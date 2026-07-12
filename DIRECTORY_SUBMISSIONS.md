# Agent Skills Directory Submission Progress

Last checked: 2026-07-11

This file tracks public distribution work for the [PlanProvider.Pro Agent Skills repository](https://github.com/oil-can-man/planprovider-401k-agent-skills).

## Scope

- Submitted only Agent Skills. No MCP server listings, server packages, registry records, or community posts were submitted.
- Skills used in this pass:
  - [`use-form-5500-mcp`](https://github.com/oil-can-man/planprovider-401k-agent-skills/tree/main/use-form-5500-mcp)
  - [`plan-prospecting`](https://github.com/oil-can-man/planprovider-401k-agent-skills/tree/main/plan-prospecting)
- Submitter: Chase Miller. The submission email is intentionally not repeated in this public progress log.

## Confirmed submissions

| Directory | Skills | Status | Evidence / next step |
| --- | --- | --- | --- |
| [MCP.Directory](https://mcp.directory/submit-skill) | `use-form-5500-mcp`, `plan-prospecting` | Submitted; under review | The site confirmed both submissions and said review/publication should occur within 24 hours. |
| [MCP Market](https://mcpmarket.com/submit) | `use-form-5500-mcp` | Free queue | The site confirmed submission to its free queue; estimated wait was 4–6 weeks. The second skill returned `Failed to submit skill` and was not retried. |
| [Awesome Skills](https://www.awesomeskills.dev/en/submit) | `use-form-5500-mcp` | Indexed immediately | [Live listing](https://www.awesomeskills.dev/en/skill/planprovider-401k-agent-skills-use-form-5500-mcp). A second deep-link attempt was treated as a duplicate of the first listing, so no duplicate was claimed. |
| [Skillstore](https://skillstore.io/submit) | `use-form-5500-mcp` | Processing / security review | [Status](https://skillstore.io/submissions/4ac9ad5e-dcdf-4499-8037-4547cf2bd716). The site expects to create a review PR in 5–10 minutes. |
| [Skillstore](https://skillstore.io/submit) | `plan-prospecting` | Processing / security review | [Status](https://skillstore.io/submissions/7a88d27c-7d39-4fa2-a4de-3f99ad74a142). The site expects to create a review PR in 5–10 minutes. |

## Agent-skill directories checked

| Directory | Result | Details |
| --- | --- | --- |
| [AgenticSkills](https://agenticskills.io/submit) | Blocked | The form returned `Submission review queue is not configured.` Do not retry until the site enables its review queue. |
| [agentskill.sh](https://agentskill.sh/submit) | Failed on the directory | A GitHub file URL caused all seven repository skills to be marked failed; a raw `SKILL.md` retry returned `Server Error`. No listing was confirmed. |
| [askill](https://askill.sh/submit) | Failed on the directory | The site found the repository but reported `Found and indexed 0 skills`; the target skill was marked failed. |
| [Skillery](https://skillery.dev/submit) | Manual auth required | The submit page is gated by “Sign In with GitHub.” |
| [Claude Skills Directory](https://skillsdir.dev/add) | Manual auth required | Submission is a GitHub issue template and the browser session was not signed in to GitHub. |
| [KillerSkills](https://killerskills.ai/submit) | Manual auth required | The form requires a KillerSkills sign-in before submission. |
| [skills.re](https://skills.re/submit) | Manual auth required | The documented flow requires connecting GitHub under Settings → Integrations before selecting a repository and version tag. |
| [skills.sh](https://www.skills.sh/docs) | No manual form confirmed | The documented distribution path is repository installation with `npx skills add oil-can-man/planprovider-401k-agent-skills`; no separate review form was confirmed. |

## MCP directory research from the supplied hit list

These are useful targets for the hosted MCP itself, but they are server directories. They were researched only; no server submission was made in this pass.

| Directory | Submission path / current finding | Why it is not marked submitted |
| --- | --- | --- |
| [Official MCP Registry](https://modelcontextprotocol.io/registry/quickstart) | Publish a `server.json` with `mcp-publisher`; GitHub authentication can publish under an `io.github.*` namespace. | The current public repository is documentation and Agent Skills, not a runnable MCP server package with registry metadata. |
| [Glama](https://glama.ai/) | Maintainer submits or connects a GitHub repository; Glama verifies repository write/admin access. | Server-only workflow; no skill submission path. |
| [Smithery](https://smithery.ai/docs) | Server publication supports hosted, external URL, and stdio release types. | Server-only workflow; no skill submission path. |
| [PulseMCP](https://www.pulsemcp.com/servers) | Directory/aggregation target; no verified Agent Skill form was found. | No skill workflow confirmed. |
| [mcp.so](https://mcp.so/) | Server submission is routed through its GitHub issue workflow. | Server-only workflow. |
| [Awesome MCP Servers](https://github.com/TensorBlock/awesome-mcp-servers) | Accepts a pull request adding a server to the relevant README category. | Server-only list. |
| [AwesomeMCP.io](https://awesomemcp.io/) | No verifiable submission workflow was found during this pass. | No skill workflow confirmed. |
| [MCP Toplist](https://mcptoplist.com/) | Aggregates from the Official Registry, Glama, Smithery, mcp.so, and PulseMCP. | No direct skill submission path. |
| [ModelContext-Protocol.com](https://modelcontext-protocol.com/) | No verifiable submission workflow was found during this pass. | No skill workflow confirmed. |
| [SafeMCP](https://safemcp.info/) | Public directory that individually categorizes and scores MCP servers. | Server-only directory; no manual skill form found. |
| [MCPize](https://mcpize.com/platform) | GitHub integration and marketplace publication are tied to deploying an MCP server on the platform. | Not a documentation/skill submission path. |
| [MCP.run](https://mcp.run/) | No verifiable submission workflow was found during this pass. | No skill workflow confirmed. |
| [MCP Market](https://mcpmarket.com/submit) | Explicitly supports Agent Skill submissions as well as MCP servers. | Agent Skills were submitted above; no server listing was submitted. |
| [Cline MCP Marketplace](https://github.com/cline/mcp-marketplace) | Accepts GitHub issues for MCP server submissions. | Server-only workflow. |
| [MCP Servers.org](https://mcpservers.org/submit) | Website submission path is for MCP server listings. | Server-only workflow. |
| [UseLoadout MCP Directory](https://www.useloadout.com/) | No verifiable Agent Skill submission workflow was found during this pass. | No skill workflow confirmed. |
| [Awesome MCP Tools](https://awesome-mcp.tools/) | Public MCP server directory and editorial content site; no Agent Skill submission path was confirmed. | Server-only / no skill workflow confirmed. |

## Manual follow-up

1. **Skillery:** Open [Skillery submit](https://skillery.dev/submit), choose **Sign In with GitHub**, authorize the repository, return to the submit page, and submit each skill using its GitHub directory URL.
2. **Claude Skills Directory:** Sign in to GitHub, then open the [add-skill issue template](https://github.com/brunogalvao/claude-skills-directory/issues/new?template=add-skill.yml). Submit one issue per skill with the repository/deep link, concise summary, and up to three relevant verticals.
3. **KillerSkills:** Sign in at [KillerSkills](https://killerskills.ai/login), return to [Submit](https://killerskills.ai/submit), and submit each public `SKILL.md` URL.
4. **skills.re:** Sign in, open Settings → Integrations → GitHub, authorize access to this repository, then use [skills.re/submit](https://skills.re/submit) to select each skill and a version tag.
5. **Skillstore:** Check the two status links above for the security audit and review PR. No action is needed unless the audit requests a change.

## Deliberately not attempted

GitHub topics, npm/PyPI publication, Reddit/Discord/Hacker News/Product Hunt posts, client marketplaces, and MCP server registries were not changed or submitted. Those actions require either a runnable/packageable MCP server or separate public launch content and are outside the Agent-Skill-only scope of this pass.
