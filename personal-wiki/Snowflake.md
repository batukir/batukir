# Snowflake Business Insights Dashboard
[Overview](Home.md) · [Projects](Projects.md) · [Development journey](Journey.md)

**Learning a data platform through a complete application**

[Repository and setup](https://github.com/batukir/snowflake-business-insights-dashboard)

## Why I made it

Snowflake came up in a conversation about the tools a team uses for its data. I had heard of it but had never used it, so I built a small sales dashboard to understand how it fits into an application.

I also wanted to practice turning an ambiguous request into something measurable: “show which products are doing well, which are declining, and how sales change over time.” Before writing code, I needed to define what declining meant, choose a fair comparison period, and decide how to handle products without enough history. The project uses synthetic data generated in the repository.

## My approach

I started with the business rules. A product is declining when revenue falls by at least 10% against the immediately preceding period of the same length. When history is insufficient, the dashboard makes that limitation visible. New products are labeled **New** instead of showing an infinite percentage change.

I separated the work into three responsibilities: Snowflake aggregates sales by month, region, and product; the Python API applies the business rules; and the dashboard presents the results. One SQL query calculates current and prior revenue with conditional aggregation, keeping both periods in a single pass over the data.

I built a local preview so I could develop and check the calculations before setting up a Snowflake account. The interface clearly identifies preview mode, and the health check reports the backend it actually checked.

## Decisions that mattered

- **Check data quality explicitly.** Snowflake's primary-key declarations do not enforce uniqueness on the standard tables used here. A duplicated dimension row could multiply revenue after a join, so the loader runs 12 data-quality checks.
- **Fit compute to dashboard usage.** I configured an XSMALL warehouse with automatic resume and suspension after 60 idle seconds, reflecting the short bursts of query activity a small dashboard generates.
- **Separate application access from setup.** The app uses its own read-only account with key-based authentication.
- **Make queries inspectable.** Query tags make application requests identifiable in Snowflake's query history.
- **Keep claims proportional to the experiment.** Roughly 10,000 rows are enough to exercise the application, but do not establish large-scale query performance or pruning behavior.

## How I checked the result

I tested numerical correctness separately from platform integration. Local tests execute the real SQL and compare results with an independent calculation in plain Python. I also deliberately broke a query to check whether the tests detected the error.

The repository README reports 100 backend tests and 24 frontend tests passing locally, plus five live integration tests passing against my Snowflake trial. Those live checks cover connectivity, seed-row counts, data quality, and revenue reconciliation. The README also records matching local and Snowflake revenue of $356,427.66 for the second half of 2025. These are the project's recorded results, rather than a fresh test run from this wiki update.

## What I learned

The main lesson was that using Snowflake involves more than changing a database connection. Separate storage and compute affect cost decisions; unenforced uniqueness affects data validation; cached results and query history affect how I inspect execution.

The setup also exposed practical mistakes. A hard-coded health label once reported Snowflake while the app used the local backend. An example username did not match the setup script. My Snowflake username contained a dot and needed quoting. Each issue reinforced the value of checking the running system and keeping setup assumptions testable.

One deliberately broken query initially escaped detection because the selected test data contained no cancelled orders. A test only catches an error when its data exercises the relevant condition.

## Where I would take it next

Run and document the included lab worksheets, inspect real query timings and result-cache reuse, and try database cloning for safe experiments. Time Travel and cloning are learning topics in the repository, not features already used by the app. Authentication would be needed before using real data.

## How this changed my approach

I now have a concrete example of why business definitions, data constraints, and test fixtures need to be designed together. A correct-looking chart can still rest on an unfair comparison or a duplicated join. For my next analytics project, I would define those failure cases early and make the last verified data state visible to the user.

[How this fits my growth](Journey.md#how-my-engineering-judgment-has-grown) · [Planned next step](Next.md)

## References

- [Project background, architecture, recorded tests, and lessons](https://github.com/batukir/snowflake-business-insights-dashboard/blob/main/README.md)
- [Snowflake lab worksheets](https://github.com/batukir/snowflake-business-insights-dashboard/tree/main/snowflake-lab)
