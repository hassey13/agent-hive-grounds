# APIs and machine-readable data sources for US Congress bills

This document lists the APIs and bulk data sources that expose US Congress bills in machine-readable form across the whole life of a bill: the bill text and its successive versions, introduction, committee action, amendments, House and Senate floor votes, presidential signature or veto, enactment as a public law (and publication in the Statutes at Large), and codification in the US Code. Each source is described with how to reach it, whether it needs a key, what format it returns, which lifecycle stages it covers, and what was and was not checked.

## How this was verified

- **Date of checks:** 2026-12-28.
- **Method:** every check was a read-only HTTP GET (a few HEAD) request made with `curl`, or with a read-only web fetch tool, against public pages, public documentation and keyless endpoints.
- **Not done:** no form was filled in or submitted, no account was created, no API key was requested or used (the shared `DEMO_KEY` was not used either), and no login was performed. No POST requests were made. When a site showed a CAPTCHA or a bot-check page, the check stopped there.
- **"gated, untested"** means: the source needs an API key, an account or a form before it returns data. Its data endpoints were therefore not called. Everything said about it comes from its public documentation, and none of its data responses were seen. Where a keyless request was sent to such an endpoint, it was only to confirm that the endpoint refuses requests without a key.
- **"unverified"** means: the claim could not be checked in this session (usually because the public page was behind a bot check that returned HTTP 403) and rests on general knowledge. Treat it as a lead to confirm, not as a fact.
- Timestamps quoted from GovInfo are in GMT, as the site labels them, so some read "29-Dec-2026".

## Keyless sources

### 1. GovInfo Bulk Data Repository (GPO)

- **Base URL:** `https://www.govinfo.gov/bulkdata`
- **Docs URL:** `https://github.com/usgpo/bulk-data` (user guides per collection); `https://github.com/usgpo/bill-status` (bill status schema, linked from the unitedstates/congress README, not fetched itself)
- **Publisher:** official government — US Government Publishing Office (GPO).
- **Access:** no key, account or form; free. No rate limit is stated in the pages fetched. Verified:
  - `GET https://www.govinfo.gov/bulkdata` → 200, HTML. Lists Congressional Bills (last modified 29-Dec-2026 02:55 GMT), Bill Status (29-Dec-2026 04:33), Bill Summaries (24-Dec-2026 08:00), Public and Private Laws "xml uslm beta" (22-Dec-2026 16:10), Statutes at Large "xml uslm beta" (09-Dec-2026 14:28).
  - `GET https://www.govinfo.gov/bulkdata/json/<COLLECTION>` with header `Accept: application/json` → 200, `application/json`, for `BILLSTATUS`, `BILLS`, `BILLSUM`, `PLAW` and `STATUTE`. Without the `Accept` header the same URL returns an HTML page.
  - `GET https://www.govinfo.gov/bulkdata/BILLSTATUS/119/hr/BILLSTATUS-119hr1.xml` → 200, `text/xml`, 1.98 MB, `<billStatus>` version 3.0.0. It contains committees, actions, amendments, recorded votes, text versions, sponsors and cosponsors, and action text "Signed by President." and "Became Public Law No: 119-21."
  - `GET https://www.govinfo.gov/bulkdata/BILLS/119/1/hr/BILLS-119hr1eh.xml` → 200, `text/xml`, bill XML with `bill-stage="Engrossed-in-House"`.
  - `GET https://www.govinfo.gov/bulkdata/BILLSUM/119/hr/BILLSUM-119hr1.xml` → 200, `text/xml`, `<BillSummaries>`, updated 2026-11-09.
  - `GET https://www.govinfo.gov/bulkdata/PLAW/119/public/PLAW-119publ1.xml` → 200, `text/xml`, USLM `<pLaw>` (schema uslm-2.0.17), Public Law 119-1, 29 Jan 2025.
  - `GET https://www.govinfo.gov/bulkdata/BILLSTATUS/119/hr` → 200, HTML directory listing (5.4 MB).
  - **Failed:** JSON and XML listings below the collection level (for example `https://www.govinfo.gov/bulkdata/json/BILLSTATUS/119/hr`, `.../json/BILLS/119`, `.../json/PLAW/119/public`, `.../xml/BILLSTATUS/119/hr`) all returned **HTTP 500** with a "GovInfo Error" HTML page, on two attempts. The docs say these listings exist; they did not work on the day of the check. The bulk-data sitemaps (see source 2) are a working substitute for enumerating files.
  - Not verified: bulk ZIP downloads per folder; any rate limit.
- **Data format:** XML per document (bill DTD XML for `BILLS`, bill status XML for `BILLSTATUS`, USLM XML for `PLAW` and `STATUTE`); JSON or XML directory listings.
- **Lifecycle stages covered:** bill text and versions (`BILLS`); introduction, committee action, amendments, floor votes (references to roll calls), passage, presidential action, public law number (`BILLSTATUS`); summaries (`BILLSUM`); public law text (`PLAW`); Statutes at Large (`STATUTE`). Not the US Code.
- **Example request:** `curl -H "Accept: application/json" https://www.govinfo.gov/bulkdata/json/BILLSTATUS`
- **Limitations:** coverage starts, as seen in the listings: `BILLSTATUS` 108th Congress (2003), `BILLS`, `BILLSUM` and `PLAW` 113th Congress (2013), `STATUTE` volumes 1 to 138. `PLAW` and `STATUTE` USLM are labelled beta. `BILLSTATUS` carries vote references and totals context, not each member's vote; use sources 3 and 4 for member-level votes. Sub-folder JSON/XML listings were returning HTTP 500.

### 2. GovInfo RSS feeds, sitemaps and direct document links (GPO)

- **Base URL:** `https://www.govinfo.gov/rss/`, `https://www.govinfo.gov/sitemap/`, `https://www.govinfo.gov/content/pkg/`, `https://www.govinfo.gov/link/`
- **Docs URL:** `https://www.govinfo.gov/feeds`, `https://www.govinfo.gov/sitemaps`, `https://www.govinfo.gov/developers`
- **Publisher:** official government — GPO.
- **Access:** no key, account or form; free. No rate limit stated in the pages fetched. Verified:
  - `GET https://www.govinfo.gov/rss/bills.xml` → 200, `text/xml`; newest items dated 23 Dec 2026.
  - `GET https://www.govinfo.gov/rss/bills-enr.xml` (enrolled bills) → 200, `text/xml`; newest items 19 Dec 2026.
  - `GET https://www.govinfo.gov/rss/plaw.xml` → 200, `text/xml`; includes "Public Law 119 - 75 - Consolidated Appropriations Act, 2026".
  - `GET https://www.govinfo.gov/rss/billstatus-batch.xml` → 200, `text/xml`; batch-complete notices.
  - `GET https://www.govinfo.gov/rss/dcpd.xml` (Daily Compilation of Presidential Documents) → 200, `text/xml`.
  - `GET https://www.govinfo.gov/sitemap/bulkdata/BILLSTATUS/sitemapindex.xml` → 200; one sitemap per Congress and bill type, starting at 108.
  - `GET https://www.govinfo.gov/sitemap/bulkdata/BILLSTATUS/119hr/sitemap.xml` → 200; 11,617 URLs with `lastmod`; highest bill seen H.R. 11623; most recent `lastmod` 2026-12-29T04:34Z.
  - `GET https://www.govinfo.gov/sitemap/BILLS_sitemap_index.xml` and `.../USCODE_sitemap_index.xml` → 200 (US Code editions listed up to 2025).
  - `GET https://www.govinfo.gov/content/pkg/BILLS-119hr1enr/xml/BILLS-119hr1enr.xml` → 200, `application/xml`, `bill-stage="Enrolled-Bill"`.
  - `GET https://www.govinfo.gov/link/plaw/119/public/1` → redirects to the PDF of Public Law 119-1, 200, `application/pdf`.
  - Not verified: the other feeds listed on the feeds page; the full link-service syntax.
- **Data format:** RSS 2.0 XML, XML sitemaps, and per-package XML, HTML and PDF.
- **Lifecycle stages covered:** bill text and versions, enrolled bills (the text sent to the President), public laws, Statutes at Large, annual US Code editions, and presidential documents (signing statements and veto messages are published in the Daily Compilation of Presidential Documents — that those specific items appear there is unverified).
- **Example request:** `curl https://www.govinfo.gov/rss/plaw.xml`
- **Limitations:** feeds only hold recent items. The sitemaps are the keyless way to detect changed files (`lastmod`). `https://www.govinfo.gov/content/pkg/BILLS-119hr1enr/mods.xml` returned 404, so the metadata file path guessed here is wrong; the documented path was not confirmed.

### 3. House Clerk roll-call vote XML

- **Base URL:** `https://clerk.house.gov/evs/<year>/roll<NNN>.xml`
- **Docs URL:** `https://clerk.house.gov/Votes` (no formal API documentation was found)
- **Publisher:** official government — Office of the Clerk, US House of Representatives.
- **Access:** no key, account or form; free. No rate limit stated. Verified:
  - `GET https://clerk.house.gov/evs/2026/roll001.xml` → 200, `application/xml`, `<rollcall-vote>`, 119th Congress 2nd session, quorum call on 6-Jan-2026.
  - `GET https://clerk.house.gov/evs/2026/roll383.xml` → 200; the highest roll number with real content on the day of the check: H R 6504, "On Motion to Suspend the Rules and Concur in the Senate Amendments", Failed, 21-Dec-2026.
  - `GET https://clerk.house.gov/evs/1990/roll001.xml` → 200, 101st Congress 2nd session.
  - HEAD requests return 405; use GET.
  - A roll number that does not exist yet (for example `roll999.xml`) returns **HTTP 200** with a 65-byte XML error stub, not a 404. Check the body, not the status.
  - `https://clerk.house.gov/evs/2026/index.asp` → 404 (the old index path is gone).
- **Data format:** XML, one file per roll call, with party totals and each member's vote.
- **Lifecycle stages covered:** House floor votes, including votes on amendments and on passage. It names the bill (`<legis-num>`) but holds no other bill data.
- **Example request:** `curl https://clerk.house.gov/evs/2026/roll383.xml`
- **Limitations:** recorded votes only (voice votes and unanimous consent are not here). Files back to 1990 were confirmed; earlier years were not tested. No documented list endpoint was found, so the latest roll number must be discovered by probing or from another source.

### 4. Senate roll-call vote XML

- **Base URL:** `https://www.senate.gov/legislative/LIS/`
- **Docs URL:** `https://www.senate.gov/general/common/generic/XML_Availability.htm`
- **Publisher:** official government — US Senate.
- **Access:** no key, account or form; free. No rate limit stated. Verified:
  - `GET https://www.senate.gov/legislative/LIS/roll_call_lists/vote_menu_119_2.xml` → 200, `text/xml`; list of votes for the session; latest was vote 340 on 20-Dec, cloture on the motion to proceed to S. 4784, Rejected 56-42.
  - `GET https://www.senate.gov/legislative/LIS/roll_call_votes/vote1192/vote_119_2_00340.xml` → 200, `text/xml`; the same vote in full.
  - `GET .../roll_call_votes/vote1192/vote_119_2_00001.xml` → 200; a nomination vote on 5 Jan 2026.
  - `GET .../roll_call_lists/vote_menu_101_1.xml` (1989) → 200. `vote_menu_100_1.xml` → redirect to a "file not found" page.
  - The XML availability page → 200; it also lists XML for floor schedule, committee hearings schedule, committee memberships and active legislation (those feeds were not fetched).
- **Data format:** XML — one list file per session and one file per vote, with each senator's vote, the related document and any amendment.
- **Lifecycle stages covered:** Senate floor votes on bills, amendments, cloture, passage and veto overrides (and nominations, which are out of scope here).
- **Example request:** `curl https://www.senate.gov/legislative/LIS/roll_call_lists/vote_menu_119_2.xml`
- **Limitations:** recorded votes only. Coverage starts at the 101st Congress (1989); the 100th returned not found.

### 5. docs.house.gov (House floor and committee documents)

- **Base URL:** `https://docs.house.gov`
- **Docs URL:** `https://docs.house.gov/floor/` and `https://docs.house.gov/Committee/Committees.aspx` (no formal API documentation was found)
- **Publisher:** official government — Clerk of the House, with the Majority Leader and the Committee on Rules.
- **Access:** no key, account or form; free. No rate limit stated. Verified:
  - `GET https://docs.house.gov/floor/` → 200, HTML; "Text of Bills for the Week of Dec. 21, 2026", last updated 20 Dec 2026.
  - `GET https://docs.house.gov/billsthisweek/20261221/20261221.xml` → 200, `text/xml`, `<floorschedule congress-num="119" week-date="2026-12-21">` with one `<floor-item>` per measure.
  - `GET https://docs.house.gov/BillsThisWeek-RSS.xml` → 200, `text/xml`, Atom feed updated 2026-12-20; the file is about 41 MB and has 2,311 entries.
  - `GET https://docs.house.gov/Committee/Committees.aspx` → 200, HTML; the page says it needs JavaScript. A guessed committee feed URL (`/Committee/RSS.aspx`) led to an error page.
  - Not verified: any machine-readable feed from the Committee Repository.
- **Data format:** XML (weekly floor schedule), Atom feed, and PDF or XML bill texts linked from each item.
- **Lifecycle stages covered:** bill text as scheduled for the House floor (including Senate amendments and rule texts), which is the step just before House floor votes; committee meeting documents on the HTML side.
- **Example request:** `curl https://docs.house.gov/billsthisweek/20261221/20261221.xml`
- **Limitations:** House only. It is a schedule of what may be considered, not a record of what happened. The Atom feed is very large. Committee Repository machine access is unverified.

### 6. US Code download, Office of the Law Revision Counsel

- **Base URL:** `https://uscode.house.gov`
- **Docs URL:** `https://uscode.house.gov/download.html`; USLM user guide `https://uscode.house.gov/download/resources/USLM-User-Guide.pdf`
- **Publisher:** official government — Office of the Law Revision Counsel (OLRC), US House of Representatives.
- **Access:** no key, account or form; free. No rate limit stated. Verified:
  - `GET https://uscode.house.gov/download/download.shtml` (the commonly cited address) → **404**. The site says it is "operating in a temporary format" and some features are unavailable.
  - `GET https://uscode.house.gov/download.html` → 200, HTML; the current release point is "Public Law 119-162 (December 17, 2026), except for Public Law 119-155". Each title is offered as XML, XHTML, PCC and PDF.
  - `GET https://uscode.house.gov/download/releasepoints/us/pl/119/162not155/xml_usc01@119-162not155.zip` → 200, `application/x-zip-compressed`, 42 KB (Title 1).
  - `GET https://uscode.house.gov/download/resources/USLM-User-Guide.pdf` → 200, `application/pdf`.
  - Old paths for prior release points, currency and classification tables (`.shtml`, `.htm`) → 404. The new pages `currency.html` and `classification/tables.html` are linked from the site but were not fetched. The prior release points page was not located.
- **Data format:** USLM XML in ZIP archives per title or for all titles; also XHTML, PCC (GPO locator text) and PDF.
- **Lifecycle stages covered:** US Code only — the law as codified after enactment. Classification tables (which public law sections went to which Code sections) are linked but unverified.
- **Example request:** `curl -O "https://uscode.house.gov/download/releasepoints/us/pl/119/162not155/xml_usc01@119-162not155.zip"`
- **Limitations:** the release-point URL changes with every release, so read `download.html` first to get the current path. The Code lags enactment by the time OLRC needs to classify a law (current through a law of 17 Dec 2026 on the day of the check, with one law skipped). Not every title is positive law. The site was in a temporary format and old URLs were broken.

### 7. Federal Register API

- **Base URL:** `https://www.federalregister.gov/api/v1`
- **Docs URL:** `https://www.federalregister.gov/developers/documentation/api/v1`
- **Publisher:** official government — Office of the Federal Register (National Archives) with GPO.
- **Access:** no key, account or form for the API; free. Rate limits: not seen (unverified). Verified:
  - `GET https://www.federalregister.gov/api/v1/documents.json?per_page=2&order=newest&conditions[type][]=PRESDOCU` → 200, `application/json`; count 8,633; newest dated 2026-12-17 (document 2026-25792).
  - `GET .../documents.json?per_page=1&order=newest&conditions[presidential_document_type][]=executive_order` → 200, `application/json`; count 1,580.
  - The documentation page itself redirected to `https://unblock.federalregister.gov/`, a CAPTCHA "Request Access" page for traffic flagged as automated. It was not completed, so the docs were **not read**. That page states that programmatic access is meant to go through the API.
- **Data format:** JSON (CSV is also offered per the docs, unverified).
- **Lifecycle stages covered:** presidential action only, and only partly: executive orders, proclamations and other presidential documents printed in the Federal Register. A search for "signing statement" among presidential documents returned one result, from 2009, so signing statements and veto messages are **not** generally here. It does not carry bills, votes or laws.
- **Example request:** `curl -g "https://www.federalregister.gov/api/v1/documents.json?per_page=2&order=newest&conditions[type][]=PRESDOCU"`
- **Limitations:** low relevance to the bill lifecycle; mostly useful for what the executive branch does after a law is enacted (rules that implement it). The square brackets in the URL need `curl -g`. HTML pages of the site block automated clients.

### 8. unitedstates/congress (open-source collectors)

- **Base URL:** `https://github.com/unitedstates/congress`
- **Docs URL:** `https://github.com/unitedstates/congress/wiki` (linked from the README; the wiki was not fetched)
- **Publisher:** third party — community project, maintained by GovTrack.us and contributors.
- **Access:** no key, account or form; free; public-domain dedication (CC0-1.0). It is code to run yourself, not a hosted API. Verified:
  - `GET https://api.github.com/repos/unitedstates/congress` → 200, JSON; not archived; last push 2026-12-09.
  - `GET https://raw.githubusercontent.com/unitedstates/congress/main/README.md` → 200. The README describes Python tools (`usc-run`) that download GovInfo `BILLSTATUS` bulk data and convert it, scrape House and Senate roll-call votes, and fetch bill text from GovInfo. The nominations scraper is described as defunct.
  - Not verified: that the tools run correctly today (no code was run).
- **Data format:** JSON and XML files written to local disk.
- **Lifecycle stages covered:** whatever its upstream sources cover: bill status (introduction, committee, amendments, actions, enactment), bill text, House and Senate votes.
- **Example request:** `usc-run govinfo --bulkdata=BILLSTATUS` then `usc-run bills` (commands from the README; not run)
- **Limitations:** it depends on sources 1, 3 and 4, so it adds convenience and a uniform schema, not new data. You host and schedule it yourself.

### 9. GovTrack.us — unverified

- **Base URL:** `https://www.govtrack.us` (historic API at `https://www.govtrack.us/api/v2/`)
- **Docs URL:** `https://www.govtrack.us/about-our-data`
- **Publisher:** third party — Civic Impulse, LLC (unverified).
- **Access:** **unverified.** Both `GET https://www.govtrack.us/about-our-data` and `GET https://www.govtrack.us/api/v2/bill?limit=1` returned **HTTP 403** with a "Just a moment..." bot-check page, from `curl` and from a web fetch tool. Nothing on the site could be read. From general knowledge (not checked today): GovTrack has not required a key, and it has long told developers to use the official sources and the unitedstates/congress project in place of its own API and bulk data. Whether the API still answers is unknown.
  - Verified only: `GET https://api.github.com/repos/govtrack/govtrack.us-web` → 200; the site's source repository is not archived and was last pushed 2026-07-24.
- **Data format:** JSON (API), unverified.
- **Lifecycle stages covered:** bill status, votes, and members, derived from the official sources (unverified).
- **Example request:** `https://www.govtrack.us/api/v2/bill?congress=119&limit=1` (historic pattern, unverified; returned 403 to automated clients today)
- **Limitations:** automated clients are blocked by a bot check, which makes it unsuitable as a programmatic source even if the API is still up. It adds no primary data beyond sources 1, 3 and 4.

## Key-gated sources

### 10. Congress.gov API (Library of Congress)

- **Base URL:** `https://api.congress.gov/v3`
- **Docs URL:** `https://api.congress.gov` (interactive OpenAPI page) and `https://github.com/LibraryOfCongress/api.congress.gov`
- **Publisher:** official government — Library of Congress.
- **Access:** **gated, untested.** A key is required. To get one, a person would have to fill in the sign-up form at `https://api.congress.gov/sign-up/` (keys are issued through api.data.gov); this was not done. Free. The README documents a rate limit of 5,000 requests per hour, a default page of 20 results and a maximum of 250. What was fetched:
  - `GET https://api.congress.gov/` → 200, HTML (Swagger UI page).
  - `GET https://api.congress.gov/v3/bill?format=json` with no key → **403**, JSON error `API_KEY_MISSING`. This confirms the gate; no data was retrieved.
  - `GET https://raw.githubusercontent.com/LibraryOfCongress/api.congress.gov/main/README.md`, `.../Documentation/BillEndpoint.md`, `.../Documentation/HouseRollCallVoteEndpoint.md`, `.../Documentation/openapi.json`, `.../ChangeLog.md` → all 200. The repository is not archived; last push 2026-12-21; the change log lists changes planned for January 2027.
  - Not verified: any data response; the coverage dates page `https://www.congress.gov/help/coverage-dates` (HTTP 403, bot check).
- **Data format:** JSON or XML (`format=json` or `format=xml`).
- **Lifecycle stages covered** (from the OpenAPI file, 113 paths): bill text versions (`/bill/{congress}/{billType}/{billNumber}/text`), introduction with sponsors and cosponsors, committee action (`/committees`, plus `/committee`, committee reports, meetings and hearings endpoints), amendments (`/amendment/...` and `/bill/.../amendments`), actions including passage and presidential action (`/actions`), summaries, related bills, public and private laws (`/law/{congress}/{lawType}/{lawNumber}`), and House roll-call votes (`/house-vote/...`, beta). Not the US Code.
- **Example request:** `https://api.congress.gov/v3/bill/119/hr/1/actions?format=json&api_key=<YOUR_KEY>`
- **Limitations:** the House vote endpoint is beta and, per its documentation, covers only the 118th and 119th Congresses and only votes tied to legislation. No Senate vote endpoint appears in the OpenAPI path list. Bill text is returned as links to files on congress.gov, not inline. The docs note that records from the 6th to 42nd Congresses lack sponsors, committees and amendments, and that introduced dates are incomplete for the 82nd to 92nd Congresses. Exact coverage start per collection is unverified.

### 11. GovInfo API (GPO)

- **Base URL:** `https://api.govinfo.gov`
- **Docs URL:** `https://api.govinfo.gov/docs/` (interactive) and `https://github.com/usgpo/api`
- **Publisher:** official government — GPO.
- **Access:** **gated, untested.** A key from api.data.gov is required. To get one, a person would have to fill in the sign-up form at `https://www.govinfo.gov/api-signup`; this was not done. Free. The README documents default limits of 36,000 requests per hour, 1,200 per minute and 40 per second, and a maximum `pageSize` of 1000. The README's examples use the shared `DEMO_KEY`; the api.data.gov manual says that key is limited to 30 requests per hour and 50 per day per IP address. `DEMO_KEY` was not used. What was fetched:
  - `GET https://api.govinfo.gov/collections` with no key → **401**, JSON error `API_KEY_MISSING`. This confirms the gate; no data was retrieved.
  - `GET https://api.govinfo.gov/docs/` → 200, HTML (a JavaScript app; its content was not rendered).
  - `GET https://raw.githubusercontent.com/usgpo/api/main/README.md` → 200. The repository is not archived; last push 2026-07-21. The README also announces a GovInfo MCP server in public preview.
  - `GET https://api.data.gov/docs/developer-manual/` → 200.
  - Not verified: any data response.
- **Data format:** JSON for listings and summaries; the documents themselves as XML, HTML, PDF, MODS metadata and ZIP (per the docs).
- **Lifecycle stages covered:** the same content as source 1 and 2 plus search and "related documents": bill text and versions (`BILLS`), bill status (`BILLSTATUS`), public laws (`PLAW`), Statutes at Large (`STATUTE`), annual US Code editions (`USCODE`), presidential documents (`DCPD`), committee reports and the Congressional Record. The `/related/` service links a bill version to its other versions and resulting law (per the README).
- **Example request:** `https://api.govinfo.gov/collections/BILLS/2026-12-01T00:00:00Z?offsetMark=*&pageSize=100&api_key=<YOUR_KEY>`
- **Limitations:** it is a document repository API, not a legislative-status API; status must be read out of the `BILLSTATUS` XML. Most of what it serves is also reachable without a key through sources 1 and 2.

### 12. LegiScan API — unverified

- **Base URL:** `https://api.legiscan.com/`
- **Docs URL:** `https://legiscan.com/legiscan`
- **Publisher:** third party — LegiScan LLC (commercial).
- **Access:** **gated, untested**, and its documentation is **unverified**: `GET https://legiscan.com/legiscan` and `GET https://api.legiscan.com/?op=getSessionList&state=US` both returned **HTTP 403** with a bot-check page, so neither the docs nor the gate message could be read. From general knowledge (not checked today): an account and API key are required; a person would have to register on legiscan.com; there is a free tier with a monthly query cap and paid tiers above it.
- **Data format:** JSON (unverified).
- **Lifecycle stages covered:** bill status, history, text, amendments and roll calls for all 50 states and the US Congress (unverified).
- **Example request:** `https://api.legiscan.com/?key=<YOUR_KEY>&op=getBill&id=<BILL_ID>` (pattern from general knowledge, unverified)
- **Limitations:** secondary data derived from the official sources; terms, pricing and limits unverified. Its main advantage is one schema across Congress and the states.

### 13. Open States / Plural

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

## Lifecycle coverage

Numbers refer to the sources above. "(k)" marks a key-gated source; "(u)" marks coverage that is unverified.

| Stage | Keyless sources | Key-gated sources |
|---|---|---|
| Bill writing / text and versions | 1 GovInfo bulk `BILLS`; 2 GovInfo feeds and direct links; 5 docs.house.gov (floor texts); 8 unitedstates/congress | 10 Congress.gov API (k); 11 GovInfo API (k); 12 LegiScan (k, u) |
| Introduction (sponsors, cosponsors) | 1 GovInfo bulk `BILLSTATUS`; 8 unitedstates/congress; 9 GovTrack (u) | 10 Congress.gov API (k); 12 LegiScan (k, u) |
| Committee action | 1 `BILLSTATUS` (referrals, activities, reports); 5 docs.house.gov (House committee documents, HTML) | 10 Congress.gov API (k); 11 GovInfo API (k, committee reports) |
| Amendments | 1 `BILLSTATUS`; 4 Senate vote XML (amendment votes); 3 House vote XML (amendment votes) | 10 Congress.gov API (k) |
| Floor votes | 3 House Clerk XML; 4 Senate XML; 1 `BILLSTATUS` (references to recorded votes); 8 unitedstates/congress; 9 GovTrack (u) | 10 Congress.gov API (k) — House only, beta, 118th Congress on |
| Passage | 1 `BILLSTATUS` actions; 3 and 4 (passage votes); 2 enrolled-bill feed | 10 Congress.gov API (k) |
| Presidential signing / veto | 1 `BILLSTATUS` actions ("Signed by President."); 2 `dcpd` feed (statements, u); 7 Federal Register API (executive documents only, not signing statements) | 10 Congress.gov API (k); 11 GovInfo API `DCPD` (k) |
| Enacted public law / Statutes at Large | 1 GovInfo bulk `PLAW` and `STATUTE`; 2 `plaw` feed and link service | 10 Congress.gov API `/law` (k); 11 GovInfo API (k) |
| US Code | 6 OLRC US Code download (USLM); 2 GovInfo `USCODE` annual editions | 11 GovInfo API `USCODE` (k) |

## Recommendation

Start with the keyless official sources; together they cover every stage and need no sign-up:

1. **GovInfo bulk data `BILLSTATUS`** as the backbone. One XML file per bill carries introduction, committees, amendments, actions, vote references, presidential action and the public law number. Use the `BILLSTATUS` sitemaps (`lastmod`) to find what changed, since the sub-folder JSON listings were failing.
2. **GovInfo bulk `BILLS`, `PLAW` and `STATUTE`** for the text at each version and the enacted law.
3. **House Clerk and Senate vote XML** for how each member voted.
4. **OLRC US Code download** for the codified result.

Add the **Congress.gov API** when you want filtered queries, paging, older Congresses or a JSON interface in place of parsing bulk XML. Add the **GovInfo API** if you need search or the related-documents service. **Both require the person to sign up for an api.data.gov key themselves** (free, a web form); nothing in this document used or requested one. LegiScan would also need the person's own account and key, and is only worth it if state legislatures matter too.

The unitedstates/congress tools are a reasonable shortcut if you would rather run existing collectors than write your own, with no key needed.

## Not usable / discontinued

- **ProPublica Congress API** — treat as discontinued. Its documentation repository `propublica/congress-api-docs` is archived (read-only since 4 Feb 2025, confirmed through the GitHub API and the repository page). The documentation site `https://projects.propublica.org/api-docs/congress-api/` returned HTTP 403 (blocked), so no shutdown notice could be read; `GET https://api.propublica.org/congress/v1/119/house/members.json` without a key returned 401 "Unauthorized". That the service is formally shut down is therefore **unverified**, but there is no visible way to get a new key and it should not be planned on.
- **Open States / Plural** — live, but it covers state legislatures, not the US Congress. Out of scope.
- **GovTrack API** — could not be checked (bot check, HTTP 403). Not usable from automated clients as tested; status unverified.
- **Federal Register API** — live and keyless, but it does not cover bills, votes, laws or (in practice) signing statements. Marginal for this purpose.
- **Old URLs that are dead:** `https://uscode.house.gov/download/download.shtml` (now `download.html`) and `https://clerk.house.gov/evs/<year>/index.asp` both return 404.
