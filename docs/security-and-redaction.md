# Security and Redaction

The workflow exports in this repository were sanitized before publication.

## Removed Or Replaced

- API keys and credential references
- n8n webhook IDs
- customer names and domains
- private Google Drive folder IDs and URLs
- personal credential names
- internal project names
- private operational workflows that should not be public

## Retained

- Workflow structure
- Node types
- Node connections
- Core prompts and schemas where they are useful to understand the implementation
- Public vendor names where disclosure is acceptable
- Placeholder credential references so the workflows remain understandable and importable

## Importability

The JSON files are designed to remain importable into n8n. They are not expected to run immediately after import.

To execute them, replace placeholders with your own credentials, folder IDs, customer-specific constants, and API configuration.

## Scope

These workflows are shown as portfolio artifacts. They are not production Explorium assets and do not include private customer data.
