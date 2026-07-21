# Company Parent Enrichment Pipeline

## Summary

Google Drive based CSV enrichment workflow that maps companies to their parent and ultimate-parent entities, enriches each entity with firmographics, and returns a normalized CSV.

## Business Context

The sales team used this workflow to map customer and prospect corporate entities. It helped identify parent-company relationships and produce a cleaner account view for go-to-market work.

This workflow uses Explorium's productized company hierarchies API. It is related to earlier company-hierarchy work, but it is not the original proof of concept that created the API.

## Architecture

Google Drive trigger -> download CSV -> parse CSV -> batch rows -> match businesses by company name and website -> fetch hierarchy IDs -> enrich company, parent, and ultimate parent -> normalize schema -> merge with original rows -> convert to CSV -> upload to Google Drive.

![Workflow diagram](diagram.png)

## Input

CSV file uploaded to a watched Google Drive folder.

Required columns:

```csv
company_name,company_website
Acme Inc,https://www.acme.example
Example Retailer,https://www.example-retailer.example
```

## Output

An enriched CSV containing the original company plus canonical company, parent, and ultimate-parent fields.

Field groups include:

- company firmographics
- parent company firmographics
- ultimate parent company firmographics
- hierarchy fields such as subsidiaries and organization tree

## Reliability Notes

The workflow batches input rows because hierarchy responses can be large. Batching helps keep payload sizes manageable and avoids integration/rate-limit issues.

Rows that cannot be matched to a business ID cannot proceed through hierarchy enrichment.

## Key n8n Concepts

- Google Drive trigger
- CSV parsing
- Split in batches
- Custom Explorium match and enrichment nodes
- HTTP request node
- Conditional filtering
- Multi-branch enrichment
- Merge nodes
- Code nodes for schema normalization
- CSV export

## What This Demonstrates

- File-based automation
- Entity matching
- API orchestration
- Parent/ultimate-parent hierarchy modeling
- Batch enrichment under payload constraints
- CSV-safe schema design
