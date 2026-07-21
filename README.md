# n8n Automation Portfolio

Production-style n8n workflows focused on AI-assisted data workflows, API orchestration, enrichment pipelines, and business-process automation.

These workflows were built during my work at Explorium. They have been sanitized for public review: credentials, internal IDs, customer identifiers, private folders, webhook IDs, and sensitive implementation details were removed or replaced with placeholders.

## Workflows

| Workflow | What it demonstrates |
| --- | --- |
| [AI ICP to Business Search](workflows/ai-icp-to-business-search) | Conversational ICP-to-API workflow using an LLM agent, MCP tools, structured output parsing, and Explorium business search |
| [AI Candidate-Sourcing Automation](workflows/ai-candidate-sourcing-automation) | End-to-end candidate sourcing workflow for a global e-commerce risk-intelligence customer: job description parsing, candidate search, enrichment, scoring, ranking, and CSV export |
| [Company Parent Enrichment Pipeline](workflows/company-parent-enrichment-pipeline) | Google Drive CSV intake, business matching, company hierarchy enrichment, parent/ultimate-parent firmographics, batching, and canonical CSV output |

## Skills Demonstrated

- Designing multi-step n8n automations with branching, batching, merging, and file-based handoffs
- Building LLM-assisted workflows with MCP tools, structured JSON outputs, and constrained prompt design
- Orchestrating REST APIs across enrichment, search, Google Drive, and Explorium data products
- Turning business inputs into usable data products: ranked candidate shortlists, ICP search results, and enriched company hierarchy files
- Handling public-repo hygiene: sanitized credentials, customer identifiers, webhook IDs, and private integration details

## How To Review

Each workflow folder contains:

- `workflow.json`: sanitized n8n export
- `README.md`: business context, architecture, inputs, outputs, and implementation notes
- `sample-input.*`: representative fake input
- `sample-output.*`: representative fake output

The workflows are intended to remain importable into n8n, but they are not runnable without reconnecting credentials and replacing placeholders.

## Import Notes

To run any workflow, create your own credentials in n8n and reconnect the placeholder credential references:

- Explorium API
- Anthropic API
- MCP HTTP header auth
- Google Drive OAuth, where relevant

Some placeholder values also need to be replaced, such as Google Drive folder IDs and customer-domain filters.

## Public Safety

See [Security and Redaction](docs/security-and-redaction.md) for what was removed and why.
