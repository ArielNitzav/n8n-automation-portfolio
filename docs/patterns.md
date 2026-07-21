# Implementation Patterns

## Structured LLM Output

The AI workflows use structured output parsers instead of relying on free-form model responses. This keeps the downstream API calls deterministic and reduces parsing failures.

## LLM As Translator, API As Source Of Truth

The agent nodes translate natural language into validated filters or scoring objects. The actual retrieval and enrichment work remains API-driven.

## Batch Processing

The company enrichment workflow batches input rows to stay within API payload, integration, and rate-limit constraints.

## Schema Normalization

Code nodes are used where n8n's native nodes become awkward: flattening API responses, prefixing parent-company fields, stringifying nested arrays for CSV output, and enforcing final column order.

## Public Export Hygiene

Workflow exports often contain implementation metadata beyond credentials. Before publication, the workflows were scanned for customer names, webhook IDs, folder IDs, hardcoded keys, and private URLs.
