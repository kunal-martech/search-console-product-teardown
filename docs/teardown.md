# Teardown: Google Search Console for multi-client agencies

Purpose: show where Search Console serves an agency account manager well, and where it creates friction when one person looks after many client sites.

> Not affiliated with or endorsed by Google. Product facts are cited to Google's own documentation (accessed 23 Dec 2026). Anything not cited is either an observation of the public product or is labelled **Assumption**.

## 1. Who and what

**User:** an account manager at a small marketing agency (roughly 3 to 30 staff, **Assumption**) responsible for the search performance of 10 to 30 client websites. Search Console is free, so it is usually the source of truth for clicks and indexing, even when the agency pays for other tools (**Assumption**).

**Jobs to be done**

| # | When... | I want to... | So that... |
|---|---|---|---|
| J1 | it is Monday morning | see which client sites changed meaningfully last week | I spend my time on the clients that need it |
| J2 | a client's traffic drops | find out quickly whether it is a site problem (indexing, manual action, security) or demand | I can tell the client what happened and what we are doing |
| J3 | a monthly report is due | pull clean numbers for each client | the client sees progress without me spending a day in spreadsheets |
| J4 | a client joins or leaves | grant or remove access for my team | access matches who actually works on the account |
| J5 | a site ships changes (migration, new sitemap) | confirm Google has picked them up | problems surface before the client notices |

## 2. Current journey: "check 20 client sites every Monday"

The journey below is a walkthrough of the public product. It is not observed user research; that is planned in [interview-guide.md](interview-guide.md).

1. **Open Search Console.** One property is shown at a time. You switch sites with the property selector.
2. **For each of 20 properties:** select the property, open Performance, set a comparison (last 7 days vs previous 7 days), read clicks and impressions, and then check the Pages indexing report and the Security & Manual Actions section.
3. **Note anything unusual** in a separate sheet or doc, because, as of 23 Dec 2026, I found no cross-property notes or status in Search Console.
4. **Investigate the flagged sites.** Filter by page or query and export if needed.
5. **Cross-check the inbox.** Search Console emails arrive per property and per issue type. You match them back to clients by hand.
6. **Repeat next Monday.** Nothing carries over between sessions except what you wrote down.

The work grows linearly with the number of clients: about the same clicks per property, times 20. **Assumption:** about 3 to 5 minutes per property, so 1 to 1.7 hours per Monday for 20 sites. This is to be validated in interviews.

## 3. Friction points (each grounded in a documented product fact)

F1 to F3 drive the proposal. F4 to F8 are context that shapes the edge cases and the scope.

| # | Friction | Product fact | Source |
|---|---|---|---|
| F1 | **No native multi-property view.** The account scales to many sites, but analysis is still one site at a time. | An account can hold "up to 1,000 properties". Official Insights documentation describes "a simplified overview of key metrics and traffic changes across your property" (singular). As of 23 Dec 2026, I found no cross-property overview in Google's documentation (to be confirmed in interviews). | [Add a website property](https://support.google.com/webmasters/answer/34592); [Insights report](https://support.google.com/webmasters/answer/16308503) |
| F2 | **Alerts are per user and per message type, not per client or per threshold.** You can mute a type of message or turn all emails off. I found no way (as of 23 Dec 2026) to say "tell me when client X loses 20% of clicks". | Notification settings let a user mute specific message types or disable email notifications entirely. | [Notification settings](https://support.google.com/webmasters/answer/140528) |
| F3 | **UI exports are capped, so agencies build pipelines.** Large clients need the API, BigQuery or Looker Studio, and each of those needs technical set-up. | "The maximum you can export through the Search Console user interface is 1,000 rows of data." The API returns up to 25,000 rows per request. Bulk export to BigQuery and a Looker Studio (formerly Data Studio) connector exist. | [Performance data deep dive (2022)](https://developers.google.com/search/blog/2022/10/performance-data-deep-dive); [searchAnalytics.query](https://developers.google.com/webmaster-tools/v1/searchanalytics/query); [Bulk export](https://developers.google.com/search/blog/2023/02/bulk-data-export); [Looker Studio connector](https://docs.cloud.google.com/looker/docs/studio/connect-to-search-console) |
| F4 | **Year-on-year history is limited.** The product keeps 16 months, so a full two-year comparison is not possible in the interface. Agencies that want long history must start exporting early. | "With the new report, you'll have 16 months of data." | [Introducing the new Search Console (2018)](https://developers.google.com/search/blog/2018/01/introducing-new-search-console) |
| F5 | **Lagging data: the latest 2 to 3 days are not yet available in the standard reports on Monday.** | Search Analytics data "is typically available after 2-3 days". A separate 24-hour view (Dec 2024) shows recent data "with a delay of only a few hours". | [Getting all your data](https://developers.google.com/webmaster-tools/v1/how-tos/all-your-data); [Recent data (2024)](https://developers.google.com/search/blog/2024/12/recent-data-search-console) |
| F6 | **Access is managed property by property.** When staff join or leave, the change is repeated for each client. | Roles are Owner, Full user and Restricted user. "A property can have a maximum of 100 non-owners." | [Managing owners, users and permissions](https://support.google.com/webmasters/answer/7687615) |
| F7 | **Old "tell Google" habits no longer work.** Agency checklists that pinged sitemaps after changes now do nothing. Submission happens in Search Console, the Sitemaps API or robots.txt. | Google announced in June 2023 that it was "deprecating our support for sitemaps ping and the endpoint will stop functioning in 6 months". | [Sitemaps lastmod and ping (2023)](https://developers.google.com/search/blog/2023/06/sitemaps-lastmod-ping) |
| F8 | **Set-up varies by property type.** Some clients sit on Domain properties and some on URL-prefix properties, which changes how ownership is verified. | "A Domain property requires you to verify ownership using DNS record verification." (Google notes exceptions for some Google-hosted sites, such as Blogger.) | [Add a website property](https://support.google.com/webmasters/answer/34592) |

## 4. What works well (credit where due)

- **Free, first-party data.** No other tool has Google's own click and impression data.
- **A strong API.** Search Analytics, Sitemaps, Sites and URL Inspection endpoints are available, with published quotas ([API reference](https://developers.google.com/webmaster-tools/v1/api_reference_index), [usage limits](https://developers.google.com/webmaster-tools/limits)). Technical agencies can build their own overview.
- **Steady improvement.** Recent additions include the 24-hour view (Dec 2024), custom chart annotations (Nov 2025, [post](https://developers.google.com/search/blog/2025/11/custom-chart-annotations)) and a `brandedClassification` field in the Search Analytics API (Nov 2026, [post](https://developers.google.com/search/blog/2026/11/search-analytics-api-update)).

## 5. Insight

The tool is built around the **property**. An agency's work is built around the **portfolio**: which of my clients needs attention this week? Teams that can afford engineers close the gap with the API and BigQuery. Small agencies close it with an account manager's Monday morning. The opportunity is to move the "which site changed?" step into the product, using data Search Console already computes per property.

Proposal: [proposal.md](proposal.md). Ranking of alternatives: [prioritisation.md](prioritisation.md).

## Sources (all accessed 23 Dec 2026)

- https://support.google.com/webmasters/answer/34592
- https://support.google.com/webmasters/answer/16308503
- https://support.google.com/webmasters/answer/140528
- https://support.google.com/webmasters/answer/7687615
- https://developers.google.com/search/blog/2022/10/performance-data-deep-dive
- https://developers.google.com/webmaster-tools/v1/searchanalytics/query
- https://developers.google.com/webmaster-tools/v1/how-tos/all-your-data
- https://developers.google.com/webmaster-tools/v1/api_reference_index
- https://developers.google.com/webmaster-tools/limits
- https://developers.google.com/search/blog/2023/02/bulk-data-export
- https://docs.cloud.google.com/looker/docs/studio/connect-to-search-console
- https://developers.google.com/search/blog/2018/01/introducing-new-search-console
- https://developers.google.com/search/blog/2024/12/recent-data-search-console
- https://developers.google.com/search/blog/2023/06/sitemaps-lastmod-ping
- https://developers.google.com/search/blog/2025/11/custom-chart-annotations
- https://developers.google.com/search/blog/2026/11/search-analytics-api-update
