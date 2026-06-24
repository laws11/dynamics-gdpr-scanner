# GDPRScanner — Project Context

This document captures all agreed design decisions for the Dynamics 365 GDPR Compliance Scanner. It is the source of truth for any agent or developer continuing this work.

---

## What We Are Building

A tool that scans a Microsoft Dynamics 365 environment for GDPR compliance issues and outputs a structured JSON file that Power BI can consume to generate a compliance report automatically.

The project is also a **learning project** for the developer — explanations of .NET patterns, C# idioms, and SaaS architecture decisions should be thorough at every implementation step.

---

## Current Status

**Design complete. Implementation not yet started.**

The next step is to scaffold the solution and implement the authentication module using TDD.

---

## Technology Stack

| Concern | Choice | Reason |
|---|---|---|
| Language | C# .NET | Developer has 5 years Dynamics/C# background |
| AI classification | Azure OpenAI | Stays within Azure tenant — GDPR-friendly, consistent credential model |
| Auth | Azure AD client credentials (OAuth 2.0) | Works locally and in Azure without interactive login |
| Config | `.env` file | Simple, safe, gitignored, maps to Azure env vars later |
| Testing | xUnit + TDD | Test-driven from the first line of code |
| Output | JSON file (local) → Azure Blob Storage (cloud) | Power BI connects directly to Blob container |

---

## Solution Structure

```
DynamicsGdprScanner/
├── DynamicsGdprScanner.Core/        # All business logic (class library)
├── DynamicsGdprScanner.Cli/         # Console app runner
└── DynamicsGdprScanner.Tests/       # xUnit test project
```

The Core library is intentionally decoupled from the runner so it can be reused by an Azure Function or Web API project without rewriting when transitioning to cloud.

---

## Scan Pipeline (in order)

### Step 1 — Global Audit Check
- One API call to check if org-level auditing is enabled
- Result stored in `scanMetadata.globalAuditEnabled`
- If off: warning added — `"Organisation-level auditing is disabled. All field-level audit findings are invalid until this is resolved."`
- Does **not** abort the scan

### Step 2 — Fetch All Tables
- Query all model-driven apps in the environment via `appmodulecomponent`
- Intersect with a hardcoded reference set of known GDPR-sensitive standard tables (see below)
- Also include all custom tables found in the apps
- Optional `.env` variable `TARGET_APP_ID` to restrict scan to a specific app (defaults to all apps)

### Step 3 — Filter System Fields
- For each table, fetch all fields with: `displayName`, `logicalName`, `description`, `fieldType`
- Remove fields whose `logicalName` matches a hardcoded exclusion list of known-safe Dynamics system fields (~20–30 entries, e.g. `timezoneruleversionnumber`, `utcconversiontimezonecode`, `importsequencenumber`)
- **Do not filter by field type** — integers (SSN, bank account) and booleans (marital status, union membership) are included because they can be personal data, especially in Danish GDPR context
- Evaluate token costs after first working version before adding further optimisation

### Step 4 — AI Classification (Azure OpenAI, per table)
- Send one request per table containing filtered field metadata
- AI returns which fields are personal data and a reason for each
- No AI call is made for tables that have zero fields after filtering

### Step 5 — Enforcement Checks (code only, no AI cost)
Run only on fields the AI flagged as personal data:

#### a) Audit Logging
- Check `EntityMetadata.IsAuditEnabled` (entity level)
- Check `AttributeMetadata.IsAuditEnabled` (field level)
- ✅ Compliant: both enabled
- ⚠️ At risk: entity on, field off
- ❌ Violation: entity audit off

#### b) Access Controls
- Check which security roles have read access to the entity
- ✅ Compliant: purpose-specific roles only
- ⚠️ At risk: broad roles present (e.g. Basic User, System Administrator)
- ❌ Violation: unrestricted catch-all role

#### c) Field-Level Security vs JavaScript Hiding
- Check if a field-level security profile is assigned to the field
- If **no** FLS profile: scan form XML and web resources for references to the field's `logicalName`
- ⚠️ At risk: no FLS profile but field referenced in form JavaScript — UI hiding is not a GDPR control, data remains accessible via API
- Pure API + string matching — zero AI token cost

### Step 6 — Output JSON
- Written via `IOutputWriter` interface
- Local implementation: file at configurable path (`.env`: `OUTPUT_PATH`), default `./output/scan-{timestamp}.json`
- Future Azure implementation: Azure Blob Storage (swap implementation, zero changes to scan logic)
- Power BI connects to blob container and refreshes automatically when new file lands

---

## JSON Output Structure

```json
{
  "scanMetadata": {
    "environmentUrl": "https://org.crm.dynamics.com",
    "scannedAt": "2026-06-24T10:00:00Z",
    "scanVersion": "1.0.0",
    "globalAuditEnabled": true,
    "globalAuditWarning": null
  },
  "summary": {
    "tablesScanned": 42,
    "tablesWithFindings": 12,
    "totalFindings": 38
  },
  "tables": [
    {
      "displayName": "Contact",
      "logicalName": "contact",
      "isCustomTable": false,
      "findings": [
        {
          "fieldDisplayName": "Email Address",
          "fieldLogicalName": "emailaddress1",
          "fieldType": "string",
          "aiReason": "Contains personal email address — direct identifier under GDPR Art. 4",
          "auditStatus": "compliant",
          "accessControlStatus": "at-risk",
          "accessControlDetail": "Basic User role has read access",
          "fieldSecurityStatus": "at-risk",
          "fieldSecurityDetail": "No field-level security profile. Field referenced in JavaScript: form_contact_main.js"
        }
      ]
    }
  ]
}
```

---

## Known GDPR-Sensitive Standard Tables (Reference Set)

These tables are always included in the scan **if present in the environment's model-driven apps**:

| Logical Name | Reason |
|---|---|
| `contact` | Core personal data — name, email, phone, address, DOB |
| `account` | Holds primary contact details |
| `lead` | Prospect personal data before conversion |
| `systemuser` | Employee/internal user data |
| `customeraddress` | Physical addresses linked to contact/account |
| `email` | Email content and recipients |
| `phonecall` | Call records with participants |
| `appointment` | Meeting records with attendees |
| `socialprofile` | Social media identities linked to contacts |
| `incident` | Support cases — contains customer communication |
| `invoice` | Financial records linked to contacts |
| `salesorder` | Order records with customer details |
| `quote` | Quote records with customer details |

> Note: `activityparty` was considered but excluded — it is an internal relationship table, not visible or meaningful to a DPO.

---

## Future: Azure-Hosted Service

The eventual target is an Azure-hosted service with a frontend where users provide:
- Environment URL
- Tenant ID
- Client ID
- Client Secret

The class library architecture is designed for this transition — the CLI runner is replaced by an Azure Function or Web API project with zero changes to Core logic.

---

## Sensitive Data Handling

- Credentials never logged, stored in output, or committed to source control
- `.env` file is gitignored
- Azure OpenAI keeps data within the Azure tenant (GDPR-friendly)
- Output JSON contains findings only — no raw field values, no credentials

---

## Suggested Skills for Next Session

When continuing implementation, invoke these skills:

- `/tdd` — use for all feature implementation (red-green-refactor from the first module)
- `/codebase-design` — use when designing module interfaces (e.g. `IOutputWriter`, `ITableScanner`)
- `/diagnosing-bugs` — use if something breaks during implementation
- `/domain-modeling` — use if domain terminology needs sharpening as the codebase grows

---

## Next Steps

1. Scaffold the solution: `dotnet new sln`, add three projects, add project references and NuGet packages
2. Implement authentication module (MSAL.NET, client credentials) — first failing test, then implementation
3. Implement table fetcher (model-driven app query + known table intersection)
4. Implement field filter (system field exclusion list)
5. Implement Azure OpenAI classifier
6. Implement enforcement checks (audit, access control, JS hiding)
7. Implement JSON output via `IOutputWriter`
8. Wire up CLI runner
