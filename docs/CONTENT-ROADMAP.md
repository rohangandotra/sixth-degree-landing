# Blog content roadmap

Standing backlog for the twice-weekly SEO content routine (Monday + Thursday,
one substantial piece per run). Update this file in the same PR whenever a
piece ships or a new idea gets added, so the next run doesn't have to
reconstruct it from memory or the scheduled-prompt text alone.

Architecture is hub-and-spoke. See AGENTS.md / the SEO routine prompt for the
full keyword targets and article standards (byline alternation, word count,
no em dashes, honesty/beta-framing constraints, etc). This file just tracks
what's built and what's next.

## Pillars (brand-side, priority order)

1. **"Influencers in Toronto" local hub** — targets "influencers in Toronto,"
   "Toronto influencers," "hire influencers Toronto," "influencer marketing
   Toronto," plus near-me intent. **Published 2026-08-06**:
   `content/posts/influencers-in-toronto.md`. Links out to cost/vetting/tier
   detail rather than repeating it, so it doesn't cannibalize the three posts
   below.
2. **"How to do influencer marketing" complete small-brand guide** — targets
   the educational head terms (c). **Published 2026-08-10**:
   `content/posts/how-to-do-influencer-marketing.md`. Generic (not
   Toronto-only) step-by-step: goal-before-budget, tier, finding creators,
   briefing, usage rights, escrow, measurement. Links out to the tier/rate/
   find posts and to the Toronto pillar rather than repeating them; the
   Toronto pillar now links back to it (two-way pillar-to-pillar link).
3. **"How to do creator marketing / UGC" guide** — targets (c). **Published
   2026-08-13**: `content/posts/how-to-do-creator-marketing-ugc.md`. Defines
   creator marketing/UGC against influencer marketing (content vs. reach),
   then covers what's actually different about it: hiring isn't by follower
   count, briefs are detailed rather than loose (opposite of pillar 2's
   advice, deliberately, since it's a different product), usage rights are
   the core of the transaction rather than an add-on, and buying happens in
   batches for testing rather than as one hero post. Links out to pillar 2,
   the find-creators spoke, and the rates post rather than repeating their
   content; pillar 2 and the find-creators spoke both got a linking sentence
   back to it (two-way pillar-to-pillar links, same pattern as pillar 2's
   launch).

All three brand-side pillars are now published.

## Spokes (published)

- `micro-vs-nano-creators.md` (2026-07-27) — tier comparison, $1,000 worked example.
- `toronto-creator-rates.md` (2026-07-28) — rate table, two worked budgets.
- `find-micro-influencers-ugc-toronto.md` (2026-08-04) — where to search,
  vetting checklist, writing an opener. **Owns the "where to find creators"
  content** — the pillar above and any future piece should link here rather
  than re-describe the search methods; that overlap was caught and fixed in
  the 2026-08-06 run (see PR history on `claude/seo-content-drafts`).
- `brand-deals-1000-10000-followers-canada.md` (2026-08-17) — creator-side:
  what to charge and how to pitch brands at 1,000 to 10,000 followers.
- `ad-rights-rider-ugc-usage-rights.md` (2026-08-20) — what an ad rights
  rider is, what organic usage covers by default vs. what a paid-usage
  agreement needs to cover, and how Sixth Degree's own rider works. Pillar 2,
  pillar 3, and `toronto-creator-rates.md` all got a linking sentence back to
  it in the same run (they already referenced the Ad Rights Rider document
  directly; this spoke is the explainer those mentions were missing).
- `engagement-rate-explained.md` (2026-08-27) — engagement rate formula,
  benchmarks by follower tier, and the signs a high number is bought rather
  than earned. Was "Next six" item 1.
- `seeding-vs-paid-influencer-marketing.md` (2026-08-24) — decision
  framework for gifting product vs. paying a fee, with worked numbers. Was
  "Next six" item 2.
- `influencer-marketing-agency-vs-marketplace-toronto.md` (2026-08-31,
  merge pending as of this note — see PR #21) — comparison content for
  "influencer marketing Toronto" (bucket (a), previously not any post's
  `target_query`): what a full-service agency does vs. a marketplace, what
  each costs, and how to decide. Picked from GSC/architecture review rather
  than the queued list below, since every named "Next six" spoke either
  needed a source we didn't have yet (TikTok rates) or would have
  substantially repeated a published section (briefing). `influencers-in-toronto.md`
  got a reciprocal linking section.
- `measure-influencer-campaign-without-fake-attribution.md` (2026-09-03) —
  what a tracked click, a creator's self-reported reach, and a
  brand-verified order each actually prove; how to set up per-creator
  tracking before a campaign starts; ties to the real traced-link/promo-code/
  ROAS product mechanic and the recap's "n/a, never a fake zero" honesty
  law. Was "Next six" item 5, promoted ahead of items 3-4 (see below) because
  pillar 2's existing measurement section was thin enough to be a real gap,
  and it needed no unavailable source. `how-to-do-influencer-marketing.md`
  got a reciprocal linking sentence in its "Measure what you can actually
  prove" section.
- `creator-marketing-kpis-what-to-track.md` (2026-09-07) — which KPI
  actually matches each of the three campaign goals from pillar 2 (reach for
  awareness, cost per click/sale for direct response, cost per usable asset
  for content), why follower growth and raw likes don't hold up as
  scorecards alone, and a worked cost-per-outcome comparison across three
  creators. Was "Next four" item 3, written as the goal-setting companion to
  the measurement spoke rather than a repeat of it: that post is about what
  a number proves once you have it, this one is about picking which number
  to watch before you do. `how-to-do-influencer-marketing.md`'s "Measure
  what you can actually prove" section got a reciprocal linking sentence;
  `modified` bumped to 2026-09-07.

- `how-to-brief-an-influencer.md` (2026-09-10) — the five things a working
  influencer brief states plainly, Canadian ad-disclosure requirements
  (#ad/#sponsored placement, per the Competition Bureau and Ad Standards
  Canada), reading a creator's last three posts before writing the brief so
  the ask matches their real voice, giving revision feedback on what's
  missing rather than rewriting their line, and a real six-line brief for a
  Toronto coffee shop. Checked pillar 2's brief paragraph and pillar 3's UGC-
  brief section first, per the standing note below; goes deeper on the
  influencer side specifically rather than repeating either. Was "Next
  three" item 2. `how-to-do-influencer-marketing.md` got a reciprocal
  linking sentence in its brief section; `modified` bumped to 2026-09-10.
- `affiliate-vs-flat-fee-influencer-payment.md` (2026-09-17) — affiliate
  commission versus a guaranteed flat fee (and the base-plus-bonus hybrid)
  as two different ways to allocate risk between brand and creator, when
  each fits, who eats the loss on a flop under each, and a worked $1,000
  Toronto launch-budget comparison. Genuinely new ground: checked every
  published post first (see the note below) and nothing already covers
  payment *structure* as distinct from seeding-vs-paid's pay-or-don't-pay
  question. `seeding-vs-paid-influencer-marketing.md` and
  `how-to-do-influencer-marketing.md` (the pillar) both got reciprocal
  linking sentences; both `modified` bumped to 2026-09-17.
- `paying-influencers-canada-contracts-tax-basics.md` (2026-09-24) — the
  paperwork side of paying a creator that no published post covered: what
  needs to be in writing before money moves (pointing to the brief and ad
  rights rider posts rather than repeating them), the contractor-not-employee
  distinction, getting an invoice every time, when the CRA's commonly cited
  $500 T4A threshold applies, and when the $30,000 GST/HST small-supplier
  threshold means a creator's invoice should carry tax. Framed explicitly as
  not tax or legal advice, with an accountant-first disclaimer, since this is
  the first post to touch CRA mechanics at all. `how-to-do-influencer-marketing.md`'s
  payment section and `brand-deals-1000-10000-followers-canada.md`'s
  invoice-chasing section both got reciprocal linking sentences; both
  `modified` bumped to 2026-09-24.

**Also found this run: PR #22 (`claude/seo-content-drafts`) merged
2026-09-21**, closing out the pattern flagged for three straight prior
entries. No PR was open at the start of this run.

**Also found this run: PR #21 (`claude/seo-content-drafts`, opened
2026-08-31) was still open and unmerged at data-pull time, ten days and
three runs after opening** (it carries the agency-vs-marketplace,
measure-honestly, and KPI posts listed above, none of which are live on
sixthdegree.app yet). This run's commit lands on that same branch/PR rather
than opening a competing one. Flagged as a founder action in the report;
worth checking why review has stalled if it happens again.

## 2026-09-14 run: expanded an existing page instead of a new post

All three pillars and all eight spokes are still published; the TikTok-rate
spoke below is still blocked (re-checked again this run, same content-mill
sources disagreeing 3 to 5x, nothing new); GSC still shows no genuine keyword
gap. Rather than force a ninth spoke, this run improved
`engagement-rate-explained.md`: GSC shows two real long-tail queries ("is 5
engagement rate good," "what is bad engagement rate") landing on that page
for four straight log entries, matched by Google but ranked too low
(position 71-95) to ever get a click. The post talked about tiers and ranges
but never directly answered either literal question. Added a "Is 5% good?
What's bad? Quick answers by number" section that does, using the same
already-cited benchmark ranges (no new stats invented). This does not
promise a ranking fix (prior entries correctly diagnosed this as a
ranking-age/backlink problem, not a title/description problem), but it closes
a real content gap for the queries already reaching the page and was the
highest-confidence, non-cannibalizing move available this run. `modified`
bumped to 2026-09-14.

**Also found this run: PR #22 (`claude/seo-content-drafts`, opened
2026-09-14) was still open and unmerged at data-pull time**, carrying the
engagement-rate-explained CTR expansion from that run. This run's commit
(the new spoke below) lands on that same branch/PR. Not yet a multi-run
pattern like PR #21 was, but flagged the same way in case it becomes one.

## 2026-09-17 run: a new spoke on payment structure, not from this queue

All three pillars and nine spokes are still published (see the list above);
the TikTok-rate spoke below is still blocked (re-checked again this run,
same content-mill sources disagreeing widely, including a Creator Fund CPM
figure that's a different thing entirely from a sponsored-post rate, still
nothing citable); GSC still shows no genuine keyword gap (5-6 total
query-dimension rows, same pattern as every prior entry). Rather than force
a tenth spoke onto a queue that was already down to "next: none," this run
re-read every published post looking for a real gap in the architecture
itself, not a GSC signal, and found one: `seeding-vs-paid-influencer-marketing.md`
answers "do you pay at all," but nothing addresses "once you're paying,
what's the fee tied to," flat fee versus a commission on tracked sales
versus a hybrid of both. That's a distinct decision with its own real-world
failure mode (a nano creator earning far under a flat rate on a
commission-only launch-week deal, worked out in the new post's numbers), not
a rewording of the seeding question. See
`affiliate-vs-flat-fee-influencer-payment.md` in the list above.

## 2026-09-21 run: expanded the pillar's near-me section, did not ship a new post

Drafted a full new spoke this run ("How to find influencers near you") aimed
at mission bucket (b), near-me intent, before checking this file. Caught the
mistake before committing: the **"Near-me: landing page, not a blog post"**
section below is a standing decision from an earlier run, and a dedicated
post whose `target_query` is "influencers near me" is exactly the thing it
says not to build. Discarded that draft rather than ship something that
overrides prior reasoning without new information or a founder call.

Instead, expanded `influencers-in-toronto.md`'s existing "Creators near me"
section with two genuinely new tactics that respect the standing decision
(support via internal content on an existing page, not a competing URL):
checking your own Google Business Profile photo tab and Instagram location
page for people who already tagged your business (the highest-signal list
available, since these people showed up in person, not a stranger's tag
search having to guess who's nearby). `modified` bumped to 2026-09-21. This
follows the 2026-09-14 run's precedent (improve an existing page rather than
force a new one) for the same underlying reason: GSC surfaced no new keyword
gap this run either (same 5-6 query-dimension rows pattern as every prior
entry; see `docs/GSC-LOG.md`), and the one queued idea (TikTok rates) is
still blocked on a citable source.

**Also found this run: PR #22 (`claude/seo-content-drafts`, opened
2026-09-14) is still open and unmerged, now three runs and a week later**
(09-14, 09-17, 09-21 all landed on it). This is the second entry flagging
this exact PR as stalled (see the 09-14 note above); it's now a genuine
pattern, not a one-off. Flagged again, more strongly, as a founder action in
this run's report.

## 2026-09-28 run: a new creator-safety spoke, not from this queue

All three pillars and the ten spokes above are still published; the
TikTok-rate spoke below is still blocked (re-checked again this run via
web search, same content-mill sources disagreeing widely on the same
tier, nothing new); GSC still shows no genuine keyword gap (7 total
query-dimension rows this window, up slightly from 5, but the two new
rows, "toronto influencer agency" and "ugc agency toronto," both already
land on `influencer-marketing-agency-vs-marketplace-toronto/`; see
`docs/GSC-LOG.md`). Rather than force an eleventh spoke onto an
architecture that already covers goal-setting, tiers, rates, finding
creators, briefing, usage rights, payment structure, contracts/tax,
measurement, and KPIs, this run re-read the creator-side content
specifically (thinner than the brand side: one spoke,
`brand-deals-1000-10000-followers-canada.md`) and found a gap that isn't a
pricing or process question at all: nothing on the platform addresses
fraud. `brand-deals-1000-10000-followers-canada.md` has one paragraph on
"exposure isn't payment" and fair product-for-post trades, but nothing on
the actual scam patterns (upfront shipping fees, credential/account-access
requests, mass-blast "you've been selected" messages) that a growing
creator audience runs into. This ties authentically to the escrow value
proposition without being a rewrite of the pricing/negotiation ground
already covered. See `brand-deal-scam-red-flags.md` (2026-09-28) below.
`brand-deals-1000-10000-followers-canada.md` got a reciprocal linking
sentence in its product-for-post paragraph; `modified` bumped to
2026-09-28.

## Spokes (published), continued

- `brand-deal-scam-red-flags.md` (2026-09-28) — the concrete red flags in a
  fake brand-collaboration DM: upfront "shipping" fee requests, gift-card
  or crypto payment, pressure to post before terms are confirmed, requests
  for login credentials or one-time codes, unverifiable senders, and
  mass-blast "you've been selected" messages, contrasted with what a real
  offer looks like. Links to `brand-deals-1000-10000-followers-canada.md`,
  `paying-influencers-canada-contracts-tax-basics.md`,
  `ad-rights-rider-ugc-usage-rights.md`, and the Creator Agreement legal
  page.
- `influencer-ambassador-program-canada.md` (2026-11-16, Aaryan) - when a
  small brand should move from one-off creator posts to an ongoing
  ambassador program: picking from the first campaign's creators (four
  questions), size and cadence (two to four creators, one post a month,
  three-month terms), the written terms (deliverables, exit, fee, narrow
  exclusivity, usage rights, disclosure every time), why a program crosses
  the $500 T4A line when a single post does not, and the renewal review.
  GSC-driven: "influencer programs canada" was the only non-brand query in
  two straight windows. Both brand pillars got reciprocal links.

## Next, in priority order (updated 2026-09-28)

1. **"Instagram vs TikTok for Toronto creator campaigns: where to put your
   budget first."** Still held back on the TikTok-rate half. Re-checked
   again this run: the same content-mill "2026 pricing guide" pages still
   disagree with each other by wide multiples on the same tier (nano rates
   quoted anywhere from $10 to $1,000 across sources checked this run,
   sometimes within a single source's own summary). Not a citable source by
   the `lib/deliverables.ts` bar. Keep checking each run; don't lower the
   bar.
2. New GSC-driven or founder-requested topics as they surface. Query volume
   is still thin (see `docs/GSC-LOG.md`); once real gaps appear, let them
   override this list instead of continuing to guess. No genuine keyword
   gap has surfaced yet as of 2026-09-28; every query with impressions
   already lands on a topically relevant published post.
3. If the founder green-lights the near-me landing page proposed below,
   that becomes the top priority the run after it's approved: it's the only
   queued item that isn't blocked on a missing source or waiting on GSC.

## Near-me: landing page, not a blog post

"Creators near me" / "influencers near me" resolve by the searcher's own
location, not a typed city name — no blog post wins that search on its own
the way it can for a typed query like "Toronto influencers." What actually
ranks for near-me intent is a page Google can match to a physical service
area: consistent NAP-style signals (name, Toronto address/area, phone if we
have one) on a dedicated page, plus a Google Business Profile (a founder
action, never create the account from a session). A blog post can support
that page with internal links, but shouldn't try to be it. Proposing a
dedicated `/toronto` or `/near-me` style landing page as a repo structure
change is a founder call, not something to build inside the blog content
pipeline.

## Before writing anything new

Check this file, re-read every published post, and check GSC data. If a new
piece's "how-to" section would substantially repeat a section that already
exists in a published post, don't repeat it: cut to a pointer + link, the way
the pillar links to the find-influencers post instead of re-listing its
methods.

## 2026-11-12 update

- `influencers-in-toronto.md` expanded (the run's piece, not a new post): a
  "What's different about hiring in Toronto" section (neighbourhood audiences,
  the 416/905 split in Instagram's top cities, Canadian disclosure, the city's
  content calendar) and a "From shortlist to posted" section linking the six
  spokes it never linked (seeding vs paid, affiliate vs flat fee, brief,
  paying in Canada, KPIs, measurement). Title and description rewritten for
  CTR. Paying-influencers and brief posts got links back to the pillar.
- Every post's "opening Fall 2026" became "onboarding our first campaigns by
  invite". Do not put a launch date back in post copy unless the founders set one.

## 2026-11-19 update

- New spoke `toronto-food-influencers-restaurants.md` (Rohan, target "toronto
  food influencers"): hosted meal vs paid post (valuing the comp honestly),
  neighbourhood accounts over list accounts, running the visit, a five-line
  restaurant brief with disclosure on comped meals, Winterlicious/Summerlicious
  and patio timing, three ways to track covers, a $700 worked example on the
  rate post's ranges. Links in from the Toronto pillar and the find-creators post.
- Vertical spokes are a new seam: if this one earns impressions, the next
  candidates are Toronto beauty/salon and fitness studio versions. Don't write
  them until GSC shows the food one getting matched.

## 2026-11-23 update

- `how-to-do-influencer-marketing.md` expanded (the run's piece, not a new
  post): a "How to start influencer marketing: a first campaign in four weeks"
  section (readiness check, week-by-week order, shortlist six and sign two or
  three, wait two weeks before judging, one decision per creator afterwards).
  Description rewritten to carry "how to start". GSC-driven: "how to start
  influencer marketing" is the first educational query to earn impressions and
  it lands on this page. Do not write a separate "how to start" post; it would
  compete with the pillar.
- PR #24 now holds three unpublished posts and two pillar expansions. Until it
  merges, prefer improving live pages over adding a fourth unpublished post.

## 2026-11-26 update

- `ad-rights-rider-ugc-usage-rights.md` expanded (the run's piece, not a new
  post): sections on brand ads versus partnership ads (Spark Ads, whitelisting),
  when the licence window starts and stops (dated example, the 1.1 rider's
  start rule), and pricing extensions up front (worked $300 Reel example, the
  rider's extension clause). Title now leads with "Influencer Usage Rights".
  The "questions worth asking" section was cut to stay near 1,500 words.
  GSC-driven: top blog page by impressions, zero clicks, and it predated the
  1.1 rider. If the app's rider changes again, update this post in the same week.
- PR #24 now holds three unpublished posts and three expansions of live pages.

## 2026-11-30 update

- `toronto-creator-rates.md` rebuilt (the run's piece, not a new post) after
  URL Inspection showed it "Crawled - currently not indexed". New: a direct
  answer up top, "What you pay on top of the creator's fee", and "Quick
  answers". Retitled "Toronto Influencer Rates: What Creators Charge in 2026".
  The platform fee figures (10% by pre-authorized debit, 12.4% by card) mirror
  the homepage FAQ; if the homepage changes, change this post the same week.
  The title carries a year: retitle for 2027 in January, and only move the
  ranges if the founders have seen quotes outside them.
- After PR #24 merges, a founder should use "Request indexing" in Search
  Console on the rates post. If it is still not indexed four weeks after that,
  the next move is merging its unique parts into the Toronto pillar and
  redirecting, not a third rewrite.
- PR #24 now holds three unpublished posts and four expansions of live pages.

## 2026-12-03 update

- `how-to-do-creator-marketing-ugc.md` expanded (the run's piece, not a new
  post): "Hiring UGC creators in Toronto: when local matters" (when a shipped
  product does not need a local creator, when a storefront does, the bio
  search), "What a first UGC test costs" (replaces "Buy in batches"; a $900
  worked test from the rates post's ranges, 30 days of ad rights on all six
  clips, extend the winners), and one rule on genuine testimonials. The
  description now carries "UGC creators in Toronto". The UGC figures mirror
  `toronto-creator-rates.md`; change both together. `influencers-in-toronto.md`
  links to it from the cost section.
- All three pillars and the rates post have now had a second pass. Next
  candidates for a refresh, by evidence: `micro-vs-nano-creators.md` (no
  recrawl since July) and `find-micro-influencers-ugc-toronto.md` (zero
  impressions, owns "find creators Toronto").
- PR #24 now holds three unpublished posts and five expansions of live pages.
  Nothing in it can rank until it merges.

## 2026-12-07 update

- `find-micro-influencers-ugc-toronto.md` expanded (the run's piece, not a new
  post): a direct answer up top, two more search methods (Instagram's
  similar-accounts row, a `site:` Google search), "Keep a list while you
  search", "A first message you can copy" (a full sample DM, the UGC variant,
  one follow-up), "When they say yes" and "Quick answers". The sample DM's
  budget ($150 to $300 for a nano Reel plus Story set) sits inside
  `toronto-creator-rates.md`; change both together. The rates post still owns
  "how to ask for a quote" as a principle; this post owns the copyable message.
- Remaining refresh candidate by evidence: `micro-vs-nano-creators.md` (no
  recrawl since July). After that every live page has had a second pass, and
  the next run should prefer skipping over a third pass until PR #24 merges.
- "how to start influencer marketing" has grown five windows running to 14
  impressions at position 2.9 with no click. The fix (description, four-week
  section) is in PR #24. Do not rewrite the pillar again before it is live.
- PR #24 now holds three unpublished posts and six expansions of live pages.

## 2026-12-10 update

- `micro-vs-nano-creators.md` rebuilt (the run's piece, not a new post) after
  URL Inspection showed it "Crawled - currently not indexed", the second page
  Google has dropped. New: a direct answer up top, "$1,000 spent both ways"
  (table: six nano creators at about $160 against one micro at about $1,000,
  one reel plus one story set each), "Can't decide? Split the first budget",
  and "Quick answers". Retitled with "influencers". The fees mirror
  `toronto-creator-rates.md`; change both together.
- Every live page has now had a second pass. Until PR #24 merges, the next
  runs should log data and skip the content step: Google cannot see any of
  it, and a third pass on unpublished drafts adds nothing.
- After PR #24 merges, use "Request indexing" in Search Console on both
  dropped posts (rates and micro-vs-nano). If either is still not indexed
  four weeks later, fold its unique parts into the Toronto pillar and
  redirect.
- PR #24 now holds three unpublished posts and seven expansions of live pages.

## 2026-12-14 update

- Content step skipped, as the 2026-12-10 note said it should be. PR #24 is
  still open and nothing changed on the live blog.
- "how to start influencer marketing" reached 40 impressions at position 3.2
  with no click (seventh window of growth). When PR #24 merges, watch this
  query first: if it still draws no click two windows after the new
  description is live, test a title that leads with "How to Start".
- The pillar also draws student queries ("for college students", "for
  graduate students"). Do not write for them.

## 2026-12-17 update

- Content step skipped again, for the same reason. PR #24 is still open and
  the live blog has not changed since September.
- "how to start influencer marketing" reached 46 impressions, but its position
  slipped from 3.2 to 3.6, the first backward step in eight windows. The page
  Google is ranking is the August version. Merging PR #24 is the fix.
- No new query appeared this window, so there is no new topic to queue.

## 2026-12-21 update

- PR #24 and PR #28 merged on 2026-12-17. Everything queued since September
  is live. Google's last sitemap download was 2026-12-14, so the three new
  posts are still unknown to it and most expansions are not recrawled.
  `micro-vs-nano-creators.md` came back into the index two days after its
  rebuild went live, which is the first evidence the "direct answer, table,
  quick answers" rebuild pattern works here.
- `influencer-marketing-agency-vs-marketplace-toronto.md` expanded (the run's
  piece, not a new post): a direct answer up top, the do-it-yourself route as
  a third option, a three-column comparison table, "$1,500 spent three ways",
  eight questions to ask a Toronto agency, a note on moving between routes,
  and "Quick answers". Retitled "Influencer Marketing in Toronto: Agency or
  Marketplace?" so the title leads with the target phrase. The agency fee
  figures (10% to 30% of creator spend, retainers of a few thousand dollars,
  minimums from $5,000 to $50,000 and up) are framed as what published
  pricing guides commonly quote, mostly American; we have no Toronto agency
  quotes, and the post says so. The Sixth Degree fee mirrors the homepage FAQ
  and `toronto-creator-rates.md`; change all three together.
- Posts still on their first version: affiliate vs flat fee, KPIs, measure,
  brief, paying in Canada, seeding vs paid, engagement rate, brand deals,
  scam red flags. None has evidence that justifies a rewrite. Do not refresh
  them on a schedule; wait for GSC to show a query or an indexing problem.
- Next runs: prefer skipping until URL Inspection shows the merged pages
  recrawled. Then judge the pillar's "how to start" CTR, the rates post's
  indexing, and whether the food post earns impressions (the gate for the
  beauty and fitness verticals).
- January: retitle `toronto-creator-rates.md` for 2027 (its title carries
  "2026"), and this post's link text to it.

## 2026-12-21 update, second pass (founder request)

- PR #29 and PR #30 merged the same day at the founder's request.
- Founder asked for TikTok Shop Canada coverage. TikTok announced on
  2026-12-09 that the Shop launches in Canada in the first half of 2027.
  Two posts, one per audience, so they do not compete:
  `tiktok-shop-canada-brands.md` (Rohan, target "tiktok shop canada") and
  `tiktok-shop-affiliate-canada-creators.md` (Aaryan, target "tiktok shop
  affiliate canada"). Reciprocal links from the affiliate vs flat fee post and
  the brand deals post.
- The session could not open the TikTok newsroom page or any news site, so
  the facts come from search results that agreed with each other. The posts
  carry no executive quotes, no user counts and no Canadian fees. A founder
  should open the newsroom link before merging.
- These are news pages and go stale. Update both the week TikTok publishes
  Canadian fees, seller rules, creator eligibility or a launch date. That
  update is the third piece; do not write a third post before those facts
  exist. Candidates once they do: a seller fee and margin walkthrough, and a
  "TikTok Shop vs paying a creator" comparison if GSC shows the query.
- News check: from this run on, each run does one search for Canadian creator
  economy news from the past two weeks (platform launches, Competition Bureau
  or Ad Standards changes, CRA changes for creators). Write only when the news
  changes what a Canadian brand or creator should do, and only from sources
  that can be named.

## 2026-12-24 update

- Content step skipped. All 21 sitemap URLs are indexed for the first time:
  the three December posts were crawled on 2026-12-24, and
  `toronto-creator-rates.md` came back into the index the same day. Both
  rebuilt pages are indexed again, so drop the "fold into the Toronto pillar
  and redirect" fallback from the 2026-11-30 and 2026-12-10 notes.
- The influencer marketing pillar is still on its 2026-11-17 crawl, so the
  "how to start" description has not been tested. Do not retitle it until two
  windows after URL Inspection shows a crawl dated after 2026-12-17.
- PR #31 (two TikTok Shop Canada posts) is open and needs a founder to open
  its three source links. Do not add a third unpublished post on top of it.
- Watch next: whether the food post earns impressions now that it is indexed
  (the gate for the beauty and fitness verticals), whether the rates post
  earns any, and `paying-influencers-canada-contracts-tax-basics.md`, which
  has gone 4, 6, 10 impressions over three windows at position 7 with the
  queries hidden. If a query surfaces for it, answer that query on the page.
- First run of January: retitle `toronto-creator-rates.md` for 2027 and
  update link text that quotes its title.

## 2026-12-28 update

- New creator-side spoke `how-to-become-a-brand-ambassador-canada.md` (Rohan,
  target "how to become a brand ambassador in canada"). GSC-driven: four days
  after `influencer-ambassador-program-canada.md` was indexed it drew "how to
  become a brand ambassador in canada" (position 10) and "influencer career
  path canada" (position 11). Those are creators, and that page is written
  for brands. Two impressions is thin evidence; the positions on a page that
  does not answer the question are the reason to act on it.
- What it covers that nothing else does: the three things the title means in
  Canada (event staff, code-and-commission programs, a paid recurring deal),
  the brand's four questions read as a creator's scorecard, a proposal
  message with a three-month bundle price, four checks on application-form
  programs, the terms to read before signing, and the tax change when one
  brand pays you monthly. It links out for rates, pitching, scams, usage
  rights and commission instead of repeating them.
- Reciprocal links added to the brand-side ambassador post and the brand
  deals post. The $175 Reel and the 25% to 100% paid usage uplift mirror
  `toronto-creator-rates.md` and `brand-deals-1000-10000-followers-canada.md`;
  change them together.
- The post links the CRA's page for social media influencers. This session
  could not open canada.ca; the wording ("monetary and non-monetary") comes
  from a search result quoting the page. A founder should open the link
  before merging.
- This overrides the 2026-12-24 note not to add a third unpublished post on
  PR #31. That note assumed no new evidence. The post depends on nothing in
  the TikTok posts and can merge without them.
- `claude/seo-weekly-landing` was merged into `claude/seo-content-drafts` in
  this run because both branches appended to this file and the two PRs
  conflicted with each other. Merge #32 and #31 in either order.
- The waitlist form on the homepage is brand-only (it requires a brand
  website and posts `role=brand`). Creator-side posts therefore send creators
  to a form that does not fit them, with the hello@ address as the fallback.
  A creator option on the form is a founder call, not a blog change.
- Creator-side now has three live or pending spokes (brand deals, scam red
  flags, this one) and the TikTok affiliate post. If two of them earn
  impressions, a creator-side hub page is the next structural step.
- Next run (2026-12-31): retitle `toronto-creator-rates.md` for 2027 and
  update link text that quotes its title. Do it then, not on 2027-01-04: the
  page went from 0 to 18 impressions in the four days after it was reindexed
  and its title goes stale on January 1.

## 2026-12-31 update

- `toronto-creator-rates.md` retitled for 2027 as planned, with the review
  line and the ten links that quote its title. Shipped on
  `claude/seo-weekly-landing` (PR #32), not on the content branch, so it can
  merge before PR #31's source links are checked. The ranges did not change:
  there is no new rate data. If a founder has seen rates move, edit the table
  and `brand-deals-1000-10000-followers-canada.md` together.
- No new post. Three finished posts are waiting in PR #31 (two TikTok Shop
  Canada posts and the creator-side brand ambassador post). A fourth
  unpublished post helps nobody. The next new post waits until PR #31 merges
  or Search Console shows a query with no page.
- After the retitle is live, watch whether the rates page keeps the position
  near 7 it has held since 2026-12-24 and whether a query surfaces. It is the
  only Toronto page earning impressions, and it links to the Toronto pillar
  in its second paragraph.
- Still waiting on a recrawl of both pillars. Nothing to change on either
  until Google has read the December versions.
