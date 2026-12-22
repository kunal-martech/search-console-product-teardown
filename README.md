# Search Console for agencies: product teardown and feature proposal

A product management case study by Kunal Yadav. It looks at Google Search Console through the eyes of a small marketing agency that manages many client websites, and it proposes one feature, with prioritisation, metrics and an experiment plan.

> **Disclaimer:** This is an independent portfolio exercise. It is not affiliated with, endorsed by or based on any internal information from Google. Product facts are cited to Google's public documentation (accessed 23 Dec 2026). All estimates are labelled as assumptions. No user interviews or experiments have been run yet.

## Summary

| | |
|---|---|
| **Problem** | An agency account manager typically checks 10 to 30 client sites every week (assumption, to be validated in interviews). Search Console allows up to 1,000 properties per account, but analysis and alerts are still one property at a time. Finding "which client changed?" means opening each property in turn. |
| **Insight** | The product is organised around the *property*. Agency work is organised around the *portfolio*. Teams with engineers close the gap with the API, BigQuery or Looker Studio. Small agencies close it by hand. |
| **Proposed feature** | **Agency Overview**: one table of every property the user can access, showing week-over-week change and new issue flags, with private labels and threshold alerts sent as a single weekly digest. |
| **How we would measure it** | North star: the weekly share of flagged changes whose property report a user opens within 3 days. Inputs: Overview adoption, alert set-up, digest click-through, time to first view. Guardrails: digest mutes, load time, "Not useful" alert rate, negative feedback. |
| **How we would test it** | Staged rollout, then a 4-week user-level A/B test. The sample size is worked through from stated assumptions. |

## Documents

1. [Teardown](docs/teardown.md): jobs to be done, the Monday-check journey, and 8 friction points cited to Google documentation (F1 to F3 drive the proposal).
2. [PRD](docs/proposal.md): goals, non-goals, user stories, requirements with acceptance criteria, edge cases, risks, launch plan and metrics.
3. [Prioritisation](docs/prioritisation.md): 7 candidate solutions scored with RICE, showing the maths and a sensitivity check.
4. [Experiment design](docs/experiment.md): hypothesis, randomisation unit, primary metric, MDE and sample size, duration and guardrails.
5. [Interview guide](docs/interview-guide.md): a 30-minute discovery script. This is a plan, not results.

## Why this topic

I work in digital marketing in Mumbai and build automation tools for agency workflows. Multi-client reporting in Search Console is part of that work. The specific pains described here are hypotheses that I plan to test in interviews. This case study turns them into a structured product argument, and keeps it clear what is known and what is assumed.

## Licence

[CC BY 4.0](LICENSE). Copyright 2026 Kunal Yadav. Google and Search Console are trademarks of Google LLC.
