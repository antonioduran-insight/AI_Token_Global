# AI Token Global — Remediation Log

Working log for the Aug 2026 website audit remediation.
Source: `audits/2026-08-06/report/AI-Token-Global-Website-Audit.pdf` — 90 findings, 17 critical.
Started 2026-08-10. Last updated **2026-10-19** (H1 applied + verified; #36, #47–#50 merged; Amplify `/` 301 live; Brotli confirmed; Sanity write token deleted; index diet Phase 1 reported).

---

## 🟢 Two milestones

### 1. The site recovered — 25/26 September

Sixty-five days of flatline ended overnight. 1 impression on 24 Sept, 25 on the 25th,
252 on the 26th. It came back **stronger than before the collapse.**

| | Before collapse<br>Jul 5–21 | Dead<br>Jul 22 – Sep 24 | Now<br>Sep 26 – Oct 4 |
|---|---|---|---|
| Impressions/day | 295 | 4.7 | **385** |
| Clicks/day | 4.2 | 0.1 | **8.6** |
| Avg position | 16.5 | 33.2 | **10.7** |
| CTR | 1.42% | — | **2.22%** |

Position is the tell. A lifted penalty returns you to 16. Position 10.7 is the
canonical-URL work paying out — ranking credit pooling into one address instead of
three.

**Cause unproven.** Technical fixes landed 18–20 Aug; Google processed them for five
weeks; recovery 25 Sept. Do not claim certainty to anyone.

### 2. Zero false prices on the site — 8 October

High-confidence price mismatches **23 → 0**. First time since the audit began that no
page on aitoken.global carries a price we know to be wrong.

> **⚠️ Correction, 2026-10-13: this milestone only covers prices the scanner could see.**
> The scanner judges a figure only when a `MODELS` name sits within ±100 characters of
> it. Per-token prices with no model named ("each token costs $0.10" = $100,000 per 1M
> tokens) were a blind spot: the sweep found **343 figures in 153 posts**, revised to
> **311** once 32 totals misread as rates were removed ("at $0.001 per token, this would
> cost $2,500"). Figures next to a model *family* that isn't a `MODELS` name ("GPT-4",
> "Claude 3", "Gemini") are a second blind spot, missed by both checks. The analyser now
> has a per-million scale check (`PRICE_SCALE`, $0.05–$100): 247 figures, 107 posts.
> Report: `audits/2026-10-08/per-token-prices.md`. Fix: S7e.

---

## Session status

| | Session | State |
|---|---|---|
| S1 | Conversion plumbing | ✅ #24, #26 |
| S2 | Truth pass — pricing | ✅ #27, #28, #29, #34 |
| S3a | Legal pages — plumbing + English | ✅ Live |
| S4 | Machine layer | ✅ #31, #32, #33 + Amplify console |
| S7a | Content corpus + price scanner | ✅ #35 |
| S7b | Evidence for the publishing decision — decision taken 8 Oct; PR #36 (2 report files) **merged 19 Oct** | ✅ |
| S7c | Price corrections in Sanity | ✅ #37 |
| S3b | Author bylines · legal translations · entity details | 🔵 Unblocked except entity details |
| S7d | Titles/meta — **live 12–13 Oct** (9 pages) · row 10 **applied + live-verified 15 Oct** (#44) · consolidation not started | ✅ / 🟡 |
| S7e | Per-token price sweep — Phase 1 (#39): 16 posts unpublished, vendor-price block rewritten in 4 locales | ✅ Phase 1 · ⚪ Phase 2 parked |
| S8 | **Index triage + retire** — 110 posts unpublished (404), 2 dead-link blocks removed (#41, applied and verified live 13 Oct) | ✅ |
| S5 | Internal linking — Part 2 live (#42, 14 Oct): subscribe box on every article, spread-out related picks, tools row · Part 3 (body links) held until translations · 11 destroyed links still to restore | 🟡 Part 2 ✅ |
| S9 | Title/body language mismatch (es/id) — batch 1 **applied 14 Oct** (#43): 6 posts, 3,860 words, check-dist PASS · es `comparacion-del-consumo-de-tokens-entre-chatgpt-claude-y-gemini` held (false claims; S10 fixed its source text, translation on Antonio's go) · the figures flagged here were fixed by S10 (15 Oct) · next batch decided after batch 1 results | 🟡 Batch 1 ✅ |
| S10 | Accuracy fixes — **applied + live-verified 15 Oct** (#45): 24 posts (6 articles × 4 locales), 108 spans. rest 20/20 + winner 4/4 written and re-read; check-dist 24/24, check-live 24/24. Invented per-token prices, harga $50→correct example, 10 tokens/word, API-key "review", ChatGPT-vs-OpenAI-API pricing/GPT-3.5, RNN/GNN/science-arts removed. Logs, backups `audits/2026-10-15/accuracy-backup-{rest,winner}-*` and check reports committed (#46, merged) | ✅ |
| H1 | Hygiene — **applied 19 Oct 04:51–04:55 UTC**: 13 non-www links in 9 posts → www + slash (re-read OK); 3 duplicate-slug docs unpublished to draft (`cxG6…`, `lT0M…` en; `GWcy…` id) — restorable by publishing the draft in Studio. check-dist + check-live all PASS (both groups). PRs **#48 then #47 merged 19 Oct 05:02–05:03Z**. Logs, backups, check reports → PR #49 (open) | ✅ |
| P1 | Cheap SEO/CLS fixes — **PR #50 merged 19 Oct**: blog index server-renders first page (CLS scroll-scenario 1.008→0.024 desktop; Lighthouse mob 0.010→0.000, desk 0.039→0.030), sitemap drops `/` (653→652), Article JSON-LD author=Org + mainEntityOfPage + og-image fallback + dateModified≥published, x-default on 92 lone posts, use-cases h3→h2 (4 skips). H1 records PR #49 merged 19 Oct. **Open:** 33 posts in clusters without an English version have no x-default — rule decision pending | ✅ · 🟡 x-default rule |
| S6 | Mobile + speed + accessibility | ⚪ Not started |

---

## Snapshot 2026-10-13 — baseline for the 23 November check

> ⚠️ **Caveat for the 23 Nov comparison:** S10 accuracy fixes (once applied) change body text on top pages: id `membeli-token-ai-pemula` (37 clicks, the winner) and its en/es/vi twins, en `token-consumption-comparison-between-chatgpt-claude-and-gemini` (10 clicks) and twins, plus the Claude-pricing, API-key and ChatGPT-API guides in all 4 locales. Note the apply date next to any click/position change on those URLs. S9 (14 Oct, 6 id/es bodies translated) and S7d row 10 (15 Oct, id harga title/meta) also changed these pages.

Data: GSC to **10 Oct** (exported 13 Oct), coverage to **9 Oct**, GA4 to 12 Oct. **All of it predates**
the title changes (live 12–13 Oct), the 16 unpublished posts and the 404 fix. Nothing we did on
12–13 Oct is visible yet.

**Search, 3 months:** 165 clicks, 8,914 impressions. Last 28 days: 116 clicks, 5.8K impressions.
Week 26 Sep–2 Oct: 67 clicks, 2,783 impr, pos 10.5. Week 3–9 Oct: 41 clicks, 2,673 impr, pos 10.4.
Daily impressions drifted 511 (1 Oct) → 298 (10 Oct); too early to call a trend.

**Concentration:** `/id/blog/membeli-token-ai-pemula/` = 37 clicks (22%). Indonesia 63 clicks (38%, CTR 4.45%,
pos 8.2). US 1,611 impr / 9 clicks / pos 19.8. Vietnam 24 clicks, pos 14.6. Brand query `aitoken` sits at
pos 5.2, `ai token king` 7.4.

**Index (the risk):** indexed **608 (24 Jul) → 536 (5 Sep) → 433 (22 Sep) → 349 (5 Oct)**. Not indexed 1,878.
Each fall matches a jump in "crawled, not indexed": 22 Sep 89→202 (indexed −101); 5 Oct 202→286 (indexed −84).
So Google is dropping pages it used to show. 150 of the 286 had impressions in the 3-month window
(1,229 impr, 19 clicks). 255 are live posts; **vi 84 of 161 posts (52%)**, en 59/192, es 54/183, id 53/183.
22 are site pages (claude-api, chatgpt-api, compliance, user-guide, api-compare, vi/id blog indexes…).
Sitemap lists 777 pages; Google knows 2,227 URLs.

**The other two lists are not problems:**
- 404 (615): every URL last crawled 25 May–14 Aug, none since. ~250 are cross-locale slugs (an English slug
  under `/es/`), the rest old machine-translated slugs. 17 of them still got 239 impressions / 4 clicks:
  a 301 map is not worth it. Leave alone.
- Redirect (778): ~585 healthy (apex host or no trailing slash → 301). ~190 were soft 404s from the old
  catch-all; expect redirect to shrink and 404 to grow over the next weeks. That is the fix showing.
- **Never press VALIDATE FIX on either.**

**Baselines for the retitled pages** (impressions / clicks / position, www + apex combined):
en calculator 306/0/16.8 · en cutting-off 232/1/8.8 · en claude-token-pricing-guide 232/0/10.6 ·
es cutting-off 154/0/8.0 · en ai-token-vs-quota 170/1/6.4 · en claud-api-vs-chat 111/3/7.3 ·
es calculator 65/0/~15 · vi calculator 23/0/40.4 · id calculator 92/5/6.3 (title unchanged, meta fixed).
⚠️ **`/en/blog/claud-api-vs-chat-version-use-cases/` is itself in "crawled, not indexed".** If Google
drops it, its title result is meaningless. Treat it as confounded.

**Analytics:** GA4 1 Jul–13 Oct: Organic Search 135 sessions, Direct 82, Organic Social 36, Referral 3.
Last 4 weeks: 50 active users, 69 organic sessions of 79. **Key events = 0 on every channel**: no conversion is
recorded, so nothing is tied to a sale. Some "direct" is probably the team (Taipei districts in the city list).
GA4 undercounts vs GSC (135 vs 165), probably the consent banner. Calculator: ~4 users in 4 weeks.
Cloudflare (Core Web Vitals only): LCP 97% good, INP 88%, CLS 81%; worst shift is the blog index cards
(`#post-grid a.post-card`, 0.648). Samples tiny; a cheap front-end fix, not a ranking lever.

**Cause of the 26 Sep recovery is still unproven** (see milestone 1). Do not claim it.

**Check date: 23 November 2026** (six weeks from the 12 Oct deploy; an earlier note said 19 Nov, which
counted from 8 Oct). Compare the retitled URLs above, 28-day clicks (hold above 116), indexed count
(stop the fall), not-indexed count, calculator position.

### Progress tracker

Done
- [x] Titles/meta live for 9 pages (12–13 Oct)
- [x] Per-token Phase 1 applied; 16 posts unpublished, return a real 404
- [x] Amplify soft-404 catch-all deleted (missing paths now 404, empty body)
- [x] `useCdn` fix (#40) merged; live es page verified clean 13 Oct 07:00 UTC
- [x] Triage of the 286 done 13 Oct (271 pages after apex/www/slash folding): KEEP 153 · MERGE 4 · RETIRE 106 · already retired 8 → `audits/2026-10-13/not-indexed-triage.csv` (read-only; nothing applied)
- [x] S8 retire applied 13 Oct: 110 posts unpublished (RETIRE 106 + MERGE 4, no redirects; 40 impr, 0 clicks) + 2 reading-list blocks deleted (vi/id `b39`), one transaction, 0 skips. Verified: local `--check-dist` 110/110 absent; live check 08:15 UTC (all 110 → 404, sitemap 652 URLs with 0 retired, kept pages 200). Backups and log in `audits/2026-10-13/` (#41). Rollback = Publish in Studio.
- [x] S5 Part 2 live 14 Oct (#42): subscribe box at the end of every article (MailerLite test passed, row deleted), related picks spread across each locale, "Useful tools" row. Orphan list (0–1 contextual links) 142 → 64; calculator inbound links 5 → 129–171 per locale. Report: `audits/2026-10-14/internal-links-audit.md`
- [x] MailerLite `+mltest-` rows deleted

Next, in order
- [x] Triage the 286 → S8 (done)
- [ ] Consolidate the 19 near-identical-title groups, after the triage decides which survive
- [x] Translate `id/harga-token-claude-antropik-api` (S9 batch 1, 14 Oct), then unhold row 10 → S7d (applied + live-verified 15 Oct, #44)
- [x] ~~Translate the bodies of the top es/id pages that are still English — first `id/blog/membeli-token-ai-pemula`~~ → S9 batch 1 (14 Oct, 6 posts incl. the winner). Batch 2 = remaining es/id English bodies (recount after S8; the old ~107/151 figure predates the retire). Then S5 Part 3 (body links)
- [ ] S5 leftovers: 10 near-orphan site pages (`user-guide`, `compliance`, vi/id `ai-trends`); 7 en posts just under the 600-word floor (e.g. `why-long-conversations-use-more-ai-tokens`)
- [ ] GA4: key events (subscribe, calculator use, click to buy) + internal-traffic filter
- [ ] Re-export Performance, last 28 days only, to see whether apex URLs still appear
- [x] Antonio: short-expiry Sanity write token deleted (19 Oct)
- [ ] Weekly Monday scoreboard: clicks, impressions, indexed, not-indexed, avg position
  - **19 Oct:** GSC 28d **147 clicks · 7.93K impressions · CTR 1.9% · avg pos 10.6**. Indexed **333 as of 12 Oct** (predates S8 retire, S10 accuracy, H1 hygiene — not yet reflected).
- [x] **Live curls, 19 Oct (9 URLs) → Amplify, 19 Oct:** `/` → `/en/` **301 added, live, verified after redeploy**. Brotli **confirmed** (111 KB → 18.8 KB).
- [ ] **404 page — parked, low priority.** Tried `/<*>` → `/404.html` as type `404 (Rewrite)`: Amplify turned it into a **302 to /404.html**, so it was removed. Dead URLs are back to plain 404 with a 0-byte body. Next: research the proper way to serve dist/404.html with status 404 on Amplify.
- [ ] **Index diet (Prompt B) — PR #51 open, dry run only (19 Oct).** 203 es/id English bodies → **169 NOINDEX_INTERIM** (es 80, id 89) · **34 PROTECTED** (28d ∪ 3-month traffic). Dry run 169 writes, 0 skips (draft guard unchecked without token). Sitemap 652 now → expect 483 after apply + rebuild. Legal es/id/vi fallbacks stay KEEP (separate PR). 10 S7e posts not in table (listed in noindex-dryrun.md). Antonio runs: `SANITY_TOKEN=… node scripts/patch-interim-noindex.mjs --apply` → rebuild → `--check-dist`. Undo: `--revert --apply`.
- [ ] 23 Nov: compare against this snapshot. **Caveat:** #42 (14 Oct) added many internal links to the calculator and the retitled pages, so the title effect cannot be isolated; the id winner's related box also changed, and S9 (14 Oct) + S10 (15 Oct) changed its body text. Watch the winner's clicks weekly. **Rollback if they drop:** restore the body from `audits/2026-10-15/accuracy-backup-winner-2026-10-15T083659/yOXF1XBkRH6Ae7xNfilhJt.json` (pre-S10; the pre-S9 body is in `audits/2026-10-14/translate-backup/`) and reverse the related-posts change: commit `04661de` exists only on branch `antonioduran/s5-internal-linking` (main has it inside squash `000276e`, #42, with the subscribe box), so reverse-apply its diff (`git show 04661de | git apply -R`) rather than `git revert`. Keep that branch

Later: vi market (after triage) · brand query / entity details (S3b) · blog-card layout shift · Phase 2 per-token ·
stale-model price sweep · two posts sharing a slug in one locale (build warns:
`id/memahami-mekanisme-token-ai`, `en/ai-token-pricing-models-comparison`) · 90 Portable Text nodes render as nothing.

**Do not:** publish piles of new posts into a shrinking index · touch the home pages · judge by week-to-week clicks.
(The do-not-touch rule on `/id/blog/membeli-token-ai-pemula` and `buying-ai-tokens-for-personal-use` is **lifted 16 Oct**: both were edited body-only with Antonio's approval, S9 on 14 Oct and S10 on 15 Oct. Titles, meta and slugs of both remain unchanged; `DO_NOT_TOUCH` in `scripts/patch-titles-meta.mjs` still guards their titles/meta.)

---

## What happened on 8 October

Applied to Sanity, every write re-read and verified:

- **Unpublished 4 posts** — the GPT-5.6 Sol price-cut cluster, all locales.
  Zero impressions in 90 days each, ~50 stale figures, premise no longer true.
  Moved to draft, recoverable from Studio.
- **Replaced 5 sentences** — Gemini 3.1 Pro "$0.020 per token" (= $20,000/M against a
  real $2) in 4 locales, plus the cancelled Sonnet 5 rise in `aitk-en-155`.
  es and id had been carrying the block in untranslated English; both now have real
  Spanish and Indonesian.
- **Deleted 5 blocks** — "Further reading" entries whose entire content was the linked
  headline *"Sol Down 20%+, Terra Down 20%, Luna Down 80%"*. Unlinking would have left
  the false claim as plain text. Every list keeps at least one other entry.

Verified in `dist/`: no `$0.020 per token`, no `$4.00 input / $20.00 output`, all four
Sol URLs gone.

---

## Verified pricing

| Model | Input | Output | Checked |
|---|---|---|---|
| GPT-5.6 Sol | 5.00 | 30.00 | **2026-10-07** |
| GPT-5.6 Terra | 2.00 | 12.00 | **2026-10-07** |
| GPT-5.6 Luna | 0.20 | 1.20 | **2026-10-07** |
| Claude Opus 5 | 5.00 | 25.00 | 2026-09-03 |
| Claude Sonnet 5 | **2.00** | **10.00** | 2026-09-03 |
| Claude Haiku 4.5 | 1.00 | 5.00 | 2026-09-03 |
| Gemini 3.1 Pro | 2.00 | 12.00 (over 200K: 4.00/18.00) | 2026-09-03 |
| Gemini 3.5 Flash-Lite | 0.30 | 2.50 | 2026-09-03 |

**Sonnet 5 is $2 / $10.** The announced rise to $3 / $15 on 1 September was **cancelled**.
PR #34 removed it; merged 2026-10-07 as `44475c8` after sitting open for a month.

**`PRICING_LAST_CHECKED` is gone as a single global date** — it lied about seven models
every time one was checked. Replaced with per-model `lastChecked`; the exported constant
now derives as the oldest date across all models so it can never overstate freshness.
Each pricing block displays the oldest date among the models it lists, so every block
currently reads 3 September. Per-row dates is the follow-up that makes the OpenAI check
visible.

**Sol is now in `MODELS`** at $5.00 / $30.00. It had never been there — our most-written-
about model was the one the price checker was blind to, which is exactly why the false
25 August article was never caught mechanically. Adding it resolved 72 unverifiable
figures. Note it renders on api-compare and the home comparison table **but not** on the
token calculator (which picks three models by name) or `ApiModelPage` (which has its own
`ALL_MODELS` list).

**Rule:** never publish a price from an aggregator. Move that model's `lastChecked` in the
same commit as any price change.

---

## The content scan — what 723 posts actually look like

Built from Sanity via GROQ, not by crawling the site. `scripts/build-content-corpus.mjs`
→ `scripts/analyse-content-corpus.mjs`. Rerunnable, read-only.

**There is no duplicate-article problem.** Highest body similarity across 65,241
same-language pairs is **0.029**. Statistically, no two articles resemble each other.
Cross that worry off — the problem is wrong and stale, not repeated.

**But there is a near-identical-title problem.** 19 groups covering **95 posts** share
their first three words. Biggest: en "understanding ai token" (18 posts), vi "hiểu về
token" (10), en "understanding ai tokens" (8). Eighteen pages competing for one query.

**Stale markers:** 100 posts. GPT-4 (68), Claude 3 (46), the year 2023 (35).

**Structure:** 40 posts have no `translationKey`; 12 have empty blocks; none under 400
words; all have headings.

---

## GSC, 3 months to 2026-10-07

- 158 clicks, 9,392 impressions
- **450 canonical paths appeared in search; 401 of them blog posts**
- **351 of 723 posts have never surfaced once**
- 345 of 401 blog paths earned zero clicks

| Locale | Paths seen | Clicks | Impressions |
|---|---|---|---|
| en | 136 | 47 | 4,982 |
| es | 116 | 13 | 1,394 |
| id | 89 | **48** | 1,358 |
| vi | 104 | 28 | 1,157 |

**Indonesia 50 clicks @ 4.19% CTR · Vietnam 28 · Spain 11 · United States 5 (from 1,714
impressions, 0.29% CTR, position 22.7).**

Converting queries are purchase-intent: `beli token ai` **position 2.75 / 19.2% CTR /
14 clicks**, `mua token ai`, `buy token ai`, `beli token ai murah`.

Top page sitewide is `/id/blog/membeli-token-ai-pemula/` — 20 clicks, 15.2% CTR.

Per-page table: `gsc-traffic-by-page-2026-10-07.csv`.

### Coverage, same date

| Status | Pages |
|---|---|
| Not found (404) | 615 |
| Page with redirect | 774 |
| **Crawled — currently not indexed** | **202** |
| **Discovered — currently not indexed** | **173** |
| Duplicate, Google chose different canonical | 19 |

**On 22 September Google dropped 101 pages from the index** (534 → 433). Three days later
traffic returned. The site got smaller and traffic went up eighty-fold.

375 pages Google actively declines to index — and for 173 of them it won't even spend the
crawl. **You cannot add traffic by adding pages to a queue Google has stopped reading.**

---

## The publishing decision — settled 8 October

**149 posts published since 22 July have earned 4 clicks between them.**

| Published | Posts | Impressions | Clicks | Impr/post |
|---|---|---|---|---|
| Before 22 Jul | 574 | 6,517 | 110 | 11.4 |
| 22 Jul – 31 Aug | 77 | 323 | 3 | 4.2 |
| 1 Sep onwards | 72 | 119 | **1** | 1.7 |

Of the top 20 pages by clicks, **14 predate 22 July and none postdates it.** The recovery
is carried entirely by content that already existed.

Age isn't the explanation — the middle bucket has had 6–11 weeks and earned three clicks.

Publishing never actually stopped. A gap 31 Aug – 13 Sep, then **20–24 posts a week from
14 September**, same count in every locale: the original full rate, not the one-a-week
Frank approved. Recovery began 11 days *after* full-rate publishing resumed, so the new
posts neither caused it nor prevented it.

**Agreed policy:** one new article a week, **English only**. Translate later, based on
performance. **Bar: 25+ impressions in six weeks.** Measure impressions, not clicks — at
these volumes clicks are zero either way and nothing would ever qualify. Two weeks is not
long enough to tell anything.

---

## Next — ranked by evidence

1. **Consolidate the 95 near-identical-title posts.** 19 groups. Eighteen pages competing
   for one query means Google picks one and ignores seventeen. Same lesson Google taught
   us on 22 September.
2. **Internal linking (S5).** _Part 2 done 14 Oct (#42); Part 3 (body links) and the 11 destroyed links still open._ Average position 10.7 is the bottom of page one — one push
   short. Links are the push, and they're how 173 uncrawled pages get found. 11 documents
   also lost their links entirely in August and were never repaired.
3. **Titles and meta where impressions already exist.** _Done 12–13 Oct (S7d, 9 pages) + row 10 on 15 Oct; now waiting on data, first signal ~26 Oct._ `/en/token-calculator/` —
   **374 impressions, 1 click**, position 17.4. Queries `ai token calculator` (48 impr,
   pos 14.5) and `token calculator` (46, pos 21.1) both at zero clicks. Fastest return of
   anything on this list: 1–2 weeks.
4. **Retire what Google has already rejected.** _Not resolved: S8 (13 Oct) retired 110 of the "crawled, not indexed" list; this "discovered, not crawled" list of 173 was never triaged._ The 173 "discovered, not crawled" cost
   zero traffic to remove — Google has already decided. This is no longer a gamble.
   The earlier "hold until November" caution applies to *ranking* pages, not these.
5. **Follow the market that's winning.** id earns 30% of clicks from 14% of impressions.
   The US gives 1,714 impressions and 5 clicks at position 22.7. Pick EN topics from what
   Indonesian and Vietnamese buyers search, so translations land on winnable queries.
6. **Models we don't cover.** ATK sells Qwen, GLM, Seedream, Sora, Kling; the site covers
   three Western text providers. The one place genuinely *new* articles make sense.
7. ~~**Translate `id/harga-token-claude-antropik-api`**, then un-hold S7d row 10.~~ Done:
   body translated 14 Oct (S9, #43), title/meta live 15 Oct (#44), calculation fixed 15 Oct (S10, #45).
8. **Sweep for normal-scale prices next to stale model names.** Figures beside GPT-4,
   GPT-4o, GPT-3.5, Claude 3, Claude 2 or Gemini 1.x ("OpenAI's GPT-4 charges $0.03 per
   1,000 input tokens") in roughly 100 posts. Neither scanner catches these: the price
   check only matches current `MODELS` names, the per-token sweep skips any figure with a
   model family nearby, and `PRICE_SCALE` passes them because $30/1M looks plausible.
   Added 2026-10-13.
9. **S10 follow-ups (added 2026-10-15).** (a) Translate held es `comparacion-del-consumo…`
   from the fixed en text — on Antonio's go. (b) S9 batch 2: es/id copies whose body is still
   English, incl. the 6 S10 touched (es compre-tokens, es claudetokenprecioguia, es
   entendiendo-tokens-de-ia-y-claves-api, es obtener-clave, id menggunakan-api-chatgpt, id
   perbandingan-konsumsi). (c) S7e Phase 2: ~20 other posts with invented generic per-token
   prices. (d) GPT-3.5 mentions: 76 spans in ~25 posts (fold into item 8). (e) Thin-post rule:
   locale threshold for id (510) proposed 14 Oct, not applied. (f) Item-1 winner still uses
   the "tokens as currency" analogy (`f9ai9hem`).

---

## Environment facts — don't rediscover these

- **Stack:** Astro 6, `output: 'static'`. Content in **Sanity**, not the repo.
- **Hosting:** AWS Amplify. **DNS:** Route 53. `www.aitoken.global` → CloudFront.
- **No server, no serverless function.** Forms POST to third parties.
- Redirects and headers are Amplify **console** settings — invisible to git.
- **Redirect rules as they behave (checked 2026-10-13, after the catch-all was deleted):**
  one rule, apex → www **301** (`https://aitoken.global/en/` → `https://www.aitoken.global/en/`;
  plain `http://aitoken.global` takes two hops, 301 to https apex, then 301 to www). Missing
  paths on www return a real **404** from CloudFront, but with an **empty body**: the branded
  `dist/404.html` is not served. A path without its trailing slash gets **301** to the slash
  (`/en/token-calculator` → `/en/token-calculator/`). `/robots.txt` and `/sitemap-index.xml`
  return 200; there is no `/llms.txt` (404 is correct).
  **Lesson:** Amplify's "404 (Redirect)" type answers **302** → target, and the target page
  then serves 200, so a `/<*>` catch-all with it turns every missing URL into a soft 404.
  The old catch-all (302 → `/index.html`) did the same, pointing at the home page,
  until 2026-10-13 (start date unknown), including for every unpublished post.
- Publishing in Sanity triggers a rebuild. So do API writes. ~9 min for ~760 pages.
- Merge style: squash. Locales en/es/id/vi. zh-CN roadmap, not shipped.
- `npm test` — 56 cases. `scripts/check-astro-compile.mjs` catches an
  `@astrojs/compiler` 4.0.0 offset bug; real fix is Astro 7.
- Schema changes need `npx sanity deploy` from `studio/`.
- **594 published posts** (Sanity, 16 Oct; was 723 before S7e Phase 1 and the S8 retire). Plus 50 published non-post documents (12 apiModelPage, 4 per page type × 9 types, 2 legalPage).
- Corpus: `node scripts/build-content-corpus.mjs && node scripts/analyse-content-corpus.mjs`
- `content-corpus.json` (8.2 MB) is gitignored; findings CSV and MD are committed.

---

## ⚠️ Prices still live in three places

`src/lib/pricing.ts` was built in August to be the single source of truth. It isn't:

- `ApiModelPage` carries its own **`ALL_MODELS`** list
- The **token calculator** picks three models by name, so Sol isn't in it

Both bypass the price checker entirely. **This is the next structural job.**

Also unpriced and therefore unverifiable: **GPT-5.6 Cyber** and **Codex** — the site
quotes prices for both. Currently on the analyser's can't-check list, which is honest but
not a fix.

---

## ⚠️ ATK pricing discrepancy — still unanswered

| Model | OpenAI's own page | ATK "official" | ATK charges |
|---|---|---|---|
| GPT-5.6 Sol | $5 / $30 | $10 / $45 | 10 / 45 credits |
| GPT-5.6 Luna | $0.20 / $1.20 | $2 / $9 | 2 / 9 credits |

Claude models match perfectly — OpenAI models specifically. Either the catalogue is wrong
or ATK charges up to 10× market. Azure hosting does not explain 10×.

**The compare page cannot show ATK prices until this is answered.** 1 ATK credit = 1 USD.
ATK is not cheaper than market; the honest pitch is convenience and cost tracking.

---

## Waiting on other people

- **Company entity details** — registered legal name, address, company number, **and
  jurisdiction**. Three placeholders are visible on the live legal pages.
- **ATK team** — explain the OpenAI pricing rows above.

## Waiting on Antonio (small)

- Terms document has no H2 headings, so no sidebar. Ten lines in Studio.
- The **weekly price monitor** — asked five times whether it ever ran. The Sonnet rise and
  the Sol cut were both found by hand. Either it never ran or nobody read it.
  The analyser now does this job properly; the monitor should either be pointed at it or
  switched off so it stops looking like coverage we don't have.

---

## Held — tracked, not forgotten

**Content / data**
- `pricingReference` is still hardcoded prose in 4 locales with a hand-typed date.
  **It will drift again.** Should render from `MODELS`
- Internal links inside Sanity bodies use absolute URLs on the **non-www host**, so every
  one takes a 301 hop. The August canonical fix touched site code, never article bodies.
  **Measured 16 Oct: 13 links in 9 posts** (en 6 in 3, es 3 in 2, id 2 in 2, vi 2 in 2), all `https://aitoken.global`, all targets live; 7 of all 17 internal links also lack the trailing slash. Fix waits for approval
- Empty Portable Text block in `pricingReference` → stray `<p></p>` on **9** model pages, not 3: claude es/id/vi (`5238fce88eab`, `4a3c6857388d`, `a3d6a0c660e3`), chatgpt es/id/vi (`81e920388cbe`, `a9f083a1c4f6`, `30bd96614da6`), gemini es/id/vi (`cd299a51fa2d`, `7267974371fc`, `113c9622cadb`). Plus 19 empty blocks in 11 posts. Audited 16 Oct; fix waits for approval
- 2 duplicate slugs, documents live but unreachable:
  `en/ai-token-pricing-models-comparison` (3 docs) and
  `id/memahami-mekanisme-token-ai` (2 docs). Audited 16 Oct: the page body comes from the lowest `_id` (unordered `[0]`), the hreflang from a different cluster. Proposal: unpublish the unreachable docs to draft; waits for approval
- 11 Sanity documents lost their link `markDefs` → fold into S5
- 29 GSC rows match no current post; the top is an old es Claude-usage slug with 249
  impressions. Worth one look
- Legal page translations — 6 documents. English fallback covers them
- 22 posts carry `imagePrompt` scaffolding. Harmless; tidy-up only
- Author bylines — 723 articles, none named. "Reviewed by [name]" is the honest option

**Code / infra**
- Blog pagination uses `href="#"` for JS controls; should be `<button>` → S6
- Context and modality columns missing from compare — blocked on Gemini context windows
- Astro 7 upgrade would remove the compiler workaround
- `audits/2026-08-06/` committed at last — **text only, 87.6 MB → 2.9 MB.** The
  screenshots (~83 MB) are gitignored and **exist nowhere but Antonio's laptop.** Single
  point of failure for the original audit evidence
- Leftover Resend/SES records in Route 53, origin unknown
- `insight-software.com` registered as a MailerLite sending domain, unauthenticated
- `docs/blog-pipeline-handoff.md` describes a video-scraping pipeline that no longer
  exists. Should be rewritten or deleted

---

## Lessons that cost us time

- MailerLite's wizard showed green ticks for DNS records that did not exist.
- Route 53 "Create record" needs the final **Create records** button pressed.
- Declined MailerLite's offer to take the **AWS root password**.
- `no-cors` responses are opaque — success proves the request left the browser, nothing more.
- Amplify's `customHttp.yml` needs its own YAML structure.
- **The audit under-described problems twice.** "Wrong prices" was "every model retired".
  "Two blockchain articles" was five plus translations.
- **"Page with redirect" climbing was the fix working.** 508 → 672 → 774 was duplicates
  being retired. Never press VALIDATE FIX on it.
- **I read totals instead of shape.** The 22 July collapse was visible in an export I had
  on 13 August and I found it on the 20th.
- **Seven of my own claims were wrong and got corrected by looking:** `articleNumber` is
  not unique; the whitespace bug was in the Sanity data, not the serializer; "Unknown
  block type" was hidden, not visible — but concealed real content loss; the first
  compliance list was written for an enterprise programme and handed to a blog; a stale
  WebFetch cache had me reporting live Sanity edits as missing; I wrote Sonnet 5 at
  $3/$15 into this log on the day #34 was still open saying otherwise; and —
- **The 25 August Sol article was true when published.** I called it fabricated four times
  and pushed hard for it to be deleted, on the strength of a price check run on 11 August,
  two weeks *before* the cut I was denying. The cut was real; it expired. The article was
  stale, not false. **Re-check the check before repeating a claim.**
- **Claude Code has now pushed back correctly eight times.** Every objection has been worth
  reading. The last one — that unlinking would leave the false headline as plain text in
  five posts — caught a mistake that would have defeated the whole exercise.
