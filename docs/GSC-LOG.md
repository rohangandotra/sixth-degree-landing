# Search Console tracking log

Appended once per SEO routine run (Monday + Thursday) so "movement since last
data" in the report means something. Property: `sc-domain:sixthdegree.app`.
Each entry covers the trailing 28-day window ending ~3 days before the run
date (GSC data lags). Numbers come straight from the `searchAnalytics.query`
API, `dimensions: ["query"]`, filtered/read for the standing keyword targets
in the SEO routine prompt. Zero-impression rows are normal early; keep them
in the table rather than dropping them, so a future run can see when a
keyword goes from zero to something.

## 2026-08-13 (window: 2026-07-13 to 2026-08-10)

First run with real API numbers pulled (prior runs found data too thin to
be worth recording, or didn't record it — no earlier baseline exists to
diff against, so this entry establishes one).

| Target keyword | Impressions | Avg position | Clicks |
|---|---|---|---|
| influencers in Toronto | 0 | — | 0 |
| Toronto influencers | 0 | — | 0 |
| find creators Toronto | 0 | — | 0 |
| hire influencers Toronto | 0 | — | 0 |
| influencer marketing Toronto | 0 | — | 0 |
| UGC creators Toronto | 0 | — | 0 |
| micro influencers Toronto | 0 | — | 0 |
| creators near me | 0 | — | 0 |
| influencers near me | 0 | — | 0 |
| how to do influencer marketing | 0 | — | 0 |
| how to do creator marketing | 0 | — | 0 |
| influencer marketing for small business | 0 | — | 0 |
| creator marketing | 0 | — | 0 |

Non-target queries that DID show impressions this window (branded/near-brand,
for context only, not part of the standing target list): "sixth degree" (13
impressions, avg position 14.6, 0 clicks), "6th degrees" (1 impression,
position 80), "ugc content booth toronto" (1 impression, position 33).

Page-level signal (from `dimensions: ["page"]`, same window; useful because
GSC suppresses very-low-volume individual queries from the query-dimension
report but still counts them at the page level, so this is the more honest
read on total organic interest so far):

| Page | Impressions | Clicks | Avg position |
|---|---|---|---|
| app.sixthdegree.app/ | 26 | 3 | 15.0 |
| blog/toronto-creator-rates/ | 13 | 3 | 2.5 |
| www.sixthdegree.app/ (see indexing note below) | 8 | 3 | 10.0 |
| blog/micro-vs-nano-creators/ | 5 | 1 | 4.4 |
| blog/influencers-in-toronto/ | 2 | 1 | 4.5 |
| blog/find-micro-influencers-ugc-toronto/ | 2 | 0 | 20.0 |
| app.sixthdegree.app/ad-rights-rider | 3 | 0 | 7.7 |
| app.sixthdegree.app/creator-agreement | 3 | 0 | 3.3 |
| blog/ (index) | 1 | 0 | 5.0 |
| app.sixthdegree.app/privacy | 1 | 0 | 3.0 |

Indexing note: URL Inspection API shows Google is currently choosing
`https://www.sixthdegree.app/` as the canonical for the homepage instead of
the declared `https://sixthdegree.app/`, even though `www` correctly 308s to
the apex (verified live) and the page's own `rel=canonical` says apex. Last
crawl on file: 2026-08-04. This is why `www...` still shows impressions
above. Likely stale index state predating the redirect fix; watch the next
run or two. If it hasn't resolved by then, a manual "Request Indexing" on
the apex homepage in Search Console (founder action, one click) would speed
recrawl.

Sitemap coverage (Search Console `sitemaps` list, same day): `sixthdegree.app/sitemap.xml`
7 submitted / 0 indexed; `app.sixthdegree.app/sitemap.xml` 5 submitted / 0
indexed (both expected to be near-zero this early; not itself a problem).

## 2026-08-20 (window: 2026-07-21 to 2026-08-17)

| Target keyword | Impressions | Avg position | Change since 2026-08-13 |
|---|---|---|---|
| influencers in Toronto | 0 | — | no change |
| Toronto influencers | 0 | — | no change |
| find creators Toronto | 0 | — | no change |
| hire influencers Toronto | 0 | — | no change |
| influencer marketing Toronto | 0 | — | no change |
| UGC creators Toronto | 0 | — | no change |
| micro influencers Toronto | 0 | — | no change |
| creators near me | 0 | — | no change |
| influencers near me | 0 | — | no change |
| how to do influencer marketing | 0 | — | no change |
| how to do creator marketing | 0 | — | no change |
| influencer marketing for small business | 0 | — | no change |
| creator marketing | 0 | — | no change |

Still zero impressions across every standing target keyword. Expected this
early (the site has 9 total indexed URLs and no backlink profile yet); the
`llms.txt`/content investment is aimed at query volume that hasn't started
appearing yet, not a signal anything is broken. Query-dimension data overall
is thin enough (4 total rows site-wide, all branded) that no CTR or
cannibalization analysis is possible from real data this run either; that
section will start being meaningful once individual pages accumulate double
digits of impressions on non-branded terms.

Non-target queries with impressions this window (branded/near-brand,
context only): "sixth degree" (16 impressions, avg position 13.25, 0
clicks), "the sixth degree" (2 impressions, position 41, new this window),
"6th degrees" (1 impression, position 80), "ugc content booth toronto" (1
impression, position 33).

Page-level signal (`dimensions: ["page"]`, same window):

| Page | Impressions | Clicks | Avg position |
|---|---|---|---|
| app.sixthdegree.app/ | 35 | 3 | 14.8 |
| blog/toronto-creator-rates/ | 13 | 3 | 2.5 |
| www.sixthdegree.app/ (see indexing note) | 11 | 4 | 12.5 |
| blog/micro-vs-nano-creators/ | 5 | 1 | 4.4 |
| blog/ (index) | 4 | 0 | 12.3 |
| app.sixthdegree.app/ad-rights-rider | 3 | 0 | 7.7 |
| app.sixthdegree.app/creator-agreement | 3 | 0 | 3.3 |
| blog/influencers-in-toronto/ | 2 | 1 | 4.5 |
| blog/find-micro-influencers-ugc-toronto/ | 2 | 0 | 20.0 |
| sixthdegree.app/ (apex root) | 1 | 1 | 4.0 |
| app.sixthdegree.app/privacy | 1 | 0 | 3.0 |
| blog/how-to-do-influencer-marketing/ | 1 | 0 | 8.0 |

`how-to-do-creator-marketing-ugc/` and `brand-deals-1000-10000-followers-canada/`
show no impressions yet; both are inside their first two weeks (published
2026-08-13 and 2026-08-17), consistent with the pattern every other post
showed before its first clicks appeared.

Indexing note, resolved: the 2026-08-13 entry flagged Google choosing
`https://www.sixthdegree.app/` as the canonical for the homepage instead of
the declared apex. URL Inspection this run shows the homepage's
`googleCanonical` now matches `userCanonical` (both
`https://sixthdegree.app/`), and inspecting `www.sixthdegree.app/` directly
returns `coverageState: "Page with redirect"` with the apex as canonical.
The www impressions still showing in the page table above are residual (SERP
snapshots not yet refreshed), not a live indexing problem; no action needed
unless it recurs.

URL Inspection API status (required check, homepage / blog index / two most
recent posts):

| URL | Verdict | Coverage | Last crawl |
|---|---|---|---|
| sixthdegree.app/ | PASS | Submitted and indexed | 2026-08-16 |
| sixthdegree.app/blog/ | PASS | Submitted and indexed | 2026-08-04 |
| blog/how-to-do-creator-marketing-ugc/ | PASS | Submitted and indexed | 2026-08-18 |
| blog/brand-deals-1000-10000-followers-canada/ | NEUTRAL | URL is unknown to Google | never crawled |

All green except the brand-deals post, which merged 2026-08-18 (three days
before this run) and has never been crawled yet — normal for a post this
new, not a regression. Re-check next run; if it's still unknown to Google by
2026-08-27, that would be worth a manual "Request Indexing."

Sitemap coverage: `sixthdegree.app/sitemap.xml` showed 8 submitted / 0
indexed as of Google's last download (2026-08-18 06:42 UTC); the live
sitemap now carries 9 URLs because the ad rights rider post (this run) and
the brand-deals post (merged 2026-08-18 17:05 EDT, after that download) both
landed after Google's last fetch. `app.sixthdegree.app/sitemap.xml`: 4
submitted / 0 indexed, unchanged. The sitemap "indexed" count is a known lag
behind URL Inspection's per-page truth (three of four inspected URLs above
are individually confirmed indexed despite the sitemap report showing 0);
treat URL Inspection as authoritative, not this count.

## 2026-09-03 (window: 2026-08-04 to 2026-08-31)

No entry was recorded for the 2026-08-31 (Monday) run; this is the next
data pulled. The `claude/seo-content-drafts` PR from that run (#21,
agency-vs-marketplace post) was still open/unmerged at data-pull time, so
its post isn't live and isn't reflected in this window's page-level numbers
yet.

| Target keyword | Impressions | Avg position | Change since 2026-08-20 |
|---|---|---|---|
| influencers in Toronto | 0 | — | no change |
| Toronto influencers | 0 | — | no change |
| find creators Toronto | 0 | — | no change |
| hire influencers Toronto | 0 | — | no change |
| influencer marketing Toronto | 0 | — | no change |
| UGC creators Toronto | 0 | — | no change |
| micro influencers Toronto | 0 | — | no change |
| creators near me | 0 | — | no change |
| influencers near me | 0 | — | no change |
| how to do influencer marketing | 0 | — | no change |
| how to do creator marketing | 0 | — | no change |
| influencer marketing for small business | 0 | — | no change |
| creator marketing | 0 | — | no change |

Still zero impressions on every standing target keyword. First real signal
of a *different* kind this run, though: two long-tail, non-target queries
now show impressions that trace directly to a specific published post
rather than to the brand name — "is 5 engagement rate good" (1 impression,
position 71) and "what is bad engagement rate" (2 impressions, position 95),
both landing on `blog/engagement-rate-explained/` (published 2026-08-27,
18 impressions total this window, 0 clicks, avg position 79.17 — the page
is being crawled and lightly matched, but ranks far too low for any click;
expected for a 5-day-old post with no backlinks, not a problem to fix).
Two more one-off long-tails appeared: "ugc content booth toronto" (1
impression, position 33, landing on `find-micro-influencers-ugc-toronto/`)
and "ugc creator management" (1 impression, position 87, landing on
`how-to-do-creator-marketing-ugc/`).

Branded queries this window: "sixth degree" (25 impressions, avg position
9.92, 0 clicks — note below on where these land), "sixthdegree" (1
impression, position 8), "the sixth degree" (2 impressions, position 41),
"6th degrees" (1 impression, position 80).

Page-level signal (`dimensions: ["page"]`, same window):

| Page | Impressions | Clicks | Avg position |
|---|---|---|---|
| app.sixthdegree.app/ | 42 | 2 | 13.21 |
| sixthdegree.app/ | 18 | 8 | 7.72 |
| blog/engagement-rate-explained/ | 18 | 0 | 79.17 |
| www.sixthdegree.app/ | 8 | 3 | 11.25 |
| how-to-do-creator-marketing-ugc/ | 8 | 0 | 62.75 |
| seeding-vs-paid-influencer-marketing/ | 8 | 0 | 50.38 |
| blog/ (index) | 7 | 2 | 9.57 |
| find-micro-influencers-ugc-toronto/ | 5 | 0 | 11.8 |
| how-to-do-influencer-marketing/ | 4 | 0 | 50.25 |
| ad-rights-rider-ugc-usage-rights/ | 3 | 0 | 59.33 |
| influencers-in-toronto/ | 2 | 1 | 4.5 |
| app.sixthdegree.app/ad-rights-rider | 1 | 0 | 6 |
| app.sixthdegree.app/creator-agreement | 1 | 0 | 2 |
| app.sixthdegree.app/privacy | 1 | 0 | 2 |
| brand-deals-1000-10000-followers-canada/ | 1 | 0 | 7 |
| toronto-creator-rates/ | 1 | 0 | 58 |

Notable movements vs. the 2026-08-20 entry (windows overlap but shift
roughly two weeks forward, so read this as trend not a clean diff):
`sixthdegree.app/` clicks roughly doubled (3 to 8) and average position
improved sharply (14.8 to 7.72) even though raw impressions dropped, a
healthy pattern (fewer, better-matched impressions). `toronto-creator-rates/`
and `micro-vs-nano-creators/` both fell out of the page table's
higher-visibility rows they held in every prior entry (toronto-creator-rates
was position 2.5 with 13 impressions in the first log entry;
micro-vs-nano-creators doesn't show at all this window) — worth watching
next run; if it repeats, the query mix that used to rank them may have
genuinely dropped rather than just cycled out of this window.

**Finding, not a config bug: `app.sixthdegree.app/` is still indexed
despite carrying `noindex, follow`.** URL Inspection confirms the live page
serves `<meta name="robots" content="noindex, follow">` correctly (verified
by direct fetch this run), but the API still returns `coverageState:
"Submitted and indexed"`, `indexingState: "INDEXING_ALLOWED"`, last crawl
2026-07-28 — before the noindex tag would have first been live. This is
very likely the same class of stale-index lag the 2026-08-13 entry recorded
for `www.sixthdegree.app/` (which took about a week to resolve on its own
once Google recrawled). It explains why "sixth degree" impressions this
window split 24-to-2 in favor of `app.sixthdegree.app/` over
`sixthdegree.app/` in the page+query breakdown: Google is currently
matching the branded query to the indexed-but-noindex'd app root more than
the marketing homepage. No code fix applies here (the live tag is already
correct); if it hasn't cleared in the next run or two, a founder
"Request Indexing" or "Validate Fix" on `app.sixthdegree.app/` in Search
Console would speed the recrawl.

URL Inspection API status (required check, homepage / blog index / two most
recent live posts):

| URL | Verdict | Coverage | Last crawl |
|---|---|---|---|
| sixthdegree.app/ | PASS | Submitted and indexed | 2026-08-29 |
| sixthdegree.app/blog/ | PASS | Submitted and indexed | 2026-08-04 |
| blog/engagement-rate-explained/ | PASS | Submitted and indexed | 2026-08-28 |
| blog/seeding-vs-paid-influencer-marketing/ | PASS | Submitted and indexed | 2026-08-25 |

All four green. "Two most recent posts" here means the two most recent
*live* posts (engagement-rate-explained, seeding-vs-paid); the
agency-vs-marketplace post from the 2026-08-31 run is not live yet (PR #21
open) so it wasn't inspected.

Sitemap coverage: `sixthdegree.app/sitemap.xml` 12 submitted / 0 indexed as
of last download (2026-09-02 10:51 UTC; live sitemap has grown to 14 URLs
with this run's two new posts, landing after that download, same lag
pattern as every prior entry). `app.sixthdegree.app/sitemap.xml`: 4
submitted / 0 indexed, unchanged since the first entry. Treat URL Inspection
as authoritative over this count, per the standing note above.

Cannibalization / CTR analysis: query-level data is still too thin for
either (9 total page+query rows this window, GSC's dimension-suppression
behavior means this undercounts the per-query totals shown above — same
known quirk noted in the 2026-08-20 entry). No genuine keyword gap
surfaced either: every long-tail query with impressions this window already
lands on a topically relevant published post; the issue is ranking depth
(position 33-95), not a missing page.

## 2026-09-07 (window: 2026-08-08 to 2026-09-04)

| Target keyword | Impressions | Avg position | Change since 2026-09-03 |
|---|---|---|---|
| influencers in Toronto | 0 | — | no change |
| Toronto influencers | 0 | — | no change |
| find creators Toronto | 0 | — | no change |
| hire influencers Toronto | 0 | — | no change |
| influencer marketing Toronto | 0 | — | no change |
| UGC creators Toronto | 0 | — | no change |
| micro influencers Toronto | 0 | — | no change |
| creators near me | 0 | — | no change |
| influencers near me | 0 | — | no change |
| how to do influencer marketing | 0 | — | no change |
| how to do creator marketing | 0 | — | no change |
| influencer marketing for small business | 0 | — | no change |
| creator marketing | 0 | — | no change |

Still zero impressions on every standing target keyword, five straight
entries now. Query-dimension data site-wide is six rows total this window:
branded/near-brand ("sixth degree" 27 impressions avg position 10.19,
"sixthdegree" 1 impression position 8, "the sixth degree" 2 impressions
position 41, "ugc creator management" 1 impression position 87, continuing
from last entry) and the same two engagement-rate long-tails as last entry
("is 5 engagement rate good" 1 impression position 71, "what is bad
engagement rate" 2 impressions position 95, both landing on
`blog/engagement-rate-explained/`). "ugc content booth toronto" and "6th
degrees," present last entry, dropped out of this window (both were
one-off single impressions; not a trend either way at this volume).

Page-level signal (`dimensions: ["page"]`, same window). Most rows are
close to the 2026-09-03 entry's numbers, expected given the two windows
share about three quarters of their days:

| Page | Impressions | Clicks | Avg position | vs. 2026-09-03 |
|---|---|---|---|---|
| app.sixthdegree.app/ | 43 | 2 | 11.67 | steady (42/2/13.21) |
| sixthdegree.app/ | 23 | 9 | 9.13 | up (18/8/7.72) |
| blog/engagement-rate-explained/ | 18 | 0 | 79.17 | unchanged |
| blog/ (index) | 8 | 2 | 8.88 | steady (7/2/9.57) |
| how-to-do-creator-marketing-ugc/ | 8 | 0 | 62.75 | unchanged |
| seeding-vs-paid-influencer-marketing/ | 8 | 0 | 50.38 | unchanged |
| www.sixthdegree.app/ | 6 | 2 | 13.33 | steady (8/3/11.25) |
| how-to-do-influencer-marketing/ | 4 | 0 | 50.25 | unchanged |
| find-micro-influencers-ugc-toronto/ | 3 | 0 | 6.33 | up from 11.8 |
| ad-rights-rider-ugc-usage-rights/ | 3 | 0 | 59.33 | unchanged |
| toronto-creator-rates/ | 2 | 0 | 31.5 | up from position 58 |
| brand-deals-1000-10000-followers-canada/ | 2 | 0 | 4 | up from position 7 |
| influencers-in-toronto/ | 2 | 1 | 4.5 | unchanged |
| app.sixthdegree.app/ad-rights-rider | 1 | 0 | 6 | unchanged |
| app.sixthdegree.app/creator-agreement | 1 | 0 | 2 | unchanged |
| app.sixthdegree.app/privacy | 1 | 0 | 2 | unchanged |

`toronto-creator-rates/` partially recovered (position 58 to 31.5) but is
still far below the 2.5 it held in the very first log entry, and
`micro-vs-nano-creators/` still doesn't appear in the page table at all,
second entry running at zero. Keep watching; not calling this resolved yet.

**Escalating, not resolved: `app.sixthdegree.app/` is still indexed
despite carrying `noindex, follow`, and Google has not recrawled it since
before the tag went live.** The 2026-09-03 entry flagged this
(`lastCrawlTime: 2026-07-28T09:20:45Z`); URL Inspection this run returns
the identical timestamp, `2026-07-28T09:20:45Z`, meaning Google has not
recrawled this URL in over five weeks despite the branded query "sixth
degree" sending it 25+ impressions a window. The live page still serves
the correct tag (verified by direct fetch this run) and `robotsTxtState:
ALLOWED` / `indexingState: INDEXING_ALLOWED` confirm Google has permission
to act on it, it just hasn't been back to look. This has now sat for two
full log entries with no movement, longer than the `www` staleness took to
clear on its own in August. **Founder action: a manual "Request Indexing"
or "Validate Fix" on `https://app.sixthdegree.app/` in Search Console**
would force a recrawl rather than waiting on Google's own schedule; no code
change applies since the live tag is already correct.

URL Inspection API status (required check, homepage / blog index / two most
recent *live* posts — engagement-rate-explained and seeding-vs-paid remain
the two most recent live posts; the three posts drafted since
[agency-vs-marketplace, measure-honestly, and this run's KPI piece] are
still sitting in unmerged PRs, so none of them are inspectable yet):

| URL | Verdict | Coverage | Last crawl |
|---|---|---|---|
| sixthdegree.app/ | PASS | Submitted and indexed | 2026-08-29 |
| sixthdegree.app/blog/ | PASS | Submitted and indexed | 2026-08-04 |
| blog/engagement-rate-explained/ | PASS | Submitted and indexed | 2026-08-28 |
| blog/seeding-vs-paid-influencer-marketing/ | PASS | Submitted and indexed | 2026-08-25 |

All four green, unchanged from last entry. `sixthdegree.app/blog/` hasn't
recrawled since 2026-08-04, over a month now; worth a "Request Indexing" in
the same founder pass as the app-root fix above if it's still stale next
entry, though lower urgency since the blog index isn't losing branded-query
share to anything the way the app root is.

Sitemap coverage: `sixthdegree.app/sitemap.xml` still shows 12 submitted /
0 indexed as of last download (2026-09-05 17:02 UTC); the live sitemap on
`main` is also still 12 URLs, since PR #21 (2 posts) remains unmerged and
this run's post stacks a third post onto the same unmerged branch, so
there's no drift, just three posts' worth of sitemap growth waiting on one
merge. `app.sixthdegree.app/sitemap.xml`: 4 submitted / 0 indexed,
unchanged since the first entry.

Cannibalization / CTR analysis: still too thin for either (6 total
query-dimension rows this window, same dimension-suppression caveat as
every prior entry). No new keyword gap surfaced: every long-tail query with
impressions already lands on a topically relevant published post; the
constraint is still ranking depth (position 8-95 depending on the page),
not a missing page. The clearest opportunity in the data remains
`blog/engagement-rate-explained/`: 18 impressions and 0 clicks at position
79 says Google is matching the page to real queries but ranking it too low
to be clickable yet, consistent with a five-week-old post with no backlink
profile rather than anything wrong with the page itself.

## 2026-09-10 (window: 2026-08-11 to 2026-09-07)

**Also found this run: PR #21 (`claude/seo-content-drafts`) is still open
and unmerged, now 10 days and three prior runs after it was opened
(2026-08-31).** It carries the agency-vs-marketplace, measure-honestly, and
KPI posts recorded in `docs/CONTENT-ROADMAP.md`; none are live on
sixthdegree.app yet, so none of their query/page data can appear below,
and none are eligible for the URL Inspection check yet either. This run's
new post (how-to-brief-an-influencer) is committed onto that same open PR
rather than a new one. See the report for the founder-action callout.

| Target keyword | Impressions | Avg position | Change since 2026-09-07 |
|---|---|---|---|
| influencers in Toronto | 0 | — | no change |
| Toronto influencers | 0 | — | no change |
| find creators Toronto | 0 | — | no change |
| hire influencers Toronto | 0 | — | no change |
| influencer marketing Toronto | 0 | — | no change |
| UGC creators Toronto | 0 | — | no change |
| micro influencers Toronto | 0 | — | no change |
| creators near me | 0 | — | no change |
| influencers near me | 0 | — | no change |
| how to do influencer marketing | 0 | — | no change |
| how to do creator marketing | 0 | — | no change |
| influencer marketing for small business | 0 | — | no change |
| creator marketing | 0 | — | no change |

Still zero impressions on every standing target keyword, six straight
entries now. Query-dimension data site-wide is the same six rows as last
entry, values steady within normal window-shift noise: "sixth degree" (23
impressions, avg position 10.35, was 27/10.19), "sixthdegree" (1
impression, position 8, unchanged), "the sixth degree" (2 impressions,
position 41, unchanged), "ugc creator management" (1 impression, position
87, unchanged, still landing on `how-to-do-creator-marketing-ugc/`), "is 5
engagement rate good" (1 impression, position 71, unchanged) and "what is
bad engagement rate" (2 impressions, position 95, unchanged), both still
landing on `blog/engagement-rate-explained/`.

Page-level signal (`dimensions: ["page"]`, same window):

| Page | Impressions | Clicks | Avg position |
|---|---|---|---|
| app.sixthdegree.app/ | 36 | 1 | 12.39 |
| sixthdegree.app/ | 23 | 9 | 9.13 |
| blog/engagement-rate-explained/ | 18 | 0 | 79.17 |
| how-to-do-creator-marketing-ugc/ | 8 | 0 | 62.75 |
| seeding-vs-paid-influencer-marketing/ | 8 | 0 | 50.38 |
| blog/ (index) | 7 | 2 | 9.43 |
| how-to-do-influencer-marketing/ | 4 | 0 | 50.25 |
| www.sixthdegree.app/ | 3 | 1 | 19.33 |
| ad-rights-rider-ugc-usage-rights/ | 3 | 0 | 59.33 |
| brand-deals-1000-10000-followers-canada/ | 3 | 0 | 4.67 |
| find-micro-influencers-ugc-toronto/ | 3 | 0 | 6.33 |
| toronto-creator-rates/ | 2 | 0 | 31.5 |
| app.sixthdegree.app/privacy | 1 | 0 | 2 |

`influencers-in-toronto/` and `app.sixthdegree.app/ad-rights-rider` and
`/creator-agreement`, present in the last two entries at 1-2 impressions
each, dropped out of this window; not a trend at this volume, just
one-offs cycling in and out. `micro-vs-nano-creators/` remains absent from
the page table for a third straight entry, longer than any other post has
gone silent; still not calling this resolved, but there is nothing
actionable to do about it beyond what the content already does (it is
linked from three other posts and the pillar).

**Escalating further: `app.sixthdegree.app/` still has not been recrawled
since before its `noindex, follow` tag went live.** Third consecutive check
(2026-09-03, 2026-09-07, and this run) returns the identical
`lastCrawlTime: 2026-07-28T09:20:45Z` and `coverageState: "Submitted and
indexed"` for a URL whose live tag has said noindex for six-plus weeks now.
`sixthdegree.app/blog/` is also going stale on the same axis, unchanged at
`2026-08-04T22:55:55Z` for a third check running (over five weeks), though
lower urgency since it isn't actively winning branded-query share the way
the app root is. **Founder action, now overdue: a manual "Request Indexing"
or "Validate Fix" on `https://app.sixthdegree.app/` in Search Console.**
No code change applies; the live tag is already correct, Google simply
hasn't been back.

URL Inspection API status (required check, homepage / blog index / two most
recent *live* posts — engagement-rate-explained and seeding-vs-paid remain
the two most recent live posts; the three PR #21 posts plus this run's are
still unmerged, so none are inspectable):

| URL | Verdict | Coverage | Last crawl |
|---|---|---|---|
| sixthdegree.app/ | PASS | Submitted and indexed | 2026-08-29 |
| sixthdegree.app/blog/ | PASS | Submitted and indexed | 2026-08-04 |
| blog/engagement-rate-explained/ | PASS | Submitted and indexed | 2026-08-28 |
| blog/seeding-vs-paid-influencer-marketing/ | PASS | Submitted and indexed | 2026-08-25 |

All four green, unchanged from last entry.

Sitemap coverage: `sixthdegree.app/sitemap.xml` still 12 submitted / 0
indexed as of last download; `main`'s live sitemap is also still 12 URLs,
since PR #21's three posts plus this run's fourth are all waiting on the
same merge. No drift, just four posts' worth of sitemap growth queued
behind one review. `app.sixthdegree.app/sitemap.xml`: 4 submitted / 0
indexed, unchanged since the first entry.

Cannibalization / CTR analysis: still too thin for either (6 total
query-dimension rows). No new keyword gap surfaced; every long-tail query
with impressions lands on a topically relevant published post already.
Same standing CTR watch item as last entry: `blog/engagement-rate-explained/`
at 18 impressions and 0 clicks, position 79, which reads as a ranking
problem (too far down to be clickable) rather than a title/description
problem, since the current meta is already specific. No action taken this
run; revisit if it's still 0 clicks at real volume once ranking position
improves or four more weeks pass without improvement.

## 2026-09-14 (window: 2026-08-15 to 2026-09-11)

| Target keyword | Impressions | Avg position | Change since 2026-09-10 |
|---|---|---|---|
| influencers in Toronto | 0 | — | no change |
| Toronto influencers | 0 | — | no change |
| find creators Toronto | 0 | — | no change |
| hire influencers Toronto | 0 | — | no change |
| influencer marketing Toronto | 0 | — | no change |
| UGC creators Toronto | 0 | — | no change |
| micro influencers Toronto | 0 | — | no change |
| creators near me | 0 | — | no change |
| influencers near me | 0 | — | no change |
| how to do influencer marketing | 0 | — | no change |
| how to do creator marketing | 0 | — | no change |
| influencer marketing for small business | 0 | — | no change |
| creator marketing | 0 | — | no change |

Still zero impressions on every standing target keyword, seven straight
entries now. Query-dimension data site-wide is five rows this window (down
from six last entry): "sixth degree" (23 impressions, avg position 10.7,
was 23/10.35, essentially flat), "sixthdegree" (1 impression, position 8,
unchanged), "is 5 engagement rate good" (1 impression, position 71,
unchanged) and "what is bad engagement rate" (2 impressions, position 95,
unchanged), both still landing on `blog/engagement-rate-explained/". "the
sixth degree" and "ugc creator management," present last entry, dropped out
of this window (both were one- or two-off impressions, not a trend at this
volume).

Page-level signal (`dimensions: ["page"]`, same window):

| Page | Impressions | Clicks | Avg position |
|---|---|---|---|
| app.sixthdegree.app/ | 33 | 1 | 11.0 |
| sixthdegree.app/ | 28 | 10 | 8.86 |
| blog/engagement-rate-explained/ | 18 | 0 | 79.17 |
| how-to-do-creator-marketing-ugc/ | 8 | 0 | 62.75 |
| seeding-vs-paid-influencer-marketing/ | 8 | 0 | 50.38 |
| blog/ (index) | 4 | 1 | 5.5 |
| how-to-do-influencer-marketing/ | 4 | 0 | 49.25 |
| ad-rights-rider-ugc-usage-rights/ | 3 | 0 | 59.33 |
| brand-deals-1000-10000-followers-canada/ | 3 | 0 | 4.67 |
| find-micro-influencers-ugc-toronto/ | 3 | 0 | 6.33 |
| toronto-creator-rates/ | 2 | 0 | 31.5 |
| app.sixthdegree.app/privacy | 1 | 0 | 2 |

`www.sixthdegree.app/`, `influencers-in-toronto/`, and the two app legal
pages besides privacy, all present in at least one of the last two entries
at 1-3 impressions, dropped out of this window; one-offs cycling, not a
trend at this volume. `micro-vs-nano-creators/` remains absent from the
page table for a fifth straight entry; still nothing actionable beyond the
three existing internal links into it.

**Both standing indexing escalations from the last three entries are
resolved this run.** `app.sixthdegree.app/` (carrying `noindex, follow`)
finally recrawled: `lastCrawlTime` is now `2026-09-14T01:23:49Z` (was stuck
at `2026-07-28T09:20:45Z` for three straight checks), and `coverageState`
correctly reads `"Excluded by 'noindex' tag"` instead of the stale
`"Submitted and indexed"` verdict that had persisted for six-plus weeks
after the tag went live. `sixthdegree.app/blog/` also recrawled
(`2026-09-13T22:22:46Z`, was stuck at `2026-08-04T22:55:55Z` for three
checks). Both cleared on their own, same pattern as the `www` staleness
that resolved itself in August; no code or founder action was needed
either time. No new indexing problem found this run.

URL Inspection API status (required check, homepage / blog index / two most
recent live posts):

| URL | Verdict | Coverage | Last crawl |
|---|---|---|---|
| sixthdegree.app/ | PASS | Submitted and indexed | 2026-08-29 |
| sixthdegree.app/blog/ | PASS | Submitted and indexed | 2026-09-13 |
| blog/how-to-brief-an-influencer/ | PASS | Submitted and indexed | 2026-09-13 |
| blog/creator-marketing-kpis-what-to-track/ | PASS | Submitted and indexed | 2026-09-13 |

All four green. The two most recently published posts (2026-09-10 and
2026-09-07) are both now indexed; this is the first entry able to inspect
them, since PR #21 was still unmerged at the last two data-pulls.

Sitemap coverage: `sixthdegree.app/sitemap.xml` showed 16 submitted / 0
indexed as of last download (2026-09-13 12:40 UTC), matching the live
sitemap's 16 URLs exactly (14 posts + home + blog index) — no drift.
`app.sixthdegree.app/sitemap.xml`: 4 submitted / 0 indexed, unchanged since
the first entry. Per the standing note, treat URL Inspection as
authoritative over this "0 indexed" count; three of four inspected URLs
above are individually confirmed indexed despite it.

Cannibalization / CTR analysis: still too thin for either (5 total
query-dimension rows this window). No new keyword gap surfaced; the two
long-tail queries with impressions already land on a topically relevant
published post. This run's content PR (#22, landing repo) added a direct-
answer section to `engagement-rate-explained.md` addressing both of them by
name, since the page has now shown 0 clicks at position 71-95 on these
exact queries across four straight entries; see `docs/CONTENT-ROADMAP.md`
for the reasoning. `toronto-creator-rates/` held steady at position 31.5,
same as last entry; still far below its all-time-best 2.5, not calling it
resolved, nothing new to act on.

## 2026-09-17 (window: 2026-08-18 to 2026-09-14)

**PR #22 (`claude/seo-content-drafts`, opened 2026-09-14) was still open and
unmerged at data-pull time.** This run's new post commits onto the same
branch/PR rather than opening a competing one.

| Target keyword | Impressions | Avg position | Change since 2026-09-14 |
|---|---|---|---|
| influencers in Toronto | 0 | n/a | no change |
| Toronto influencers | 0 | n/a | no change |
| find creators Toronto | 0 | n/a | no change |
| hire influencers Toronto | 0 | n/a | no change |
| influencer marketing Toronto | 0 | n/a | no change |
| UGC creators Toronto | 0 | n/a | no change |
| micro influencers Toronto | 0 | n/a | no change |
| creators near me | 0 | n/a | no change |
| influencers near me | 0 | n/a | no change |
| how to do influencer marketing | 0 | n/a | no change |
| how to do creator marketing | 0 | n/a | no change |
| influencer marketing for small business | 0 | n/a | no change |
| creator marketing | 0 | n/a | no change |

Still zero impressions on every standing target keyword, eighth straight
entry. Query-dimension data site-wide is six rows this window (up one from
last entry's five): "sixth degree" (24 impressions, avg position 12.08, was
23/10.7, a small position drop, within normal window-shift noise at this
volume), "sixthdegree" (1 impression, position 8, unchanged), "6 degree" (1
impression, position 39, new this window, a one-off not seen before), "is 5
engagement rate good" (1 impression, position 71, unchanged) and "what is
bad engagement rate" (2 impressions, position 95, unchanged), both still
landing on `blog/engagement-rate-explained/`, and "ugc creator management"
(1 impression, position 87, back after dropping out last entry, still
landing on `how-to-do-creator-marketing-ugc/`).

Page-level signal (`dimensions: ["page"]`, same window):

| Page | Impressions | Clicks | Avg position |
|---|---|---|---|
| sixthdegree.app/ | 36 | 11 | 9.19 |
| app.sixthdegree.app/ | 32 | 1 | 12.06 |
| blog/engagement-rate-explained/ | 18 | 0 | 79.17 |
| sixthdegree.app/blog/ | 7 | 1 | 17.0 |
| how-to-do-creator-marketing-ugc/ | 8 | 0 | 62.75 |
| seeding-vs-paid-influencer-marketing/ | 8 | 0 | 50.38 |
| how-to-do-influencer-marketing/ | 4 | 0 | 49.25 |
| ad-rights-rider-ugc-usage-rights/ | 3 | 0 | 59.33 |
| brand-deals-1000-10000-followers-canada/ | 3 | 0 | 4.67 |
| find-micro-influencers-ugc-toronto/ | 3 | 0 | 6.33 |
| toronto-creator-rates/ | 2 | 0 | 31.5 |
| app.sixthdegree.app/privacy | 1 | 0 | 2.0 |

Twelve page rows, same count as last entry. `influencers-in-toronto/` and
`www.sixthdegree.app/`, each present in at least one recent entry at 1-3
impressions, dropped out of this window again; still reading as noise
cycling in and out at this volume, not a trend. `micro-vs-nano-creators/`
remains absent from the page table for a sixth straight entry; nothing new
to act on beyond the three existing internal links into it.
`sixthdegree.app/` picked up its best click count yet (11, up from 10 last
entry) at a slightly better position (9.19 vs 8.86); too small a sample to
call a trend at this traffic level, noted for continuity only.

URL Inspection API status (required check, homepage / blog index / two most
recent live posts):

| URL | Verdict | Coverage | Last crawl |
|---|---|---|---|
| sixthdegree.app/ | PASS | Submitted and indexed | 2026-09-17 |
| sixthdegree.app/blog/ | PASS | Submitted and indexed | 2026-09-13 |
| blog/how-to-brief-an-influencer/ | PASS | Submitted and indexed | 2026-09-13 |
| blog/creator-marketing-kpis-what-to-track/ | PASS | Submitted and indexed | 2026-09-13 |

All four green. The homepage recrawled again since last entry (2026-09-17
vs 2026-08-29); the other three are unchanged since the last check but were
already confirmed indexed, so no concern.

Sitemap coverage: `sixthdegree.app/sitemap.xml` showed 16 submitted / 0
indexed as of last download (2026-09-17, before this run's build), matching
the live sitemap's 16 URLs exactly (14 posts + home + blog index); this
run's new post and `seeding-vs-paid-influencer-marketing.md`'s `modified`
bump will grow it to 17 once merged. `app.sixthdegree.app/sitemap.xml`: 4
submitted / 0 indexed, unchanged since the first entry. Per the standing
note, treat URL Inspection as authoritative over this "0 indexed" count.

Cannibalization / CTR analysis: still too thin for either (6 total
query-dimension rows this window). No new keyword gap surfaced; every query
with impressions lands on a topically relevant published post, and the two
`engagement-rate-explained/` long-tail queries are already answered by
PR #22's unmerged direct-answer section, not something this run needed to
duplicate. `toronto-creator-rates/` held steady at position 31.5 for a third
straight entry now; still well below its all-time-best 2.5, still nothing
new to act on since it's already linked from three posts and the pillar.

## 2026-09-21 (window: 2026-08-21 to 2026-09-18)

**PR #22 (`claude/seo-content-drafts`, opened 2026-09-14) is still open and
unmerged, now three runs and a week later** (09-14, 09-17, this run all
landed on it). Flagged again as a founder action; see the report.

| Target keyword | Impressions | Avg position | Change since 2026-09-17 |
|---|---|---|---|
| influencers in Toronto | 0 | n/a | no change |
| Toronto influencers | 0 | n/a | no change |
| find creators Toronto | 0 | n/a | no change |
| hire influencers Toronto | 0 | n/a | no change |
| influencer marketing Toronto | 0 | n/a | no change |
| UGC creators Toronto | 0 | n/a | no change |
| micro influencers Toronto | 0 | n/a | no change |
| creators near me | 0 | n/a | no change |
| influencers near me | 0 | n/a | no change |
| how to do influencer marketing | 0 | n/a | no change |
| how to do creator marketing | 0 | n/a | no change |
| influencer marketing for small business | 0 | n/a | no change |
| creator marketing | 0 | n/a | no change |

Still zero impressions on every standing target keyword, ninth straight
entry. Query-dimension data site-wide is five rows this window (down one
from last entry's six): "sixth degree" (21 impressions, avg position 12.29,
was 24/12.08, a small drop, within normal window-shift noise at this
volume), "sixthdegree" (1 impression, position 8, unchanged), "6 degree" (1
impression, position 39, unchanged), "is 5 engagement rate good" (1
impression, position 71, unchanged) and "what is bad engagement rate" (2
impressions, position 95, unchanged), both still landing on
`blog/engagement-rate-explained/`. "ugc creator management" (1 impression,
position 87 last entry) dropped out of this window; consistent with the
in-and-out noise pattern already noted for low-volume rows, not a new
concern.

Page-level signal (`dimensions: ["page"]`, same window):

| Page | Impressions | Clicks | Avg position |
|---|---|---|---|
| sixthdegree.app/ | 41 | 13 | 8.71 |
| app.sixthdegree.app/ | 27 | 1 | 10.67 |
| blog/engagement-rate-explained/ | 18 | 0 | 79.17 |
| sixthdegree.app/blog/ | 8 | 1 | 16.0 |
| seeding-vs-paid-influencer-marketing/ | 8 | 0 | 50.38 |
| ad-rights-rider-ugc-usage-rights/ | 5 | 0 | 39.4 |
| how-to-do-creator-marketing-ugc/ | 5 | 0 | 49.2 |
| brand-deals-1000-10000-followers-canada/ | 3 | 0 | 4.67 |
| find-micro-influencers-ugc-toronto/ | 3 | 0 | 6.33 |
| how-to-brief-an-influencer/ | 2 | 0 | 5.0 |
| how-to-do-influencer-marketing/ | 2 | 0 | 5.5 |
| toronto-creator-rates/ | 2 | 0 | 31.5 |
| influencers-in-toronto/ | 1 | 0 | 11.0 |
| app.sixthdegree.app/privacy | 1 | 0 | 2.0 |

Fourteen page rows, up two from last entry's twelve. `influencers-in-toronto/`
cycled back in at 1 impression (consistent with the noise pattern already
noted); `how-to-brief-an-influencer/` shows up for the first time (2
impressions, position 5.0, a strong position for a page this new).
`micro-vs-nano-creators/` remains absent for a seventh straight entry;
nothing new to act on beyond its three existing internal links.
`sixthdegree.app/` continues an upward click trend for a third straight
entry (10, 11, 13) at a slightly better position each time (9.6, 9.19,
8.71); still a small sample, but consistent enough now to name as a trend
rather than pure noise. `ad-rights-rider-ugc-usage-rights/` moved from
position 59.33 to 39.4 on slightly more impressions (3 to 5); worth watching
next entry, no action yet at this volume. `how-to-do-influencer-marketing/`
shows a large position swing (49.25 to 5.5) on only 2 impressions; too small
a sample to trust, flagged for continuity rather than as a finding.

URL Inspection API status (required check, homepage / blog index / two most
recent live posts):

| URL | Verdict | Coverage | Last crawl |
|---|---|---|---|
| sixthdegree.app/ | PASS | Submitted and indexed | 2026-09-17 |
| sixthdegree.app/blog/ | PASS | Submitted and indexed | 2026-09-13 |
| blog/how-to-brief-an-influencer/ | PASS | Submitted and indexed | 2026-09-13 |
| blog/creator-marketing-kpis-what-to-track/ | PASS | Submitted and indexed | 2026-09-13 |

All four green, unchanged since last entry (checked the same two most
recent LIVE posts; `affiliate-vs-flat-fee-influencer-payment.md` isn't
inspected here since it isn't live on sixthdegree.app yet, still stuck in
unmerged PR #22).

Sitemap coverage: `sixthdegree.app/sitemap.xml` (live, fetched at audit
time) has 16 URLs (14 posts + home + blog index), matching the 14 posts
actually merged to main; parity confirmed. The local working tree (this
branch, unmerged) now builds 17 URLs (15 posts, including the still-unmerged
affiliate post, + home + blog index) after this run's pillar edit; that
count reaches prod once PR #22 merges.

Cannibalization / CTR analysis: still too thin for either (5 total
query-dimension rows this window). No new keyword gap surfaced; every query
with impressions lands on a topically relevant published post. Biggest CTR
watch item remains `engagement-rate-explained/` (18 impressions, position
79.17, 0 clicks): already addressed by PR #22's unmerged direct-answer
section, which is why this run didn't duplicate it; merging that PR is the
actual fix available, not further content work this run.

## 2026-09-24 (window: 2026-08-27 to 2026-09-23)

PR #22 merged 2026-09-21, four days before this run; the direct-answer
section it carried for `engagement-rate-explained/` is now live. Too soon
for a position change to show in this window's data (last crawl for that
page would need to refresh past the merge date first), so this run
watches it rather than reading anything into the still-flat 79.17.

| Target keyword | Impressions | Avg position | Change since 2026-09-21 |
|---|---|---|---|
| influencers in Toronto | 0 | n/a | no change |
| Toronto influencers | 0 | n/a | no change |
| find creators Toronto | 0 | n/a | no change |
| hire influencers Toronto | 0 | n/a | no change |
| influencer marketing Toronto | 0 | n/a | no change |
| UGC creators Toronto | 0 | n/a | no change |
| micro influencers Toronto | 0 | n/a | no change |
| creators near me | 0 | n/a | no change |
| influencers near me | 0 | n/a | no change |
| how to do influencer marketing | 0 | n/a | no change |
| how to do creator marketing | 0 | n/a | no change |
| influencer marketing for small business | 0 | n/a | no change |
| creator marketing | 0 | n/a | no change |

Still zero impressions on every standing target keyword, tenth straight
entry. Query-dimension data site-wide is five rows this window (same count
as last entry): "sixth degree" (17 impressions, avg position 12.35, down
from 21/12.29, within normal window-shift noise at this volume), "6 degree"
(1 impression, position 39, unchanged), "6th degree" (2 impressions,
position 34.5, a new variant this window; "sixthdegree" as one word, which
carried 1 impression last entry, dropped out), "is 5 engagement rate good"
(1 impression, position 71, unchanged) and "what is bad engagement rate" (2
impressions, position 95, unchanged), both still landing on
`blog/engagement-rate-explained/`.

Page-level signal (`dimensions: ["page"]`, same window):

| Page | Impressions | Clicks | Avg position |
|---|---|---|---|
| sixthdegree.app/ | 43 | 12 | 10.21 |
| app.sixthdegree.app/ | 13 | 0 | 14.69 |
| blog/engagement-rate-explained/ | 18 | 0 | 79.17 |
| sixthdegree.app/blog/ | 7 | 1 | 17.0 |
| seeding-vs-paid-influencer-marketing/ | 7 | 0 | 46.57 |
| how-to-brief-an-influencer/ | 2 | 0 | 5.0 |
| ad-rights-rider-ugc-usage-rights/ | 2 | 0 | 9.5 |
| brand-deals-1000-10000-followers-canada/ | 2 | 0 | 3.5 |
| find-micro-influencers-ugc-toronto/ | 2 | 0 | 8.0 |
| toronto-creator-rates/ | 2 | 0 | 31.5 |
| how-to-do-creator-marketing-ugc/ | 1 | 0 | 73.0 |
| how-to-do-influencer-marketing/ | 1 | 0 | 4.0 |
| influencers-in-toronto/ | 1 | 0 | 11.0 |

Thirteen page rows, down one from last entry's fourteen.
`app.sixthdegree.app/privacy` (1 impression last entry) dropped out,
consistent with the in-and-out noise pattern at this volume. `sixthdegree.app/`
picked up its best impression count yet (43, up from 41) but clicks and
position both eased slightly (12 vs 13 clicks, 10.21 vs 8.71); still too
small a sample to call a reversal of the three-entry upward trend noted
last time. `app.sixthdegree.app/` dropped sharply (27 to 13 impressions, 1
to 0 clicks); no site change explains it and nothing else moved with it, so
it reads as noise at this volume rather than a signal, flagged for
continuity. `ad-rights-rider-ugc-usage-rights/` swung back toward its
earlier position (39.4 to 9.5 on fewer impressions, 5 to 2); same
too-small-a-sample caveat as `how-to-do-influencer-marketing/`'s swing the
other direction last entry (5.5 to 4.0 here, still 1-2 impressions).
`toronto-creator-rates/` held steady at position 31.5 for a fourth straight
entry. `how-to-do-creator-marketing-ugc/` dropped from 5 to 1 impression
and its position eased from 49.2 to 73.0; nothing to act on yet.
`engagement-rate-explained/` is unchanged at 18 impressions and position
79.17, exactly flat; see the merge-timing note above for why that's
expected this entry.
`measure-influencer-campaign-without-fake-attribution/`,
`creator-marketing-kpis-what-to-track/`, and
`influencer-marketing-agency-vs-marketplace-toronto/` remain absent from
the page table; `micro-vs-nano-creators/` remains absent for an eighth
straight entry. Nothing new to act on for any of them beyond their existing
internal links.

URL Inspection API status (required check, homepage / blog index / two most
recent live posts):

| URL | Verdict | Coverage | Last crawl |
|---|---|---|---|
| sixthdegree.app/ | PASS | Submitted and indexed | 2026-09-17 |
| sixthdegree.app/blog/ | PASS | Submitted and indexed | 2026-09-13 |
| blog/affiliate-vs-flat-fee-influencer-payment/ | PASS | Submitted and indexed | 2026-09-22 |
| blog/how-to-brief-an-influencer/ | PASS | Submitted and indexed | 2026-09-13 |

All four green. The two-most-recent-posts pair rolled forward this entry
(`affiliate-vs-flat-fee-influencer-payment/` published 2026-09-17 is now
more recent than `creator-marketing-kpis-what-to-track/`, which drops out
of the required pair); it already shows a real crawl five days after
merge, one day before this run's own new post published, so the next
entry's pair becomes this run's `paying-influencers-canada-contracts-tax-basics/`
and `affiliate-vs-flat-fee-influencer-payment/`.

Sitemap coverage: `sixthdegree.app/sitemap.xml` (live, fetched at audit
time, before this run's build) has 17 URLs (15 posts + home + blog index),
matching the 15 posts merged to main via PR #22; parity confirmed. This
run's build adds the new post and the two reciprocal-link edits, bringing
the local working tree to 18 URLs (16 posts + home + blog index); that
count reaches prod once this run's PR merges.

Cannibalization / CTR analysis: still too thin for either (5 total
query-dimension rows this window). No new keyword gap surfaced; every query
with impressions lands on a topically relevant published post.
`engagement-rate-explained/` remains the biggest CTR watch item (18
impressions, position 79.17, 0 clicks) and is the one page where the fix is
already shipped and merged; next entry is the first one that can actually
show whether the direct-answer section moved its position. No other page
crossed the volume needed to propose a title/description change this
window.

## 2026-09-28 (window: 2026-08-29 to 2026-09-25)

| Target keyword | Impressions | Avg position | Change since 2026-09-24 |
|---|---|---|---|
| influencers in Toronto | 0 | n/a | no change |
| Toronto influencers | 0 | n/a | no change |
| find creators Toronto | 0 | n/a | no change |
| hire influencers Toronto | 0 | n/a | no change |
| influencer marketing Toronto | 0 | n/a | no change |
| UGC creators Toronto | 0 | n/a | no change |
| micro influencers Toronto | 0 | n/a | no change |
| creators near me | 0 | n/a | no change |
| influencers near me | 0 | n/a | no change |
| how to do influencer marketing | 0 | n/a | no change |
| how to do creator marketing | 0 | n/a | no change |
| influencer marketing for small business | 0 | n/a | no change |
| creator marketing | 0 | n/a | no change |

Still zero impressions on every standing target keyword, eleventh straight
entry. Query-dimension data site-wide is seven rows this window, up from
five last entry: "sixth degree" (18 impressions, avg position 10.8, up from
17/12.35), "6 degree" (1 impression, position 39, unchanged), "6th degree"
(2 impressions, position 34.5, unchanged), "is 5 engagement rate good" (1
impression, position 71, unchanged), "what is bad engagement rate" (2
impressions, position 95, unchanged, still landing on
`blog/engagement-rate-explained/`), and two new this window: "toronto
influencer agency" (2 impressions, position 18) and "ugc agency toronto" (1
impression, position 18), both landing on
`influencer-marketing-agency-vs-marketplace-toronto/` (see below), which is
showing up in the page table for the first time since it published almost a
month ago.

Page-level signal (`dimensions: ["page"]`, same window):

| Page | Impressions | Clicks | Avg position |
|---|---|---|---|
| sixthdegree.app/ | 46 | 11 | 9.9 |
| app.sixthdegree.app/ | 11 | 0 | 12.6 |
| blog/engagement-rate-explained/ | 18 | 0 | 79.2 |
| sixthdegree.app/blog/ | 8 | 1 | 17.1 |
| ad-rights-rider-ugc-usage-rights/ | 4 | 0 | 8.0 |
| influencers-in-toronto/ | 3 | 0 | 10.0 |
| brand-deals-1000-10000-followers-canada/ | 2 | 0 | 3.5 |
| influencer-marketing-agency-vs-marketplace-toronto/ | 2 | 0 | 18.0 |
| how-to-brief-an-influencer/ | 2 | 0 | 5.0 |
| seeding-vs-paid-influencer-marketing/ | 2 | 0 | 6.0 |
| toronto-creator-rates/ | 2 | 0 | 31.5 |
| find-micro-influencers-ugc-toronto/ | 1 | 0 | 8.0 |
| how-to-do-influencer-marketing/ | 1 | 0 | 4.0 |

Thirteen page rows again, same count as last entry but different
composition: `influencer-marketing-agency-vs-marketplace-toronto/` enters
the table for the first time (2 impressions, position 18, matching the two
new queries above); `how-to-do-creator-marketing-ugc/` (1 impression last
entry) drops out, consistent with the in-and-out noise pattern at this
volume. `sixthdegree.app/` picked up its best impression count yet again
(46, up from 43) with clicks essentially flat (11 vs 12) and position
improved (9.9 vs 10.21); still too small a sample to call a firm trend but
now four straight entries moving the same direction. `app.sixthdegree.app/`
eased further (13 to 11 impressions); no site change explains it, same
noise caveat as last entry. `ad-rights-rider-ugc-usage-rights/` held its
recent swing (9.5 to 8.0 on roughly the same volume). `toronto-creator-rates/`
is now flat at position 31.5 for a fifth straight entry; no new query data
points to a specific content gap the way the engagement-rate page's direct
questions did, so this remains a watch item rather than an action.
`seeding-vs-paid-influencer-marketing/` swung from position 46.57 to 6.0,
its best position on record, though impressions dropped from 7 to 2 in the
same window; a real improvement is plausible but the sample is too small
this entry to call it one over noise, watch next entry.
`engagement-rate-explained/` is unchanged for a third straight entry (18
impressions, position 79.2, 0 clicks); the 2026-09-21 direct-answer fix
still hasn't shown any movement, which continues to read as the
already-diagnosed ranking-age/backlink problem rather than a title or
content issue, so no further copy change is proposed this entry.
`measure-influencer-campaign-without-fake-attribution/`,
`creator-marketing-kpis-what-to-track/`, `how-to-do-creator-marketing-ugc/`,
`paying-influencers-canada-contracts-tax-basics/`, and
`affiliate-vs-flat-fee-influencer-payment/` are all absent from the page
table this entry (the last two are simply too new to have accumulated
volume yet); `micro-vs-nano-creators/` remains absent for a tenth straight
entry.

URL Inspection API status (required check, homepage / blog index / two most
recent live posts):

| URL | Verdict | Coverage | Last crawl |
|---|---|---|---|
| sixthdegree.app/ | PASS | Submitted and indexed | 2026-09-17 |
| sixthdegree.app/blog/ | PASS | Submitted and indexed | 2026-09-13 |
| blog/paying-influencers-canada-contracts-tax-basics/ | PASS | Submitted and indexed | 2026-09-27 |
| blog/affiliate-vs-flat-fee-influencer-payment/ | PASS | Submitted and indexed | 2026-09-22 |

All four green, including a fresh crawl on the newest post three days after
it published. This entry's pair rolls forward once this run's new post
(`brand-deal-scam-red-flags/`) merges: the next entry's required pair
becomes `brand-deal-scam-red-flags/` and
`paying-influencers-canada-contracts-tax-basics/`.

Sitemap coverage: `sixthdegree.app/sitemap.xml` (live, fetched at audit
time, before this run's build) has 18 URLs (16 posts + home + blog index),
matching the 16 posts merged to main via PR #23; parity confirmed (GSC's
own `sitemaps.list` also reports 18 submitted for this sitemap, same day).
This run's build adds the new post and the one reciprocal-link edit,
bringing the local working tree to 19 URLs (17 posts + home + blog index);
that count reaches prod once this run's PR merges.
`app.sixthdegree.app/sitemap.xml` still lists exactly its 4 legal pages, as
expected.

Cannibalization / CTR analysis: still thin (7 total query-dimension rows
this window, up from 5). No new keyword gap surfaced: the two new
near-target queries above both land on a topically relevant already-published
page. `engagement-rate-explained/` remains the biggest CTR watch item (18
impressions, position 79.2, 0 clicks), unchanged for a third straight entry
since the fix merged; see above for why no further action is proposed. No
other page crossed the volume needed to propose a title/description change
this window.

This run's audit (redirects, canonicals, JSON-LD, sitemap-vs-routes parity,
robots.txt, llms.txt, PRE-LAUNCH-state CTA/sign-in-link check, internal link
health on the two newest posts) found no drift; no safe-fixes PR was opened
this run.

## 2026-10-08 (window: 2026-09-09 to 2026-10-06)

Thin window again. Query rows: "sixth degree" 20 impressions / 4 clicks /
position 8.4 (brand); "toronto influencer agency" 2 / 0 / 18;
"ugc agency toronto" 1 / 0 / 18; "6th degree" 2 / 0 / 34.5; two other
brand-name variants and one unrelated foreign-language query. None of the
standing (a), (b), (c) target phrases has impressions yet; all rows stay at
zero and visible.

Page rows (impressions / clicks / position): `/` 57 / 11 / 7.1;
`/blog/` 8 / 0 / 17.2; `ad-rights-rider-ugc-usage-rights/` 6 / 0 / 8.5;
`paying-influencers-canada-contracts-tax-basics/` 5 / 1 / 7.6;
`influencers-in-toronto/` 4 / 0 / 13.8; `affiliate-vs-flat-fee-influencer-payment/`
2 / 0 / 9; `how-to-brief-an-influencer/` 2 / 0 / 5;
`seeding-vs-paid-influencer-marketing/` 2 / 0 / 8.5;
`influencer-marketing-agency-vs-marketplace-toronto/` 2 / 0 / 18;
`how-to-do-influencer-marketing/` 1 / 0 / 4; `find-micro-influencers-ugc-toronto/`
1 / 0 / 7; `app.sixthdegree.app/` 5 / 0 / 13.6.

URL Inspection: `/` PASS (crawled 2026-10-05), `/blog/` PASS (2026-09-13),
`paying-influencers-canada-contracts-tax-basics/` PASS (2026-09-27),
`affiliate-vs-flat-fee-influencer-payment/` PASS (2026-09-22). All indexed,
apex canonical.

Audit: 200s on all fetched URLs; www 308s to apex; app `/blog/*` 308s to the
apex blog; live sitemap has 18 URLs matching the posts on main; homepage JSON-LD
parses. Drift: the founder-merged landing restructure (PR #25, 2026-10-05)
put `app.sixthdegree.app/login` links back on the homepage, which the
pre-launch state had removed. Not reverted (founder's own change); flagged.
`brand-deal-scam-red-flags` (PR #24) still unmerged.

Content decision: no new post this run. Impressions are too sparse to pick a
GSC-driven topic, and PR #24 has sat unmerged for 10 days; stacking more
unmerged posts adds nothing.

## 2026-10-12 (window: 2026-09-14 to 2026-10-10)

Still thin. Queries: "sixth degree" 23 impressions / 7 clicks / position 6
(brand); "toronto influencer agency" 2 / 0 / 18; "ugc agency toronto" 1 / 0 / 18;
"6th degree" 2 / 0 / 34.5; two other brand-name variants and one unrelated
foreign-language query. No (a), (b) or (c) target phrase has impressions;
rows stay at zero and visible.

Pages (impressions / clicks / position): `/` 62 / 16 / 6.8; `/blog/` 9 / 0 / 15.6;
`paying-influencers-canada-contracts-tax-basics/` 6 / 1 / 8.7;
`ad-rights-rider-ugc-usage-rights/` 6 / 0 / 8.5; `influencers-in-toronto/` 4 / 0 / 13.8;
`seeding-vs-paid-influencer-marketing/` 4 / 0 / 8.5; two each for affiliate,
brief and agency-vs-marketplace; one for find-micro-influencers.

URL Inspection: `/` and `/blog/` PASS, apex canonical. Both newest posts
(paying-influencers, affiliate) PASS (see run report).

Audit: 200s on all fetched URLs; www and app `/blog/*` 308 correctly; live
sitemap 18 URLs, parity with main; JSON-LD parses everywhere. Drift unchanged:
homepage still carries `app.sixthdegree.app/login` links (founder's PR #25).
`brand-deal-scam-red-flags` (PR #24) still unmerged.

Content decision: no new post. Too little query data to pick a GSC-driven
topic, and an unmerged post is still waiting.

## 2026-10-15 (window: 2026-09-16 to 2026-10-13)

Unchanged from 10-12. Queries: "sixth degree" 23 impressions / 7 clicks /
position 6 (brand); "toronto influencer agency" 2 / 0 / 18; "ugc agency toronto"
1 / 0 / 18; "6th degree" 2 / 0 / 34.5; two unrelated variants. No (a), (b) or (c)
target phrase has impressions; rows stay at zero and visible.

Pages (impressions / clicks / position): `/` 60 / 16 / 6.2; `/blog/` 9 / 0 / 7.7;
`paying-influencers-canada-contracts-tax-basics/` 8 / 1 / 8.1;
`ad-rights-rider-ugc-usage-rights/` 6 / 0 / 8.5; `influencers-in-toronto/` 4 / 0 / 13.8;
`seeding-vs-paid-influencer-marketing/` 4 / 0 / 8.5; others 1 to 2.

URL Inspection: `/`, `/blog/`, paying-influencers, affiliate-vs-flat-fee all PASS,
apex canonical. Audit: all fetched URLs 200; www 308s to apex; app `/blog/*` 308s
to the apex blog; sitemap 18 URLs; homepage JSON-LD parses. Drift unchanged:
homepage carries 6 `app.sixthdegree.app/login` links (founder PR #25); /blog/ has none.
PR #24 still open.

Content decision: no new post (too little query data; PR #24 unmerged 17 days).

## 2026-10-19 (window: 2026-09-20 to 2026-10-17)

Unchanged in kind. Queries: "sixth degree" 25 impressions / 7 clicks / position 5.6
(brand); "toronto influencer agency" 2 / 0 / 18; "ugc agency toronto" 1 / 0 / 18;
"degree 6" 1 / 0 / 4; one unrelated foreign-language query. No (a), (b) or (c)
target phrase has impressions; rows stay at zero and visible.

Pages (impressions / clicks / position): `/` 64 / 15 / 5.2; `/blog/` 9 / 0 / 6.8;
`paying-influencers-canada-contracts-tax-basics/` 10 / 1 / 7.3;
`ad-rights-rider-ugc-usage-rights/` 5 / 0 / 7.8; `influencers-in-toronto/` 5 / 0 / 17.4;
`seeding-vs-paid-influencer-marketing/` 4 / 0 / 8.5; others 1 to 3.
`app.sixthdegree.app/terms` 5 impressions (app legal pages are indexed, fine).

URL Inspection: `/`, `/blog/`, influencers-in-toronto, how-to-brief-an-influencer all
PASS, apex canonical. Audit: all fetched URLs 200; www 308s to apex (home, /blog/,
a post); app `/blog/<slug>/` 308s (via /blog/<slug>) to the apex blog; sitemap 18
URLs, parity with blog dirs; all JSON-LD parses; one canonical per page. Drift
unchanged: live homepage carries 6 `app.sixthdegree.app/login` links (founder PR #25).
PR #24 still open (21 days).

Content decision: no new post. Pillars and named spokes all exist; no query gap.

## 2026-11-12 (window: 2026-10-13 to 2026-11-10)

First run since 10-19 (three-week gap). Queries: "sixth degree" 20 impressions /
1 click / position 7.5 (brand; was 25 / 7 / 5.6); "6th degree" 3 / 1 / 13.7;
"6 degree" 2 / 0 / 5; "influencer programs canada" 1 / 0 / 95 (first non-brand
Canada query, on `/blog/`); other brand variants. "toronto influencer agency"
and "ugc agency toronto" dropped out of the window. No (a), (b) or (c) target
phrase has impressions; rows stay at zero and visible.

Pages (impressions / clicks / position): `/` 71 / 10 / 7.2; `/blog/` 16 / 1 / 11.6;
`influencers-in-toronto/` 10 / 0 / 10.9; `paying-influencers-canada-contracts-tax-basics/`
7 / 0 / 6.9; `micro-vs-nano-creators/` 5 / 0 / 8.6; `ad-rights-rider-ugc-usage-rights/`
4 / 0 / 7.8; `toronto-creator-rates/` 4 / 0 / 6.8; `engagement-rate-explained/` 3 / 0 / 7;
`find-micro-influencers-ugc-toronto/` 1 / 1 / 8; homepage `#fragment` URLs now
show up separately (new landing nav, PR #27). App: `/terms` 9, `/privacy` 4,
`/creator-agreement` 3, `/ad-rights-rider` 3, `/login` 2.

Brand CTR fell: homepage clicks 15 to 10 and "sixth degree" clicks 7 to 1 since
the redesign. The live meta description is 180 characters (cut off in results);
a 155-character rewrite is proposed on `claude/seo-weekly-landing`.

URL Inspection: `/` PASS (crawled 2026-10-28), `/blog/` PASS (2026-10-11),
paying-influencers PASS (2026-09-27), affiliate-vs-flat-fee PASS (2026-09-22).
All indexed, apex canonical.

Audit: all fetched URLs 200; www 308s to apex (home, /blog/, a post); app
`/blog` and `/blog/<slug>/` 308 to the apex blog; live sitemap 18 URLs, equal to
main; every page has exactly one self canonical and all JSON-LD parses. App
robots/sitemap match `app/sitemap.ts` (4 legal pages). Drift unchanged: live
homepage carries 6 `app.sixthdegree.app/login` links (founder's PR #25/#27).
PR #24 still open (45 days); main merged into it this run (sitemap conflict
resolved by regenerating).

Content decision: expanded the Toronto pillar (highest-impression post, sitting
at position 10.9 with no clicks): new Toronto-specific section, a hiring-steps
section linking the six newer spokes it never linked, a sharper title and
description. Swept "opening Fall 2026" out of every post (it goes false in
five weeks) for "onboarding our first campaigns by invite", matching the
homepage FAQ.

## 2026-11-16 (window: 2026-10-17 to 2026-11-14)

Totals: 89 impressions, 11 clicks, average position 8.3. Queries: "sixth degree"
22 / 1 / 7.3 (was 20 / 1 / 7.5); "6th degree" 3 / 1 / 13.7; "6 degree" 2 / 0 / 5;
"influencer programs canada" 1 / 0 / 95 on `/blog/` (second entry in a row,
and now the subject of a new post); other brand variants. No (a), (b) or (c)
target phrase has impressions; rows stay at zero and visible.

Pages (impressions / clicks / position): `/` 71 / 9 / 7.2; `/blog/` 15 / 1 / 12.4;
`influencers-in-toronto/` 8 / 0 / 8.2 (was 10.9: first movement since the
11-12 expansion, which is still unmerged in PR #24, so this is not from that);
`paying-influencers-canada-contracts-tax-basics/` 5 / 0 / 9;
`ad-rights-rider-ugc-usage-rights/` 4 / 0 / 7.2; `micro-vs-nano-creators/` 4 / 0 / 10;
`toronto-creator-rates/` 4 / 0 / 6.8; `engagement-rate-explained/` 3 / 0 / 7;
`find-micro-influencers-ugc-toronto/` 1 / 1 / 8; `measure-influencer-campaign...` 1 / 0 / 8;
`seeding-vs-paid...` 1 / 0 / 1. App: `/terms` 6, legal pages 3 each, `/login` 2.

URL Inspection: `/` PASS (crawled 2026-11-16), `/blog/` PASS (2026-10-11),
paying-influencers PASS (2026-09-27), affiliate-vs-flat-fee PASS (2026-09-22).
All indexed, Google and user canonical both the apex URL.

Audit: every fetched URL 200; www 308s to apex (home, /blog/, a post); app
`/blog` and `/blog/<slug>/` 308 to the apex blog (the slashed form takes two
hops: app strips the slash, then redirects); live sitemap 18 URLs, equal to
main; every live page has exactly one self canonical and all JSON-LD parses.
App robots/sitemap unchanged (4 legal pages). Drift unchanged: live homepage
meta description 180 characters (fix in PR #28, unmerged) and 6
`app.sixthdegree.app/login` links on the homepage (founder's redesign).

Content decision: new spoke `influencer-ambassador-program-canada` (target
"influencer program canada"), the only non-brand query with impressions two
runs running and a topic no post covered: moving from one-off posts to an
ongoing program. Reciprocal links added from both brand pillars.

## 2026-11-19 (window: 2026-10-21 to 2026-11-17)

Totals: 83 impressions, 7 clicks, average position 8.6 (was 89 / 11 / 8.3).
Queries: "sixth degree" 21 / 0 / 7.4 (was 22 / 1 / 7.3); "6th degree" 4 / 1 / 15.2;
"6 degree" 2 / 0 / 5; "influencer programs canada" 1 / 0 / 95 (third window running);
other brand variants. No (a), (b) or (c) target phrase has impressions; rows stay
at zero and visible.

Pages (impressions / clicks / position): `/` 66 / 6 / 7.6; `/blog/` 15 / 0 / 11.5;
`influencers-in-toronto/` 9 / 0 / 7.8 (was 8.2, 10.9 before that); `ad-rights-rider-ugc-usage-rights/`
6 / 0 / 7.7; `engagement-rate-explained/` 6 / 0 / 6.5; `micro-vs-nano-creators/` 6 / 0 / 9.5;
`seeding-vs-paid...` 5 / 0 / 6.4; `paying-influencers...` 4 / 0 / 8.8; `toronto-creator-rates/`
4 / 0 / 6.8; `find-micro-influencers-ugc-toronto/` 1 / 1 / 8. Homepage `#faq`, `#how`,
`#who` 2 each. App: `/terms` 8, `/privacy`, `/creator-agreement`, `/ad-rights-rider` 6 each, `/login` 2.
"sixth degree" got zero clicks at position 7.4: the 180-character homepage
description (PR #28) is still live.

URL Inspection: `/` PASS (crawled 2026-11-16), `/blog/` PASS (2026-11-18),
paying-influencers PASS (2026-09-27), affiliate-vs-flat-fee PASS (2026-09-22).
All indexed, Google and user canonical the apex. (The three newer posts are
still unmerged in PR #24, so they are not live and cannot be inspected.)

Audit: every fetched URL 200; www 308s to apex (home, /blog/, a post); app `/blog`
and `/blog/<slug>` 308 to the apex blog (slashed form two hops); live sitemap 18
URLs, equal to main; every live page one self canonical, all JSON-LD parses. App
robots/sitemap unchanged. Drift unchanged: homepage description 180 characters and
6 `app.sixthdegree.app/login` links on the homepage.

Content decision: new spoke `toronto-food-influencers-restaurants` (target
"toronto food influencers"). Food is the biggest Toronto creator category and
restaurants are the most common small local buyer; no post covered the
restaurant-specific parts (hosted meal vs fee, running the visit, tracking covers
with no checkout link). Toronto pillar and find-creators post link to it.

## 2026-11-23 (window: 2026-10-25 to 2026-11-21)

Totals: 85 impressions, 10 clicks, average position 7.5 (was 83 / 7 / 8.6).
Queries: "sixth degree" 20 / 0 / 7.5 (was 21 / 0 / 7.4); "6th degree" 4 / 1 / 15.2;
"6 degree" 2 / 0 / 5; **"how to start influencer marketing" 2 / 0 / 1 on
`how-to-do-influencer-marketing/`** (new: the first educational, bucket (c)
adjacent query to show at all); other brand variants. "influencer programs
canada" dropped out after three windows. No exact (a), (b) or (c) target
phrase has impressions; rows stay at zero and visible.

Pages (impressions / clicks / position): `/` 62 / 10 / 7.3; `/blog/` 8 / 0 / 5.4
(was 15 / 0 / 11.5); `ad-rights-rider-ugc-usage-rights/` 7 / 0 / 7.9;
`paying-influencers...` 7 / 0 / 9.1; `seeding-vs-paid...` 6 / 0 / 5.5;
`influencers-in-toronto/` 4 / 0 / 8 (was 9 / 0 / 7.8); `how-to-do-influencer-marketing/`
3 / 0 / 13.3 (back in the table); `engagement-rate-explained/` 3 / 0 / 6;
`micro-vs-nano-creators/` 3 / 0 / 9; `toronto-creator-rates/` 1 / 0 / 9;
`measure-influencer-campaign...` 1 / 0 / 8. Homepage `#faq`, `#how`, `#who` 2 each.
App: `/terms` 5, `/privacy`, `/creator-agreement`, `/ad-rights-rider` 3 each, `/login` 2.
Five of the ten clicks came on one day (2026-11-21), all on the homepage and
none attributed to a visible query. "sixth degree" itself got zero clicks for
a second window; the 180-character homepage description (PR #28) is still live.

URL Inspection: `/` PASS (crawled 2026-11-16), `/blog/` PASS (2026-11-18),
paying-influencers PASS (2026-09-27), affiliate-vs-flat-fee PASS (2026-09-22).
All indexed, Google and user canonical the apex. The three newer posts are
unmerged in PR #24 and cannot be inspected.

Audit: every fetched URL 200; www 308s to apex (home, /blog/, a post); app `/blog`
and `/blog/<slug>` 308 to the apex blog (slashed form two hops); live sitemap 18
URLs, equal to main; every live page one self canonical, all JSON-LD parses. App
robots/sitemap unchanged (4 legal pages). Drift unchanged: homepage description
180 characters and 6 `app.sixthdegree.app/login` links on the homepage.

Content decision: expanded pillar 2 instead of a new post. The one new query is
"how to start influencer marketing", it already lands on the pillar, and the
pillar had no starting sequence (it is a decision guide that links out). Added
"How to start influencer marketing: a first campaign in four weeks" and put
"how to start" in the description. A separate "how to start" post would have
competed with the pillar for the same query.

## 2026-11-26 (window: 2026-10-27 to 2026-11-24)

Totals: 89 impressions, 11 clicks, average position 6.8 (was 85 / 10 / 7.5).
Queries: "sixth degree" 19 / 0 / 7.2 (was 20 / 0 / 7.5); "6th degree" 4 / 1 / 15.3;
**"how to start influencer marketing" 3 / 0 / 2.7** on `how-to-do-influencer-marketing/`
(was 2 / 0 / 1; second window running); "how to become an influencer marketer"
1 / 0 / 15 on the same page (new, career intent, not ours to chase); "6 degree"
2 / 0 / 5; other brand variants. No exact (a), (b) or (c) target phrase has
impressions; rows stay at zero and visible.

Pages (impressions / clicks / position): `/` 61 / 11 / 6.1 (was 62 / 10 / 7.3);
`ad-rights-rider-ugc-usage-rights/` 9 / 0 / 8.3 (was 7 / 0 / 7.9; now the
top blog page by impressions, three windows of growth: 6, 7, 9); `/blog/` 8 / 0 / 5;
`paying-influencers...` 7 / 0 / 9.1; `seeding-vs-paid...` 7 / 0 / 4.9;
`how-to-do-influencer-marketing/` 5 / 0 / 12.2 (was 3); `influencers-in-toronto/`
4 / 0 / 8; `engagement-rate-explained/` 3 / 0 / 6; `micro-vs-nano-creators/` 3 / 0 / 9;
`toronto-creator-rates/` 1 / 0 / 9; `measure-influencer-campaign...` 1 / 0 / 8.
Homepage `#faq`, `#how`, `#who` 1 each. App: `/terms` 5, `/privacy`,
`/creator-agreement`, `/ad-rights-rider` 3 each, `/login` 1. "sixth degree" got
zero clicks for a third window; the 180-character homepage description (PR #28)
is still live. No cannibalization: every non-brand query lands on one page.

URL Inspection: `/` PASS (crawled 2026-11-16), `/blog/` PASS (2026-11-18),
paying-influencers PASS (2026-09-27), affiliate-vs-flat-fee PASS (2026-09-22).
All indexed, Google and user canonical the apex. The two older posts have not
been recrawled in two months. The three newer posts are unmerged in PR #24 and
cannot be inspected.

Audit: every fetched URL 200; www 308s to apex (home, /blog/, a post); app `/blog`
and `/blog/<slug>` 308 to the apex blog (slashed form two hops); live sitemap 18
URLs, equal to main; every live page one self canonical, all JSON-LD parses.
Drift unchanged on the landing site: homepage description 180 characters (fix
waiting in PR #28) and 6 `app.sixthdegree.app/login` links on the homepage (from
the 2026-10-19 redesign; left alone, founder call). New drift found in the app:
`app/sitemap.ts` lastmod dates were older than the four legal pages' own "Last
updated" lines (the rider said 2026-07-08, the page says 2026-09-20). Fixed on
the app repo's `claude/seo-weekly-review` branch.

Content decision: expanded `ad-rights-rider-ugc-usage-rights.md` instead of a new
post. It is the top blog page by impressions with zero clicks, and it described
the 1.0 rider: nothing on the start rule or extensions that 1.1 added in
September. Added three sections (brand ads versus partnership ads, when the
window starts and stops with a dated example, pricing extensions with a worked
example), cut the "questions worth asking" section they replace, and led the
title with "influencer usage rights", the phrase people search, keeping "ad
rights rider" in it. PR #24 still holds three unpublished posts, so a fourth
unpublished post would have added nothing live.

## 2026-11-30 (window: 2026-10-30 to 2026-11-27)

Totals: 107 impressions, 9 clicks, average position 7.8 (was 89 / 11 / 6.8).
First window over 100 impressions; the gain is blog pages, not the homepage.
Queries: "sixth degree" 21 / 0 / 7.3 (was 19 / 0 / 7.2); **"how to start
influencer marketing" 6 / 0 / 2.5** on `how-to-do-influencer-marketing/` (was
3 / 0 / 2.7; third window running: 2, 3, 6); "influencer marketing tips for
college students" 1 / 0 / 1 on the same page (new, not ours to chase); "how to
become an influencer marketer" 1 / 0 / 15; "6th degree" 4 / 0 / 18.8;
"6 degree" 4 / 0 / 17.5; other brand variants. No exact (a), (b) or (c) target
phrase has impressions; rows stay at zero and visible.

Pages (impressions / clicks / position): `/` 69 / 9 / 7.5 (was 61 / 11 / 6.1);
`ad-rights-rider-ugc-usage-rights/` 14 / 0 / 8.6 (was 9; four windows of
growth: 6, 7, 9, 14, still no visible query); `how-to-do-influencer-marketing/`
11 / 0 / 9.8 (was 5); `/blog/` 6 / 0 / 3.7; `paying-influencers...` 6 / 0 / 9.2;
`seeding-vs-paid...` 6 / 0 / 5.5; `influencers-in-toronto/` 4 / 0 / 8;
`micro-vs-nano-creators/` 4 / 0 / 9.2; `engagement-rate-explained/` 3 / 0 / 6;
`toronto-creator-rates/` 1 / 0 / 9; `measure-influencer-campaign...` 1 / 0 / 8.
App: `/terms` 5, `/privacy`, `/creator-agreement`, `/ad-rights-rider` 3 each.
Canada 40 impressions and all 9 clicks; USA 21, India 13, UK 8. "sixth degree"
got zero clicks for a fourth window; the 180-character homepage description
(PR #28) is still live. No cannibalization: every non-brand query lands on one
page.

URL Inspection, this run on all 18 sitemap URLs: 17 PASS, indexed, Google and
user canonical the apex (`/` crawled 2026-11-25, `/blog/` 2026-11-18).
**`toronto-creator-rates/` is "Crawled - currently not indexed"** (last crawl
2026-09-27). Earlier runs inspected only four URLs, so the drop date is
unknown; the page still drew one impression inside this window. It is linked
from 13 posts, so discovery is not the cause; Google crawled it and chose not
to keep it. Four other posts have not been recrawled since mid-September
(kpis, measure, agency-vs-marketplace, find-micro-influencers), and
micro-vs-nano not since 2026-07-29. The three newer posts are unmerged in
PR #24 and cannot be inspected. Inspect all sitemap URLs every run from now on.

Audit: every fetched URL 200; www 308s to apex (home, /blog/, a post); app `/blog`
and `/blog/<slug>` 308 to the apex blog (slashed form two hops); live sitemap 18
URLs, equal to main; every live page one self canonical, all JSON-LD parses.
Drift unchanged: homepage description 180 characters (PR #28), 6
`app.sixthdegree.app/login` links on the homepage (founder call), app sitemap
lastmod dates (app PR #40).

Content decision: rebuilt `toronto-creator-rates.md` instead of a new post. It
is the only page Google dropped, it is the price page every Toronto post links
to, and it had gone four months without a change. Added a direct answer in the
first paragraph, a "What you pay on top of the creator's fee" section (product
at cost, agency or platform fee with our published 10% / 12.4%, HST and the
$30,000 threshold), and a "Quick answers" section (10,000-follower pricing,
free product, flat fee vs commission, monthly bookings, restaurants, Toronto vs
other cities, answered honestly as "we don't know"). Title now says
"Influencer Rates" and "Charge", the words people search; the description
leads with "How much". Anchor text across ten posts follows the new title. The
closing section now points at the waitlist instead of an email address.

## 2026-12-03 (window: 2026-11-03 to 2026-11-30)

Totals: 110 impressions, 10 clicks, average position 7.9 (was 107 / 9 / 7.8).
Queries: "sixth degree" 22 / 1 / 7.6 (was 21 / 0 / 7.3; first click in five
windows); **"how to start influencer marketing" 8 / 0 / 3.1** on
`how-to-do-influencer-marketing/` (was 6 / 0 / 2.5; fourth window running: 2,
3, 6, 8); "how to influencer marketing for college students" and "influencer
marketing tips for college students" 1 / 0 / 1 each on the same page; "how to
become an influencer marketer" 1 / 0 / 15; "6 degree" 5 / 0 / 21.2; "6th
degree" 2 / 0 / 19; other brand variants at 1. No exact (a), (b) or (c) target
phrase has impressions; rows stay at zero and visible.

Pages (impressions / clicks / position): `/` 66 / 10 / 7.8 (was 69 / 9 / 7.5);
`ad-rights-rider-ugc-usage-rights/` 14 / 0 / 8.6 (flat);
`how-to-do-influencer-marketing/` 14 / 0 / 8.5 (was 11);
`seeding-vs-paid...` 9 / 0 / 6.2 (was 6); `/blog/` 6 / 0 / 5.3;
`paying-influencers...` 6 / 0 / 9.2; `influencers-in-toronto/` 4 / 0 / 8;
`micro-vs-nano-creators/` 4 / 0 / 9.2; `engagement-rate-explained/` 3 / 0 / 6;
`toronto-creator-rates/` 1 / 0 / 9. App: `/terms` 6, `/privacy`,
`/creator-agreement`, `/ad-rights-rider` 3 each, `/login` 1 (for "sixth
degree", position 11). Seven posts drew zero impressions, among them the
creator marketing pillar and the find-creators post, which between them carry
three of the (a) targets. Canada 41 impressions and all 10 clicks; USA 24,
India 13, UK 6. No cannibalization: every non-brand query lands on one page.

URL Inspection on all 18 sitemap URLs: 17 PASS, indexed, Google canonical the
apex (`/` crawled 2026-12-03, `/blog/` 2026-11-18).
`toronto-creator-rates/` is still "Crawled - currently not indexed", last
crawl 2026-09-27; the rebuild is unmerged in PR #24 so Google has nothing new
to see. No recrawl since mid-September on kpis, measure,
agency-vs-marketplace, find-micro-influencers, affiliate and paying; none
since 2026-07-29 on micro-vs-nano.

Audit: every fetched URL 200; www 308s to apex (home, /blog/, a post); app
`/blog` and `/blog/<slug>` 308 to the apex blog; live sitemap 18 URLs, equal
to main; every live page one self canonical, all JSON-LD parses. Drift
unchanged: homepage description 180 characters (PR #28), 6
`app.sixthdegree.app/login` links on the homepage (founder call), app sitemap
lastmod dates (app PR #40).

Content decision: expanded `how-to-do-creator-marketing-ugc.md`, the one
pillar never touched since August and a zero-impression page in every window.
No page answered "UGC creators Toronto" from the hiring side. New: "Hiring UGC
creators in Toronto: when local matters", "What a first UGC test costs" (a
$900 worked test on the rates post's ranges, short ad window on everything and
extensions on the winners), and a testimonial honesty rule in the brief
section. The Toronto pillar now links to it.

## 2026-12-07 (window: 2026-11-07 to 2026-12-04)

Totals: 136 impressions, 12 clicks, average position 8.8 (was 110 / 10 / 7.9).
Queries: "sixth degree" 25 / 2 / 9.3 (was 22 / 1 / 7.6); **"how to start
influencer marketing" 14 / 0 / 2.9** on `how-to-do-influencer-marketing/` (was
8 / 0 / 3.1; fifth window running: 2, 3, 6, 8, 14, still no click); the same
page also drew "how to influencer marketing for college students" 3 / 0 / 3,
"influencer marketing tips for college students" 2 / 0 / 4, "for beginners"
1 / 0 / 1, "for students" 1 / 0 / 1, "influencer marketing program" 2 / 0 / 25
and "how to become an influencer marketer" 1 / 0 / 15; "influencer programs"
1 / 0 / 18 on `/blog/` (the ambassador post that answers it is unmerged);
"6 degree" 4 / 0 / 24.5; "6th degree" 2 / 0 / 19; other brand variants at 1.
No exact (a), (b) or (c) target phrase has impressions; rows stay at zero and
visible.

Pages (impressions / clicks / position): `/` 71 / 11 / 7.7 (was 66 / 10 / 7.8);
`how-to-do-influencer-marketing/` 29 / 0 / 7.4 (was 14; doubled, now the top
blog page); `ad-rights-rider-ugc-usage-rights/` 15 / 0 / 9.1;
`/blog/` 10 / 0 / 15.5; `seeding-vs-paid...` 9 / 0 / 6.2;
`paying-influencers...` 7 / 0 / 9.1; **`influencers-in-toronto/` 4 / 1 / 10.2
(first click on any blog post)**; `micro-vs-nano-creators/` 4 / 0 / 9.2;
`engagement-rate-explained/` 3 / 0 / 6. App: `/terms` 7, `/privacy`,
`/creator-agreement`, `/ad-rights-rider` 3 each, `/login` 2 (for "sixth
degree"). Eight posts drew zero impressions, among them the creator marketing
pillar, the find-creators post and the rates post (not indexed). Canada 50
impressions and all 12 clicks. No cannibalization: every non-brand query lands
on one page.

CTR: the influencer marketing pillar is the one real problem, 29 impressions
and no click with its main query at position 2.9. The live title and
description do not say "start"; the version in PR #24 puts "how to start" in
the description and adds the four-week section. Merge before rewriting again.

URL Inspection on all 18 sitemap URLs: 17 PASS, indexed, Google canonical the
apex (`/` crawled 2026-12-05, `/blog/` 2026-11-18). Google recrawled
`measure...` (2026-12-06) and `agency-vs-marketplace...` (2026-12-04) for the
first time since September. `toronto-creator-rates/` is still "Crawled -
currently not indexed", last crawl 2026-09-27. No recrawl since mid-September
on kpis, find-micro-influencers, affiliate and paying. `micro-vs-nano` was not
re-inspected this run.

Audit: every fetched URL 200; www 308s to apex (home, /blog/, a post); app
`/blog` and `/blog/<slug>` 308 to the apex blog; live sitemap 18 URLs, equal
to main; every live page one self canonical, all JSON-LD parses. Drift
unchanged: homepage description 180 characters (PR #28), 6
`app.sixthdegree.app/login` links on the homepage (founder call), app sitemap
lastmod dates (app PR #40). No new safe fixes.

Content decision: expanded `find-micro-influencers-ugc-toronto.md`, named as
the next refresh candidate on 2026-12-03. It owns "find creators Toronto",
"hire influencers Toronto" and "micro influencers Toronto", has never drawn
an impression, and Google last crawled it on 2026-09-14. New: a direct answer
in the first paragraph, two search methods (Instagram's similar-accounts row,
a `site:` Google search of bios), "Keep a list while you search" (fifteen
rows, vet to six, message four, sign two or three, matching the pillar's
four-week plan), "A first message you can copy" (a full sample DM priced
inside the rates post's nano ranges, the UGC variant, one follow-up), "When
they say yes" and "Quick answers". The closing section points at the waitlist
instead of an email address. Existing sections were tightened to hold the post
near 1,550 words.

## 2026-12-10 (window: 2026-11-10 to 2026-12-07)

Totals: 156 impressions, 14 clicks, average position 8.5 (was 136 / 12 / 8.8).
Queries: "sixth degree" 26 / 2 / 11.3 (was 25 / 2 / 9.3); **"how to start
influencer marketing" 24 / 0 / 3.1** on `how-to-do-influencer-marketing/` (was
14 / 0 / 2.9; sixth window running: 2, 3, 6, 8, 14, 24, still no click on the
query itself); the same page also drew "how to influencer marketing for
college students" 4 / 0 / 2.5, "influencer marketing tips for college
students" 2 / 0 / 4, "for beginners", "for students" and "for graduate
students" 1 / 0 / 1 each, "influencer marketing program" 2 / 0 / 25 and "how
to become an influencer marketer" 1 / 0 / 15; "influencer programs" 1 / 0 / 18
on `/blog/` (the ambassador post that answers it is unmerged); "6 degree"
3 / 0 / 32; "6th degree" 2 / 0 / 19; other brand variants at 1. No exact (a),
(b) or (c) target phrase has impressions; rows stay at zero and visible.

Pages (impressions / clicks / position): `/` 75 / 12 / 7.8 (was 71 / 11 / 7.7);
**`how-to-do-influencer-marketing/` 43 / 1 / 5.9 (was 29 / 0 / 7.4; its first
click, from a query Google did not report)**;
`ad-rights-rider-ugc-usage-rights/` 15 / 0 / 9.1 (flat); `/blog/` 11 / 0 / 15.1;
`seeding-vs-paid...` 9 / 0 / 6.2; `paying-influencers...` 5 / 0 / 9.6;
`influencers-in-toronto/` 4 / 1 / 10.2; `micro-vs-nano-creators/` 4 / 0 / 9.2;
`engagement-rate-explained/` 3 / 0 / 6; five posts at 1 impression each
(brand-deals, kpis, brief, creator marketing pillar, agency-vs-marketplace).
App: `/terms` 9, `/privacy`, `/creator-agreement`, `/ad-rights-rider` 3 each,
`/login` 2 (for "sixth degree"). Canada 52 impressions and 13 of 14 clicks;
USA 33 and 1 click; Pakistan 13 and India 12 (the student queries). No
cannibalization: every non-brand query lands on one page.

CTR: unchanged diagnosis. The influencer marketing pillar's main query sits at
position 3.1 with 24 impressions and no click; the live description does not
say "start". The fix is in PR #24. Do not rewrite again before it is live.

URL Inspection on all 18 sitemap URLs: 16 PASS, indexed, Google canonical the
apex (`/` crawled 2026-12-05, `/blog/` 2026-11-18). **Two pages are now
"Crawled - currently not indexed": `toronto-creator-rates/` (last crawl
2026-09-27) and, new this run, `micro-vs-nano-creators/` (last crawl
2026-07-29; it was not inspected on 2026-12-07, so the drop happened at some
point after 2026-12-03).** They are the two oldest posts on the site and
neither has changed on the live site since August. Still no recrawl since
September on kpis, find-micro-influencers, affiliate and paying.

Audit: every fetched URL 200; www 308s to apex (home, /blog/, a post); app
`/blog` and `/blog/<slug>` 308 to the apex blog; live sitemap 18 URLs, equal
to main; every live page one self canonical, all JSON-LD parses, no em dashes.
Drift unchanged: homepage description 180 characters (PR #28), 6
`app.sixthdegree.app/login` links on the homepage (founder call), app sitemap
lastmod dates (app PR #40). No new safe fixes.

Content decision: rebuilt `micro-vs-nano-creators.md`, the last page without a
second pass and now the second one Google has dropped. New: a direct answer in
the first paragraph, "$1,000 spent both ways" (a side by side table of six
nano creators against one micro creator, fees inside the rates post's ranges),
"Can't decide? Split the first budget" (a $500 / $500 test with a promo code
per creator), and "Quick answers". Retitled "Micro vs nano influencers: which
fits a Toronto brand?" (the query says influencers, the old title said
creators); anchor text in seven posts follows. The closing section points at
the waitlist instead of an email address. About 1,560 words.

## 2026-12-14 (window: 2026-11-17 to 2026-12-14)

Totals: 180 impressions, 15 clicks, average position 9.1 (was 156 / 14 / 8.5).
Queries: **"how to start influencer marketing" 40 / 0 / 3.2** on
`how-to-do-influencer-marketing/` (was 24 / 0 / 3.1; seventh window running:
2, 3, 6, 8, 14, 24, 40, still no click on the query itself; it is now the
site's top query, ahead of the brand name); "sixth degree" 21 / 2 / 12.4 (was
26 / 2 / 11.3); the pillar also drew "how to influencer marketing for college
students" 4 / 0 / 2.5, "influencer marketing tips for college students"
2 / 0 / 4, "for beginners", "for students" and "for graduate students"
1 / 0 / 1 each, "influencer marketing program" 3 / 0 / 25.7 and "how to
become an influencer marketer" 3 / 0 / 29; "influencer programs" 1 / 0 / 18 on
`/blog/` (the ambassador post that answers it is unmerged); "6 degree"
3 / 0 / 32; new on the homepage: "it's not a scam ?" 2 / 0 / 1; other brand
variants at 1 or 2. No exact (a), (b) or (c) target phrase has impressions;
rows stay at zero and visible.

Pages (impressions / clicks / position): `/` 72 / 13 / 9.7 (was 75 / 12 / 7.8);
**`how-to-do-influencer-marketing/` 62 / 1 / 6.6 (was 43 / 1 / 5.9)**;
`ad-rights-rider-ugc-usage-rights/` 15 / 0 / 9.5 (flat); `/blog/` 10 / 0 / 16.9;
`paying-influencers...` 7 / 0 / 8.9; `seeding-vs-paid...` 6 / 0 / 5.0;
`engagement-rate-explained/` 3 / 0 / 4.7; `influencers-in-toronto/` 2 / 1 / 14
(was 4 / 1 / 10.2); six posts at 1 impression each (brand-deals, kpis, brief,
creator marketing pillar, agency-vs-marketplace, micro-vs-nano). Zero
impressions: find-micro-influencers, affiliate, measure, rates (not indexed).
App: `/terms` 6, `/login` 2 (for "sixth degree"). Canada 58 impressions and
14 of 15 clicks; USA 39 and 1 click; Pakistan 15 and India 13 (the student
queries). Cannibalization: none on non-brand queries. The brand query spreads
over `/`, three homepage anchors, `/blog/`, app `/login` and app `/terms`,
which is normal sitelink behaviour.

CTR: unchanged diagnosis, larger numbers. The influencer marketing pillar's
main query holds position 3.2 with 40 impressions and no click; the live
description does not say "start". The fix has sat in PR #24 since 2026-11-23.
It was not copied into the small PR (#28) because the new description
promises the four-week plan, which is only in PR #24, and a second version of
the same line on another branch would make PR #24 conflict.

URL Inspection on all 18 sitemap URLs: 16 PASS, indexed, Google canonical the
apex (`/` crawled 2026-12-05, `/blog/` 2026-11-18). Still "Crawled - currently
not indexed": `toronto-creator-rates/` (last crawl 2026-09-27) and
`micro-vs-nano-creators/` (last crawl 2026-07-29). No crawl dates moved since
2026-12-10.

Audit: every fetched URL 200; www 308s to apex (home, /blog/, a post, the
sitemap); app `/blog` and `/blog/<slug>` 308 to the apex blog; live sitemap 18
URLs, equal to main; every live page one self canonical, all JSON-LD parses,
every Article author is a Person, no em dashes. App sitemap lists the four
legal pages and matches `app/sitemap.ts` (app PR #40 merged 2026-12-10, so
that drift is closed); `/login` and `/request-invite` carry noindex. Drift
unchanged on the landing site: homepage description 180 characters (PR #28),
6 `app.sixthdegree.app/login` links on the homepage (founder call). No new
safe fixes in either repo.

Content decision: skipped, per the 2026-12-10 roadmap note. Every live page
has had a second pass and all of it is unpublished in PR #24 (open since
2026-09-28). The student queries on the pillar ("for college students") are
not buyers and do not justify a page.

## 2026-12-17 (window: 2026-11-20 to 2026-12-17)

Totals: 187 impressions, 14 clicks, average position 8.9 (was 180 / 15 / 9.1).
Queries: **"how to start influencer marketing" 46 / 0 / 3.6** on
`how-to-do-influencer-marketing/` (was 40 / 0 / 3.2; eighth window of growth:
2, 3, 6, 8, 14, 24, 40, 46, still no click on the query itself, and the
position slipped for the first time); "sixth degree" 23 / 2 / 11.3 (was
21 / 2 / 12.4); the pillar also drew "how to influencer marketing for college
students" 4 / 0 / 2.5, "influencer marketing tips for college students"
3 / 0 / 5.3, "for beginners", "for students" and "for graduate students"
1 / 0 / 1 each, "influencer marketing program" 3 / 0 / 25.7 and "how to
become an influencer marketer" 3 / 0 / 29; "influencer programs" 1 / 0 / 18 on
`/blog/` (the ambassador post that answers it is unmerged); "6 degree"
3 / 0 / 32; "it's not a scam ?" 2 / 0 / 1 on the homepage; other brand
variants at 1 or 2. No exact (a), (b) or (c) target phrase has impressions;
rows stay at zero and visible. No new query appeared this window.

Pages (impressions / clicks / position): `/` 72 / 12 / 9.8 (was 72 / 13 / 9.7);
**`how-to-do-influencer-marketing/` 68 / 1 / 6.1 (was 62 / 1 / 6.6)**;
`ad-rights-rider-ugc-usage-rights/` 18 / 0 / 9.4 (was 15 / 0 / 9.5);
`/blog/` 10 / 0 / 16.9; `seeding-vs-paid...` 7 / 0 / 5.6;
`paying-influencers...` 4 / 0 / 8.2; `engagement-rate-explained/` 3 / 0 / 4.7;
`influencers-in-toronto/` 2 / 1 / 14; six posts at 1 impression each
(brand-deals, kpis, brief, creator marketing pillar, agency-vs-marketplace,
micro-vs-nano). Zero impressions: find-micro-influencers, affiliate, measure,
rates (not indexed). App: `/terms` 6, `/login` 2 (for "sixth degree"). Canada
58 impressions and 13 of 14 clicks; USA 40 and 1 click; India 16 and Pakistan
14 (the student queries). Cannibalization: none on non-brand queries; the
brand query spreads over `/`, three homepage anchors, `/blog/`, app `/login`
and app `/terms`, which is normal sitelink behaviour.

CTR: unchanged diagnosis. The influencer marketing pillar's main query has 46
impressions at position 3.6 and no click; the live description does not say
"start". The fix has sat in PR #24 since 2026-11-23. Keyword gaps: none new.
Every non-brand query with impressions lands on a page written for it, except
"influencer programs", whose page is in PR #24.

URL Inspection on all 18 sitemap URLs: 16 PASS, indexed, Google canonical the
apex (`/` recrawled 2026-12-12, `/blog/` 2026-11-18; the measure post
recrawled 2026-12-06 and agency-vs-marketplace 2026-12-04). Still "Crawled -
currently not indexed": `toronto-creator-rates/` (last crawl 2026-09-27) and
`micro-vs-nano-creators/` (last crawl 2026-07-29). The two most recent live
posts (paying-influencers, affiliate) are indexed with the apex canonical.

Audit: every fetched URL 200; www 308s to apex (home, /blog/, a post, the
sitemap); app `/blog` and `/blog/<slug>` 308 to the apex blog; live sitemap 18
URLs, equal to main; every live page one self canonical, all JSON-LD parses,
every Article author is a Person, no em dashes. App sitemap lists the four
legal pages and matches `app/sitemap.ts`; app `/login` carries noindex. Drift
unchanged on the landing site: homepage description 180 characters (PR #28),
6 `app.sixthdegree.app/login` links on the homepage (founder call). No new
safe fixes in either repo.

Content decision: skipped, per the 2026-12-10 roadmap note. PR #24 is still
open (since 2026-09-28) and nothing has changed on the live blog since
September, so Google has nothing new to read and a third pass on unpublished
drafts adds nothing.

## 2026-12-21 (window: 2026-11-24 to 2026-12-21)

Totals: 200 impressions, 9 clicks, average position 9.0 (was 187 / 14 / 8.9).
Queries: **"how to start influencer marketing" 45 / 0 / 3.6** on
`how-to-do-influencer-marketing/` (was 46 / 0 / 3.6; flat for the first time
after eight windows of growth, still no click); "sixth degree" 28 / 2 / 10.2
(was 23 / 2 / 11.3); the pillar's student queries are unchanged ("for college
students" 4 / 0 / 2.5, "tips for college students" 3 / 0 / 5.3, "for
beginners", "for students", "for graduate students" 1 each at position 1);
"influencer marketing program" 3 / 0 / 25.7; "how to become an influencer
marketer" 2 / 0 / 36; "influencer programs" 1 / 0 / 18 on `/blog/`; brand
variants ("six degree app" 3 / 0 / 8, "6 degree" 3 / 0 / 32, "degree60",
"6 degrees toronto" and others at 1 or 2); "it's not a scam ?" 2 / 0 / 1 on
the homepage. No exact (a), (b) or (c) target phrase has impressions; rows
stay at zero and visible. No new non-brand query appeared.

Pages (impressions / clicks / position): `/` 82 / 7 / 9.9 (was 72 / 12 / 9.8);
`how-to-do-influencer-marketing/` 66 / 1 / 6.0 (was 68 / 1 / 6.1);
`ad-rights-rider-ugc-usage-rights/` 19 / 0 / 9.5; `/blog/` 11 / 0 / 15.7;
`paying-influencers...` 6 / 0 / 9.2; `seeding-vs-paid...` 6 / 0 / 6.3;
`engagement-rate-explained/` 3 / 0 / 4.7; `influencers-in-toronto/`
2 / 1 / 14; six posts at 1 impression each (brand-deals, kpis, brief, creator
marketing pillar, agency-vs-marketplace at position 19, micro-vs-nano). Zero
impressions: find-micro-influencers, affiliate, measure, rates, and the three
posts that went live on 2026-12-17. App: `/terms` 7, `/login` 2, `/privacy` 1.
Canada 60 impressions and 7 of 9 clicks; USA 42 and 1 click; India 18 and
Pakistan 14 (the student queries). Cannibalization: none on non-brand
queries; the brand query spreads over `/`, three homepage anchors, `/blog/`,
app `/login` and app `/terms`, as before. The drop in clicks is all brand
clicks on the homepage (12 to 7) on more impressions.

**PR #24 and PR #28 merged on 2026-12-17.** Three posts and seven expansions
are live, and the homepage description is 155 characters. Google has seen
almost none of it yet:

- Search Console last downloaded the sitemap on 2026-12-14, three days before
  the merge, and still counts 18 URLs. The live sitemap has 21.
- URL Inspection on all 21 sitemap URLs: 17 PASS, indexed, Google canonical
  the apex. `micro-vs-nano-creators/` is **indexed again** (recrawled
  2026-12-19, two days after its rebuild went live). `/` recrawled 2026-12-19,
  `influencers-in-toronto/` 2026-12-18, `paying-influencers...` 2026-12-17.
- "URL is unknown to Google": `toronto-food-influencers-restaurants/`,
  `influencer-ambassador-program-canada/`, `brand-deal-scam-red-flags/` (the
  three new posts; Google has not fetched the new sitemap or followed the
  links yet).
- Still "Crawled - currently not indexed": `toronto-creator-rates/`, last
  crawl 2026-09-27, so Google has not seen the rebuilt version.
- Not recrawled since the merge: the influencer marketing pillar (last crawl
  2026-11-17, so the "how to start" description is not in results yet),
  `/blog/` (2026-11-18), the creator marketing pillar, the usage rights post,
  the find-creators post (2026-09-14).

CTR: unchanged diagnosis, fix now live but not crawled. The clock on "two
windows after the new description is live" starts when URL Inspection shows a
crawl of the pillar dated after 2026-12-17. Keyword gaps: none new.

Audit: every fetched URL 200; www 308s to apex (home, /blog/, a post, the
sitemap); app `/blog` and `/blog/<slug>` 308 to the apex blog; live sitemap 21
URLs, equal to main; live llms.txt equal to main; every live page one self
canonical, all JSON-LD parses, every Article author is a Person, no em
dashes, every title 60 characters or fewer and every description 155 or
fewer. App sitemap lists the four legal pages and matches `app/sitemap.ts`
and the pages' "Last updated" dates; app `/login` carries noindex. Remaining
drift: 6 `app.sixthdegree.app/login` links on the homepage (founder call, in
place since the October redesign). New drift: the waitlist block the post
template appends to every post still said "Private beta opens Fall 2026",
missed on 2026-11-12 when the post bodies dropped the date. Fixed in the
template on `claude/seo-weekly-landing`. No app changes.

Content decision: expanded `influencer-marketing-agency-vs-marketplace-toronto/`
(see the roadmap). It is the only post that owns a priority (a) target
("influencer marketing Toronto") and it was the shortest post on the blog,
untouched since August, sitting at position 19.

## 2026-12-24 (window: 2026-11-27 to 2026-12-24)

Totals: 203 impressions, 10 clicks, average position 9.4 (was 200 / 9 / 9.0).
Queries: **"how to start influencer marketing" 44 / 0 / 3.5** on
`how-to-do-influencer-marketing/` (was 45 / 0 / 3.6; flat for a second
window, still no click); "sixth degree" 26 / 2 / 10.1 (was 28 / 2 / 10.2);
the pillar's student queries are unchanged ("for college students"
4 / 0 / 2.5, "tips for college students" 2 / 0 / 7.5, "for beginners", "for
students" and "for graduate students" 1 each at position 1); "influencer
marketing program" 3 / 0 / 25.7; "how to become an influencer marketer"
2 / 0 / 36; "influencer programs" 1 / 0 / 18 on `/blog/`; brand variants
("6 degree" 5 / 0 / 25, "six degree app" 3 / 0 / 8, "degree60", "six degree",
"6 degrees toronto" and others at 1 or 2); "it's not a scam ?" 2 / 0 / 1 on
the homepage. One new non-brand query: "micro macro nano" 2 / 0 / 56 on
`micro-vs-nano-creators/`, the first query that page has shown since it came
back into the index. No exact (a), (b) or (c) target phrase has impressions;
all thirteen rows stay at zero and visible, unchanged from 2026-12-21.

Pages (impressions / clicks / position): `/` 85 / 8 / 9.9 (was 82 / 7 / 9.9);
`how-to-do-influencer-marketing/` 64 / 1 / 6.1 (was 66 / 1 / 6.0);
`ad-rights-rider-ugc-usage-rights/` 15 / 0 / 9.5 (was 19);
`/blog/` 11 / 0 / 15.7; **`paying-influencers...` 10 / 0 / 7.0** (was
6 / 0 / 9.2, and 4 the window before; Google hides the queries);
`seeding-vs-paid...` 6 / 0 / 6.3; `engagement-rate-explained/` 3 / 0 / 4.7;
`micro-vs-nano-creators/` 3 / 0 / 38.7 (was 1); `influencers-in-toronto/`
2 / 1 / 14; five posts at 1 impression each (brand-deals, kpis, brief,
creator marketing pillar, agency-vs-marketplace at position 19). Zero
impressions: find-micro-influencers, affiliate, measure, rates, and the three
posts that went live on 2026-12-17 (indexed today, see below). App: `/terms`
7, `/login` 2, `/privacy` 1. Canada 69 impressions and 8 of 10 clicks; USA 40
and 1 click; India 16 and Pakistan 14 (the student queries). Cannibalization:
none on non-brand queries; the brand query spreads over `/`, three homepage
anchors, `/blog/`, app `/login` and app `/terms`, as before.

**All 21 sitemap URLs are indexed, for the first time.** Search Console
downloaded the sitemap on 2026-12-24 and counts 21 URLs. URL Inspection on
all 21: PASS, "Submitted and indexed", Google canonical the apex on every one.

- The three new posts (food influencers, ambassador program, scam red flags)
  were crawled and indexed on 2026-12-24.
- `toronto-creator-rates/` is **indexed again**, crawled 2026-12-24. It had
  been "Crawled - currently not indexed" since at least 2026-11-30. With
  `micro-vs-nano-creators/` on 2026-12-19, both dropped pages came back
  within a week of their rebuilds going live. The fold-and-redirect fallback
  in the roadmap is no longer needed.
- Also crawled 2026-12-24: `/blog/`, the brief post, the engagement rate post.
- Not recrawled since the 2026-12-17 merge: the influencer marketing pillar
  (last crawl 2026-11-17), the creator marketing pillar (2026-11-16), the
  usage rights post (2026-10-29), the find-creators post (2026-09-14),
  agency-vs-marketplace (2026-12-04, so its 2026-12-21 rewrite is unseen),
  seeding (2026-11-18), brand deals (2026-11-18), affiliate (2026-09-22),
  KPIs (2026-09-13), measure (2026-12-06).

CTR: unchanged diagnosis. "how to start influencer marketing" has 44
impressions at position 3.5 and no click, and Google is still showing the
November version of the page. The clock on "two windows after the new
description is live" has not started; it starts when URL Inspection shows a
crawl of the pillar dated after 2026-12-17. Keyword gaps: none. "micro macro
nano" lands on the page written for it.

Audit: every fetched URL 200; www 308s to apex (home, /blog/, a post, the
sitemap); app `/blog` and `/blog/<slug>` 308 to the apex blog; live sitemap 21
URLs, equal to main; live llms.txt and robots.txt equal to main; every live
page one self canonical, all JSON-LD parses, every Article author is a
Person, no em dashes, every title 60 characters or fewer and every
description 155 or fewer. The "Fall 2026" line is gone from every live post
(PR #30). `npm run build:blog` on main produces no diff. App sitemap lists
the four legal pages and matches `app/sitemap.ts` and the pages' "Last
updated" dates; app `/login` carries noindex. Remaining drift: 6
`app.sixthdegree.app/login` links on the homepage (founder call, in place
since the October redesign). No safe fixes needed in either repo.

News check (one search, per the 2026-12-21 roadmap note): nothing dated in
the past two weeks on Canadian creator rules, platform launches or CRA
changes. PR #31 (the two TikTok Shop Canada posts) is open and waiting on a
founder to open its three source links; this session could not reach
newsroom.tiktok.com either.

Content decision: skipped. Nothing on the live site lacks a page, and the
pages whose rewrites matter most have not been recrawled, so there is no new
evidence to act on.

## 2026-12-28 (window: 2026-11-30 to 2026-12-27)

Totals: 224 impressions, 10 clicks, average position 9.8 (was 203 / 10 / 9.4).
Queries: "how to start influencer marketing" 41 / 0 / 3.7 on
`how-to-do-influencer-marketing/` (was 44 / 0 / 3.5; third flat window, still
no click); "sixth degree" 28 / 1 / 11.6 (was 26 / 2 / 10.1); the pillar's
student queries are unchanged ("for college students" 3 / 0 / 3.0, "tips for
college students" 2 / 0 / 7.5, "for beginners", "for students" and "for
graduate students" 1 each at position 1); "influencer marketing program"
3 / 0 / 25.7; "how to become an influencer marketer" 2 / 0 / 36; "micro macro
nano" 2 / 0 / 56; brand variants at 1 to 3 each. **Three new non-brand
queries, all on `influencer-ambassador-program-canada/`**, which was indexed
on 2026-12-24: "influencer and ambassador programs" 2 / 0 / 20, **"how to
become a brand ambassador in canada" 1 / 0 / 10** and "influencer career path
canada" 1 / 0 / 11. The first is the page's own topic. The other two are
creators asking how to get the deal, and the page is written for the brand
offering it. No exact (a), (b) or (c) target phrase has impressions; all
thirteen rows stay at zero and visible, unchanged from 2026-12-24.

Pages (impressions / clicks / position): `/` 82 / 7 / 9.4 (was 85 / 8 / 9.9);
`how-to-do-influencer-marketing/` 58 / 1 / 5.9 (was 64 / 1 / 6.1);
`ad-rights-rider-ugc-usage-rights/` 19 / 0 / 9.6 (was 15);
**`toronto-creator-rates/` 18 / 1 / 7.1** (was 0; every impression is from
2026-12-24 on, the day it came back into the index, with 11 on 2026-12-26
alone; Google hides the queries); `/blog/` 10 / 0 / 16.2;
`paying-influencers...` 10 / 0 / 7.0 (flat, queries still hidden);
`influencer-ambassador-program-canada/` 6 / 0 / 12.0 (was 0);
`seeding-vs-paid...` 5 / 0 / 7.0; `engagement-rate-explained/` 4 / 0 / 10.8;
`brand-deal-scam-red-flags/` 3 / 0 / 52.3 (was 0); `micro-vs-nano-creators/`
3 / 0 / 38.7; `influencers-in-toronto/` 2 / 1 / 14; five posts at 1 each
(brand-deals, kpis, brief, creator marketing pillar, agency-vs-marketplace at
position 19). Zero impressions: find-micro-influencers, affiliate, measure,
and `toronto-food-influencers-restaurants/` (indexed four days, nothing yet).
App: `/terms` 6, `/login` 1, `/privacy` 1. Canada 84 impressions and 8 of 10
clicks (was 69); USA 37 and 1 click; India 23 and Pakistan 14 (the student
queries). Cannibalization: none on non-brand queries; the brand query spreads
over `/`, three homepage anchors, `/blog/`, app `/login` and app `/terms`, as
before.

Indexing: all 21 sitemap URLs PASS, "Submitted and indexed", Google canonical
the apex on every one, for the second run in a row. Search Console's last
sitemap download is still 2026-12-24 (21 URLs). Crawled since the last run:
`/` (2026-12-27) and the usage rights post (2026-12-26, its first crawl since
2026-10-29, so its December expansion is now seen). Still not recrawled since
the 2026-12-17 merge: the influencer marketing pillar (2026-11-17), the
creator marketing pillar (2026-11-16), find-creators (2026-09-14),
agency-vs-marketplace (2026-12-04), seeding (2026-11-18), affiliate
(2026-09-22), KPIs (2026-09-13), measure (2026-12-06).

CTR: unchanged diagnosis. "how to start influencer marketing" has 41
impressions at position 3.7 and no click, and Google is still showing the
November version of the pillar. The two-window clock has not started. Keyword
gap, the first real one since November: "how to become a brand ambassador in
canada" and "influencer career path canada" reach a brand-side page at
positions 10 and 11 with no creator-side page to land on. Two impressions is
thin, but the page had been indexed for three days when it drew them.

Audit: every fetched URL 200; www 308s to apex (home, /blog/, a post, the
sitemap); app `/blog` and `/blog/<slug>` 308 to the apex blog; live sitemap 21
URLs, equal to main; live llms.txt and robots.txt equal to main; every live
page one self canonical, all JSON-LD parses, every Article author is a
Person, no em dashes, no "Fall 2026", every post title 60 characters or fewer
and every description 155 or fewer. `npm run build:blog` on main produces no
diff. App sitemap lists the four legal pages and matches `app/sitemap.ts`;
app `/login` carries noindex. Remaining drift: 6 `app.sixthdegree.app/login`
links on the homepage (founder call, in place since the October redesign). No
safe fixes needed in either repo.

News check: nothing dated in the past two weeks on Canadian creator rules,
platform launches or CRA changes. PR #31 is still open.

Content decision: new creator-side spoke
`how-to-become-a-brand-ambassador-canada.md` on `claude/seo-content-drafts`
(see the roadmap), written for the gap above.

## 2026-12-31 (window: 2026-12-03 to 2026-12-30)

Totals: 213 impressions, 9 clicks, average position 10.4 (was 224 / 10 / 9.8;
the window lost its busiest early-December days and the holiday week is
quiet). Queries: "how to start influencer marketing" 38 / 0 / 3.7 on
`how-to-do-influencer-marketing/` (was 41 / 0 / 3.7; fourth flat-to-down
window, still no click); "sixth degree" 30 / 1 / 12.7 (was 28 / 1 / 11.6);
the pillar's student queries ("for college students" 3 / 0 / 3.0, "tips for
college students" 2 / 0 / 7.5, "for beginners" and "for graduate students" 1
each at position 1); "how to become an influencer marketer" 2 / 0 / 36;
"influencer marketing program" 1 / 0 / 27; "micro macro nano" 2 / 0 / 56;
on the ambassador post "influencer and ambassador programs" 2 / 0 / 20, "how
to become a brand ambassador in canada" 1 / 0 / 10, "influencer career path
canada" 1 / 0 / 11 and one new query, "ambassador program" 1 / 0 / 83; brand
variants at 1 to 3 each. No exact (a), (b) or (c) target phrase has
impressions; all thirteen rows stay at zero and visible, unchanged.

Pages (impressions / clicks / position): `/` 83 / 6 / 10.1 (was 82 / 7 / 9.4);
`how-to-do-influencer-marketing/` 50 / 1 / 5.4 (was 58 / 1 / 5.9);
**`toronto-creator-rates/` 20 / 1 / 6.9** (was 18 / 1 / 7.1; by day from
2026-12-24: 1, 3, 11, 3, 1, 1, so the 2026-12-26 spike has not repeated yet;
queries still hidden); `ad-rights-rider-ugc-usage-rights/` 16 / 0 / 9.4 (was
19); `paying-influencers...` 10 / 0 / 7.0 (flat, last impressions 2026-12-22
at position 3); `/blog/` 8 / 0 / 16.6; `influencer-ambassador-program-canada/`
7 / 0 / 22.1 (was 6 / 0 / 12.0); `engagement-rate-explained/` 4 / 0 / 10.8;
`seeding-vs-paid...` 3 / 0 / 5.0 (was 5); `brand-deal-scam-red-flags/`
3 / 0 / 52.3; `micro-vs-nano-creators/` 3 / 0 / 38.7;
`influencers-in-toronto/` 2 / 1 / 14; five posts at 1 each (brand-deals,
kpis, brief, creator marketing pillar, agency-vs-marketplace at position
19). Zero impressions: find-micro-influencers, affiliate, measure, and
`toronto-food-influencers-restaurants/` (indexed a week, nothing yet). App:
`/terms` 6, `/login` 1, `/privacy` 1. Canada 79 impressions and 7 of 9 clicks
(was 84); USA 38 and 1 click; India 23; Pakistan 12; UK 11. Cannibalization:
none on non-brand queries; the brand query spreads over `/`, three homepage
anchors, `/blog/`, app `/login` and app `/terms`, as before.

Indexing: all 21 sitemap URLs PASS, "Submitted and indexed", Google canonical
the apex on every one, third run in a row. Search Console's last sitemap
download is still 2026-12-24 (21 URLs). No page has been crawled since the
last run; the newest crawl is `/` on 2026-12-27. Still on a crawl older than
the 2026-12-17 merge: the influencer marketing pillar (2026-11-17), the
creator marketing pillar (2026-11-16), find-creators (2026-09-14),
agency-vs-marketplace (2026-12-04), seeding (2026-11-18), affiliate
(2026-09-22), KPIs (2026-09-13), measure (2026-12-06).

CTR: unchanged diagnosis. "how to start influencer marketing" has 38
impressions at position 3.7 and no click, and Google is still showing the
November version of the pillar. The two-window clock has not started. Keyword
gaps: none new. The creator-side ambassador queries have their page waiting
in PR #31.

Audit: every fetched URL 200; www 308s to apex (home, /blog/, a post, the
sitemap); http 308s to https; app `/blog` and `/blog/<slug>` 308 to the apex
blog; live sitemap 21 URLs, equal to main; live llms.txt and robots.txt equal
to main; every live page one self canonical, all JSON-LD parses, every
Article author is a Person, no em dashes, no "Fall 2026", every title 60
characters or fewer and every description 155 or fewer. App sitemap lists the
four legal pages and matches `app/sitemap.ts`; app `/login` and
`/request-invite` carry noindex. Remaining drift: 6
`app.sixthdegree.app/login` links on the homepage (founder call, in place
since the October redesign). No app changes.

Safe fix, on `claude/seo-weekly-landing`: `toronto-creator-rates.md` retitled
"Toronto Influencer Rates: What Creators Charge in 2027", its review line
updated, and the ten links in other posts that quote the title updated to
match. The ranges themselves are unchanged. It rides on PR #32 so it is not
held behind the source checks PR #31 needs.

News check: nothing dated in the past two weeks on Canadian creator rules,
platform launches or CRA changes. PR #31 is still open.

Content decision: the rates refresh is this run's piece. No new post: three
finished posts are already waiting in PR #31, Search Console shows no gap
without a page, and the rewrites that matter most have not been recrawled.
