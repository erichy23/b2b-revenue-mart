# b2b-revenue-mart

A dbt + Snowflake analytics engineering project modeling B2B sales pipeline data. Focus is price realization and revenue drivers.

## Business context

MavenTech is a B2B company selling computer hardware. Sales negotiate deal-by-deal, so actual close values diverge from list price in both directions. This mart makes that variance measurable.

## Questions this mart answers

1. Is revenue growth driven by volume, price realization, or product/segment mix?
2. Which sales agents rely on deep discounting to hit volumne, and how does their price realization compare to the team median?
3. Which sectors show deteriorating price realization over time?
4. What are the stage conversion rates and cycle times from Prospecting > Engaging > Won, split by regional office?
5. Do larger accounts systematically receive better pricing, and is the magnitude justified?

## Data Source
Maven Analytics — CRM Sales Opportunities (originally from data.world).
License: Public Domain. Raw CSVs are committed under `seeds/`.

| Table | Rows | Role |
|---|---|---|
| sales_pipeline | 8,800 | Fact — one row per opportunity |
| accounts | 85 | Dimension |
| products | 7 | Dimension |
| sales_teams | 35 | Dimension |

Coverage: 2016-10-20 to 2017-12-31.

## Data Quality Findings
[TODO]

## Modeling Decisions
[TODO]

## Architecture

seeds/ > staging/ > intermediate/ > marts/

## Stack
- dbt Code
- Snowflake
- GitHub Actions