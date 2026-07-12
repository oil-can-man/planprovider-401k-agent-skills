# PlanProvider.Pro MCP

Research retirement plans and service providers with an AI assistant. The [PlanProvider.Pro](https://planprovider.pro/) MCP connects compatible clients to Form 5500-derived plan records and a directory of auditors, advisors, administrators, recordkeepers, insurers, and ERISA attorneys.

## What you can do

- Find a company's retirement plan and review participants, assets, filing context, and listed providers.
- Search for retirement-plan providers by service, name, or state.
- Retrieve provider profiles and canonical source pages.
- Build sourced research or prospecting briefs from a named list of employers.

Every result is designed to be traceable to a canonical PlanProvider.Pro page, so an assistant can separate filing-derived facts from interpretation.

## Get started

Add this remote MCP endpoint in a compatible client such as Codex, Claude, Cursor, or VS Code:

```text
https://swhejpcukgzywbwacfdv.supabase.co/functions/v1/mcp
```

Then:

1. Let the client open the PlanProvider.Pro OAuth flow.
2. Sign in and approve access.
3. Ask a retirement-plan research question.

The endpoint is public by design. OAuth and the connected account determine which rows and fields are available. Never put an access token in a configuration file or prompt.

The MCP provides these read-only research tools:

- `lookup_company_plan` — find indexed retirement plans by company or sponsor name.
- `search_providers` — search auditors, advisors, administrators, insurers, and ERISA attorneys.
- `get_provider` — retrieve a provider profile after its slug is known.

See [`mcp/README.md`](mcp/README.md) for detailed setup guidance, tool behavior, examples, and source-grounding rules.

## Discovery resources

- [MCP Server Card](https://planprovider.pro/.well-known/mcp/server-card.json)
- [API catalog](https://planprovider.pro/.well-known/api-catalog.json)
- [OAuth protected-resource metadata](https://planprovider.pro/.well-known/oauth-protected-resource)
- [OAuth authorization-server metadata](https://planprovider.pro/.well-known/oauth-authorization-server)
- [Agent Skills index](https://planprovider.pro/.well-known/agent-skills/index.json)
- [Crawler guide](https://planprovider.pro/llms.txt)

## Example prompts

```text
Find the retirement plan for Acme Manufacturing. Show participants, assets, filing year, current providers, and the canonical source URL.
```

```text
Search for 401(k) auditors in Texas, shortlist the best matches, and cite their PlanProvider.Pro profile URLs.
```

```text
For these named employers, identify the listed advisor and recordkeeper. Separate filing-derived facts from any prospecting inference.
```

## Agent skills

The included skill files teach compatible agents how to use the MCP for common workflows:

- [Hire 401(k) auditor](hire-401k-auditor/SKILL.md)
- [Hire plan advisor](hire-plan-advisor/SKILL.md)
- [Hire TPA or recordkeeper](hire-tpa-recordkeeper/SKILL.md)
- [Research plan health](research-plan-health/SKILL.md)
- [Research 401(k) benchmarks](research-401k-benchmarks/SKILL.md)
- [Use the Form 5500 MCP](use-form-5500-mcp/SKILL.md)
- [Prospect retirement-plan accounts](plan-prospecting/SKILL.md)

The machine-readable [skill index](index.json) contains the published skill URLs and SHA-256 digests.

## Data and access notes

Form 5500 data can be delayed, amended, or tied to a filing period rather than a provider relationship today. Preserve the filing context, distinguish MCP-returned fields from linked-page details, and include canonical PlanProvider.Pro source URLs.

The MCP is a research tool, not legal, fiduciary, investment, tax, or accounting advice. Account tier and OAuth authorization determine which rows and fields a connected client can access.

## License

MIT
