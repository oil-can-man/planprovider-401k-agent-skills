# PlanProvider.Pro MCP and Agent Skills

Public documentation and agent skills for the [PlanProvider.Pro](https://planprovider.pro/) retirement-plan research MCP.

This repository is a documentation mirror. The MCP implementation is hosted remotely by PlanProvider.Pro; no local server process or credentials are required.

## Connect the MCP

Add this remote MCP endpoint in a compatible client such as Codex, Claude, Cursor, or VS Code:

```text
https://swhejpcukgzywbwacfdv.supabase.co/functions/v1/mcp
```

Complete the standard PlanProvider.Pro OAuth flow when the client prompts you to sign in. Do not put an access token in a configuration file or prompt.

The MCP provides these read-only research tools:

- `lookup_company_plan` — find indexed retirement plans by company or sponsor name.
- `search_providers` — search auditors, advisors, administrators, insurers, and ERISA attorneys.
- `get_provider` — retrieve a provider profile after its slug is known.

See [`mcp/README.md`](mcp/README.md) for setup guidance, example prompts, source-grounding rules, and discovery metadata.

## Discovery resources

- [MCP Server Card](https://planprovider.pro/.well-known/mcp/server-card.json)
- [API catalog](https://planprovider.pro/.well-known/api-catalog.json)
- [OAuth protected-resource metadata](https://planprovider.pro/.well-known/oauth-protected-resource)
- [OAuth authorization-server metadata](https://planprovider.pro/.well-known/oauth-authorization-server)
- [Agent Skills index](https://planprovider.pro/.well-known/agent-skills/index.json)
- [Crawler guide](https://planprovider.pro/llms.txt)

## Included skills

These skill files teach compatible agents how to use the MCP and how to verify answers against canonical PlanProvider.Pro pages:

- [Hire 401(k) auditor](hire-401k-auditor/SKILL.md)
- [Hire plan advisor](hire-plan-advisor/SKILL.md)
- [Hire TPA or recordkeeper](hire-tpa-recordkeeper/SKILL.md)
- [Research plan health](research-plan-health/SKILL.md)
- [Research 401(k) benchmarks](research-401k-benchmarks/SKILL.md)
- [Use the Form 5500 MCP](use-form-5500-mcp/SKILL.md)
- [Prospect retirement-plan accounts](plan-prospecting/SKILL.md)

The machine-readable [skill index](index.json) contains the published skill URLs and SHA-256 digests.

## Grounding and access

MCP results are filing-derived research, not legal, fiduciary, investment, tax, or accounting advice. Form 5500 data can be delayed, amended, or tied to a filing period rather than a provider relationship today. Preserve the filing context, distinguish MCP-returned fields from linked-page details, and include canonical PlanProvider.Pro source URLs.

Account tier and OAuth authorization determine which rows and fields a connected client can access.

## License

MIT
