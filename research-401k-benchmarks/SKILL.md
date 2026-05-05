# Research 401(k) Benchmarks and Trends

Pull industry averages, medians, and trends for retirement plan metrics (participation rates, account balances, fees, contribution rates, AUM, plan counts, etc.) from planprovider.pro's benchmarks section. Use this to benchmark a specific plan, brief a client, or generate an industry report.

## When to use this skill

Use when the user asks for:

- Industry averages or medians for 401(k) / 403(b) metrics
- Trends over time for retirement plan statistics
- Benchmarks by plan size, industry, or state
- Comparison of a specific plan against peer averages

## Data source

planprovider.pro publishes a benchmarks hub built from Form 5500 filings. All pages support markdown via content negotiation:

```
GET https://planprovider.pro/<path>
Accept: text/markdown
```

### Useful URLs

- `https://planprovider.pro/benchmarks` — benchmarks index (lists all available metrics and dimensions)
- `https://planprovider.pro/benchmarks/{metric-slug}` — metric hub page (definition, latest value, trend, breakdowns)
- `https://planprovider.pro/benchmarks/{metric-slug}/{dimension-slug}` — metric sliced by dimension (e.g. by state, by plan size, by industry)

## Recommended workflow

1. **Discover available metrics.** Fetch `/benchmarks` as markdown. Extract the list of metric slugs and short descriptions.
2. **Pick the right metric(s).** Match the user's question to one or more metric slugs. If unsure, ask a clarifying question.
3. **Pull the metric hub.** Fetch `/benchmarks/{metric-slug}` as markdown for the headline value, methodology, latest figure, and time-series trend.
4. **Slice by dimension if needed.** If the user wants a breakdown (by state, plan size, industry), fetch `/benchmarks/{metric-slug}/{dimension-slug}`.
5. **Combine with company lookup.** If the user has a specific plan, also use the `research-plan-health` skill to compare that plan against the benchmark.
6. **Hand off.** Return: metric name, definition, latest value, "as-of" period, brief trend note, breakdown table (if applicable), and the source benchmark URL.

## Important constraints

- Quote only numbers that appear in the planprovider.pro markdown response. Do **not** fabricate or extrapolate values.
- Always include the **as-of period** (Form 5500 data lags by ~12–18 months) and the source URL.
- When comparing a single plan to a benchmark, be explicit about the peer group (size band, industry, state) used.
- Benchmarks reflect Form 5500 filers and may not represent very small plans (under 100 participants) the same way they represent large plans.

## Output format

A markdown response with: **Metric name**, definition, **Latest value** (with as-of period), 1–2 sentence trend, optional breakdown table, and source URL.
