# AI Candidate-Sourcing Automation

## Summary

End-to-end candidate sourcing workflow for a global e-commerce risk-intelligence customer. The workflow turns a job description into a ranked, explained candidate shortlist.

## Business Context

The workflow was built to replace an incumbent LinkedIn-based sourcing tool with an automated Explorium-powered process. It combines job-description interpretation, candidate search, enrichment, and LLM-based ranking.

## Architecture

Form submission -> LLM filter generation -> form constraint injection -> Explorium prospect search -> customer-domain exclusion -> batching -> profile enrichment -> LLM candidate scoring -> structured output parser -> sorting -> CSV export -> Google Drive upload.

![Workflow diagram](diagram.png)

## Input

The workflow starts from an n8n form with:

- job description / target role text
- whether to include related job titles
- job level constraints
- job department constraints
- company size constraints
- minimum/maximum total experience
- minimum/maximum current-role tenure

## Output

A ranked CSV shortlist with structured candidate evaluation fields:

- `prospect_id`
- `full_name`
- `role_evaluated`
- `fit_score`
- `confidence`
- `recommendation`
- `summary`
- `top_reasons`
- `dealbreakers`
- `missing_information`
- `red_flags`

## Key n8n Concepts

- Form trigger
- LangChain agent nodes
- Anthropic chat model
- Structured output parser with auto-fix
- Custom Explorium prospect fetch/enrichment nodes
- Split in batches
- Merge
- Sort
- Convert to file
- Google Drive upload

## What This Demonstrates

- Prompt engineering for candidate search and evaluation
- Structured LLM output for operational workflows
- API-based candidate sourcing
- Batch enrichment
- Scoring, ranking, and explainability
- Exporting business-ready deliverables
