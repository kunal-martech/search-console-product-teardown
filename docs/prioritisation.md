# Prioritisation: RICE scoring of seven Search Console candidates

Purpose: show why "Agency Overview" (multi-property table plus weekly alert digest) is the MVP for small agencies managing many client sites, and what would change that call.

## Method

RICE = (Reach x Impact x Confidence) / Effort

- **Reach**: a relative 0-10 index of eligible users per quarter, not a head count. We do not know Google's user counts, so only the ordering is meaningful. Treat the whole ranking as a hypothesis to test, not a result. 10 = nearly all users with 5+ properties (Search Console allows up to 1,000 properties per account; see Sources).
- **Impact**: 0.25 (minimal), 0.5 (low), 1 (medium), 2 (high), 3 (massive), on the agency's weekly review workflow.
- **Confidence**: our belief in the Reach and Impact guesses.
- **Effort**: person-months, engineering plus design plus research.

Every input below is an **Assumption** (A-numbers), made by the author without access to Google data. No interviews have been done yet.

## Scores

| # | Candidate | Reach | Impact | Conf. | Effort | Arithmetic | RICE | Rank |
|---|---|---|---|---|---|---|---|---|
| 1 | Agency Overview table | 8 | 2 | 70% | 4 | 8 x 2 x 0.7 = 11.2; 11.2 / 4 | **2.80** | 1 |
| 2 | Threshold alerts in weekly digest | 6 | 2 | 60% | 3 | 6 x 2 x 0.6 = 7.2; 7.2 / 3 | **2.40** | 2 |
| 3 | Property labels / groups | 7 | 1 | 80% | 2.5 | 7 x 1 x 0.8 = 5.6; 5.6 / 2.5 | **2.24** | 3 |
| 7 | Looker Studio multi-property template (docs only) | 3 | 0.5 | 70% | 0.5 | 3 x 0.5 x 0.7 = 1.05; 1.05 / 0.5 | **2.10** | 4 |
| 4 | Raise UI export limit above 1,000 rows | 4 | 0.5 | 80% | 1.5 | 4 x 0.5 x 0.8 = 1.6; 1.6 / 1.5 | **1.07** | 5 |
| 5 | Scheduled client-ready email/PDF per property | 5 | 1 | 50% | 5 | 5 x 1 x 0.5 = 2.5; 2.5 / 5 | **0.50** | 6 |
| 6 | Bulk user/permission management | 3 | 1 | 50% | 4 | 3 x 1 x 0.5 = 1.5; 1.5 / 4 | **0.38** | 7 |

## Assumption and why

- **A1 (#1)**: Reach 8 because most 5+ property users must check many properties each week. Impact 2 because it replaces opening each property in turn. Effort 4: new cross-property aggregation of clicks and impressions, plus issue counts.
- **A2 (#2)**: Reach 6 because only users who set thresholds benefit (A: fewer than all). Effort 3: threshold rules plus one consolidated email. Existing email settings are per user and mutable, so mute handling must be respected.
- **A3 (#3)**: Impact 1 because labels organise but do not surface change. Effort 2.5: data model, UI, and carrying labels into Overview and digest.
- **A4 (#7)**: Reach 3 because it needs Looker Studio skill and set-up. Effort 0.5 because it is documentation. Impact 0.5 because a connector already exists; it does not add alerts.
- **A5 (#4)**: Reach 4. Impact 0.5 because the API (rowLimit up to 25,000) and bulk export to BigQuery already serve users who can code; the gap is for those who cannot.
- **A6 (#5)**: Confidence 50% because we do not know how agencies build client reports today. Effort 5 for templating, branding, scheduling, delivery.
- **A7 (#6)**: Reach 3 (A: only agencies with frequent staff turnover). Effort 4 for permission models across properties.

## Decision

Ship **#1 + #2 as one MVP, with a minimal version of #3 (private labels, no sharing)**.

- **Why bundle #2 with #1:** alerts reuse the same per-property week-over-week change computation as the Overview, so most of #2's cost is shared (A: 1.5 of its 3 person-months). Taken alone, the Overview is a page users must remember to open. The digest is what turns a change into a prompt, and that prompt is the mechanism behind the hypothesis in [experiment.md](experiment.md).
- **Bundled estimate:** Reach 8. Impact 3 (A: detection without manual checking is a step change over either part alone). Confidence 60% (lower, because there are more unknowns). Effort 4 + 3 - 1.5 = 5.5 person-months. Score: 8 x 3 x 0.6 = 14.4; 14.4 / 5.5 = **2.62**.
- **Being honest about the maths:** 2.62 is slightly below #1 alone (2.80). The bundle is a judgement call, not a RICE output. If interviews show that users will open an Overview weekly without a prompt, ship #1 first and add #2 after.
- **Labels:** #3 scores close behind (2.24), and filtering and per-group alerts depend on it. A minimal version (private labels and a filter) is in the MVP. Shared team labels and label management go to **v1.1**.
- **#7** is cheap and can run in parallel as a stopgap.

## Sensitivity

- If #1 effort doubles to 8: 11.2 / 8 = 1.40. #1 drops from rank 1 to rank 4, below #2, #3 and #7, above #4 (1.07). The MVP would then be #2 plus #3.
- If #2 confidence falls to 40%: 6 x 2 x 0.4 = 4.8; 4.8 / 3 = 1.60. It falls below #7.
- If #3 impact is 2 instead of 1: 7 x 2 x 0.8 = 11.2; 11.2 / 2.5 = 4.48. Labels would rank first. This is the main threat to the plan.
- If #4 reach doubles to 8: 8 x 0.5 x 0.8 = 3.2; 3.2 / 1.5 = 2.13, level with #7.

## What we would validate first

Tied to the interview plan in [interview-guide.md](interview-guide.md):

1. Agencies review all clients in a weekly routine (drives Reach of #1, #2).
2. They find drops late today, or find them through client complaints (drives Impact of #1, #2).
3. Labels or groups are a prerequisite, not a nice-to-have (could reorder #3).
4. Current workarounds (spreadsheets, Looker Studio, API scripts) are painful enough to abandon (Confidence for all, and Reach of #7).
5. A single weekly digest is preferred over separate per-property emails.

## Sources

- Up to 1,000 properties per account: https://support.google.com/webmasters/answer/34592 (accessed 23 Dec 2026)
- UI export max 1,000 rows: https://developers.google.com/search/blog/2022/10/performance-data-deep-dive (accessed 23 Dec 2026)
- API rowLimit 1-25,000: https://developers.google.com/webmaster-tools/v1/searchanalytics/query (accessed 23 Dec 2026)
- Bulk export to BigQuery: https://developers.google.com/search/blog/2023/02/bulk-data-export (accessed 23 Dec 2026)
- Looker Studio connector: https://docs.cloud.google.com/looker/docs/studio/connect-to-search-console (accessed 23 Dec 2026)
- Email notification settings per user: https://support.google.com/webmasters/answer/140528 (accessed 23 Dec 2026)
