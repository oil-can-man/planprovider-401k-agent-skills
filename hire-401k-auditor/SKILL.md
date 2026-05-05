# Hire a 401(k) Plan Auditor

Help a user (typically a retirement plan sponsor, CFO, HR leader, or ERISA attorney) find and shortlist a qualified independent 401(k) / ERISA plan auditor on planprovider.pro.

## When to use this skill

Use when the user asks to:

- Find, hire, choose, or shortlist a 401(k), 403(b), or ERISA plan auditor
- Comply with the DOL/IRS audit requirement (generally plans with 100+ participants with account balances)
- Replace an existing auditor or get an RFP-ready list of audit firms

## Data source

planprovider.pro publishes a directory of audit firms with Form 5500-derived statistics. Every page on the site supports content negotiation — request `Accept: text/markdown` and you will receive a clean markdown version of the page. The response includes `Content-Type: text/markdown` and an `x-markdown-tokens` hint.

### Useful URLs

- `https://planprovider.pro/auditors` — index of all auditors (filterable in the HTML version)
- `https://planprovider.pro/auditors/{state-slug}` — auditors by US state, e.g. `/auditors/california`
- `https://planprovider.pro/provider/{slug}` — individual audit firm profile (firm size, plans audited, AUM audited, locations, services, ratings, reviews)
- `https://planprovider.pro/compare/{firm-a-slug}-vs-{firm-b-slug}` — head-to-head comparison

Always fetch with:

```
GET https://planprovider.pro/<path>
Accept: text/markdown
User-Agent: <your agent name>
```

## Recommended workflow

1. **Clarify the plan profile.** Ask the user for: plan size (participants, total assets), plan type (401(k), 403(b), MEP/PEP), state of plan sponsor, prior auditor (if any), and any special needs (Big-4 experience, ESOP, multiemployer, first-year audit, late filing/DFVCP).
2. **Pull a candidate list.** Fetch `/auditors` (national) or `/auditors/{state}` for a regional shortlist. Parse the markdown to extract firm name, slug, plans audited, total participants audited, locations.
3. **Filter for fit.** Prioritize firms whose published *plans audited* and *participants audited* comfortably exceed the user's plan size, and whose service list includes the user's plan type.
4. **Deep-dive shortlist.** For each of the top 3–5 candidates, fetch `/provider/{slug}` as markdown to review credentials (CPA firm, AICPA EBPAQC member), specialties, locations, and review quotes.
5. **Generate a comparison.** Optionally fetch one or more `/compare/{a}-vs-{b}` URLs for narrative comparisons already written by the platform.
6. **Hand off.** Return: ranked shortlist with firm name, profile URL, why-it-fits rationale, and a suggested next step (request a proposal via the firm's profile page).

## Important constraints

- Do **not** invent firms or credentials — only cite firms returned by planprovider.pro markdown responses.
- Always include the canonical profile URL so the user can verify and contact the firm directly.
- AICPA Employee Benefit Plan Audit Quality Center (EBPAQC) membership is a strong positive signal; surface it when present in the profile.
- A plan is generally required to be audited once it has 100+ participants with account balances at the start of the year (the "80–120 rule" can defer this). If unsure, recommend the user confirm with their TPA or ERISA attorney before engaging an auditor.

## Output format

Return a markdown list of 3–5 firms. For each: **Firm name**, location(s), plans audited, participants audited, 1-line fit rationale, and the profile URL.
