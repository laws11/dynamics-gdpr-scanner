# PRD: Dynamics 365 GDPR Compliance Scanner

## Problem Statement

Organisations using Microsoft Dynamics 365 struggle to verify that their environment is configured in compliance with GDPR. Personal data is spread across standard and custom tables, audit logging is inconsistently enabled, field-level security is often bypassed using JavaScript workarounds, and access controls are frequently too broad. There is no out-of-the-box tool that gives a Data Protection Officer (DPO) or compliance team a clear, structured view of where their Dynamics environment is exposed. Manual audits are time-consuming, inconsistent, and do not scale across multiple client environments.

## Solution

A .NET CLI tool that connects to a Dynamics 365 environment using Azure AD credentials, scans all tables and fields for personal data using AI classification, then checks each identified personal data field against three enforcement controls: audit logging, access controls, and field-level security. The results are written as a structured JSON file that Power BI can consume to generate a compliance report automatically. The tool is designed from the ground up to transition to a cloud-hosted Azure service with a self-service frontend.

## User Stories

1. As a DPO, I want to run a scan against our Dynamics environment and receive a structured report, so that I can understand our GDPR exposure without needing technical knowledge of the system internals.
2. As a compliance consultant, I want the tool to automatically identify personal data fields across all tables, so that I don't have to manually catalogue every field in the environment.
3. As a compliance consultant, I want the tool to scan custom tables as well as standard ones, so that client-specific customisations are not missed.
4. As a DPO, I want to see whether audit logging is enabled at both entity and field level for personal data fields, so that I can verify there is an accountability trail for data access and changes.
5. As a DPO, I want to see which security roles have read access to entities containing personal data, so that I can assess whether access is appropriately restricted.
6. As a compliance consultant, I want the tool to detect when a field has no field-level security profile but is referenced in form JavaScript, so that I can flag UI-based hiding as an insufficient GDPR control.
7. As a DPO, I want each finding to include a plain-English reason explaining why a field is considered personal data, so that I can communicate findings to non-technical stakeholders.
8. As a DPO, I want to see a global audit warning prominently in the report if org-level auditing is disabled, so that I know immediately that all field-level audit findings are unreliable.
9. As a compliance consultant, I want the output to be a JSON file I can import into Power BI, so that I can generate a visual compliance dashboard with minimal manual effort.
10. As a compliance consultant, I want each finding to have a clear compliance status (compliant, at-risk, violation), so that the Power BI report can use colour coding and filtering without transformation.
11. As a compliance consultant, I want the tool to work against any Dynamics 365 environment by providing credentials, so that I can use it across multiple client engagements.
12. As a developer, I want credentials provided via a `.env` file, so that sensitive information is never hardcoded or committed to source control.
13. As a developer, I want the tool to only scan tables that are visible in the environment's model-driven apps, so that the scan reflects what users actually interact with rather than all system tables.
14. As a developer, I want to optionally restrict the scan to a specific model-driven app via configuration, so that large environments with multiple apps can be scanned selectively.
15. As a developer, I want known Dynamics system fields to be excluded before the AI classification step, so that token costs are minimised and AI results are focused on meaningful fields.
16. As a developer, I want the AI classification to run per table rather than across all tables at once, so that field context is preserved and token limits are respected.
17. As a developer, I want the output path to be configurable via environment variable, so that the same codebase works locally and in Azure Blob Storage without code changes.
18. As a future SaaS user, I want to provide my environment URL, tenant ID, client ID, and client secret through a web frontend, so that I can run a scan without needing developer access or a local tool installed.
19. As a DPO reviewing results in Power BI, I want a summary section showing total tables scanned, tables with findings, and total findings, so that I can see the overall compliance posture at a glance.
20. As a compliance consultant, I want the scan to include known GDPR-sensitive standard tables (contact, account, lead, etc.) whenever they are present in the environment, so that the most critical entities are always covered.
21. As a developer, I want the core scanning logic isolated in a class library separate from the CLI runner, so that it can be reused by an Azure Function or Web API without rewriting.
22. As a compliance consultant, I want the report to indicate whether a table is a custom table or a standard Dynamics table, so that I can distinguish between platform risk and customisation risk.

## Implementation Decisions

- **Solution structure:** Three projects — `DynamicsGdprScanner.Core` (class library, all logic), `DynamicsGdprScanner.Cli` (console runner), `DynamicsGdprScanner.Tests` (xUnit).
- **Authentication:** Azure AD client credentials flow via MSAL.NET. Credentials loaded from `.env` file — never logged, stored in output, or committed to source control.
- **Table discovery:** Query `appmodulecomponent` to fetch tables present in model-driven apps. Intersect with a hardcoded reference set of known GDPR-sensitive standard table logical names. Include all custom tables found in the apps.
- **Known GDPR-sensitive standard tables reference set:** `contact`, `account`, `lead`, `systemuser`, `customeraddress`, `email`, `phonecall`, `appointment`, `socialprofile`, `incident`, `invoice`, `salesorder`, `quote`.
- **Field filtering:** Before AI classification, exclude fields whose `logicalName` matches a hardcoded exclusion list of known-safe Dynamics system fields. Do not filter by field type — integers and booleans are included because they can represent personal data (SSN, bank account, birthdate, marital status) particularly in Danish GDPR context.
- **AI classification:** Azure OpenAI, per-table batching. Each request contains `displayName`, `logicalName`, `description`, and `fieldType` for all non-excluded fields in a table. AI returns which fields are personal data and a reason for each. Token usage to be evaluated after first working version before adding further optimisation.
- **Enforcement checks (code only, no AI cost):**
  - *Audit:* `EntityMetadata.IsAuditEnabled` + `AttributeMetadata.IsAuditEnabled`. Statuses: `compliant` (both on), `at-risk` (entity on, field off), `violation` (entity off).
  - *Access controls:* Security roles with read access to the entity. Statuses: `compliant` (purpose-specific roles only), `at-risk` (broad roles such as Basic User or System Administrator present), `violation` (unrestricted catch-all role).
  - *Field-level security:* Check if a field-level security profile is assigned. If none: scan form XML and web resources for references to the field `logicalName`. Status: `at-risk` if referenced in JavaScript with no FLS profile. Pure string matching — zero AI cost.
- **Global audit check:** Single API call before table scanning. Result stored in `scanMetadata.globalAuditEnabled`. Warning message added to `scanMetadata.globalAuditWarning` if disabled. Scan continues regardless.
- **Output:** Written via `IOutputWriter` interface. Local implementation writes to configurable path (`OUTPUT_PATH` env var, default `./output/scan-{timestamp}.json`). Azure implementation will write to Blob Storage — same interface, different implementation, zero changes to Core logic.
- **Key interfaces:** `IAuthTokenProvider`, `IDynamicsMetadataClient`, `IAiClassifier`, `IOutputWriter`, `GdprScanOrchestrator`.

### JSON Output Contract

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

## Testing Decisions

- **What makes a good test:** Tests assert on external behaviour only — what goes in and what comes out. Never test internal implementation details like private methods or intermediate state. A test should survive a refactor of the internals without changing.
- **Primary test seam:** `GdprScanOrchestrator` — the single orchestrator that wires all dependencies together. Integration tests inject mocked implementations of all four interfaces and assert on the final JSON output structure and compliance status values.
- **Interfaces to mock in tests:**
  - `IAuthTokenProvider` — eliminates need for real Azure AD credentials in tests
  - `IDynamicsMetadataClient` — eliminates need for a live Dynamics environment
  - `IAiClassifier` — returns deterministic field classifications for predictable test assertions
  - `IOutputWriter` — captures written output in memory for assertion
- **Modules to test:**
  - `GdprScanOrchestrator` — full pipeline tests with all mocked dependencies
  - `FieldFilter` — unit tests for system field exclusion logic
  - `ComplianceChecker` — unit tests for audit/access/FLS status determination logic
  - `AiClassifier` — unit tests for prompt construction and response parsing
- **Test framework:** xUnit with TDD discipline — write a failing test before writing any implementation code.

## Out of Scope

- Automated remediation — the tool identifies and reports issues but does not fix them
- GDPR Article 9 special category data detection beyond what the AI naturally identifies (e.g. health data, political opinions) — the AI will flag these but no specific rules are hardcoded
- Non-Dynamics data sources (SharePoint, Dataverse outside model-driven apps, external databases)
- Email or notification delivery of the report
- Multi-environment comparison in a single scan
- Historical scan diffing (comparing current scan to a previous one)
- User interface for the local CLI version — credentials via `.env` only
- Scheduled/automated scanning — manual trigger only in v1

## Further Notes

- The project is intentionally designed for a future transition to an Azure-hosted SaaS service. The class library architecture, `IOutputWriter` abstraction, and Azure AD credential model all reflect this. When transitioning to Azure, the CLI runner is replaced by an Azure Function or Web API project — Core logic is unchanged.
- The tool is intended to be usable across any Dynamics 365 environment regardless of which modules (Sales, Customer Service, Field Service etc.) are installed. Table discovery via model-driven apps ensures the scan adapts to what is actually present.
- Danish GDPR context is explicitly considered — CPR numbers, bank account numbers, and fields like marital status or union membership are relevant personal/special category data and must not be filtered out by field type.
- Token cost for Azure OpenAI classification should be measured after the first working version before any optimisation is attempted. The per-table batching approach is chosen for accuracy over cost efficiency.
