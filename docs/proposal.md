# PRD: Agency Overview with change alerts

Status: proposal (portfolio exercise, not affiliated with Google). Author: Kunal Yadav. Last updated: 23 Dec 2026.

## 1. Problem

People who manage many properties can hold up to 1,000 of them in one Search Console account ([source](https://support.google.com/webmasters/answer/34592)). Reading the data is still one property at a time, and email notifications can only be muted by message type or switched off ([source](https://support.google.com/webmasters/answer/140528)). An agency account manager therefore opens each client's property every week to find the few that changed. The work grows with the client count, and real problems can be missed between checks. Evidence and friction details: [teardown.md](teardown.md).

## 2. Goals and non-goals

**Goals**
- G1: A multi-property user can see in one screen which properties changed meaningfully last week.
- G2: Users are told about meaningful changes on properties they choose, in one digest instead of many emails.
- G3: Shorten the time from a significant drop to someone looking at it.

**Non-goals**
- Showing data a user cannot already see. The permission model does not change.
- Adding data sources from outside Search Console, or recommending fixes.
- Replacing the API, BigQuery export or Looker Studio for custom reporting.
- Client-facing white-label reports (scored separately in [prioritisation.md](prioritisation.md)).

## 3. Users and stories

Primary user: an agency account manager with 5 or more properties. Secondary user: an in-house team with several brands or country sites.

| ID | Story |
|---|---|
| US1 | As an account manager, I want a table of all my properties with last week's change in clicks and impressions, so that I can see where to look first. |
| US2 | As an account manager, I want new indexing issues, manual actions and security issues flagged per property, so that site problems are not hidden behind traffic numbers. |
| US3 | As an account manager, I want to label properties by client or team, so that I can filter to the sites I own. |
| US4 | As an account manager, I want to set a threshold alert (for example, clicks down more than 20% week over week), so that I hear about drops without checking. |
| US5 | As an account manager, I want one weekly digest for all my alerts, so that my inbox is not flooded. |

## 4. Requirements and acceptance criteria

| ID | Requirement | Acceptance criteria |
|---|---|---|
| R1 | Overview table of all properties the user can access | Lists every property in the account, up to the 1,000 limit. Columns: property, label(s), clicks and impressions for the last complete 7 days, % change vs the previous 7 days, open issue flags. Sortable by any column. Paginated at 50 rows. |
| R2 | Consistent comparison window | Uses the same finalised-data window for all properties (the latest day with final data, not partial days), and shows the dates on screen. |
| R3 | Issue flags | Shows a count of indexing issues that are new since the previous week, plus a yes/no for any manual action and any security issue. Each flag links to the existing report for that property. |
| R4 | Labels | User-defined, private to the user, up to 10 labels per property (**Assumption**: limit to be confirmed in design). The table can be filtered by label. |
| R5 | Threshold alerts | The user can set metric (clicks or impressions), direction, % threshold and a minimum baseline volume (to avoid noise on tiny sites), applied to all properties, to a label, or to one property. |
| R6 | Weekly digest | One email per user per week listing triggered alerts and new flags, with deep links. The user can choose a weekday. If nothing triggered, no email is sent (configurable). |
| R7 | Permissions respected | A row shows only data the user's role already allows. Restricted users see what they can already see in the property. |
| R8 | Performance | p95 load time of 3 s or less for 100 properties, and 5 s or less for 1,000 properties (**Assumption**: targets to be confirmed with engineering). |
| R9 | Feedback | Each alert in the digest has a "Not useful" control, which feeds the guardrail metric. |

## 5. Edge cases

- **New property with no prior week:** show "not enough data", and do not alert.
- **Low-traffic property:** the minimum-baseline setting stops "-100%" alerts on a site that went from 2 clicks to 0.
- **Duplicate coverage** (a Domain property plus URL-prefix properties for the same site): show both rows, marked with their type. Do not merge them.
- **Lost access mid-week:** remove the row and suppress its alerts at the next refresh.
- **Data delays or reprocessing:** if Google flags a data anomaly for the period, show that next to the change figure instead of alerting.
- **Seasonality** (holidays, sale weeks): v1 offers week-over-week only. Year-over-year is a follow-up, and it is limited by the 16-month window ([source](https://developers.google.com/search/blog/2018/01/introducing-new-search-console)).
- **Users with 1 to 4 properties:** the entry point is hidden by default and stays reachable through a URL.

## 6. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Alert fatigue undoes the digest's benefit | Minimum-baseline default, one digest per week, and a "Not useful" rate as a guardrail |
| Serving cost of computing changes for accounts with up to 1,000 properties | Precompute weekly, and compute lazily for accounts above a threshold |
| Users misread week-over-week noise as a problem | Show absolute numbers next to %, and link to the full report |
| Overlap with Insights and third-party tools | Keep it to triage: "which property, and why go there", not a reporting suite |
| Privacy: labels might hold client names | Labels are private to the user and never shared with other users of the property |

## 7. Launch plan

1. Internal dogfood with teams that own many properties.
2. Staged rollout: 1%, then 10% of eligible users (5 or more properties), watching guardrails.
3. A/B test at 50/50 among eligible users for 4 weeks. Design: [experiment.md](experiment.md).
4. Launch to all eligible users if the primary metric improves and guardrails hold, then announce on the Search Central blog with help-centre documentation.
5. v1.1: year-over-year comparison and shared team labels (private labels ship in v1), decided from launch data.

## 8. Metrics

| Type | Metric | How it is measured |
|---|---|---|
| North star | Weekly flag follow-up rate: share of flags (qualifying changes on properties of eligible users, 5 or more properties) where the user opens that property's report within 3 days | Flags (computed the same way for every eligible user, whether or not they use the Overview) joined to property-report page views by the same user within 72 hours, ÷ all flags |
| Input | Overview weekly active rate among eligible users | Users with 1 or more Overview views in the week ÷ eligible users |
| Input | Alert set-up rate | Eligible users with 1 or more active alerts ÷ eligible users |
| Input | Digest click-through rate | Digests with 1 or more clicks ÷ digests delivered |
| Input | Median time from flag to first view of the affected report | Timestamp difference per flag, median per week |
| Outcome check | Share of flagged indexing issues later marked fixed through Search Console's existing validation flow | Validation status of flagged issues 28 days after the flag (a slower, downstream check that opening a report led to action) |
| Guardrail | Digest mute or unsubscribe rate | Mutes and unsubscribes ÷ digests delivered |
| Guardrail | Overview p95 load time | Client-side timing logs |
| Guardrail | Share of alerts marked "Not useful" | "Not useful" clicks ÷ alerts shown |
| Guardrail | Negative in-product feedback | Feedback items tagged to the Overview per 1,000 eligible users, compared with control |

Thresholds and sample size are in [experiment.md](experiment.md). All targets are **Assumptions** until they are checked against real baselines.
