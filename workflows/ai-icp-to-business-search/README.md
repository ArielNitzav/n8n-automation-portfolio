# AI ICP to Business Search

## Summary

Conversational n8n workflow that turns a free-text ideal customer profile into structured Explorium business search filters, then fetches matching businesses.

## Business Context

This was built as a public demonstration for Explorium users. The goal was to show how MCP tools and LLM agents can make a technical business-search API usable through natural language.

## Architecture

Chat trigger -> LLM agent -> MCP autocomplete/tools -> structured output parser -> Explorium Fetch Businesses API.

![Workflow diagram](diagram.png)

## Input

A user enters a natural-language ICP, for example:

```text
Find mid-market SaaS companies in the US using Salesforce and showing recent hiring growth.
```

## Output

The agent creates a JSON filter object for Explorium's Fetch Businesses endpoint. The workflow then returns matching business records and pagination metadata from the API.

Typical fields include `business_id`, `name`, `domain`, `website`, `business_description`, `country_name`, `region`, `city_name`, `number_of_employees_range`, `yearly_revenue_range`, `naics`, `linkedin_profile`, `response_context`, and `total_results`.

## Key n8n Concepts

- Chat trigger
- LangChain agent node
- Anthropic chat model
- MCP client tool
- Structured output parser
- Custom Explorium API node

## What This Demonstrates

- Constrained LLM prompting
- Natural-language-to-API translation
- Tool-assisted taxonomy resolution
- JSON schema enforcement before API execution
- Product demo workflow design
