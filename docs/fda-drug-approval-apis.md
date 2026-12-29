# APIs and machine-readable data sources for the history of FDA drug approvals

This document lists the public APIs and bulk data files that expose the history of US Food and Drug Administration (FDA) drug approvals in machine-readable form: original approvals of new drug applications (NDA), generic applications (ANDA) and biologics licences (BLA), supplements, tentative approvals, discontinuation and withdrawal, labels, and patents and exclusivity. Each source is described with how to reach it, whether it needs a key, what format it returns, how far back it goes, and what was and was not checked. A few related sources (clinical trials, drug naming) and non-FDA comparators are included and labelled as such.

## How this was verified

- **Date of checks:** first pass on 2026-12-29, between about 13:42 and 13:50 UTC (first request to commit). A second, independent reviewer repeated the checks later the same day under the same rules (GET, HEAD and byte-range requests only), and this document reflects their corrections and additions. Every count, date, size and field name they re-ran matched the first pass unless a difference is noted. Items marked "(recheck)" below were observed in that second pass, not the first.
- **Method:** every check was a read-only HTTP GET or HEAD request (some with a byte range) made with `curl` against public pages, public documentation and keyless endpoints. Where a file was downloaded to look inside it, it was saved to a temporary directory outside this repository, read as text only (never executed), and not committed.
- **Not done:** no form was filled in or submitted, no account was created, no API key was requested or used (no shared demo key either), and no login was performed. No POST requests were made. When a site showed a CAPTCHA or a bot-check page, the check stopped there; nothing was done to get around it.
- **"gated, untested"** means: the source needs an API key, an account or a form before it returns data. Its data endpoints were therefore not called. Everything said about it comes from its public pages, and none of its data responses were seen.
- **"unverified"** means: the claim could not be checked (usually because the public page returned HTTP 403 or a bot-check page) and rests on general knowledge. Treat it as a lead to confirm, not as a fact.
- Counts and dates below are what the responses contained at the time of the check. Dates inside data are quoted in the format the source uses.

## Keyless sources

### 1. openFDA Drugs@FDA endpoint (`drug/drugsfda`)

- **Base URL:** `https://api.fda.gov/drug/drugsfda.json`
- **Docs URL:** `https://open.fda.gov/apis/drug/drugsfda/`; keys and limits: `https://open.fda.gov/apis/authentication/`
- **Publisher:** official government — FDA (openFDA).
- **Access:** works with no key, account or form. The authentication page (fetched, 200) states: "With no API key: 240 requests per minute, per IP address. 1,000 requests per day, per IP address. With an API key: 240 requests per minute, per key. 120,000 requests per day, per key." A key needs a sign-up form; none was requested. Verified, all keyless:
  - `GET https://api.fda.gov/drug/drugsfda.json?limit=1` → 200, `application/json; charset=utf-8`, 6,038 bytes. `meta.last_updated` "2026-12-28", `meta.results.total` 29550. The response carries a `link: <...search_after=...>; rel="next"` header for paging. No rate-limit headers were present in the response.
  - `GET ...?search=submissions.submission_type:ORIG&sort=submissions.submission_status_date:asc&limit=1` → 200, 11,562 bytes. First record: `NDA000552`, sponsor "ASPEN GLOBAL INC" (heparin sodium products, all "Discontinued"), with `ORIG` submission 1, status `AP`, `submission_status_date` "19390209".
  - `GET ...?count=submissions.submission_status_date` → 200, 866,930 bytes; 15,352 distinct dates from "19390209" to "20261222".
  - `GET ...?count=submissions.submission_type` → 200; applications with an `ORIG` submission 26629, with a `SUPPL` submission 18491.
  - `GET ...?count=submissions.submission_status` → 200; `AP` 25799, `TA` 1119, `CR` 1 (counts of applications).
  - `GET ...?count=products.marketing_status` → 200; "Discontinued" 14934, "Prescription" 13526, "None (Tentative Approval)" 703, "Over-the-counter" 615 (counts of applications).
  - `GET ...?search=application_number:NDA*&limit=1` → total 5934; `ANDA*` → total 23122; `BLA*` → total 494.
  - `GET ...?count=submissions.submission_class_code_description.exact` → 404 (that field has no `.exact` form).
  - `GET ...?count=submissions.application_docs.type` → 200: Letter 8635, Label 5152, Review 4695, Medication Guide 1024, Other Important Information from FDA 851, Summary Review 723, REMS 468 (counts of applications) (recheck).
  - CBER products are absent (recheck): `GET ...?search=products.brand_name:GARDASIL` → 404 NOT_FOUND; `KYMRIAH` → 404; `HUMIRA` → 200, `BLA125057`; `"HUMULIN R"` → 200, `BLA018780`.
  - `GET https://open.fda.gov/apis/drug/drugsfda/` → 200; it states "Frequency of API updates: Daily (Monday-Friday)" and "Time period covered in this API: 1939 to null" (recheck).
- **Data format:** JSON. One record per application: `application_number`, `sponsor_name`, `products[]` (brand name, dosage form, marketing status, and more), `submissions[]` (`submission_type`, `submission_number`, `submission_status`, `submission_status_date`, `review_priority`, `submission_class_code`, `submission_class_code_description`, and `application_docs[]` with `id`, `url`, `date`, `type` (recheck)), and an `openfda` block of harmonised identifiers.
- **Coverage:** earliest approval date observed 9 February 1939; latest 22 December 2026. The docs page says "Drugs@FDA includes most of the drug products approved since 1939. The majority of patient information, labels, approval letters, reviews, and other information are available for drug products approved since 1998." Events covered: original approvals, supplements (with class, such as labeling or efficacy), tentative approvals (`TA`), and current marketing status including "Discontinued". NDA, ANDA and 494 BLA applications; the BLAs are CDER-regulated therapeutic biologics, not CBER products (recheck, see Limitations). Last updated 2026-12-28 as observed; the docs page states "Frequency of API updates: Daily (Monday-Friday)" (recheck).
- **Example request:** `curl "https://api.fda.gov/drug/drugsfda.json?search=application_number:NDA000552&limit=1"`
- **Limitations:** keyless use is capped at 1,000 requests per day per IP address, so use the bulk file (source 2) for a full copy. `count` queries count applications, not submissions. No withdrawal date field was seen: a withdrawn or discontinued product shows only as marketing status "Discontinued". No patent or exclusivity data. The 494 BLA applications are CDER-regulated therapeutic biologics, including biosimilars and former NDAs deemed to be BLAs on March 23, 2020 (recheck; evidence under source 3). Biologics regulated by CBER (vaccines, cell and gene therapy) are absent: GARDASIL and KYMRIAH returned 404 here, and five CBER products tested were absent from the underlying file (recheck). The `submissions[].application_docs[].url` links point to PDFs that an automated client could not fetch (see source 3 Limitations).

### 2. openFDA related drug endpoints and bulk downloads

- **Base URL:** `https://api.fda.gov/` (endpoints `drug/label.json`, `drug/ndc.json`, `drug/orangebook.json`, `transparency/crl.json`); bulk index `https://api.fda.gov/download.json`; bulk files under `https://download.open.fda.gov/`
- **Docs URL:** `https://open.fda.gov/apis/`; `https://open.fda.gov/apis/drug/drugsfda/download/`
- **Publisher:** official government — FDA (openFDA).
- **Access:** no key, account or form; same stated keyless limits as source 1. Verified:
  - `GET https://api.fda.gov/download.json` → 200, `application/json`, 603,052 bytes, `meta.last_updated` "2026-12-29". Under `results.drug` it lists: `drugsfda` (export date 2026-12-29, 29550 records, 1 file, 9.04 MB), `orangebook` (2026-12-29, 49166 records, 1 file, 2.37 MB), `label` (2026-12-29, 266428 records, 14 files, the first 130.91 MB), `ndc` (2026-12-29, 139090 records, 1 file, 26.92 MB), `enforcement` (2026-12-25, 18237 records), `event` (2026-12-25, 21054159 records, 1799 files), `shortages` (2026-12-29, 1614 records). Under `results.transparency`: `crl` (2026-12-25, 471 records). Under `results.other`: `historicaldocument` (8858), `unii` (178788), `nsde` (676779), `substance` (177121).
  - `HEAD https://download.open.fda.gov/drug/drugsfda/drug-drugsfda-0001-of-0001.json.zip` → 200, `application/zip`, 9,476,233 bytes, last modified Tue, 29 Dec 2026 06:09:44 GMT. Not downloaded.
  - `GET https://api.fda.gov/drug/orangebook.json?limit=1` → 200, 1,223 bytes, total 49166, `last_updated` "2026-12-29". Record keys: `approval_date`, `product_number`, `products[]` (ingredients, brand name, application type and number, reference listed drug flag, marketing status, dosage form, route).
  - `GET https://api.fda.gov/drug/orangebook.json?count=approval_date` → 200, 466,502 bytes; dates from "19820104" to "20261209".
  - `GET https://api.fda.gov/drug/label.json?limit=1` → 200, 3,933 bytes, total 266428, `last_updated` "2026-12-29". Label sections as fields, plus `set_id`, `version`, `effective_time`.
  - `GET https://api.fda.gov/drug/ndc.json?limit=1` → 200, 2,009 bytes, total 139090, `last_updated` "2026-12-28". Record includes `product_ndc`, `marketing_category` ("ANDA"), `application_number` ("ANDA202995"), `marketing_start_date` ("20240601"), `listing_expiration_date`.
  - `GET https://api.fda.gov/transparency/crl.json?limit=1` → 200, 14,569 bytes, total 471, `last_updated` "2026-12-18". Complete response letters: `application_number`, `letter_date`, `letter_type`, `approval_status`, `company_name`, `text` (text extracted from a PDF, with visible OCR errors). Records also carry `approver_center`, `approver_name`, `file_name`, `letter_year`; `letter_date` is text in "MM/DD/YYYY" form. The sample record has `approval_status` "Approved".
  - `GET https://open.fda.gov/apis/transparency/` → 200, links to `/apis/transparency/completeresponseletters/`; `GET https://open.fda.gov/apis/transparency/crl/` → 403 (recheck).
  - `GET https://api.fda.gov/transparency/crl.json?count=letter_date` → 200; 416 distinct dates, "20020315" to "20261214" (recheck).
  - `GET https://api.fda.gov/drug/orangebook.json?search=_exists_:patent&limit=1` and `...search=_exists_:products.patents&limit=1` → both 404 "No matches found!" (recheck). The openFDA Orange Book API page (200) states "Frequency of API updates: Monthly" (recheck).
  - `GET https://api.fda.gov/drug/label.json?count=effective_time` → 200; 6,317 distinct dates, range "19700103" to "20290530"; only 43 labels dated before 2006; some dates are in the future, so there is junk at both ends; latest non-future date "20261229" (recheck).
  - `GET https://api.fda.gov/drug/label.json?search=openfda.application_number:BLA*&limit=1` → 200, total 655 (recheck).
  - `GET https://api.fda.gov/drug/ndc.json?count=marketing_start_date` → 200; 9,157 distinct dates; the earliest are placeholders "19000101" and "19000107", then "19250401"; the first cluster is "19410419" (301 products); latest "20261228" (recheck).
  - `GET https://api.fda.gov/drug/ndc.json?count=marketing_category` → 200; 16 categories, the largest: ANDA 51336, OTC MONOGRAPH DRUG 37067, BULK INGREDIENT 13705, UNAPPROVED HOMEOPATHIC 13339, NDA 7447 (recheck).
  - `GET https://api.fda.gov/drug/ndc.json?search=marketing_category:BLA&limit=1` → 200, total 4140 (recheck). CBER products are present: `search=brand_name:GARDASIL` → `BLA125126`, `marketing_start_date` "20060608", `product_type` "VACCINE"; `KYMRIAH` → `BLA125646`, "20170830", "CELLULAR THERAPY"; `ZOLGENSMA` → `BLA125694`, "20190524" (recheck).
- **Data format:** JSON from the API; zipped JSON for bulk files; the index is JSON.
- **Coverage:** `drugsfda` bulk file is the full copy of source 1. `orangebook` gives one approval date per product from 4 January 1982 on (products approved earlier carry no real date in the Orange Book, see source 4); the record seen had no patent or exclusivity fields. The FDA Orange Book page (200) says the openFDA API gives "product, patent, and exclusivity data", but no patent field was found (the two `_exists_` checks above returned 404). `label` is current labelling, not label history. `ndc` links currently marketed products to their application number and marketing start date; it lists BLA products, including CBER ones (vaccines, cell and gene therapy), with BLA number and marketing start date (recheck). That date is a listing date and only a proxy for approval, and it covers currently listed products only. `transparency/crl` gives 471 complete response letters dated 2002 to 2026; the sample record is marked "Approved", so these are letters for applications that were later approved, at least in part, rather than a list of refusals. `drug/orangebook` is stated to be updated monthly.
- **Example request:** `curl "https://api.fda.gov/drug/orangebook.json?limit=1"`
- **Limitations:** `label` `effective_time` and `ndc` `marketing_start_date` contain placeholder and implausible dates (1900, 1970, future years; see the counts above), so filter them before using either as a timeline. `ndc` covers many product types that never had an approval (OTC monograph, bulk ingredient, unapproved homeopathic). The bulk ZIP files themselves were not downloaded, so their internal layout is unverified beyond what the index states. The `transparency/crl` documentation path `/apis/transparency/crl/` returned 403; the linked `/apis/transparency/completeresponseletters/` page was not read.

### 3. Drugs@FDA data files (FDA)

- **Base URL:** `https://www.fda.gov/media/89850/download?attachment` (the ZIP); landing page `https://www.fda.gov/drugs/drug-approvals-and-databases/drugsfda-data-files`
- **Docs URL:** the landing page, which carries the table definitions (keys, data types, field lengths).
- **Publisher:** official government — FDA, Center for Drug Evaluation and Research (CDER).
- **Access:** no key, account or form. No rate limit is stated on the page. Verified:
  - `GET` landing page → 200, `text/html`, 37,692 bytes. It says: "The data file is updated each morning, Monday through Friday", "All fields are separated by tab delimiters", 12 text tables, and "Data Last Updated: December 28nd, 2026" (as written on the page).
  - `HEAD` and `GET https://www.fda.gov/media/89850/download?attachment` → 200, `application/zip`, 6,141,625 bytes, `content-disposition: inline; filename=dafdat20261228.zip`, last modified Mon, 28 Dec 2026 18:15:47 GMT. (The page's own link text says "ZIP - 5.87KB", which is wrong.)
  - Contents: 12 files dated 12-25-2026, 43,737,918 bytes unzipped: `ActionTypes_Lookup.txt`, `ApplicationDocs.txt`, `Applications.txt`, `ApplicationsDocsType_Lookup.txt`, `Join_Submission_ActionTypes_Lookup.txt`, `MarketingStatus.txt`, `MarketingStatus_Lookup.txt`, `Products.txt`, `SubmissionClass_Lookup.txt`, `SubmissionPropertyType.txt`, `Submissions.txt`, `TE.txt`.
  - `Applications.txt`: 29,551 applications — ANDA 23,122, NDA 5,935, BLA 494.
  - `Submissions.txt`: 194,987 rows — `ORIG` 28,086, `SUPPL` 166,901. Status `AP` 193,801, `TA` 1,184, `CR` 1, blank 1. Of the `ORIG` rows, 26,946 are `AP` and 1,139 are `TA`.
  - Dates: earliest real `SubmissionStatusDate` is 1939-02-09 (application 000552, `ORIG` 1, `AP`); latest is 2026-12-22. One row (application 060904) carries the placeholder date 1900-01-01, and 9 rows have no date. Earliest `ORIG` date for a BLA-type application: 1964-04-01.
  - `MarketingStatus.txt`: 52,805 product rows — Prescription 26,274, Discontinued 23,782, None (Tentative Approval) 1,937, Over-the-counter 811, For Further Manufacturing Use 1.
  - `Products.txt` 52,224 rows; `TE.txt` (therapeutic equivalence codes) 27,116 rows; `ApplicationDocs.txt` 81,973 rows of document links, dated up to 2026-12-22. The document types are almost entirely Letter (37,702), Label (30,246) and Review (7,915); Federal Register Notice has 19 rows, Exclusivity Letter 3 and Withdrawal Notice 2, so the "Withdrawal Notice" type is not a withdrawal record (recheck). 1,990 rows are dated before 1998; the minimum date is the placeholder `1900-01-01` (recheck).
  - Biologics (recheck): `Products.txt` has 853 product rows under BLA applications. GARDASIL, KYMRIAH, ZOLGENSMA, PREVNAR and LUXTURNA are absent; HUMIRA and KEYTRUDA are present. `ApplicationDocs.txt` has rows titled "This Former NDA Was Deemed To Be a BLA on March 23, 2020", and `SubmissionClass_Lookup.txt` has a `BIOSIMILAR` class.
  - Document links are bot-blocked (recheck): `HEAD https://www.accessdata.fda.gov/drugsatfda_docs/appletter/2003/04782slr125ltr.pdf` → 302 to `/apology_objects/abuse-detection-apology.html`; `HEAD https://www.accessdata.fda.gov/drugsatfda_docs/label/2025/125427s121lbl.pdf` → the same. The check stopped there. `HEAD https://www.accessdata.fda.gov/cder/ndctext.zip` was still 200 straight afterwards, so the block is specific to that path.
- **Data format:** ZIP of 12 tab-delimited text tables with a header row. The files contain bytes that are not valid UTF-8; read them as Latin-1 or bytes.
- **Coverage:** approvals from 1939 to the present. Events covered: original approvals, every approved supplement with its class and action types, tentative approvals, current marketing status (including Discontinued), therapeutic equivalence codes, and link metadata (type, date, URL) for approval letters, labels and reviews. The 494 BLA applications are CDER-regulated therapeutic biologics, including biosimilars and former NDAs deemed to be BLAs in 2020 (recheck). Updated each weekday morning (stated); file observed dated 28 December 2026.
- **Example request:** `curl -L -o drugsatfda.zip "https://www.fda.gov/media/89850/download?attachment"`
- **Limitations:** only approved or tentatively approved actions are present (statuses `AP` and `TA`, apart from one `CR` row); refused, pending and withdrawn-before-approval applications are not. No withdrawal date field was seen; withdrawal of approval shows only as "Discontinued", which also covers products the maker simply stopped selling. Pre-1998 records have few linked documents (stated by openFDA docs; 1,990 of 81,973 document rows are dated before 1998). The URLs in `ApplicationDocs.txt` (and `submissions[].application_docs[].url` in openFDA) point to `accessdata.fda.gov/drugsatfda_docs/...`. Two HEAD requests to such PDFs were redirected to the 'FDA Apology' abuse-detection page. The link metadata (type, date, URL) is keyless; automated retrieval of the documents is blocked/unverified. CBER-regulated biologics are absent: the five CBER products tested (vaccine, cell and gene therapy) were not in `Products.txt` (recheck). The media number in the URL (`89850`) could change; resolve it from the landing page. The Drugs@FDA web application at `https://www.accessdata.fda.gov/scripts/cder/daf/index.cfm` returned a bot-check page (see "Blocked or unverified sources").

### 4. Orange Book data files (FDA)

- **Base URL:** `https://www.fda.gov/media/76860/download?attachment` (the ZIP); landing page `https://www.fda.gov/drugs/drug-approvals-and-databases/orange-book-data-files`
- **Docs URL:** the landing page (field descriptions); `https://www.fda.gov/drugs/drug-approvals-and-databases/approved-drug-products-therapeutic-equivalence-evaluations-orange-book`
- **Publisher:** official government — FDA (CDER).
- **Access:** no key, account or form. No rate limit stated. Verified:
  - `GET` both pages → 200, `text/html` (36,553 and 41,672 bytes).
  - `HEAD` and `GET https://www.fda.gov/media/76860/download?attachment` → 200, `application/zip`, 1,110,221 bytes, `filename=EOBZIP_2026_11.zip`, last modified Fri, 11 Dec 2026 17:28:09 GMT.
  - Contents: `products.txt` (49,166 data rows), `patent.txt` (22,833), `exclusivity.txt` (2,480), each with a header row as well; 8,911,539 bytes unzipped.
  - `products.txt` columns: `Ingredient~DF;Route~Trade_Name~Applicant~Strength~Appl_Type~Appl_No~Product_No~TE_Code~Approval_Date~RLD~RS~Type~Applicant_Full_Name`. By `Appl_Type`: `A` (ANDA) 38,207, `N` (NDA) 10,959. By `Type`: `RX` 24,972, `DISCN` 23,405, `OTC` 789.
  - `Approval_Date`: 5,873 rows say "Approved Prior to Jan 1, 1982" in place of a date; real dates run from "Jan 4, 1982" (9 rows; the openFDA copy shows the same earliest date, "19820104") to "Dec 9, 2026".
  - `patent.txt` columns: `Appl_Type~Appl_No~Product_No~Patent_No~Patent_Expire_Date_Text~Drug_Substance_Flag~Drug_Product_Flag~Patent_Use_Code~Delist_Flag~Submission_Date`. `exclusivity.txt` columns: `Appl_Type~Appl_No~Product_No~Exclusivity_Code~Exclusivity_Date`.
  - The three appendix PDFs linked from the page (`/media/71494`, `/media/71502`, `/media/71523`) → 200, `application/pdf`.
- **Data format:** ZIP of three tilde-delimited (`~`) ASCII text files. Dates are text such as "Apr 12, 2023".
- **Coverage:** currently listed and discontinued NDA and ANDA products, with one approval date per product (not per supplement), therapeutic equivalence code, reference listed drug flags, and current patents and exclusivity periods. Exact dates start in January 1982. The file name says November 2026 but it held approvals up to 9 December 2026; the Orange Book page (200) says "The Orange Book downloadable data files are updated monthly." (recheck).
- **Example request:** `curl -L -o orangebook.zip "https://www.fda.gov/media/76860/download?attachment"`
- **Limitations:** no exact date for anything approved before 1982. Patents and exclusivity are a current snapshot: expired entries drop out, so history needs past monthly editions. FDA's page offers none; Wayback Machine captures of this ZIP exist from 2019 on (source 14, contents not opened). No biologics (see Purple Book). No supplements, no tentative approvals. The media number in the URL could change.

### 5. FDA National Drug Code (NDC) Directory files

- **Base URL:** `https://www.accessdata.fda.gov/cder/ndctext.zip` (also `ndcxls.zip`, `ndc_unfinished.zip`, `ndc_excluded.zip`, `compounders_ndc_directory.zip` in the same folder)
- **Docs URL:** `https://www.fda.gov/drugs/drug-approvals-and-databases/national-drug-code-directory`
- **Publisher:** official government — FDA (CDER).
- **Access:** no key, account or form. No rate limit stated. Verified:
  - `GET` docs page → 200, `text/html`, 35,570 bytes. It says the directory "is updated daily" and that "Inclusion in the NDC Directory does not indicate that FDA has verified the information provided or that the products are FDA-approved."
  - `HEAD https://www.accessdata.fda.gov/cder/ndctext.zip` → 200, `application/x-zip-compressed`, 10,907,390 bytes, last modified Tue, 29 Dec 2026 09:15:58 GMT.
  - `HEAD .../ndc_excluded.zip` → 200, 31,900,172 bytes, last modified 29 Dec 2026 09:16:14 GMT. `HEAD .../ndc_unfinished.zip` → 200, 3,454,710 bytes, last modified 29 Dec 2026 09:45:56 GMT.
  - The ZIP files were not downloaded in the first pass. ZIP contents (recheck), read from the central directory with `curl -r -2048` (206) and by inflating the first 8 KB of each member:
    - `ndctext.zip`: `package.txt` (30,513,845 bytes unzipped) and `product.txt` (40,406,835 bytes), dated 2026-12-29, tab-delimited.
    - `product.txt` header: `PRODUCTID PRODUCTNDC PRODUCTTYPENAME PROPRIETARYNAME PROPRIETARYNAMESUFFIX NONPROPRIETARYNAME DOSAGEFORMNAME ROUTENAME STARTMARKETINGDATE ENDMARKETINGDATE MARKETINGCATEGORYNAME APPLICATIONNUMBER LABELERNAME SUBSTANCENAME ACTIVE_NUMERATOR_STRENGTH ACTIVE_INGRED_UNIT PHARM_CLASSES DEASCHEDULE NDC_EXCLUDE_FLAG LISTING_RECORD_CERTIFIED_THROUGH`.
    - `package.txt` header: `PRODUCTID PRODUCTNDC NDCPACKAGECODE PACKAGEDESCRIPTION STARTMARKETINGDATE ENDMARKETINGDATE NDC_EXCLUDE_FLAG SAMPLE_PACKAGE`.
    - `ndcxls.zip`: `package.xls` and `product.xls`, with byte sizes identical to the `.txt` members (probably the same tab-delimited text; not opened).
    - `ndc_unfinished.zip` and `ndc_excluded.zip`: four files each (`.txt` and `.xls` pairs).
    - `compounders_ndc_directory.zip`: 559,330 bytes, last modified 18 Sep 2026.
  - The same data was seen as JSON through openFDA `drug/ndc` (source 2).
- **Data format:** ZIP of two tab-delimited text files, `product.txt` and `package.txt` (recheck). `ndcxls.zip` holds `.xls`-named files of identical size, not opened.
- **Coverage:** products currently listed with FDA by their labelers, with marketing category, application number and marketing start date (fields seen in the openFDA copy). It is a listing record, not an approval record. Because it includes BLA products regulated by CBER with their BLA number and `STARTMARKETINGDATE`, it is a usable proxy for CBER approvals that Drugs@FDA lacks, for currently listed products only (recheck, through the openFDA copy; see source 2). Updated daily (stated; files observed dated 29 December 2026).
- **Example request:** `curl -I "https://www.accessdata.fda.gov/cder/ndctext.zip"`
- **Limitations:** not an approval history: it includes unapproved products, and a product leaves the main file when its listing lapses. The search application on the same host (`/scripts/cder/ndc/`) was not tested; another `/scripts/` application on that host returned a bot-check page.

### 6. FDA novel drug approvals pages, CDER NME compilation, and CBER approval lists

- **Base URL:** `https://www.fda.gov/drugs/development-approval-process-drugs/novel-drug-approvals-fda`; `https://www.fda.gov/drugs/drug-approvals-and-databases/compilation-cder-new-molecular-entity-nme-drug-and-new-biologic-approvals`; `https://www.fda.gov/vaccines-blood-biologics/development-approval-process-cber/biological-approvals-year`
- **Docs URL:** the same pages; data dictionary PDF at `https://www.fda.gov/media/177920/download?attachment`
- **Publisher:** official government — FDA (CDER and CBER).
- **Access:** no key, account or form. No rate limit stated. Verified:
  - `GET` novel drug approvals page → 200, `text/html`, 37,275 bytes. Links to yearly pages 2021 to 2026 (older years point to web archives).
  - `GET https://www.fda.gov/drugs/novel-drug-approvals-fda/novel-drug-approvals-2026` → 200, 45,172 bytes; an HTML table (No., Drug Name, Active Ingredient, Approval Date, FDA-approved use). Top row: "61. Lohypto lorundrostat 12/18/2026". "Content current as of: 12/21/2026".
  - `GET` compilation page → 200, 36,520 bytes; "Compilation of CDER NME and New Biologic Approvals 1985-2025"; "Content current as of: 05/12/2026".
  - `HEAD` and `GET https://www.fda.gov/media/177921/download?attachment` → 200, `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`, 294,422 bytes, filename "2026 Compilation_of_CDER_NME_and_New_Biologic_Approvals_1985-2025.xlsx", last modified Tue, 12 May 2026 19:32:08 GMT. One sheet, "2025 Compilation", range `A1:AA1388` (1,388 rows including the header). Columns include Proprietary Name, Active Ingredient/Moiety, Applicant, NDA/BLA, Application Number, Dosage Form, Route, FDA Receipt Date, FDA Approval Date, Approval Year, Approved Use(s), Review Designation, Orphan Drug Designation, Accelerated Approval, Breakthrough Therapy Designation, Fast Track Designation, Qualified Infectious Disease Product, priority review voucher fields, Notes. (The page's link title says ".csv" but the file served is an Excel workbook.)
  - `HEAD https://www.fda.gov/media/177920/download?attachment` → 200, `application/pdf`, 210,293 bytes (data dictionary).
  - Compilation contents (recheck): 1,387 data rows; Approval Year from 1985 (31 rows) to 2025 (46 rows); NDA 1,108, BLA 279. First row Lupron, NDA 19010, approved 1985-04-09; last row Nereus, approved 12/30/2025.
  - `GET` CBER "Biological Approvals by Year" page → 200, 41,283 bytes; links to yearly pages 2023 to 2026 on fda.gov, earlier years in web archives.
  - `GET https://www.fda.gov/vaccines-blood-biologics/development-approval-process-cber/2026-biological-license-application-approvals` → 200, 43,519 bytes; an HTML table (Tradename/Proper Name, Indication for Use, STN, Manufacturer/License Number, Approval Date); first row dated 10/30/2026; "Content current as of: 11/30/2026". The 2026 CBER index page also links `2026-biological-license-application-supplement-noteworthy-approvals` and `2026-biological-device-application-approvals` (neither fetched).
- **Data format:** Excel workbook (the compilation); HTML tables (yearly pages). No JSON or CSV was found for the yearly pages.
- **Coverage:** the compilation covers CDER novel approvals (new molecular entities and new therapeutic biologics) from 1985 to 2025 with original approval date and review designations: 1,387 rows, first approval 9 April 1985, last 30 December 2025 (recheck). Yearly novel-approval pages cover 2021–2026 on the live site. CBER pages list biologics licence approvals (vaccines, blood, cell and gene therapy), which sources 1, 3 and 4 do not carry. Original approvals only; no supplements (CBER has a separate "supplement noteworthy approvals" page, not fetched), no withdrawals.
- **Example request:** `curl -L -o nme.xlsx "https://www.fda.gov/media/177921/download?attachment"`
- **Limitations:** the compilation is updated about once a year and is described by FDA as "for research purposes only". In its approval date column, 14 cells are text ("12/30/2025") and the rest are Excel serial numbers, so both forms must be parsed (recheck). The yearly pages must be scraped from HTML. CBER years before 2023 are only in web archives (not fetched). No machine-readable CBER approval file was found.

### 7. NLM DailyMed web services

- **Base URL:** `https://dailymed.nlm.nih.gov/dailymed/services/v2/`
- **Docs URL:** `https://dailymed.nlm.nih.gov/dailymed/app-support-web-services.cfm`; bulk label downloads: `https://dailymed.nlm.nih.gov/dailymed/spl-resources-all-drug-labels.cfm`
- **Publisher:** official government — US National Library of Medicine (NLM), with labels supplied by FDA.
- **Access:** no key, account or form. No rate limit was found on the docs page. Verified:
  - `GET .../spls.json?pagesize=2` → 200, `application/json`, 804 bytes; `total_elements` 159129; `db_published_date` "Dec 28, 2026 09:49:39PM EST".
  - `GET .../applicationnumbers.json?pagesize=2` → 200, 589 bytes; `total_elements` 16236.
  - `GET .../spls.json?application_number=NDA021436&pagesize=2` → 200, 835 bytes; first result "ABILIFY (ARIPIPRAZOLE) TABLET [OTSUKA AMERICA PHARMACEUTICAL, INC.]", `spl_version` 73, published "Feb 03, 2025".
  - `GET .../spls/c040bd1d-45b7-49f2-93ea-aed7220b30ac/history.json?pagesize=100` → 200, 2,305 bytes; 32 versions, from version 1 published "Jan 18, 2008" to version 73 published "Feb 03, 2025".
  - `GET` docs page → 200, 88,569 bytes; lists `/spls`, `/spls/{SETID}`, `/spls/{SETID}/history`, `/spls/{SETID}/media`, `/spls/{SETID}/ndcs`, `/spls/{SETID}/packaging` among others.
  - `GET` bulk downloads page → 200, 109,830 bytes; 99 links to ZIP files, served over `ftp://public.nlm.nih.gov/nlmdata/.dailymed/` (for example `dm_spl_daily_update_12282026.zip`). The FTP links were not fetched.
  - Old label versions download without a key (recheck): `HEAD https://dailymed.nlm.nih.gov/dailymed/getFile.cfm?setid=c040bd1d-45b7-49f2-93ea-aed7220b30ac&type=zip&version=1` → 200, `application/zip`, 56,563 bytes, filename beginning `20080118_c040bd1d-`.
  - `GET .../spls/c040bd1d-45b7-49f2-93ea-aed7220b30ac.xml` → 200, 538,010 bytes; the SPL XML carries `<approval>` and `marketingAct` elements (recheck).
- **Data format:** JSON or XML (change the extension); label documents are SPL XML; bulk ZIP files of SPL XML.
- **Coverage:** labels (structured product labelling) for marketed products and their version history with publication dates, searchable by FDA application number. In the one history checked, versions went back to January 2008. Covers label changes, not approval decisions. Database published daily (observed 28 December 2026).
- **Example request:** `curl "https://dailymed.nlm.nih.gov/dailymed/services/v2/spls.json?application_number=NDA021436&pagesize=2"`
- **Limitations:** the history list gives version numbers and dates, and versions are not all listed (32 entries for 73 versions); older versions can be fetched one at a time through `getFile.cfm` with a `version` parameter (one version tested, recheck). No approval decision dates as a searchable field; the `<approval>` and `marketingAct` elements inside the SPL XML were seen but their values were not examined. Labels before the SPL era (roughly the mid-2000s) are not here — unverified beyond the one example.

### 8. NLM RxNorm / RxNav APIs

- **Base URL:** `https://rxnav.nlm.nih.gov/REST/`
- **Docs URL:** `https://lhncbc.nlm.nih.gov/RxNav/APIs/RxNormAPIs.html` (not fetched); terms: `https://lhncbc.nlm.nih.gov/RxNav/TermsofService.html`; files: `https://www.nlm.nih.gov/research/umls/rxnorm/docs/rxnormfiles.html`
- **Publisher:** official government — NLM.
- **Access:** no key, account or form. The terms page (200) says users must "send no more than 20 requests per second per IP address", and that the limit can be raised to 100 requests per second with a UMLS Terminology Services (UTS) API key — optional, and not requested. Verified:
  - `GET .../version.json` → 200, `application/json`; `{"version":"07-Dec-2026","apiVersion":"3.1.359"}`.
  - `GET .../rxcui.json?name=atorvastatin` → 200; RxCUI `83367`.
  - `GET .../rxcui/83367/historystatus.json` → 200, 369 bytes; status "Active", `activeStartDate` "042005".
  - `GET .../ndcstatus.json?ndc=00071015523&history=1` → 200, 403 bytes; "atorvastatin 10 MG Oral Tablet [Lipitor]", NDC history `startDate` "200706", `endDate` "202612".
  - `GET .../rxcui/83367/allhistoricalndcs.json` → 200, body `{}` (no NDCs at ingredient level).
  - `GET` RxNorm files page → 200; lists `https://download.nlm.nih.gov/rxnorm/RxNorm_full_prescribe_12072026.zip` marked "(no license required)". Not downloaded. `HEAD` on that URL → 200, 75,153,777 bytes, keyless (recheck); this is the "prescribable" subset.
  - RxNav responses carried the header `x-rate-tier: std` (recheck).
- **Data format:** JSON or XML.
- **Coverage:** drug naming and identifier history (RxCUI status, NDC activity periods by month), not approvals. Useful to join brand, generic, ingredient and NDC across the other sources. Dates start with RxNorm itself (2005 in the example). Monthly release observed: 7 December 2026.
- **Example request:** `curl "https://rxnav.nlm.nih.gov/REST/ndcstatus.json?ndc=00071015523&history=1"`
- **Limitations:** holds no approval dates or application actions. The full RxNorm release files need a UMLS licence (see gated sources).

### 9. Federal Register API

- **Base URL:** `https://www.federalregister.gov/api/v1`
- **Docs URL:** `https://www.federalregister.gov/developers/documentation/api/v1` — redirected to `https://unblock.federalregister.gov/` ("Federal Register :: Request Access"), a CAPTCHA page; not completed, so the documentation is unverified. `https://www.federalregister.gov/reader-aids/developer-resources/rest-api` redirected to the same CAPTCHA page (recheck; stopped there).
- **Publisher:** official government — Office of the Federal Register (National Archives) and GPO.
- **Access:** the API itself answered with no key, account or form. Rate limits: unverified (docs pages blocked; no rate-limit headers were seen on API responses, recheck). Verified:
  - `GET .../documents.json?conditions[agencies][]=food-and-drug-administration&conditions[term]=%22withdrawal+of+approval%22+%22new+drug+applications%22&conditions[type][]=NOTICE&per_page=3&order=newest` → 200, `application/json`, 7,319 bytes; `count` 383. Newest: "Rhodes Pharmaceuticals LLC, et al.; Withdrawal of Approval of 23 Abbreviated New Drug Applications", published 2026-12-21, document 2026-25932; then "Global Blood Therapeutics; Withdrawal of Approval of New Drug Application for OXBRYTA (Voxelotor) Tablets...", 2026-11-30, document 2026-24166.
  - `GET .../documents.json?conditions[agencies][]=food-and-drug-administration&conditions[term]=%22withdrawal+of+approval%22&conditions[type][]=NOTICE&per_page=5&order=newest` (the example request below) → 200, 11,755 bytes; `count` 620.
  - The first query with `order=oldest&per_page=1` → 200; oldest: "KV Pharmaceutical Co.; Proposal To Withdraw Approval of Two Abbreviated New Drug Applications and One Abbreviated Antibiotic Drug Application; Opportunity for a Hearing", published 1995-06-26, document 95-15539.
  - `GET .../documents.json?conditions[agencies][]=food-and-drug-administration&conditions[term]=%22not+withdrawn+from+sale+for+reasons+of+safety+or+effectiveness%22&per_page=1&order=newest` → 200; `count` 457; newest: "Determination That VELTASSA (Patiromer) Powder for Oral Suspension, Equivalent to 25.2 Grams, Was Not Withdrawn From Sale for Reasons of Safety or Effectiveness", 2026-12-23, document 2026-26195.
  - `GET .../documents.json?conditions[agencies][]=food-and-drug-administration&conditions[publication_date][lte]=1994-12-31&per_page=1&order=oldest` → 200; `count` 362; oldest document dated 1994-01-04 (recheck).
- **Data format:** JSON (document metadata with links to full text in HTML, XML and PDF).
- **Coverage:** FDA notices of withdrawal of approval of NDAs and ANDAs, proposals to withdraw, and determinations on whether a discontinued product was withdrawn for safety or effectiveness reasons — the withdrawal events the Drugs@FDA files lack. The API's database starts in January 1994 (recheck); the withdrawal query above reached back to 1995. Published every federal working day; newest item seen dated 23 December 2026.
- **Example request:** `curl -g "https://www.federalregister.gov/api/v1/documents.json?conditions[agencies][]=food-and-drug-administration&conditions[term]=%22withdrawal+of+approval%22&conditions[type][]=NOTICE&per_page=5&order=newest"`
- **Limitations:** notices are prose: the application numbers sit in tables inside the document text and must be parsed out. The search is by words, so result counts include related notices (the 383 above includes "Determination" notices). Nothing before January 1994 is in the API: the limit is the database, not the search (recheck). Approvals themselves are not published in the Federal Register.

### 10. ClinicalTrials.gov API v2 (related source: pre-approval history)

- **Base URL:** `https://clinicaltrials.gov/api/v2`
- **Docs URL:** `https://clinicaltrials.gov/data-api/api` (recheck: 200, 93,847 bytes, but a JavaScript shell with no readable text)
- **Publisher:** official government — NLM.
- **Access:** no key, account or form. Rate limits: unverified (docs page unreadable; no rate-limit headers seen, recheck). Verified:
  - `GET .../version` → 200, `application/json`; `"apiVersion" : "2.0.5"`, `"dataTimestamp" : "2026-12-28T10:00:05"`.
  - `GET .../studies?query.intr=semaglutide&pageSize=1&countTotal=true&fields=NCTId,BriefTitle,StartDate,OverallStatus` → 200, 312 bytes; `totalCount` 834; paging by `nextPageToken`.
  - `GET .../stats/size` → 200, 7,396 bytes; `totalStudies` 617880.
  - `GET .../studies?query.intr=semaglutide&pageSize=1&format=csv` → 200, `text/csv` (recheck).
  - `GET .../studies` with `query.term=AREA[IsFDARegulatedDrug]true` → `totalCount` 55891 (recheck).
- **Data format:** JSON; CSV with `format=csv` (recheck).
- **Coverage:** registered clinical studies and their results, by intervention name. It is the trial record before and after approval, not an approval record; there is no FDA application number link in the fields requested. Data timestamp observed 28 December 2026.
- **Example request:** `curl "https://clinicaltrials.gov/api/v2/studies?query.intr=semaglutide&pageSize=1&countTotal=true"`
- **Limitations:** not FDA approval data. Matching a trial to an approved application has to be done by drug name and sponsor.

### 11. European Medicines Agency JSON data files (not FDA)

- **Base URL:** `https://www.ema.europa.eu/en/documents/report/medicines-output-medicines_json-report_en.json`
- **Docs URL:** `https://www.ema.europa.eu/en/about-us/about-website/download-website-data-json-data-format`
- **Publisher:** official government, **not FDA** — European Medicines Agency (EU).
- **Access:** no key, account or form. No rate limit seen. Verified:
  - `GET` docs page → 200, `text/html`, 123,654 bytes. It says the files are updated "twice a day, at 06:00 and 18:00 Amsterdam time". It links 18 JSON files, including medicines, post-authorisation procedures, orphan designations, referrals and shortages.
  - `HEAD` medicines file → 200, `application/json`, 6,859,599 bytes, last modified Tue, 29 Dec 2026 05:00:07 GMT.
  - `GET` with `Range: bytes=0-1499` → 206; `"total_records": 2778`, `"timestamp": "2026-12-29T06:02:20Z"`; first record "Fymskina" (ustekinumab), `medicine_status` "Authorised", `ema_product_number` "EMEA/H/C/005805".
  - `GET` with `Range: bytes=0-3999` → 206; date fields seen: `marketing_authorisation_date`, `european_commission_decision_date`, `opinion_adopted_date`, `refusal_of_marketing_authorisation_date`, `withdrawal_expiry_revocation_lapse_of_marketing_authorisation_date`, `suspension_of_marketing_authorisation_date`, in DD/MM/YYYY form (recheck).
  - HEAD mismatch: the recheck `HEAD` returned `content-length: 0` where the first pass saw 6,859,599; the last-modified value matched. Both observations are recorded; do not rely on HEAD for this file's size.
- **Data format:** JSON (one file per data set).
- **Coverage:** medicines evaluated through the EU centralised procedure, with status (authorised, withdrawn, refused). Each record carries authorisation, Commission decision, opinion, refusal, withdrawal/expiry/revocation/lapse and suspension dates (recheck). The earliest authorisation date was not read (only the first 4,000 bytes were fetched) — unverified.
- **Example request:** `curl -r 0-1499 "https://www.ema.europa.eu/en/documents/report/medicines-output-medicines_json-report_en.json"`
- **Limitations:** EU decisions, not FDA. Covers centrally authorised products only (general knowledge; unverified). Useful as a comparator.

### 12. Health Canada Drug Product Database API (not FDA)

- **Base URL:** `https://health-products.canada.ca/api/drug/`
- **Docs URL:** `https://health-products.canada.ca/api/documentation/dpd-documentation-en.html`
- **Publisher:** official government, **not FDA** — Health Canada.
- **Access:** no key, account or form. No key or rate limit is mentioned in the parts of the docs page read. Verified:
  - `GET` docs page → 200, `text/html`, 119,138 bytes, "Drug Product Database (DPD) API Guide".
  - `GET .../drugproduct/?din=02229145&lang=en&type=json` → 200, `application/json`, 235 bytes; "NORVIR", "ABBVIE CORPORATION", `drug_code` 43516.
  - `GET .../status/?id=10687&lang=en&type=json` → 200, 167 bytes; `"status":"Marketed"`, `"original_market_date":"1990-12-31"`.
  - `GET .../status/?lang=en&type=json` (no filter) → 200, 10,383,922 bytes, 58,629 records; `original_market_date` from "1904-12-31" to "2026-12-15". This call returns the whole table; avoid repeating it.
- **Data format:** JSON or XML (`type` parameter).
- **Coverage:** Canadian drug products with status (marketed, cancelled and so on), status history date and original market date. Update frequency not checked.
- **Example request:** `curl "https://health-products.canada.ca/api/drug/status/?id=10687&lang=en&type=json"`
- **Limitations:** Canadian market authorisations, not FDA. The date is a market date, not the approval decision date.

### 13. ChEMBL web services (third party)

- **Base URL:** `https://www.ebi.ac.uk/chembl/api/data/`
- **Docs URL:** `https://chembl.gitbook.io/chembl-interface-documentation/web-services` (not fetched)
- **Publisher:** third party — EMBL's European Bioinformatics Institute (a public research institute; not a regulator).
- **Access:** no key, account or form. Rate limits: unverified. Verified:
  - `GET .../status.json` → 200, `application/json`; `"chembl_db_version": "ChEMBL_37"`, `"chembl_release_date": "2026-05-01"`, `"status": "UP"`.
  - `GET .../molecule.json?max_phase=4&first_approval__lte=1950&limit=1&only=molecule_chembl_id,pref_name,first_approval,max_phase` → 200, 365 bytes; `total_count` 104; first record `CHEMBL421` "SULFASALAZINE", `first_approval` 1950.
  - `GET .../molecule.json?max_phase=4&first_approval__isnull=false&order_by=first_approval&limit=1` → `total_count` 3776; earliest CLIOQUINOL 1934, latest VORASIDENIB 2024 (recheck).
  - `GET .../drug_warning.json?warning_type=Withdrawn&limit=1` → 200, with `warning_year`, `warning_country`, `warning_refs`; the sample cites a 2007 Federal Register notice (recheck). The `drug` endpoint also has `withdrawn_flag`, `applicants`, `ob_patent`, `usan_year` (recheck).
- **Data format:** JSON or XML.
- **Coverage:** one "first approval" year per molecule (year only), compiled from regulators' data including FDA. Good for a quick molecule-level list of first approval years (1934 to 2024 observed, 3,776 molecules), including pre-1982 years. Withdrawals are available through the `drug_warning` endpoint (year, country, references) and the `withdrawn_flag` on `drug` (recheck). Release dated 1 May 2026.
- **Example request:** `curl "https://www.ebi.ac.uk/chembl/api/data/molecule.json?max_phase=4&first_approval__lte=1950&limit=1"`
- **Limitations:** secondary, curated data: year only, no supplements, and the first approval may be by a regulator other than FDA (unverified which). Withdrawal data is by year and country, not an FDA action date. The newest first approval is 2024, so it lags by about two years. Updated only at each ChEMBL release.

### 14. Internet Archive Wayback CDX API (third party: past snapshots of the FDA ZIP files)

- **Base URL:** `https://web.archive.org/cdx/search/cdx`; captures at `https://web.archive.org/web/{timestamp}id_/{url}`
- **Docs URL:** `https://github.com/internetarchive/wayback/tree/master/wayback-cdx-server` (not fetched)
- **Publisher:** third party — Internet Archive, a non-profit. Not FDA.
- **Access:** no key, account or form. Rate limit: unverified. Verified, all (recheck):
  - `GET https://web.archive.org/cdx/search/cdx?url=fda.gov/media/76860/download&output=json&filter=statuscode:200&collapse=timestamp:6&fl=timestamp,mimetype,length&limit=200` → 200, JSON; 30 monthly `application/zip` captures from 20190719 to 20261208 (the Orange Book ZIP of source 4).
  - The same query for `fda.gov/media/89850/download` (the Drugs@FDA ZIP of source 3) → 15 captures, 20191022 to 20261120.
- **Data format:** JSON (or text) index of captures; each capture is the archived file itself.
- **Coverage:** past editions of the Orange Book and Drugs@FDA ZIP files from 2019 on. This is the keyless route to the history of patents and exclusivity, which the current Orange Book file drops as entries expire.
- **Example request:** `curl "https://web.archive.org/cdx/search/cdx?url=fda.gov/media/76860/download&output=json&filter=statuscode:200&collapse=timestamp:6&fl=timestamp,mimetype,length"`
- **Limitations:** no capture was downloaded, so the contents are unverified. There are gaps between captures. Editions before 2019 sit under older FDA URLs, which were not searched.

### 15. FDA Biosimilar Product Information

- **Base URL:** `https://www.fda.gov/drugs/biosimilars/biosimilar-product-information`
- **Docs URL:** the same page.
- **Publisher:** official government — FDA (CDER).
- **Access:** no key, account or form. No rate limit stated. Verified (recheck):
  - `GET` the page → 200, `text/html`, 61,577 bytes. An HTML table with columns Biosimilar Name, Approval Date, Reference Product, More Information; 95 rows, from Zarxio (March 2015) to December 2026; "Content current as of: 12/16/2026".
- **Data format:** HTML table only.
- **Coverage:** every approved biosimilar with its reference product and approval month, 2015 to the present. Original approvals only.
- **Example request:** `curl "https://www.fda.gov/drugs/biosimilars/biosimilar-product-information"`
- **Limitations:** must be scraped. Dates are month and year only. It is a partial substitute for the Purple Book: biosimilars only, no exclusivity data.

### 16. FDA First Generic Drug Approvals

- **Base URL:** `https://www.fda.gov/drugs/drug-and-biologic-approval-and-ind-activity-reports/first-generic-drug-approvals`
- **Docs URL:** the same page.
- **Publisher:** official government — FDA (CDER).
- **Access:** no key, account or form. No rate limit stated. Verified (recheck):
  - `GET` the page → 200, 85,884 bytes. An HTML table with columns ANDA Number, Generic Name, ANDA Applicant, Brand Name, ANDA Approval Date, ANDA Indication; 95 rows for 2026, dated 1/6/2026 to 10/30/2026; current as of 12/21/2026. It links to `/drugs/first-generic-drug-approvals/anda-generic-drug-approvals-previous-years` (not fetched).
- **Data format:** HTML table only.
- **Coverage:** first generic approvals for the current year, with ANDA number and approval date. Earlier years are on a separate page that was not fetched, so how far back they go is unverified.
- **Example request:** `curl "https://www.fda.gov/drugs/drug-and-biologic-approval-and-ind-activity-reports/first-generic-drug-approvals"`
- **Limitations:** HTML only; one year per page. The same approvals are in source 3; this page only adds the "first generic" flag.

### 17. FDA Accelerated Approval lists (with withdrawal dates)

- **Base URL:** `https://www.fda.gov/drugs/nda-and-bla-approvals/accelerated-approval-program`; withdrawn cancer list: `https://www.fda.gov/drugs/cancer-approvals/withdrawn-cancer-accelerated-approvals`
- **Docs URL:** the program page.
- **Publisher:** official government — FDA (CDER).
- **Access:** no key, account or form. No rate limit stated. Verified (recheck):
  - `GET` the program page → 200; it links ongoing, verified and withdrawn lists for cancer, infectious disease and other indications.
  - `GET https://www.fda.gov/drugs/cancer-approvals/withdrawn-cancer-accelerated-approvals` → 200, 45,924 bytes. An HTML table with columns Drug Name, AA Indication, Accelerated Approval Date, Withdrawal Date; 36 rows, from Celebrex (approved 12/23/1999, withdrawn 6/8/2012) to Zepzelca (approved 6/15/2020, withdrawn 9/30/2026); current as of 10/05/2026.
- **Data format:** HTML tables only.
- **Coverage:** accelerated approvals and what became of them, including dated withdrawals of indications — one of the few FDA lists that gives a withdrawal date next to the approval date.
- **Example request:** `curl "https://www.fda.gov/drugs/cancer-approvals/withdrawn-cancer-accelerated-approvals"`
- **Limitations:** HTML only. Accelerated approvals only. No application numbers in the columns seen, so joining to source 3 is by drug name. The other list pages were not fetched.

### 18. FDA "What's New: Drugs" RSS feed

- **Base URL:** `https://www.fda.gov/about-fda/contact-fda/stay-informed/rss-feeds/drugs/rss.xml`
- **Docs URL:** none found; the RSS index page returned 404 (recheck).
- **Publisher:** official government — FDA.
- **Access:** no key, account or form. Verified (recheck):
  - `GET` the feed → 200, `application/rss+xml`, 14,516 bytes; the 20 newest items; newest `pubDate` Mon, 28 Dec 2026 15:21:44 EST.
- **Data format:** RSS 2.0 XML.
- **Coverage:** recent changes to FDA drug pages. Useful only as a change signal for when to re-fetch the other sources.
- **Example request:** `curl "https://www.fda.gov/about-fda/contact-fda/stay-informed/rss-feeds/drugs/rss.xml"`
- **Limitations:** a general page-change feed (warning letters, safety notices), not an approvals feed, and it holds no history. No approvals-specific feed was found.

### 19. NCATS GSRS and Inxight Drugs (not FDA)

- **Base URL:** `https://gsrs.ncats.nih.gov/api/v1/substances/search`; `https://drugs.ncats.io/api/v1/substances/search`
- **Docs URL:** not fetched.
- **Publisher:** official government, **not FDA** — NIH National Center for Advancing Translational Sciences (NCATS).
- **Access:** no key, account or form. Rate limits: unverified. Verified (recheck):
  - `GET https://gsrs.ncats.nih.gov/api/v1/substances/search?q=atorvastatin&top=1` → 200, JSON, total 51.
  - `GET https://drugs.ncats.io/api/v1/substances/search?q=atorvastatin&top=1` → 200, JSON, total 72. Inxight exposes an "Approval Year" facet; for this query: 1996 ×10, Unknown ×54, and odd values such as 1899.
- **Data format:** JSON.
- **Coverage:** substance records (UNII, names, codes); Inxight adds an approval year per substance.
- **Example request:** `curl "https://drugs.ncats.io/api/v1/substances/search?q=atorvastatin&top=1"`
- **Limitations:** year only, secondary data, no application actions, and some implausible years. Low value next to source 3.

### 20. PubChem PUG View (not FDA)

- **Base URL:** `https://pubchem.ncbi.nlm.nih.gov/rest/pug_view/data/compound/{cid}/JSON?heading=...`
- **Docs URL:** not fetched.
- **Publisher:** official government, **not FDA** — NIH National Library of Medicine. An aggregator of other sources.
- **Access:** no key, account or form. Rate limits: unverified. Verified (recheck):
  - `GET https://pubchem.ncbi.nlm.nih.gov/rest/pug_view/data/compound/60823/JSON?heading=Drug+and+Medication+Information` → 200, 61,146 bytes. Sections include "First Approval" (1996 for atorvastatin; described as "Earliest known approval year"), "FDA National Drug Code Directory", "Drug Labels" and "Drug Warnings".
  - The same URL with `heading=FDA+Orange+Book` → 404.
- **Data format:** JSON.
- **Coverage:** one earliest approval year per compound, plus pointers to NDC and label data.
- **Example request:** `curl "https://pubchem.ncbi.nlm.nih.gov/rest/pug_view/data/compound/60823/JSON?heading=Drug+and+Medication+Information"`
- **Limitations:** aggregator; year only; one request per compound.

## Gated sources

Each source below needs a key, an account or a form. All are **gated, untested**: no data endpoint was called, and no key, account or form was used.

### 21. openFDA with an API key — gated, untested

- **What it is:** the same openFDA API as sources 1 and 2 with a higher daily limit.
- **Publisher:** official government — FDA.
- **Access:** the authentication page (`https://open.fda.gov/apis/authentication/`, fetched, 200) states 120,000 requests per day per key against 1,000 per day per IP address without one. Getting a key needs a sign-up form. gated, untested. Keyless use is fully covered by sources 1 and 2, and the bulk files make a key unnecessary for a full copy.

### 22. FDA Data Dashboard API — gated, untested

- **Base URL / Docs URL:** `https://datadashboard.fda.gov/oii/api/index.htm`
- **Publisher:** official government — FDA.
- **Access:** `GET https://datadashboard.fda.gov/oii/api/index.htm` → **403** "403 - Forbidden: Access is denied."; `GET https://datadashboard.fda.gov/` → 403 after redirect to `/oii/index.htm`. The API page returned 403 again on the recheck. The public documentation could therefore not be read. From general knowledge (unverified): the API needs an authorisation user and key obtained through an account, and its data are inspections, compliance actions, recalls and import refusals, not drug approvals. gated, untested; and probably not relevant to approval history.

### 23. DrugBank — gated, untested

- **Base URL / Docs URL:** `https://go.drugbank.com/releases/latest`; API docs `https://docs.drugbank.com/v1/`
- **Publisher:** third party, commercial (free academic tier).
- **Access:** `GET https://go.drugbank.com/releases/latest` → 200, "DrugBank Release Version 5.1.22". The page says "Create a free account or log in to explore DrugBank data", shows download commands that need an account email and password, and marks downloads "Temporarily unavailable" while "we update how we distribute DrugBank data". The release page returned 200 with the same text on the recheck. `GET https://docs.drugbank.com/v1/` → 403 with a "Securing Connection" bot-check page; not pursued. gated, untested. What approval data it holds is unverified.

### 24. Full RxNorm / UMLS release files — gated, untested

- **Docs URL:** `https://www.nlm.nih.gov/research/umls/rxnorm/docs/rxnormfiles.html`
- **Publisher:** official government — NLM.
- **Access:** the files page (200) marks only the "Current Prescribable Content" file as "(no license required)". The full release files and the UTS API key need a UMLS licence and account (general knowledge for the full files; the terms page confirms that a UTS key comes with "a free UMLS license"). Disclosure: on the recheck the reviewer sent one `HEAD` request to the full file `https://download.nlm.nih.gov/umls/kss/rxnorm/RxNorm_full_12072026.zip`; it returned 302 to `uts.nlm.nih.gov/uts/login`. The redirect was not followed and no data was received. That confirms the full file sits behind a login. gated, untested. Not needed: the keyless RxNav API and the prescribable subset file (source 8) cover the same naming data.

## Blocked or unverified sources

These are public, but an automated check could not read them. No bot check was bypassed.

- **Purple Book (FDA; biologics, biosimilars, reference product exclusivity)** — unverified. `GET https://purplebooksearch.fda.gov/downloads` and `GET https://purplebooksearch.fda.gov/robots.txt` both ended at `https://purplebooksearch.fda.gov/apology_objects/abuse-detection-apology.html` with status 404 and the page title "FDA Apology" (an abuse-detection bot check). The check stopped there. The FDA page `https://www.fda.gov/drugs/therapeutic-biologics-applications-bla/purple-book-lists-licensed-biological-products-reference-product-exclusivity-and-biosimilarity-or` (200) says the Purple Book is "a searchable, online database" of FDA-licensed biological products regulated by CDER, plus "allergenic, cellular and gene therapy, hematologic, and vaccine products regulated by CBER", and links to `https://purplebooksearch.fda.gov/`. Whether it offers downloadable data files, their format, and how far back licensure dates go are all unverified. It stays blocked: no keyless route to Purple Book data was found on the recheck. Partial substitutes: the biosimilar table (source 15) and BLA products in openFDA `drug/ndc` (source 2). A person opening the downloads page in a normal browser should be able to confirm this without any sign-up (unverified).
- **Drugs@FDA web application** — `GET https://www.accessdata.fda.gov/scripts/cder/daf/index.cfm` ended at the same "FDA Apology" bot-check page (404). Not needed for the tables: sources 1 and 3 carry the data. The NDC ZIP files under `https://www.accessdata.fda.gov/cder/` (source 5) answered normally; that does not extend to other paths on the host.
- **Drugs@FDA documents (approval letters, labels, reviews) under `https://www.accessdata.fda.gov/drugsatfda_docs/`** — blocked. Two HEAD requests to PDFs linked from `ApplicationDocs.txt` (`.../appletter/2003/04782slr125ltr.pdf` and `.../label/2025/125427s121lbl.pdf`) were redirected (302) to the "FDA Apology" abuse-detection page (recheck); the check stopped there. The links are public and listed keylessly, but whether the documents can be retrieved by an automated client is unverified.
- **Federal Register API documentation** — redirected to a CAPTCHA page (`https://unblock.federalregister.gov/`); the API itself works (source 9).
- **DrugCentral (third party, academic)** — `GET https://drugcentral.org/download` failed with a TLS error, "SSL certificate problem: certificate has expired". Certificate checking was not turned off. It was still failing the same way on the recheck. Its content (a drug database with approval data and a database dump, per general knowledge) is unverified.
- **Drugs.com new drug approvals (third party, commercial)** — `GET https://www.drugs.com/newdrugs.html` → 403 "Access Denied". No API is known; unverified.
- **Wikidata (third party, community)** — the SPARQL endpoint answers without a key: `GET https://query.wikidata.org/sparql?format=json&query=...` → 200, `application/sparql-results+json` (HTTP 200; the query returned a count of 502 items that have property `P3640`, which is the NDC identifier, not an approval property). A count of `p:P3493` statements returned 721 (recheck). How much FDA approval data it holds was not assessed; unverified, and likely thin.
- **NBER Orange Book patent and exclusivity data 1985–2016 (third party, academic)** — `GET https://www.nber.org/research/data/orange-book-patent-and-exclusivity-data-1985-2016` → 403 (recheck); stopped there. Contents unverified.
- **data.gov catalog API** — `https://catalog.data.gov/api/3/action/package_search` → 404 (recheck).
- **healthdata.gov legacy API** — 404 "endpoint retired" (recheck).
- **GovInfo bulk Federal Register** — `GET https://www.govinfo.gov/bulkdata/json/FR` with `Accept: application/json` → 200, keyless, year folders (recheck). Not explored further; it may reach Federal Register issues that the API of source 9 lacks, but that is unverified.

## Recommendation

Use the keyless official FDA sources as the base; together they give a dated history with no sign-up:

1. **Drugs@FDA data files (source 3)** as the backbone: every approved original application and supplement since 1939 with action dates, tentative approvals and current marketing status, in one 6 MB ZIP refreshed each weekday. Use the **openFDA `api.fda.gov/drug/drugsfda` endpoint or its bulk JSON file (sources 1 and 2)** when JSON or ad-hoc queries are easier than loading 12 tables; the content is the same, and keyless calls are limited to 1,000 per day. This covers CDER only: NDAs, ANDAs and CDER-regulated biologics.
2. **Orange Book data files (source 4)** for patents, exclusivity and therapeutic equivalence, joined on application and product number. For how patents and exclusivity changed over time, list past editions through the **Wayback CDX API (source 14)**; captures exist from 2019 on, and their contents still need to be confirmed.
3. **openFDA `drug/ndc` or the NDC directory `product.txt` (sources 2 and 5)** as a proxy for CBER biologics (vaccines, blood, cell and gene therapy): BLA number and marketing start date for currently listed products. Add the **CBER yearly pages and the CDER NME compilation (source 6)** for approval dates and review designations, and the **biosimilar table (source 15)** for biosimilars and their reference products.
4. **Federal Register API (source 9)** for withdrawals of approval and safety-or-effectiveness determinations, which the Drugs@FDA files do not date, and the **accelerated approval lists (source 17)** for dated withdrawals of accelerated-approval indications.
5. **DailyMed (source 7)** for label version history, and **RxNav (source 8)** to join names, ingredients and NDCs.

Approval letters, labels and review PDFs are linked from Drugs@FDA (type, date and URL are in the data), but the PDFs themselves were not retrievable by script: requests to `accessdata.fda.gov/drugsatfda_docs/` hit a bot check. Plan on the link metadata only, or on a person opening the documents in a browser. DailyMed is the scriptable source for label text.

ClinicalTrials.gov (source 10) adds pre-approval trial history. EMA, Health Canada, ChEMBL, NCATS and PubChem (sources 11–13, 19, 20) are comparators or shortcuts, not FDA records; ChEMBL is the quickest source of first-approval years and withdrawal years per molecule. The first-generics page (16) and the RSS feed (18) are minor additions. None of the gated sources is needed.

Known gaps:

- **Before 1939, and thin before 1982 / 1998:** nothing earlier than February 1939 was seen. The Orange Book has no exact dates before 1982. Approval letters, labels and reviews are mostly listed only for approvals since 1998 (1,990 of 81,973 document rows are older).
- **Biologics, CDER versus CBER:** the 494 BLA applications in Drugs@FDA are CDER-regulated therapeutic biologics, including biosimilars and former NDAs deemed BLAs in 2020. CBER products (the five tested were absent) have no approval-history file: they are machine-readable only as current listings in `drug/ndc` (a marketing start date, not an approval date, and only while listed), and as HTML tables for recent years (source 6). The Purple Book, which should fill this gap, could not be read (bot check) and is unverified; the biosimilar page (source 15) is a partial substitute.
- **Withdrawn and unapproved applications:** withdrawal of approval is not dated in Drugs@FDA or the Orange Book; it has to be parsed from Federal Register notices, and the Federal Register API starts in January 1994. The accelerated approval lists (source 17) give withdrawal dates for that programme only. Applications that were refused, withdrawn before approval or are pending are not published; the 471 complete response letters in openFDA `transparency/crl` cover applications later approved, at least in part.
- **Patent and exclusivity history:** the Orange Book files are a current snapshot. Wayback captures (source 14) reach back to 2019 and were not opened; NBER's 1985–2016 data set returned 403. Nothing keyless was confirmed for the years in between or before.
- **Approval documents:** letters, labels and reviews under `accessdata.fda.gov/drugsatfda_docs/` are linked but blocked to automated clients.
- **Not checked:** the contents of the openFDA bulk ZIP files and of any Wayback capture, DailyMed FTP downloads, rate limits for the Federal Register, ClinicalTrials.gov, ChEMBL, Wayback, NCATS and PubChem APIs, the earliest date in the EMA file, the previous-years first-generics page, and the other accelerated-approval list pages.
