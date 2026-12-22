# Interview guide (PLAN): agency Search Console workflows

**No interviews have been conducted yet.** This is a plan. Nothing here is a finding.

Purpose: test the riskiest assumptions behind Agency Overview in a 30-minute conversation with people who manage 5+ client sites.

## Research goals

Tied to [prioritisation.md](prioritisation.md):

1. Do agencies review all clients on a routine (for example Monday)? Drives Reach of #1 and #2.
2. How and when do they find a drop today? Drives Impact of #1 and #2.
3. Are labels or groups a prerequisite? Could reorder #3.
4. How painful are current workarounds (spreadsheets, Looker Studio, API scripts, per-property emails)? Drives Confidence for all.
5. Would one weekly digest replace per-property emails, or add to the noise?

## Screener

- Account manager or search performance lead at a marketing agency.
- Manages 5 or more client sites in Search Console (ask for the actual count).
- Opens Search Console at least weekly.
- Exclude Google employees and anyone who works on competing reporting tools.
- Mix: agency sizes (2-10 staff, 11-50), and at least one person who uses scripts or Looker Studio.

## Recruit plan

Mumbai-based agencies first, through the author's own professional network, local marketing communities and LinkedIn messages. Offer a small thank-you of the interviewee's choice (A: value to be set before outreach). Aim for variety: do not interview only friends.

## Consent and recording

Ask permission before recording; say it is for note-taking only, will not be shared outside the project, and can stop at any time. Do not ask for client names or client data; if screen sharing, ask them to hide client names. Store notes with a participant code, not a name.

## Script (30 minutes)

**Intro (3 min)**: Thank them. Say we are learning about their work, not testing them; there are no right answers. Confirm consent. Ask: role, number of client sites, team size.

**Current Monday workflow, "show me" (10 min)**
- "Walk me through the last time you checked your clients' search performance. Please show me, if you can."
- "What did you open first? What happened next?"
- "How do you know which client needs attention?"
- "What do you send to clients, and how do you build it?"
- "Where do emails from Search Console fit in?"

**Pain probing (8 min)**
- "Tell me about the last time something went wrong on a client site. How did you find out?"
- "How long between the problem starting and you noticing?"
- "What do you do to work around the limits of the tool?"
- "What have you tried that did not work?"
- Follow up with "Can you tell me more?" and "What happened then?"

**Concept test, neutral wording (6 min)**
Show a rough sketch: a page listing properties with week-over-week change, issue counts, labels, and a weekly email summary. Say: "This is a rough idea, not a product."
- "What do you see here?"
- "Talk me through what you would do first, if anything."
- "What is missing or confusing?"
- "How does this compare with how you work today?"

**Wrap (3 min)**: "Is there anything I should have asked?" "Who else should I speak to?" Thank them.

## What we will not ask

- "Would you use this?" or "Would you pay for it?" (people over-promise).
- "Don't you find X annoying?" (leading).
- Questions about the future in general terms; ask about the last time instead.
- Anything about client confidential data.

## Note-taking template

| Field | Notes |
|---|---|
| Participant code, date, role, number of clients | |
| Tools used and steps in the Monday routine | |
| How the last problem was found; delay | |
| Workarounds | |
| Reaction to concept (verbatim quote, flag as quote) | |
| Surprises | |
| Assumption touched (1-5) and evidence for or against | |

Keep quotes separate from interpretation.

## Synthesis plan

- Affinity-map notes within 48 hours of each interview.
- **5-8 interviews**: a small, similar group will usually show the main repeating patterns by around 5, and extra sessions add checking (A: a common rule of thumb, not a guarantee). Stop when the last 2 add no new themes.
- Count how many participants show each pattern. Do not report percentages from 8 people.

**Decision rules** (A: thresholds set by the author before interviews):
- **Kill or rethink the Overview** if fewer than half describe a routine weekly review of all clients, or if most already have a working setup they would not leave.
- **Change the plan** (labels first, or reports first) if half or more say they cannot use a multi-property page without client grouping, or if client-report building is the main pain rather than detection.
- **Drop the digest** if most prefer per-property emails or real-time alerts.
- **Proceed** if most find problems late and describe the weekly check as a burden.

## Sources

- Up to 1,000 properties per account: https://support.google.com/webmasters/answer/34592 (accessed 23 Dec 2026)
- Email notification settings per user: https://support.google.com/webmasters/answer/140528 (accessed 23 Dec 2026)
