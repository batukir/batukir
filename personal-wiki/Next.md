# Next big thing: a reliable analytics workflow
[Overview](Home.md) · [My growth](Journey.md) · [Snowflake lessons](Snowflake.md)

**Status: proposed direction — planning, with implementation still ahead.**

## Why this follows my recent work

The Snowflake dashboard helped me practice defining and verifying analytical results. PulseCheck gave me experience with scheduled background work. A useful next step is to connect those ideas: a sales analytics workflow that refreshes on a schedule, checks the incoming data, and makes the outcome of every run inspectable.

The question I want the application to answer is: “Are these numbers current, and what evidence says they are trustworthy?”

## The approach I would take

1. **Define the metric contract.** Document completed-order rules, date boundaries, comparison windows, and how new products and missing history appear. Build fixtures with cancelled orders, duplicate keys, empty periods, and boundary dates.
2. **Track each refresh.** Give every load a run identifier and record its source, start time, finish time, row counts, and outcome. Make retries safe so the same input cannot double revenue.
3. **Validate before publishing.** Check uniqueness, required fields, and relationships; reconcile selected totals with an independent calculation. Preserve the last verified result when a new run fails.
4. **Show freshness and failure clearly.** Display the last successful refresh and explain when a new refresh has failed. Make run history available for diagnosis.
5. **Measure platform behavior.** Use query tags and query history to record timings, warehouse activity, and cache behavior. Compare changes against a documented baseline before making performance claims.

## What would count as progress

| Milestone | Evidence I would look for |
|---|---|
| Repeatable loading | Loading the same input twice leaves row counts and revenue unchanged. |
| Useful quality gates | A duplicate dimension key or broken relationship fails validation before new results appear. |
| Trustworthy failure behavior | A failed refresh preserves the last verified result and exposes its age. |
| Correct comparisons | Independent calculations agree across normal, new-product, empty-period, and cancelled-order cases. |
| Inspectable execution | A dashboard refresh can be traced from its run record to its tagged warehouse queries. |

## Scope of the first version

Start with synthetic sales data and one scheduled refresh path. Establish correctness, safe retries, and visible run history before expanding the feature set. Authentication and access controls would be required before introducing real business data.

This is a plan for extending my engineering skills, rather than a claim that these capabilities already exist in the current dashboard.
