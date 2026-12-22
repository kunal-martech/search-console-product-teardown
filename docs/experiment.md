# Experiment design: staged rollout and A/B test for Agency Overview

Purpose: define how we would test whether Agency Overview plus the weekly digest gets multi-property users to act on drops faster. This is a plan; nothing has been run.

All numbers not from Google sources are **Assumptions** (A1, A2, ...).

## Hypothesis

If users with 5+ properties get one Overview page and one weekly digest of flagged properties, then a larger share will open the affected property's report within 3 days of a qualifying drop, because they no longer need to check each property or sift through separate per-property emails.

## Eligible population

Signed-in users with access to 5+ properties (Search Console allows up to 1,000 per account). Property count is measured at assignment time.

## Randomisation

- **Unit**: user account.
- **Interference**: agency colleagues share properties and talk. A control user may hear about a drop from a treated colleague and open the report, which pushes the measured effect toward zero.
- **Alternative**: cluster randomisation by property owner group or agency. It removes most spillover, but needs far more users (design effect) and we cannot reliably identify agencies from account data.
- **Choice**: randomise by user; accept a conservative (biased toward zero) estimate. Mitigation: report a secondary analysis where treated users have no control colleague on the same property. Sensitivity: **A1** design effect 1.6 (cluster size 3, intra-cluster correlation 0.3: 1 + 2 x 0.3). It would raise the required sample to about 8,596 per arm (5,372 x 1.6).

## Arms

- **Control**: current product, including existing per-property emails.
- **Treatment**: Overview page plus configurable alerts and one weekly digest. Per-property alert emails stay as per the user's existing settings (email settings are per user and mutable).

## Metrics

- **Primary**: share of eligible users who open the affected property's report within 3 days of a qualifying drop. A **qualifying drop** is identical in both arms: **A2** a property's weekly clicks fall more than 20% versus the prior week and prior-week clicks are at least 100. Computed offline for control from the same data.
- **Secondary (outcome)**: share of flagged indexing issues marked fixed through Search Console's validation flow within 28 days. This guards against the primary metric being a proxy that is only clicks.
- **Secondary (inputs)**: Overview weekly active rate among eligible users; share configuring at least one alert; digest click-through rate; median time from flag to first view of the affected report.
- **Guardrails and stop thresholds** (all **A3**):
  - Digest mute/unsubscribe rate: stop if more than 2 percentage points above control.
  - Overview p95 load time: stop if above 3 seconds.
  - Alerts dismissed as "not useful": stop if above 30% of alerts.
  - Negative in-product feedback per 1,000 users: stop if above 2x control.

## Sample size

Formula: n per arm = (z(1-a/2) + z(1-b))^2 x [p1(1-p1) + p2(1-p2)] / d^2

- alpha 0.05 gives z = 1.96. Power 0.8 gives z = 0.8416. Sum = 2.8016; squared = 7.849.
- **A4** baseline p1 = 30% (no data; unknown). MDE d = 3 points absolute, so p2 = 33%.
- Variance term: 0.30 x 0.70 + 0.33 x 0.67 = 0.2100 + 0.2211 = 0.4311.
- n = 7.849 x 0.4311 / 0.0009 = 3.384 / 0.0009 = **3,760 per arm** (qualifying-drop users), 7,520 in total.

Only users who experience a qualifying drop contribute. **A5**: 70% of eligible users have at least one qualifying drop over 4 weeks (a single week is lower, about 40% under A6; 1 - 0.6^4 would give 87% if weeks were independent, so 70% is conservative).

Required eligible users per arm = 3,760 / 0.70 = 5,372 (rounded up), so **10,744 in total**. With a 1-week test at 40%: 3,760 / 0.40 = 9,400 per arm.

Sensitivity: MDE of 2 points (p2 = 32%): variance 0.2100 + 0.2176 = 0.4276; n = 7.849 x 0.4276 / 0.0004 = 8,391 per arm.

We do not know Google's eligible user count, so feasibility is unchecked.

## Duration

- Whole weeks (agency Monday cycle). Minimum 2 full weekly cycles. Plan **4 weeks** to let novelty fade.
- Add a **3-day buffer**: Search Console data typically lands 2-3 days late, and the 3-day outcome window needs to close for week-4 drops.
- Total: 28 days exposure + 3-day outcome window + 3-day data-lag buffer = 34 days. Read results on the next Monday (day 35).
- Each user's first qualifying drop in the test window counts once.

## Staged rollout

| Stage | Audience | Length | Go criteria |
|---|---|---|---|
| Dogfood | Internal staff with 5+ properties | 1 week | No data errors; digest numbers match the Performance report |
| 1% | Eligible users | 1 week | No guardrail breach; p95 load within threshold |
| 10% | Eligible users | 2 weeks | Guardrails clean; alert dismissal under threshold |
| 50/50 test | Eligible users, random | 4 weeks + buffer | Pre-registered readout |
| 100% | All eligible | Ongoing | Primary metric up with CI excluding 0, guardrails clean |

No-go at any stage: any stop threshold breached for 2 consecutive days.

## Analysis plan

- Pre-register hypothesis, metric definitions, and thresholds before launch.
- Intention-to-treat: analyse by assignment, not by use of Overview.
- No peeking at the primary metric; use a sequential test (alpha-spending) if interim looks are required. Guardrails may be monitored daily.
- Segments: property-count bands (5-9, 10-24, 25-99, 100+), drop size, user tenure. Exploratory only.

## Risks and limitations

- Spillover (above) biases toward zero.
- The baseline of 30% is a guess; a different baseline changes n.
- Opening a report is a proxy for acting on the drop; it does not show the problem was fixed.
- Qualifying-drop definition may flag seasonal swings; high alert volume could cause fatigue.
- Agencies cannot be identified directly; the eligible group is a proxy for them.

## Sources

- Up to 1,000 properties per account: https://support.google.com/webmasters/answer/34592 (accessed 23 Dec 2026)
- Data typically available after 2-3 days: https://developers.google.com/webmaster-tools/v1/how-tos/all-your-data (accessed 23 Dec 2026)
- Email notification settings per user: https://support.google.com/webmasters/answer/140528 (accessed 23 Dec 2026)
