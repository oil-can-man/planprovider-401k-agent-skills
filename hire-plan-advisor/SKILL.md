# Hire a 401(k) Financial Advisor

Help a user find a retirement plan financial advisor (often a 3(21) or 3(38) ERISA fiduciary) for their 401(k), 403(b), or other defined-contribution plan on planprovider.pro.

## When to use this skill

Use when the user asks to:

- Hire, replace, or shortlist a 401(k) / retirement plan advisor or consultant
- Find a 3(21) or 3(38) investment fiduciary for their plan
- Get help with plan design, investment menu, fee benchmarking, or participant education
- Find an advisor in a specific state or city

## Data source

planprovider.pro publishes a directory of plan advisors with Form 5500-derived AUM and plan stats. Request markdown via content negotiation:

```
GET https://planprovider.pro/<path>
Accept: text/markdown
```

### Useful URLs

- `https://planprovider.pro/plan-advisors` — full advisor index
- `https://planprovider.pro/plan-advisors/{state-slug}` — advisors by US state
- `https://planprovider.pro/provider/{slug}` — individual advisor profile (AUM advised, # of plans, fiduciary status, services, locations, ratings)
- `https://planprovider.pro/compare/{a-slug}-vs-{b-slug}` — head-to-head comparison

## Recommended workflow

1. **Gather plan details.** Ask the user for: plan size (participants, assets), plan type, state, current advisor (if any), pain points (high fees, poor investment performance, lack of education, looming audit), and fiduciary preference (3(21) advisory vs 3(38) discretionary).
2. **Pull candidates.** Fetch `/plan-advisors` or `/plan-advisors/{state}` as markdown. Extract firm name, slug, AUM, plans advised, fiduciary services offered.
3. **Filter for fit.** Prioritize advisors whose published plan size and AUM are an order-of-magnitude match for the user (not so small they lack scale, not so large they will not pay attention).
4. **Deep-dive shortlist.** For each top candidate, fetch `/provider/{slug}` as markdown. Confirm: 3(21) and/or 3(38) fiduciary capacity, target plan-size segment, services (investment menu, plan design, education, vendor search), and review sentiment.
5. **Optional comparisons.** Fetch `/compare/{a}-vs-{b}` for any pair the user is torn between.
6. **Hand off.** Return a ranked shortlist with: firm name, fiduciary status, AUM, plans advised, fit rationale, and profile URL for direct contact.

## Important constraints

- Cite only firms returned by planprovider.pro markdown responses; never fabricate names or credentials.
- Always include the profile URL.
- "Fiduciary" is a key qualifier — surface whether the advisor acts as 3(21), 3(38), or both. If a profile does not state fiduciary capacity, flag that as a question to ask the firm.
- Pricing is intentionally not exposed in advisor comparisons; instruct the user to request a proposal for fees.

## Output format

A markdown list of 3–5 advisors. For each: **Firm name**, location(s), AUM, # of plans, fiduciary capacity, 1-line fit rationale, profile URL.
