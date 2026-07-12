# PlanProvider.Pro MCP

The PlanProvider.Pro MCP lets an AI assistant research retirement plans and the firms that serve them. It combines a searchable provider directory with Form 5500-derived company plan records and links every result back to a canonical PlanProvider.Pro source page.

It is useful for plan sponsors evaluating providers, advisors preparing research, auditors and administrators building market lists, and anyone who needs a fast starting point for retirement-plan research.

## Remote endpoint

```text
https://swhejpcukgzywbwacfdv.supabase.co/functions/v1/mcp
```

Add the endpoint through the MCP connections or integrations settings of a compatible client. The client should follow the OAuth discovery flow, open PlanProvider.Pro sign-in, and ask you to approve access.

The endpoint is public by design. The endpoint URL is not a credential. Never paste an access token into an MCP configuration file or prompt.

## First questions to try

- “Find the retirement plan for Acme Manufacturing and show participants, assets, filing year, listed providers, and the source URL.”
- “Search for 401(k) auditors in Texas and return a cited shortlist.”
- “Look up these five employers, identify their current listed providers, and separate facts from inferences.”

## Tools

### `lookup_company_plan`

Search indexed Form 5500 plan records by company or sponsor name. Results may include the sponsor, plan name, EIN, plan number, participants, assets, filing context, and canonical PlanProvider.Pro URL.

### `search_providers`

Search published retirement-plan providers by name, provider type, or US state. Supported provider types include auditors, advisors, administrators, insurers, and ERISA attorneys.

### `get_provider`

Retrieve a published provider profile after its PlanProvider.Pro slug is known.

## Recommended workflow

1. State the company, plan, provider type, geography, or named employer list being researched.
2. Call the narrowest matching MCP tool.
3. Confirm company-plan matches using sponsor, plan name, EIN, plan number, participants, assets, and filing year.
4. Follow the returned canonical PlanProvider.Pro URL when the question needs fields beyond the MCP response. Request `Accept: text/markdown` when supported.
5. Include canonical source URLs and distinguish MCP-returned fields from linked-page details.

## Example prompts

- “Use the PlanProvider.Pro MCP to find the retirement plan for Acme Manufacturing, show participants and assets, and include the canonical source URL.”
- “Search for 401(k) auditors in Texas, retrieve the top provider profiles, and cite their PlanProvider.Pro URLs.”
- “For these named employers, identify the listed advisor and recordkeeper and separate filing-derived facts from prospecting inferences.”

## Discovery metadata

- [MCP Server Card](https://planprovider.pro/.well-known/mcp/server-card.json)
- [API catalog](https://planprovider.pro/.well-known/api-catalog.json)
- [Protected-resource metadata](https://planprovider.pro/.well-known/oauth-protected-resource)
- [Authorization-server metadata](https://planprovider.pro/.well-known/oauth-authorization-server)
- [Authentication guide](https://planprovider.pro/auth.md)
- [MCP documentation](https://planprovider.pro/form-5500-ai-mcp)

## Important limitations

Form 5500 results are filing-derived and can lag, be amended, or reflect a filing period rather than a current relationship. Do not invent provider relationships, credentials, contact details, assets, participant counts, or intent signals. Account tier controls the available rows and fields. The MCP is a research tool, not legal, fiduciary, investment, tax, or accounting advice.
