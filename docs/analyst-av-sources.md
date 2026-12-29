# Ranked public audio and video sources for stock analysts

Ten publicly accessible sources of audio or video that an equity analyst would find informative, ranked, with what was and was not confirmed about access.

## Ranking criteria

Sources are ranked on four criteria, weighed together:

1. Information value to a stock analyst (how directly the content bears on company, sector or market valuation).
2. Timeliness (live or same-day availability, and how often new material appears).
3. Breadth of coverage (how many companies, sectors or markets one source covers).
4. Ease of retrieval with no login, form or payment, including how well access was verified.

## How this was verified

All checks were read-only page and header fetches (HTTP GET/HEAD) made on 2026-12-28. "Fetched" below means the URL returned HTTP 200 with the expected content. No playback was tested for any source. No forms were filled in or submitted and no logins were used; anything that appeared to need one is recorded as "gated, untested". A second, independent reviewer repeated the checks the same day under the same rules, and this document reflects their corrections.

Two general notes apply to every YouTube-hosted source. The keyless feed pattern `https://www.youtube.com/feeds/videos.xml?channel_id=<ID>` returns only the latest 15 videos; anything older needs the channel page. YouTube's terms were not read; check them before downloading any media.

## 1. Federal Reserve FOMC press conferences and speeches

- **URL:** https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm (per-meeting pages follow `/monetarypolicy/fomcpresconfYYYYMMDD.htm`; YouTube channel ID `UCAzhpt9DmG6PnHXjmJTvRGQ`)
- **Media type:** Video (Brightcove embed on the Fed's site, plus YouTube), with a transcript PDF linked from the press conference page.
- **Access:** Verified by fetch: the calendar, which links seven 2026 press conference pages (20260318, 20260429, 20260617, 20260729, 20260916, 20261028 and 20261209; none seen for January); the 20260729 press conference page (also links a transcript PDF); `/videos.htm`; `/live-broadcast.htm`; and the YouTube feed (15 entries, latest 2026-12-15); no login, form or payment seen. Not verified: playback, archive depth, and the other six press conference pages (not fetched). `/feeds/speeches.xml` is a text RSS feed, not media. No gated part found.
- **What an analyst gets:** About eight press conferences a year, live and same-day, with the Chair's statement and reporter Q&A on rates, inflation and the balance sheet, plus governor speeches.
- **Why this rank:** It moves every asset class, is live, is published by the primary source, and was among the most fully verified sources with no gate of any kind.

## 2. Company investor-relations earnings-call webcasts and investor days

- **URL:** https://www.microsoft.com/en-us/investor/events/default (other examples: `https://www.apple.com/investor/earnings-call/`, `https://www.jpmorganchase.com/ir/events`)
- **Media type:** Mostly audio webcasts, some video; confirmed for one event only (Microsoft's FY2026 Q4 call is HLS video with an English audio track), unconfirmed for every other company.
- **Access:** Open access is verified for one company (Microsoft), not for the category. Verified by fetch: the three example pages above returned 200; `https://www.microsoft.com/en-us/Investor/events/FY-2026/earnings-fy-2026-q4` (200, titled "Microsoft Fiscal Year 2026 Fourth Quarter Earnings Conference Call") contains an iframe to `https://medius.microsoft.com/Embed/video-nc/55b7ccb2-44c5-4ddd-8c69-696af249231f`; that embed page returned 200, titled "Earnings Call FY26 Q4", with a `<video>` element and no sign-in, login or register text; its source names the HLS manifest `https://stream.event.microsoft.com/prodnc/Content/HLS/VOD/4921/6388/05a9c1bc-2b47-4f8e-9d81-7f5c2e6d7d4f/08c5d43f-97bc-68ee-7869-23692690be7f/master.m3u8`, which returned 200, `application/x-mpegURL`, listing an English audio track and video variants from 320x180 up. Only the manifest text was read; no segments were fetched and playback was not tested. Not verified: any media URL for Apple (its page says streams last "approximately two weeks" and its stream config URL returned 404) or JPMorgan (no media URL in the static HTML). Returned 403 to automated fetch: `investor.apple.com`, `investor.nvidia.com`, `ir.tesla.com`, `abc.xyz/investor/`, `ir.aboutamazon.com`. Microsoft's pages also link `event.webcasts.com/starthere.jsp`, which was not opened: gated, untested. Webcast hosts `events.q4inc.com`, `edge.media-server.com` and `app.webinar.net` returned 200 at their root pages but no real event was opened; many webcasts ask for registration: gated, untested. There is no common feed or API, and replay windows are often short.
- **What an analyst gets:** Guidance, analyst Q&A and management tone, every quarter and live, plus investor days with long-range targets.
- **Why this rank:** It has the highest information value of any source here, but retrieval is per company and open access was verified for one company only (Microsoft, HLS video with audio); other companies were blocked to automated fetch, or gated and untested, which keeps it below the Fed.

## 3. Business and investing podcasts via RSS

- **URL:** https://feeds.megaphone.fm/CLS2859450455 (Invest Like the Best; the other fetched feeds are listed in the Access line)
- **Media type:** Audio (MP3 enclosures in RSS feeds).
- **Access:** Verified by fetch, no login: Invest Like the Best (611 items, 2016-09 to 2026-12-22); Odd Lots `https://www.omnycontent.com/d/playlist/e73c998e-6e60-432f-8610-ae210140c5b1/8a94442e-5a74-4fa2-8b8d-ae27003a8d6b/982f5071-765c-403d-969d-ae27003a8d83/podcast.rss` (1,330 items, 2015-11-04 to 2026-12-28); In Good Company `https://feeds.acast.com/public/shows/622618c7057f3400120d15db` (316 items, 2022-03 to 2026-12-25); Goldman Sachs Exchanges `https://feeds.megaphone.fm/GLD9218176758` (659 items, 2014-12 to 2026-12-22); Acquired `https://feeds.transistor.fm/acquired` (219 items, 2015-10 to 2026-12-18); Business Breakdowns `https://feeds.megaphone.fm/breakdowns` (263 items, 2021-03 to 2026-12-24); Squawk Pod `https://feeds.simplecast.com/VHAcgaw_` (2,130 items, 2019-09 to 2026-12-28). All seven feeds carry one audio/mpeg enclosure tag per item; a header check of an actual media file was done for one feed only (Invest Like the Best: 302 then 200, audio/mpeg, 96 MB). Other feeds can be found without a key at `https://itunes.apple.com/search?term=<name>&entity=podcast`. Not verified: playback and podcast-host terms (not read). No gated part found.
- **What an analyst gets:** Long-form interviews with CEOs, investors and strategists, single-company deep dives (Acquired, Business Breakdowns), and daily market discussion (Odd Lots, Squawk Pod).
- **Why this rank:** It is the easiest source to retrieve in bulk (direct MP3s, full archives, no login) and covers many companies, but the content is secondary commentary and less time-critical than the two sources above.

## 4. Bloomberg Television on YouTube

- **URL:** https://www.youtube.com/@markets (channel ID `UCIALMKvObZNtJ6AmdCLP7Lg`)
- **Media type:** Video (YouTube clips and live segments).
- **Access:** Verified by fetch: the keyless YouTube feed for the channel (15 entries, latest 2026-12-28), no login. Not verified: playback, the archive beyond the latest 15 videos, and YouTube's terms (not read). The handle `@BloombergTelevision` is an unrelated channel and should not be used. No gated part found.
- **What an analyst gets:** Daily interviews with CEOs, CFOs and investors, with many clips posted each day across sectors and regions.
- **Why this rank:** It gives broad, same-day coverage of management and investor views at no cost, but the clips are short and edited, so each one carries less than a full earnings call or hearing.

## 5. US congressional committee hearings (House and Senate)

- **URL:** https://financialservices.house.gov/calendar/ (cross-committee schedule: `https://docs.house.gov/Committee/Calendar/ByWeek.aspx`; Senate Banking: `https://www.banking.senate.gov/hearings`)
- **Media type:** Video (YouTube live streams and recordings for House committees; the Senate uses its own player at `https://www.senate.gov/isvp/`, plus committee YouTube channels).
- **Access:** Verified by fetch: the House Financial Services calendar; event page `/calendar/EventSingle.aspx?EventID=411082`, which embeds `youtube.com/live/ZJaYQTLeTK0`; the docs.house.gov weekly schedule; YouTube feeds (15 entries each) for the House Financial Services majority channel `youtube.com/gopfinancialservices`, ID `UCDQFSLK68yQLJPb8E9ZWmQQ` (latest 2026-12-03), for `UCiGw0gRK-daU7Xv4oDMr9Hg` (@USHouseFSC, the minority side: feed titles say "Ranking Member Waters"), for House Energy and Commerce `UC5s1kIfkfWbap31d5ef-VtQ`, and for `UC1nE6N0zEcHGPVwPSKxvm8w` (titled "U.S. Senate Banking Committee GOP", latest 2026-12-17); the Senate Banking hearings page and the Senate player page; and the Senate hearing page `https://www.banking.senate.gov/hearings/empowering-main-street-by-unlocking-access-to-capital/` (200, no login wording), which embeds `https://www.senate.gov/isvp/?type=arch&comm=banking&filename=banking080626`. Not verified: playback, and the second channel Senate Banking links, `youtube.com/@senatebankinghousingandurbdems` (`UCdGVNfn42jsovvTUgj6N-dA`, feed not fetched). The handle `@SenateBanking` is stale and should not be used. No gated part found.
- **What an analyst gets:** Live sworn testimony from CEOs, regulators and the Fed chair, with questioning that signals coming legislation and regulation; hearings run weekly when Congress is in session.
- **Why this rank:** Testimony is primary-source and can move whole sectors, and both House and Senate pages and feeds were verified (playback untested), but relevance to any one stock is occasional and sources are spread across committees and party-run channels.

## 6. ECB press conferences and webcasts

- **URL:** https://www.ecb.europa.eu/press/tvservices/webcast/html/index.en.html (also `/press/press_conference/html/index.en.html` and `/press/tvservices/podcast/html/index.en.html`; the ECB pages link `youtube.com/user/ecbeuro`, channel ID `UCXB8fM4VyQubRu3UVGhd3wA`)
- **Media type:** Video (YouTube embeds), plus an audio podcast (MP3 via RSS, also on SoundCloud and Spotify).
- **Access:** Verified by fetch: the webcast, press conference and podcast index pages (all 200, no login or form seen); the YouTube feed (15 entries, titled "European Central Bank", latest 2026-12-24); and the podcast RSS `https://feeds.soundcloud.com/users/soundcloud:users:707035498/sounds.rss` (200, 152 items, 152 audio/mpeg enclosures, latest 2026-12-22), found through the Apple Podcasts id `1481819425` linked from the ECB podcast page and `https://itunes.apple.com/lookup?id=1481819425`. Not verified: playback and video archive depth. No gated part found.
- **What an analyst gets:** Eight rate-decision press conferences a year, live, with the President's statement and Q&A, plus other ECB webcasts, speeches and a podcast.
- **Why this rank:** It is the euro-area counterpart to the Fed and as easy to reach, but it matters to a narrower set of equities for most analysts, so it sits below the US sources.

## 7. FDA advisory committee meetings

- **URL:** https://www.fda.gov/advisory-committees/advisory-committee-calendar (YouTube `@US_FDA`, channel ID `UC_giJ3xlEL9jUF1YfJdzzuQ`)
- **Media type:** Video (YouTube live streams and recordings).
- **Access:** Verified by fetch: the advisory committee calendar (200, links the YouTube channel); the YouTube feed (15 entries, latest 2026-12-28), whose latest 15 entries are all "EDRLS 2026" conference sessions and none an advisory committee meeting; and `https://www.youtube.com/@US_FDA/streams` (200), which does list advisory committee meetings, for example "193rd Vaccines and Related Biological Products Advisory Committee Meeting"; no login. Not verified: playback and any individual meeting page on fda.gov. No gated part found.
- **What an analyst gets:** Live panel discussion and votes on drug and device applications, which are binary events for pharma, biotech and medtech stocks.
- **Why this rank:** The information value is very high for the stocks concerned and it is live, but coverage is limited to one sector, and meeting recordings have to be found on the channel's streams page because the feed is filled with other FDA events (playback untested).

## 8. US Supreme Court and Federal Circuit oral-argument audio

- **URL:** https://www.supremecourt.gov/oral_arguments/argument_audio.aspx (redirects to `/argument_audio/2026`; Federal Circuit: `https://www.cafc.uscourts.gov/home/oral-argument/listen-to-oral-arguments/`)
- **Media type:** Audio (MP3 files served directly by the courts).
- **Access:** Verified: the Supreme Court audio index and the 2010 and 2009 term indexes returned 200; a HEAD on `https://www.supremecourt.gov/media/audio/mp3files/25-183.mp3` returned 200, audio/mpeg, 45 MB (pattern `/media/audio/mp3files/<docket>.mp3`); a HEAD on the Federal Circuit file `/oral-arguments/25-1570_12152026.mp3` returned 200, audio/mpeg, 19.7 MB (pattern `/oral-arguments/<docket>_<MMDDYYYY>.mp3`); the Federal Circuit RSS `/category/oral-argument/feed/` returned 200, `application/rss+xml`; the third-party keyless API `https://api.oyez.org/cases?per_page=2&filter=term:2024` returned JSON. Not verified: playback, how soon after argument the Supreme Court posts audio, Federal Circuit archive depth, and whether the Federal Circuit RSS carries audio enclosures (contents not checked). The CourtListener audio API returned 401 and needs a token: gated, untested.
- **What an analyst gets:** Full argument audio in antitrust, securities, patent, agency-power, tariff and trade cases, where the judges' questions hint at outcomes that affect companies and sectors.
- **Why this rank:** Retrieval is excellent (direct MP3s with predictable URLs), but relevant cases are infrequent and reading the outcome from argument takes legal judgment.

## 9. CNBC Television on YouTube

- **URL:** https://www.youtube.com/@CNBCtelevision (channel ID `UCrp_UI8XtuYfpiqluWLD7Lw`)
- **Media type:** Video (YouTube clips).
- **Access:** Verified by fetch: the keyless YouTube feed for the channel (200, 15 entries, titled "CNBC Television", latest 2026-12-29 UTC), no login. Not verified: playback, the archive beyond the latest 15 videos, and YouTube's terms (not read). The ID `UCvJJ_dzjViJCoLf5uKUTwoA` belongs to a different channel titled "CNBC" and is not this one. No gated part found.
- **What an analyst gets:** Daily clips of executive and analyst interviews and market commentary, mostly on US-listed companies.
- **Why this rank:** It is timely and broad, but it overlaps heavily with Bloomberg Television, and Squawk Pod in the podcast entry already gives part of CNBC's output as directly retrievable audio.

## 10. CNBC Warren Buffett Archive (Berkshire Hathaway annual meetings)

- **URL:** https://buffett.cnbc.com/annual-meetings/
- **Media type:** Video (annual meeting recordings; page source references an `m3u8` stream).
- **Access:** Verified by fetch: the annual meetings page returned 200 and lists "1994 Annual Meeting" through "2026 Berkshire Hathaway Annual Meeting"; per-year meeting pages and video pages returned 200, and page source references an `m3u8` stream; no login or form seen. Not verified: playback of any meeting and the site's terms. No gated part found.
- **What an analyst gets:** More than three decades of Berkshire Hathaway shareholder meeting Q&A on valuation, capital allocation, insurance and the businesses Berkshire owns.
- **Why this rank:** It is a deep and unusual archive, but it covers one company, updates once a year and is more educational than time-sensitive.

## Runners-up

In order of preference:

- Bank of England: `https://www.bankofengland.co.uk/news/events` (200); YouTube channel `UCY70MMJ8Rj4wtwt7bVN6hIA` (feed fetched, 15 entries, latest "Financial Stability Report Press Conference, 26 November 2026").
- SEC open meetings: `https://www.youtube.com/user/SECViews`, channel `UCptda15--amT6JyBiJnWmNA` (feed fetched, 15 entries, latest 2026-12-24). Every sec.gov page returned 403, so on-site webcasts are unverified.
- Internet Archive TV News: `https://archive.org/details/tv`. The keyless search API works (`TV-CNBC` 47,264 items from 2009; `TV-BLOOMBERG` 53,471 items), but files are flagged private, so full video and captions are not directly downloadable, and what the player allows is unknown.
- Yahoo Finance video: `https://finance.yahoo.com/videos/`; YouTube channel `UCEAZeUIeJs0IjQiqTCdVSIg` (feed fetched, 15 entries).
- Conference and institution YouTube channels. Feeds fetched, 15 entries each: Milken Institute `UCIRzxohZ6SbwsPqHFQGMJ7A`, World Economic Forum `UCw-kH-Od73XDAt7qtH9uBYA`, Stanford GSB `UCGwuxdEeCf0TIA2RbPOj-8g`, Goldman Sachs `UCyz6-taovlaOkPsPtK4KNEg`, Morgan Stanley `UCz6RzD6KG_hH_oHb2kyW5jQ`, IMF `UCIYhr3JsLYfKkCM7-W5B6DA`. Handle resolved but feed for this ID not fetched: JPMorgan `@jpmorgan` = `UCBnFes2U2diA3QfR5m8l_Tw` (whether this is the official channel is not confirmed), a16z `@a16z` = `UC9cn0TuPq4dnbTY-CBsm8XA`.
- C-SPAN: `https://www.c-span.org/`; YouTube `@cspan` = `UCb--64Gl51jIEVE-GLDAVTg` (handle resolved; feed for this ID not fetched). Downloads need an account (gated, untested) and the terms say personal, non-commercial use. robots.txt disallows AI crawlers: c-span.org pages were fetched by the first researcher before its robots.txt was read; no further fetches were made, and the account and terms claims were not re-checked by the reviewer.
- parliamentlive.tv: `https://parliamentlive.tv/Commons` (200). Clip download works by emailed link (gated, untested).
- FERC and FCC open meetings: FERC YouTube channel `UCo9LfvEBzLB7kIX85e-7GKQ`; FCC `https://www.fcc.gov/news-events/events` and YouTube channel `UCIWI0h4WenWWPlJrqU7GGsg` (feeds fetched, 15 entries each). ferc.gov returned 403.
- Company YouTube channels: NVIDIA `@NVIDIA` = `UCHuiy8bXnmK5nisYHUd1J5g`, Microsoft `@Microsoft` = `UCFtEEv80fQVKkD4h1PF-Xqw`, Apple `@Apple` = `UCE_M8A5yxnLfW0KghEeajjw` (handles resolved; feeds for these IDs not fetched). They are marketing-heavy, and earnings calls on them were not verified.

## Not verified or gated

Applies to everything above:

- Playback was not tested for any source. "Fetched" confirms a page, feed, manifest or file header only.
- YouTube feeds show the latest 15 videos only; deeper archives were not checked. YouTube's terms and the podcast hosts' terms were not read.

Gated, untested:

- Earnings webcasts that ask for registration on hosts such as `events.q4inc.com`, `edge.media-server.com` and `app.webinar.net`, and `event.webcasts.com/starthere.jsp` linked from Microsoft's pages (not opened).
- earningscall.biz (API key, pricing and login).
- CourtListener audio API (returned 401, needs a token).
- C-SPAN downloads (need an account).
- parliamentlive.tv clip downloads (delivered by emailed link).

Blocked to automated fetch (HTTP 403), so unverified:

- Investor sites: `investor.apple.com`, `investor.nvidia.com`, `ir.tesla.com`, `abc.xyz/investor/`, `ir.aboutamazon.com`.
- Government and institution sites: all sec.gov pages, ferc.gov, congress.gov, `imf.org/en/Videos`, bankofcanada.ca.

Not verified, by source:

- Federal Reserve: archive depth; six of the seven 2026 press conference pages linked from the calendar (only 20260729 was fetched).
- Company IR: open access was confirmed for one company only (Microsoft's FY2026 Q4 call, by reading the HLS manifest; no segments fetched). No media URL was confirmed for Apple (stream config URL returned 404; streams last "approximately two weeks") or JPMorgan (none in static HTML), or for any other company. Replay windows are often short and there is no common feed or API.
- Earnings-call aggregators, checked and not recommended: quartr.com and Seeking Alpha (audio unverified), Motley Fool (text only).
- Podcasts: all seven feeds carry one audio/mpeg enclosure tag per item, but an actual media file was checked by header for one feed only (Invest Like the Best).
- Congress: the feed for Senate Banking's second linked channel `UCdGVNfn42jsovvTUgj6N-dA`.
- ECB: video archive depth.
- FDA: any individual meeting page on fda.gov. Advisory committee recordings are listed on the channel's streams page, not in the latest 15 feed entries.
- Courts: Supreme Court posting timing; Federal Circuit archive depth; whether the Federal Circuit RSS (200, `application/rss+xml`) carries audio enclosures.
- CNBC Warren Buffett Archive: playback and terms.
- Internet Archive TV News: what the player allows, given that files are flagged private.
- Runners-up YouTube channels: feeds were not fetched for the handle-resolved IDs of NVIDIA, Microsoft, Apple, C-SPAN, JPMorgan and a16z; whether `@jpmorgan` is the official JPMorgan channel is not confirmed.
- C-SPAN: the account and terms claims come from the first researcher and were not re-checked.

Not found:

- No European Parliament or Bank of Japan media source was confirmed.
