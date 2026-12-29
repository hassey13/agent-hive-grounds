# APIs and machine-readable data sources for US Congress bills

This document lists the APIs and bulk data sources that expose US Congress bills in machine-readable form across the whole life of a bill: the bill text and its successive versions, introduction, committee action, amendments, House and Senate floor votes, presidential signature or veto, enactment as a public law (and publication in the Statutes at Large), and codification in the US Code. Each source is described with how to reach it, whether it needs a key, what format it returns, which lifecycle stages it covers, and what was and was not checked.

## How this was verified

- **Date of checks:** first pass on 2026-12-28. A second, independent reviewer repeated the checks on 2026-12-29 (about 04:40 GMT) under the same rules, and this document reflects their corrections and additions. Items marked "(recheck)" below were observed in that second pass.
- **Method:** every check was a read-only HTTP GET or HEAD request, made with `curl` or a read-only web fetch tool, against public pages, public documentation and keyless endpoints.
- **Not done:** no form was filled in or submitted, no account was created, no API key was requested or used (the shared `DEMO_KEY` was not used either), and no login was performed. No POST requests were made. When a site showed a CAPTCHA or a bot-check page, the check stopped there; no CAPTCHA was completed.
- **"gated, untested"** means: the source needs an API key, an account or a form before it returns data. Its data endpoints were therefore not called. Everything said about it comes from its public documentation, and none of its data responses were seen. Where a keyless request was sent to such an endpoint, it was only to confirm that the endpoint refuses requests without a key.
- **"unverified"** means: the claim could not be checked (usually because the public page was behind a bot check that returned HTTP 403) and rests on general knowledge. Treat it as a lead to confirm, not as a fact.
- Timestamps quoted from GovInfo are in GMT, as the site labels them.

## Keyless sources

### 1. GovInfo Bulk Data Repository (GPO)

- **Base URL:** `https://www.govinfo.gov/bulkdata`
- **Docs URL:** `https://github.com/usgpo/bulk-data` (user guides per collection); `https://github.com/usgpo/bill-status` (bill status schema, linked from the unitedstates/congress README, not fetched itself)
- **Publisher:** official government — US Government Publishing Office (GPO).
- **Access:** no key, account or form; free. No rate limit is stated in the pages fetched. Verified:
  - `GET https://www.govinfo.gov/bulkdata` → 200, HTML. Lists Congressional Bills (last modified 29-Dec-2026 02:55 GMT), Bill Status (29-Dec-2026 04:33), Bill Summaries (24-Dec-2026 08:00), Statute Compilations "xml uslm beta" (25-Dec-2026 12:09), Public and Private Laws "xml uslm beta" (22-Dec-2026 16:10), Statutes at Large "xml uslm beta" (09-Dec-2026 14:28).
  - `GET https://www.govinfo.gov/bulkdata/json/<COLLECTION>` with header `Accept: application/json` → 200, `application/json`, for `BILLSTATUS`, `BILLS`, `BILLSUM`, `PLAW` and `STATUTE`; also `.../json/BILLS/uslm` and `.../json/COMPS` → 200 (recheck). Without the `Accept` header the same URL returns an HTML page.
  - Listings below the collection level are **intermittent**: on the first check `.../json/BILLSTATUS/119/hr`, `.../json/BILLSTATUS/119`, `.../json/BILLS/119`, `.../json/PLAW/119/public` and `.../xml/BILLSTATUS/119/hr` all returned HTTP 500 with a "GovInfo Error" page (two attempts). On the recheck they all returned 200: `.../json/BILLSTATUS/119/hr` → `application/json`, 4,146,283 bytes, 11,618 entries; `.../xml/BILLSTATUS/119/hr` with `Accept: application/xml` → `application/xml`. Build in a retry, or fall back to the sitemaps in source 2.
  - `GET https://www.govinfo.gov/bulkdata/BILLSTATUS/119/hr/BILLSTATUS-119hr1.xml` → 200, `text/xml`, 1.98 MB, `<billStatus>` version 3.0.0. It contains committees, actions, amendments, recorded-vote references, text versions, sponsors and cosponsors, and action text "Signed by President." and "Became Public Law No: 119-21."
  - `HEAD https://www.govinfo.gov/bulkdata/BILLSTATUS/119/hr/BILLSTATUS-119-hr.zip` → 200, `application/zip`, 35,187,579 bytes (recheck): one ZIP per folder.
  - `GET https://www.govinfo.gov/bulkdata/BILLS/119/1/hr/BILLS-119hr1eh.xml` → 200, `text/xml`, bill XML with `bill-stage="Engrossed-in-House"`.
  - `GET https://www.govinfo.gov/bulkdata/BILLSUM/119/hr/BILLSUM-119hr1.xml` → 200, `text/xml`, `<BillSummaries>`, updated 2026-11-09.
  - `GET https://www.govinfo.gov/bulkdata/PLAW/119/public/PLAW-119publ1.xml` → 200, `text/xml`, USLM `<pLaw>` (schema uslm-2.0.17), Public Law 119-1, 29 Jan 2025.
  - `GET https://www.govinfo.gov/bulkdata/BILLSTATUS/119/hr` → 200, HTML directory listing (5.4 MB).
  - Not verified: any rate limit; the contents of `BILLS/uslm` and `COMPS` beyond their top-level listings.
- **Data format:** XML per document (bill DTD XML for `BILLS`, USLM XML for `BILLS/uslm`, bill status XML for `BILLSTATUS`, USLM XML for `PLAW`, `STATUTE` and `COMPS`); ZIP per folder; JSON or XML directory listings.
- **Lifecycle stages covered:** bill text and versions (`BILLS`, and `BILLS/uslm` for bills in USLM); introduction, committee action, amendments, floor vote references, passage, presidential action, public law number (`BILLSTATUS`); summaries (`BILLSUM`); public law text (`PLAW`); Statutes at Large (`STATUTE`); statute compilations (`COMPS`), which are amended-to-date texts of individual laws and sit between the public law and the US Code. Not the US Code itself.
- **Example request:** `curl -H "Accept: application/json" https://www.govinfo.gov/bulkdata/json/BILLSTATUS/119/hr`
- **Limitations:** coverage starts, as seen in the listings: `BILLSTATUS` 108th Congress (2003), `BILLS`, `BILLSUM` and `PLAW` 113th Congress (2013), `STATUTE` volumes 1 to 138. `PLAW`, `STATUTE` and `COMPS` USLM are labelled beta. In `BILLSTATUS`, a `<recordedVote>` carries only a reference (roll number, URL, chamber, congress, date, session number): no totals and no member votes; use sources 3 and 4 for those. Sub-folder listings failed intermittently with HTTP 500.

### 2. GovInfo RSS feeds, sitemaps and direct document links (GPO)

- **Base URL:** `https://www.govinfo.gov/rss/`, `https://www.govinfo.gov/sitemap/`, `https://www.govinfo.gov/content/pkg/`, `https://www.govinfo.gov/metadata/pkg/`, `https://www.govinfo.gov/link/`
- **Docs URL:** `https://www.govinfo.gov/feeds`, `https://www.govinfo.gov/sitemaps`, `https://www.govinfo.gov/developers`, `https://github.com/usgpo/link-service`
- **Publisher:** official government — GPO.
- **Access:** no key, account or form; free. No rate limit stated in the pages fetched. Verified:
  - **Feeds.** Items are **not in date order**; sort by `pubDate`.
    - `GET https://www.govinfo.gov/rss/bills.xml` → 200, `text/xml`; newest `pubDate` 29 Dec 2026 02:56 GMT (recheck).
    - `GET https://www.govinfo.gov/rss/bills-enr.xml` (enrolled bills) → 200, `text/xml`; newest 24 Dec 2026 14:21 GMT (recheck).
    - `GET https://www.govinfo.gov/rss/plaw.xml` → 200, `text/xml`; the first item, "Public Law 119 - 75 - Consolidated Appropriations Act, 2026", is dated 24 Jun 2026, while the newest item is dated 22 Dec 2026 (recheck).
    - `GET https://www.govinfo.gov/rss/billstatus-batch.xml` → 200, `text/xml`; batch-complete notices.
    - `GET https://www.govinfo.gov/rss/dcpd.xml` (Daily Compilation of Presidential Documents) → 200, `text/xml`; 99 items dated 3 Nov to 23 Dec 2026 (recheck).
    - Other collections, each with a 200 feed and a 200 `sitemap/<CODE>_sitemap_index.xml` (recheck): `CREC` (Congressional Record: floor debate, veto messages), `CRPT` (committee reports), `CHRG` (hearings), `CCAL` (calendars), `HOB` (History of Bills), `HJOURNAL` (House Journal), `CPRT` (committee prints), `CDOC` (congressional documents). `CREC` is not in the bulk repository; its keyless access is the feed, the sitemap and `/content/pkg/`.
  - **Sitemaps.**
    - `GET https://www.govinfo.gov/sitemap/bulkdata/BILLSTATUS/sitemapindex.xml` → 200; one sitemap per Congress and bill type, starting at 108.
    - `GET https://www.govinfo.gov/sitemap/bulkdata/BILLSTATUS/119hr/sitemap.xml` → 200; 11,617 URLs with `lastmod`; highest bill seen H.R. 11623; most recent `lastmod` 2026-12-29T04:34Z.
    - `GET https://www.govinfo.gov/sitemap/BILLS_sitemap_index.xml` and `.../USCODE_sitemap_index.xml` → 200 (US Code editions listed up to 2025).
    - `https://www.govinfo.gov/sitemap/DCPD_2026_sitemap.xml` → 760 entries (recheck), including `DCPD-2026ACTSAPPROVED`.
  - **Direct links and metadata.**
    - `GET https://www.govinfo.gov/content/pkg/BILLS-119hr1enr/xml/BILLS-119hr1enr.xml` → 200, `application/xml`, `bill-stage="Enrolled-Bill"`.
    - `GET https://www.govinfo.gov/metadata/pkg/BILLS-119hr1enr/mods.xml` → 200, `application/xml`; `premis.xml` in the same place → 200 (recheck). The path `/content/pkg/BILLS-119hr1enr/mods.xml` is 404.
    - `GET https://www.govinfo.gov/link/plaw/119/public/1` → redirects to the PDF of Public Law 119-1, 200, `application/pdf`.
    - `https://www.govinfo.gov/link/bills/119/hr/1?billversion=enr&link-type=mods` redirects to the MODS file above (recheck). The link-service README documents `link-type` values `xml`, `html`, `mods`, `premis` and `details`.
  - **Presidential documents (DCPD)** (recheck). Signing statements and veto messages are in this collection, confirmed from `/metadata/pkg/<id>/mods.xml` titles: `DCPD-202201143` "Statement on Signing the James M. Inhofe National Defense Authorization Act for Fiscal Year 2023", and `DCPD-202000903` "Message to the House of Representatives Returning Without Approval the National Defense Authorization Act for Fiscal Year 2021". The current `dcpd.xml` feed held neither kind, so use the yearly DCPD sitemap for full enumeration. "Acts Approved by the President" is a yearly DCPD document: the 2022 one is 200 HTML listing bill, public law number and approval date; link-service pattern `https://www.govinfo.gov/link/cpd/<year>?dcpdtype=actsapproved`.
- **Data format:** RSS 2.0 XML, XML sitemaps, and per-package XML, HTML, PDF, MODS and PREMIS metadata.
- **Lifecycle stages covered:** bill text and versions; committee action (`CRPT` reports, `CHRG` hearings, `CPRT` prints); floor proceedings and debate (`CREC`, `HJOURNAL`, `HOB`, `CCAL`); enrolled bills (the text sent to the President); presidential action (`DCPD` signing statements, veto messages, Acts Approved lists); public laws; Statutes at Large; annual US Code editions.
- **Example request:** `curl -L "https://www.govinfo.gov/link/bills/119/hr/1?billversion=enr&link-type=mods"`
- **Limitations:** feeds only hold recent items and are not sorted. The sitemaps are the reliable keyless way to enumerate a collection and detect changed files (`lastmod`). The committee and Congressional Record collections are documents (text, PDF, metadata), not structured status data. The full link-service syntax was not tested beyond the examples above.

### 3. House Clerk: roll-call vote XML and floor proceedings

- **Base URL:** `https://clerk.house.gov/evs/<year>/roll<NNN>.xml` (votes); `https://clerk.house.gov/floor/` (floor proceedings)
- **Docs URL:** `https://clerk.house.gov/Votes` (no formal API documentation was found)
- **Publisher:** official government — Office of the Clerk, US House of Representatives.
- **Access:** no key, account or form; free. No rate limit stated. Verified:
  - **Roll-call votes.**
    - `GET https://clerk.house.gov/evs/2026/roll001.xml` → 200, `application/xml`, `<rollcall-vote>`, 119th Congress 2nd session, quorum call on 6-Jan-2026.
    - `GET https://clerk.house.gov/evs/2026/roll383.xml` → 200; the highest roll number with real content: H R 6504, "On Motion to Suspend the Rules and Concur in the Senate Amendments", Failed, 21-Dec-2026.
    - List of roll calls: `GET https://clerk.house.gov/evslegacy/2026/index.asp` → 200, HTML (recheck); linked from `https://clerk.house.gov/Votes`; a table of every roll call in the session, with 383 at the top. It is HTML, not XML. The old address `https://clerk.house.gov/evs/2026/index.asp` is 404.
    - `GET https://clerk.house.gov/evs/1990/roll001.xml` → 200, 101st Congress 2nd session. `GET https://clerk.house.gov/evs/1989/roll001.xml` → 200 with the 65-byte error stub (recheck), so coverage starts in 1990.
    - A roll number that does not exist (for example `roll999.xml`) returns **HTTP 200** with a 65-byte XML stub ("Error sanitizing file"), not a 404. Check the body, not the status.
    - HEAD requests return 405; use GET.
  - **Floor proceedings** (recheck). These record floor actions that have no roll call, such as voice votes and unanimous consent.
    - `GET https://clerk.house.gov/Home/Feed` → 200, `application/rss+xml`, "House Floor Proceedings", items through 28 Dec 2026.
    - `GET https://clerk.house.gov/floor/HDoc-119-2-FloorProceedings.xml` → 200, `text/xml`, 2.86 MB (the whole session).
    - `GET https://clerk.house.gov/floor/20261221.xml` → 200; one file per legislative day.
- **Data format:** XML, one file per roll call, with party totals and each member's vote; XML and RSS for floor proceedings; an HTML table for the roll-call list.
- **Lifecycle stages covered:** House floor votes (including votes on amendments and on passage), and House floor actions without a recorded vote. It names the bill (`<legis-num>`) but holds no other bill data.
- **Example request:** `curl https://clerk.house.gov/evs/2026/roll383.xml`
- **Limitations:** House only. Vote XML starts in 1990. The roll-call list is HTML only. The schema of the floor proceedings XML and how far back it goes were not examined.

### 4. Senate: roll-call vote XML and other XML feeds

- **Base URL:** `https://www.senate.gov/legislative/LIS/`
- **Docs URL:** `https://www.senate.gov/general/common/generic/XML_Availability.htm`
- **Publisher:** official government — US Senate.
- **Access:** no key, account or form; free. No rate limit stated. Verified:
  - `GET https://www.senate.gov/legislative/LIS/roll_call_lists/vote_menu_119_2.xml` → 200, `text/xml`; list of votes for the session; latest was vote 340 on 20-Dec, cloture on the motion to proceed to S. 4784, Rejected 56-42.
  - `GET https://www.senate.gov/legislative/LIS/roll_call_votes/vote1192/vote_119_2_00340.xml` → 200, `text/xml`; the same vote in full.
  - `GET .../roll_call_votes/vote1192/vote_119_2_00001.xml` → 200; a nomination vote on 5 Jan 2026.
  - `GET .../roll_call_lists/vote_menu_101_1.xml` (1989) → 200.
  - A missing file ends in **HTTP 200 HTML** after a redirect: `vote_119_2_00341.xml` → 200 `text/html` at `.../legislative/roll-call-vote-not-available.htm` (recheck); `vote_menu_100_1.xml` → 200 HTML at `file_not_found.htm`. Check the content type or the final URL, not the status.
  - Other XML feeds (recheck): `https://www.senate.gov/reference/active_bill_type/119.xml` → 200 (active legislation, dated December 18, 2026); `https://www.senate.gov/legislative/schedule/floor_schedule.xml` → 200; `https://www.senate.gov/general/committee_schedules/hearings.xml` → 200 (near-empty during recess); `committee_memberships_SSAP.xml` → 200.
  - Not verified: Floor Summaries XML — only a 2015 sample is linked, so current availability is unknown.
- **Data format:** XML — one list file per session and one file per vote, with each senator's vote, the related document and any amendment; XML for the schedule, hearings and active-legislation feeds.
- **Lifecycle stages covered:** Senate floor votes on bills, amendments, cloture, passage and veto overrides (and nominations, which are out of scope here); Senate committee hearing schedule; Senate floor schedule and a list of active legislation.
- **Example request:** `curl https://www.senate.gov/legislative/LIS/roll_call_lists/vote_menu_119_2.xml`
- **Limitations:** recorded votes only; no keyless structured Senate source for voice votes or unanimous consent was confirmed. Coverage starts at the 101st Congress (1989); the 100th is not found.

### 5. docs.house.gov (House floor and committee documents)

- **Base URL:** `https://docs.house.gov`
- **Docs URL:** `https://docs.house.gov/committee/Help.aspx` (section "XML Description for Re-publishers and Third-party Data Users"); `https://docs.house.gov/floor/`
- **Publisher:** official government — Clerk of the House, with the Majority Leader and the Committee on Rules.
- **Access:** no key, account or form; free. No rate limit stated. Verified:
  - `GET https://docs.house.gov/floor/` → 200, HTML; "Text of Bills for the Week of Dec. 21, 2026", last updated 20 Dec 2026.
  - `GET https://docs.house.gov/billsthisweek/20261221/20261221.xml` → 200, `text/xml`, `<floorschedule congress-num="119" week-date="2026-12-21">` with one `<floor-item>` per measure.
  - `GET https://docs.house.gov/BillsThisWeek-RSS.xml` → 200, `text/xml`, Atom feed updated 2026-12-20; the file is about 41 MB and has 2,311 entries.
  - `GET https://docs.house.gov/committee/Help.aspx` → 200 (recheck). It says one XML file exists per posted committee meeting, in addition to the weekly floor XML.
  - Committee meeting XML (recheck): `GET https://docs.house.gov/meetings/RU/RU00/20261214/118856/HMTG-119-RU00-20261214.xml` → 200, `text/xml`, `<committee-meeting congress-num="119" meeting-id="HMTG118856">`. Apparent pattern, inferred from this one example only (not documented, and not tested on other meetings): `https://docs.house.gov/meetings/<CC>/<committee code>/<yyyymmdd>/<EventID>/HMTG-<congress>-<committee code>-<yyyymmdd>.xml`.
  - Discovery of meetings (recheck): `GET https://docs.house.gov/Committee/Calendar/ByWeek.aspx?WeekOf=12132026_12192026` (HTML with EventIDs), then `ByEvent.aspx?EventID=118856`. No single list feed was found; a guessed `/Committee/RSS.aspx` leads to an error page.
- **Data format:** XML (weekly floor schedule; one file per committee meeting), Atom feed, HTML calendar, and PDF or XML documents linked from each item.
- **Lifecycle stages covered:** bill text as scheduled for the House floor (including Senate amendments and rule texts), which is the step just before House floor votes; House committee meetings, hearings and markups with their documents.
- **Example request:** `curl https://docs.house.gov/billsthisweek/20261221/20261221.xml`
- **Limitations:** House only. The floor file is a schedule of what may be considered, not a record of what happened (source 3 has that). The Atom feed is very large. Committee meeting XML has to be discovered through the HTML calendar.

### 6. US Code download, Office of the Law Revision Counsel

- **Base URL:** `https://uscode.house.gov`
- **Docs URL:** `https://uscode.house.gov/download.html`; USLM user guide `https://uscode.house.gov/download/resources/USLM-User-Guide.pdf`
- **Publisher:** official government — Office of the Law Revision Counsel (OLRC), US House of Representatives.
- **Access:** no key, account or form; free. No rate limit stated. Verified:
  - `GET https://uscode.house.gov/download.html` → 200, HTML; the current release point is "Public Law 119-162 (December 17, 2026), except for Public Law 119-155". Each title is offered as XML, XHTML, PCC and PDF.
  - `GET https://uscode.house.gov/download/releasepoints/us/pl/119/162not155/xml_usc01@119-162not155.zip` → 200, `application/x-zip-compressed`, 42 KB (Title 1). `xml_uscAll@119-162not155.zip` → 200, 108,778,152 bytes (recheck).
  - `GET https://uscode.house.gov/download/resources/USLM-User-Guide.pdf` → 200, `application/pdf`.
  - Recheck, all 200: `https://uscode.house.gov/currency.html` (same release point); `https://uscode.house.gov/classification/tables.html` (classification tables in Public Law order and in Code order, HTML only; `tbl119pl_2nd.html` → 200); `https://uscode.house.gov/priorreleasepoints.html` (12 prior release points, from 119-154 of 2 Dec 2026 back to 119-102not101 of 12 Jul 2026; nothing older is listed).
  - The site says it is "operating in a temporary format". The commonly cited address `https://uscode.house.gov/download/download.shtml` is **404**, as are the other old `.shtml` and `.htm` paths.
- **Data format:** USLM XML in ZIP archives per title or for all titles; also XHTML, PCC (GPO locator text) and PDF. Classification tables are HTML.
- **Lifecycle stages covered:** US Code — the law as codified after enactment — and the classification tables that map public law sections to Code sections.
- **Example request:** `curl -O "https://uscode.house.gov/download/releasepoints/us/pl/119/162not155/xml_uscAll@119-162not155.zip"`
- **Limitations:** the release-point URL changes with every release, so read `download.html` first to get the current path. The Code lags enactment by the time OLRC needs to classify a law. Prior release points listed go back only to July 2026. Not every title is positive law. Old URLs are broken while the site is in its temporary format.

### 7. Federal Register API

- **Base URL:** `https://www.federalregister.gov/api/v1`
- **Docs URL:** `https://www.federalregister.gov/developers/documentation/api/v1`
- **Publisher:** official government — Office of the Federal Register (National Archives) with GPO.
- **Access:** no key, account or form for the API; free. Rate limits: unverified (no rate-limit headers were seen, and the docs could not be read). Verified:
  - `GET https://www.federalregister.gov/api/v1/documents.json?per_page=2&order=newest&conditions[type][]=PRESDOCU` → 200, `application/json`; count 8,633; newest dated 2026-12-17 (document 2026-25792).
  - `GET .../documents.json?per_page=1&order=newest&conditions[presidential_document_type][]=executive_order` → 200, `application/json`; count 1,580.
  - `GET .../api/v1/documents.csv?per_page=2&conditions[type][]=PRESDOCU` → 200, `text/csv` (recheck).
  - The documentation page redirects to `https://unblock.federalregister.gov/`, a CAPTCHA "Request Access" page for traffic flagged as automated, on both checks. It was not completed, so the docs were **not read**. That page states that programmatic access is meant to go through the API.
- **Data format:** JSON and CSV.
- **Lifecycle stages covered:** presidential action only, and only partly: executive orders, proclamations and other presidential documents printed in the Federal Register. A search for "signing statement" among presidential documents returned one result, from 2009, so signing statements and veto messages are not generally here (they are in DCPD, source 2). It does not carry bills, votes or laws.
- **Example request:** `curl -g "https://www.federalregister.gov/api/v1/documents.json?per_page=2&order=newest&conditions[type][]=PRESDOCU"`
- **Limitations:** low relevance to the bill lifecycle; mostly useful for what the executive branch does after a law is enacted (rules that implement it). The square brackets in the URL need `curl -g`. HTML pages of the site block automated clients.

### 8. unitedstates/congress (open-source collectors)

- **Base URL:** `https://github.com/unitedstates/congress`
- **Docs URL:** `https://github.com/unitedstates/congress/wiki` (linked from the README; the wiki was not fetched)
- **Publisher:** third party — community project, maintained by GovTrack.us and contributors.
- **Access:** no key, account or form; free; public-domain dedication (CC0-1.0). It is code to run yourself, not a hosted API. Verified:
  - `GET https://api.github.com/repos/unitedstates/congress` → 200, JSON; not archived; last push 2026-12-09.
  - `GET https://raw.githubusercontent.com/unitedstates/congress/main/README.md` → 200. The README describes Python tools (`usc-run`) with these tasks: `bills` (and amendments, converted from GovInfo `BILLSTATUS` bulk data), `votes` (House and Senate roll calls), `nominations` (the scraper is described as defunct), `committee_meetings`, `govinfo` (bill text and other documents, fetching only updated files) and `statutes`.
  - Not verified: that the tools run correctly today (no code was run).
- **Data format:** JSON and XML files written to local disk.
- **Lifecycle stages covered:** whatever its upstream sources cover: bill status (introduction, committee, amendments, actions, enactment), bill text, House and Senate votes, committee meetings, statutes.
- **Example request:** `usc-run govinfo --bulkdata=BILLSTATUS` then `usc-run bills` (commands from the README; not run)
- **Limitations:** it depends on sources 1 to 5, so it adds convenience and a uniform schema, not new data. You host and schedule it yourself.

## Key-gated sources

### 9. Congress.gov API (Library of Congress)

- **Base URL:** `https://api.congress.gov/v3`
- **Docs URL:** `https://api.congress.gov` (interactive OpenAPI page) and `https://github.com/LibraryOfCongress/api.congress.gov`
- **Publisher:** official government — Library of Congress.
- **Access:** **gated, untested.** A key is required. To get one, a person would have to fill in the sign-up form at `https://api.congress.gov/sign-up/` (keys are issued through api.data.gov); this was not done. Free. The README documents a rate limit of 5,000 requests per hour, a default page of 20 results and a maximum of 250. What was fetched:
  - `GET https://api.congress.gov/` → 200, HTML (Swagger UI page).
  - `GET https://api.congress.gov/v3/bill?format=json` with no key → **403**, JSON error `API_KEY_MISSING`. This confirms the gate; no data was retrieved.
  - `GET https://raw.githubusercontent.com/LibraryOfCongress/api.congress.gov/main/README.md`, `.../Documentation/BillEndpoint.md`, `.../Documentation/HouseRollCallVoteEndpoint.md`, `.../Documentation/openapi.json`, `.../ChangeLog.md` → all 200. The repository is not archived; last push 2026-12-21; the change log lists changes planned for January 2027.
  - Not verified: any data response; the coverage dates page `https://www.congress.gov/help/coverage-dates` (HTTP 403 bot check on both checks). `https://www.congress.gov/rss` redirects to `/get-alerts`, which is also 403, so congress.gov RSS could not be assessed. No congress.gov bulk offering was found other than GovInfo.
- **Data format:** JSON or XML (`format=json` or `format=xml`).
- **Lifecycle stages covered** (from the OpenAPI file, 113 paths): bill text versions (`/bill/{congress}/{billType}/{billNumber}/text`), introduction with sponsors and cosponsors, committee action (`/committees`, plus `/committee`, committee reports, meetings and hearings endpoints), amendments (`/amendment/...` and `/bill/.../amendments`), actions including passage and presidential action (`/actions`), summaries, related bills, public and private laws (`/law/{congress}/{lawType}/{lawNumber}`), and House roll-call votes (`/house-vote/...`, beta). Not the US Code.
- **Example request:** `https://api.congress.gov/v3/bill/119/hr/1/actions?format=json&api_key=<YOUR_KEY>`
- **Limitations:** the House vote endpoint is beta and, per its documentation, covers only the 118th and 119th Congresses and only votes tied to legislation. No Senate vote endpoint appears in the OpenAPI path list. Bill text is returned as links to files on congress.gov, not inline. The docs note that records from the 6th to 42nd Congresses lack sponsors, committees and amendments, and that introduced dates are incomplete for the 82nd to 92nd Congresses. Exact coverage start per collection is unverified.

### 10. GovInfo API (GPO)

- **Base URL:** `https://api.govinfo.gov`
- **Docs URL:** `https://api.govinfo.gov/docs/` (interactive) and `https://github.com/usgpo/api`
- **Publisher:** official government — GPO.
- **Access:** **gated, untested.** A key from api.data.gov is required. To get one, a person would have to fill in the sign-up form at `https://www.govinfo.gov/api-signup`; this was not done. Free. The README documents default limits of 36,000 requests per hour, 1,200 per minute and 40 per second, and a maximum `pageSize` of 1000. The README's examples use the shared `DEMO_KEY`; the api.data.gov manual says that key is limited to 30 requests per hour and 50 per day per IP address. `DEMO_KEY` was not used. What was fetched:
  - `GET https://api.govinfo.gov/collections` with no key → **401**, JSON error `API_KEY_MISSING`. This confirms the gate; no data was retrieved.
  - `GET https://api.govinfo.gov/docs/` → 200, HTML (a JavaScript app; its content was not rendered).
  - `GET https://raw.githubusercontent.com/usgpo/api/main/README.md` → 200. The repository is not archived; last push 2026-07-21.
  - `GET https://api.data.gov/docs/developer-manual/` → 200.
  - GovInfo MCP server (public preview): `docs/mcp.md` in `usgpo/api` gives the endpoint `https://api.govinfo.gov/mcp` and requires an `x-api-key` header (recheck). It is also **gated, untested**.
  - Not verified: any data response.
- **Data format:** JSON for listings and summaries; the documents themselves as XML, HTML, PDF, MODS metadata and ZIP (per the docs).
- **Lifecycle stages covered:** the same content as sources 1 and 2 plus search and "related documents": bill text and versions (`BILLS`), bill status (`BILLSTATUS`), public laws (`PLAW`), Statutes at Large (`STATUTE`), annual US Code editions (`USCODE`), presidential documents (`DCPD`), committee reports and the Congressional Record. The `/related/` service links a bill version to its other versions and resulting law (per the README).
- **Example request:** `https://api.govinfo.gov/collections/BILLS/2026-12-01T00:00:00Z?offsetMark=*&pageSize=100&api_key=<YOUR_KEY>`
- **Limitations:** it is a document repository API, not a legislative-status API; status must be read out of the `BILLSTATUS` XML. Most of what it serves is also reachable without a key through sources 1 and 2.

### 11. LegiScan API — documentation unverified

- **Base URL:** `https://api.legiscan.com/`
- **Docs URL:** `https://legiscan.com/legiscan`
- **Publisher:** third party — LegiScan LLC (commercial).
- **Access:** **gated, untested**, and its documentation is **unverified**: `GET https://legiscan.com/legiscan` and `GET https://api.legiscan.com/?op=getSessionList&state=US` returned **HTTP 403** with a bot-check page on both checks, so neither the docs nor the gate message could be read. From general knowledge (not checked): an account and API key are required; a person would have to register on legiscan.com; there is a free tier with a monthly query cap and paid tiers above it.
- **Data format:** JSON (unverified).
- **Lifecycle stages covered:** bill status, history, text, amendments and roll calls for all 50 states and the US Congress (unverified).
- **Example request:** `https://api.legiscan.com/?key=<YOUR_KEY>&op=getBill&id=<BILL_ID>` (pattern from general knowledge, unverified)
- **Limitations:** secondary data derived from the official sources; terms, pricing and limits unverified. Its main advantage is one schema across Congress and the states.

### 12. Open States / Plural

- **Base URL:** `https://v3.openstates.org/`
- **Docs URL:** `https://docs.openstates.org/api-v3/`
- **Publisher:** third party — Open States, now part of Plural.
- **Access:** **gated, untested.** A key is required; a person would have to create an account at `https://open.pluralpolicy.com/` and register for a key; this was not done. Cost and rate limits are not stated in the pages read. What was fetched:
  - `GET https://docs.openstates.org/api-v3/` → 200, HTML. It describes a JSON API for state legislative information, with the key passed in an `X-API-KEY` header or `apikey` parameter. The older GraphQL API is marked deprecated.
  - `GET https://v3.openstates.org/jurisdictions` with no key → **403**, JSON message that an API key must be provided. This confirms the gate.
  - `GET https://open.pluralpolicy.com/` → 200 (through the web fetch tool). It says Open States is now part of Plural and that the site remains mainly for API key registration, with most other tools disabled.
- **Data format:** JSON.
- **Lifecycle stages covered:** for state legislatures: bills, versions, actions, votes, committees, events. The docs describe jurisdictions as states, DC, Puerto Rico and municipal governments, and do not mention the US Congress.
- **Example request:** `https://v3.openstates.org/bills?jurisdiction=<STATE>&apikey=<YOUR_KEY>`
- **Limitations:** scope is state legislatures, so it is out of scope for US Congress bills. Listed for completeness only.

## Unverified third-party sources

### 13. GovTrack.us — API status unverified

- **Base URL:** `https://www.govtrack.us` (historic API at `https://www.govtrack.us/api/v2/`)
- **Docs URL:** `https://www.govtrack.us/about-our-data` (blocked); page source at `https://raw.githubusercontent.com/govtrack/govtrack.us-web/main/templates/website/about-our-data.html`
- **Publisher:** third party — GovTrack.us.
- **Access:** **unverified**; it is not known whether a key is needed or whether the API still answers. `GET https://www.govtrack.us/about-our-data` and `GET https://www.govtrack.us/api/v2/bill?limit=1` returned **HTTP 403** with a "Just a moment..." bot-check page on both checks. What could be read:
  - The page template in the site's source repository (200, recheck). It says GovTrack's bill status comes from the GovInfo `BILLSTATUS` bulk data by way of unitedstates/congress, and its votes from the House and Senate XML; that its 1989–2014 bill status came from THOMAS and "is no longer available anywhere in a structured data format"; and it does not mention a GovTrack API or bulk download.
  - `website/api.py` is still in the repository (last changed 2017) (recheck).
  - `GET https://api.github.com/repos/govtrack/govtrack.us-web` → 200; not archived; last push 2026-07-24.
- **Data format:** JSON (historic API; unverified).
- **Lifecycle stages covered:** bill status, votes and members, derived from sources 1, 3 and 4.
- **Example request:** `https://www.govtrack.us/api/v2/bill?congress=119&limit=1` (historic pattern, unverified; 403 to automated clients)
- **Limitations:** automated clients are blocked by a bot check, so it is not usable as a programmatic source as tested. It adds no primary data beyond sources 1, 3 and 4.

## Lifecycle coverage

Numbers refer to the sources above. "(k)" marks a key-gated source; "(u)" marks coverage that is unverified.

| Stage | Keyless sources | Key-gated sources |
|---|---|---|
| Bill writing / text and versions | 1 GovInfo bulk `BILLS` and `BILLS/uslm`; 2 GovInfo feeds and direct links; 5 docs.house.gov (floor texts); 8 unitedstates/congress | 9 Congress.gov API (k); 10 GovInfo API (k); 11 LegiScan (k, u) |
| Introduction (sponsors, cosponsors) | 1 GovInfo bulk `BILLSTATUS`; 4 Senate active legislation XML; 8 unitedstates/congress | 9 Congress.gov API (k); 11 LegiScan (k, u) |
| Committee action | 1 `BILLSTATUS` (referrals, activities, report citations); 2 GovInfo `CRPT` reports, `CHRG` hearings, `CPRT` prints; 5 docs.house.gov (per-meeting XML, discovered through the HTML calendar); 4 Senate hearings schedule XML | 9 Congress.gov API (k); 10 GovInfo API (k) |
| Amendments | 1 `BILLSTATUS`; 3 House vote XML (amendment votes); 4 Senate vote XML (amendment votes) | 9 Congress.gov API (k) |
| Floor votes | 3 House Clerk vote XML and floor proceedings XML (voice votes, unanimous consent); 4 Senate vote XML; 1 `BILLSTATUS` (vote references only); 2 GovInfo `CREC`, `HJOURNAL`; 8 unitedstates/congress | 9 Congress.gov API (k) — House only, beta, 118th Congress on |
| Passage | 1 `BILLSTATUS` actions; 3 House votes and floor proceedings; 4 Senate votes; 2 enrolled-bill feed and `BILLS` enrolled version (an enrolled bill means both chambers passed the same text); 2 `HOB` | 9 Congress.gov API (k) |
| Presidential signing / veto | 1 `BILLSTATUS` actions ("Signed by President."); 2 GovInfo `DCPD` (signing statements, veto messages, yearly "Acts Approved by the President" with approval dates); 2 `CREC` (veto messages); 7 Federal Register API (executive documents only) | 9 Congress.gov API (k); 10 GovInfo API `DCPD` (k) |
| Enacted public law / Statutes at Large | 1 GovInfo bulk `PLAW`, `STATUTE`, `COMPS`; 2 `plaw` feed and link service | 9 Congress.gov API `/law` (k); 10 GovInfo API (k) |
| US Code | 6 OLRC US Code download (USLM) and classification tables; 2 GovInfo `USCODE` annual editions | 10 GovInfo API `USCODE` (k) |

GovTrack (13) is left out of the table because its access is unverified.

## Recommendation

Start with the keyless official sources; together they cover every stage and need no sign-up:

1. **GovInfo bulk data `BILLSTATUS`** as the backbone. One XML file per bill carries introduction, committees, amendments, actions, vote references, presidential action and the public law number. Find what changed through the `BILLSTATUS` sitemaps (`lastmod`) or the JSON folder listings; the listings failed intermittently, so keep the sitemaps as the fallback.
2. **GovInfo bulk `BILLS`, `PLAW` and `STATUTE`** for the text at each version and the enacted law.
3. **House Clerk and Senate vote XML** for how each member voted, and the **House Clerk floor proceedings XML** for House actions with no recorded vote.
4. **GovInfo `DCPD`** (through its yearly sitemap) for signing statements, veto messages and the "Acts Approved by the President" list of approval dates.
5. **OLRC US Code download** for the codified result, with its classification tables to link a public law to Code sections.
6. **docs.house.gov** and GovInfo `CRPT` / `CHRG` when committee detail matters.

Add the **Congress.gov API** when you want filtered queries, paging, older Congresses or a JSON interface in place of parsing bulk XML. Add the **GovInfo API** if you need search or the related-documents service. **Both require the person to sign up for an api.data.gov key themselves** (free, a web form); nothing in this document used or requested one. LegiScan would also need the person's own account and key, and is only worth it if state legislatures matter too.

The unitedstates/congress tools are a reasonable shortcut if you would rather run existing collectors than write your own, with no key needed.

## Not usable / discontinued

- **ProPublica Congress API** — treat as discontinued. Evidence: its documentation repository `propublica/congress-api-docs` is archived (read-only since 4 Feb 2025); the latest issue in that repository is "DataStore for getting API key is down" (15 Apr 2024); GovTrack's site repository has commit `882ec8b` (2 Jul 2024), "Remove ProPublica Congress API calls which are being discontinued"; and `GET https://api.propublica.org/congress/v1/119/house/members.json` without a key returns 401 "Unauthorized". The documentation site `https://projects.propublica.org/api-docs/congress-api/` returns HTTP 403 (blocked), so a formal shutdown notice is **unverified**.
- **Open States / Plural** — live, but it covers state legislatures, not the US Congress. Out of scope.
- **GovTrack API** — could not be checked (bot check, HTTP 403); API status unverified. Its own data page source points to GovInfo `BILLSTATUS`, unitedstates/congress and the House and Senate vote XML as the underlying sources.
- **Federal Register API** — live and keyless, but it does not cover bills, votes, laws or signing statements. Marginal for this purpose.
- **congress.gov RSS and help pages** — `https://www.congress.gov/rss` (redirects to `/get-alerts`) and `https://www.congress.gov/help/coverage-dates` return 403 to automated clients; unverifiable.
- **Still blocked, so still unverified:** LegiScan docs and API host (403), Federal Register documentation page (CAPTCHA, not completed).
- **Old URLs that are dead:** `https://uscode.house.gov/download/download.shtml` (now `download.html`) and `https://clerk.house.gov/evs/<year>/index.asp` (now `https://clerk.house.gov/evslegacy/<year>/index.asp`) return 404.
