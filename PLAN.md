# PLAN — eve-bazaar-appraisal

Status: **draft, waiting for Guus's approval** (2026-12-21; skill boards 2026-12-22; search and price scoring moved into the MVP 2026-12-26). No application code until approved.

Main use (Guus, 2026-12-26): **give a search request** (for example SP range, budget, roles or
ships it must fly) and get the **current Bazaar listings that match, ranked by how good their
price is**. Appraising a single character is the engine under that ranking.

Goal: estimate what an EVE Online character is worth on the official Character Bazaar, so
Guus does not overpay when buying or underprice when selling, and check whether a character
fits a requirement profile (alliance doctrines). Every component of the value is shown, not
one number.

After approval this plan is split into the workbench's standard files (handbook 20):
`docs/PRODUCT.md`, `docs/ARCHITECTURE.md`, `docs/adr/0001-stack.md`, `STATUS.md`, `CLAUDE.md`,
`README.md`, `SECURITY.md`, and one `specs/<slug>.md` per milestone feature. This file is
then deleted (git keeps it).

---

## 1. Research findings (verified 2026-12-21)

### 1.1 Skill injectors and extractors
Source: [EVE University, Skill trading](https://wiki.eveuniversity.org/Skill_trading),
[CCP, Increased skill injector flexibility](https://www.eveonline.com/article/increased-skill-injector-flexibility-coming-on-may-23rd).
No change to these numbers found for 2024–2026.

| Total SP of the character (checked per injector, at the moment it is used) | SP per Large Skill Injector |
|---|---|
| below 5,000,000 | 500,000 |
| 5,000,000 – 50,000,000 | 400,000 |
| 50,000,000 – 80,000,000 | 300,000 |
| above 80,000,000 | 150,000 |

- Small Skill Injector = 1/5 of a Large (100k / 80k / 60k / 30k).
- Extraction needs at least 5,500,000 SP; one extractor removes 500,000 SP and yields one Large
  Skill Injector; a character cannot drop below 5,000,000 SP.
- Not extractable: Infomorph Psychology, Advanced Infomorph Psychology, Cybernetics,
  Command Center Upgrades, Interplanetary Consolidation. Prerequisites of trained skills
  cannot be extracted first (top-down only). Alpha characters may only extract Omega skills.
- Consequence for the floor: the brief's formula `floor((SP − 5.5M) / 500k)` is an upper
  bound. The real count also subtracts the SP in the five non-extractable skills. The model
  computes both and shows the difference.

### 1.2 Market data (ESI)
- Large Skill Injector (type 40520) and Skill Extractor (type 40519): The Forge,
  `GET /markets/10000002/orders/?type_id=…`, filtered to Jita 4-4 (location 60003760).
  Route group `market-order`, limit 12,000 tokens / 15 min, `Expires` about 5 minutes ahead,
  `ETag` supported.
- **PLEX (44992) has no orders in The Forge.** PLEX trades on the global PLEX market,
  region `19000001`. The brief's assumption needs this correction.
- Live check today (Jita 4-4): Large Skill Injector buy 683.4M / sell 721.9M; Skill
  Extractor buy 459.1M / sell 478.5M; PLEX buy 5.20M / sell 5.37M.
- Fees ([EVE University, Trading](https://wiki.eveuniversity.org/Trading#Sales_tax)):
  sales tax 7.5 % × (1 − 0.11 × Accounting) = 3.375 % at Accounting V; broker fee
  3 % − 0.3 % × Broker Relations − standings, 1.5 % at BR V with zero standings. Both are
  settings in the app, defaulting to Accounting V / BR V.

Worked example for the acceptance criterion (50M SP, today's prices, ignoring the
non-extractable skills): 89 extractions.
- *Instant* (sell injectors into buy orders, buy extractors from sell orders, sales tax
  only): 683.4 − 478.5 − 23.1 = 181.8M per extraction → **≈ 16.2B**.
- *Patient* (sell orders for injectors, buy orders for extractors, sales tax and broker
  fees on both): 721.9 − 24.4 − 10.8 − 459.1 − 6.9 = 220.7M → **≈ 19.6B**.
- Injector replacement from zero SP: 10 injectors to 5M + 113 to 50M = 123 Large Skill
  Injectors → **≈ 84B (buy orders) to 89B (sell orders)**.
  The gap between floor and replacement is large, which is exactly why comparables matter.

### 1.3 ESI etiquette ([best practices](https://developers.eveonline.com/docs/services/esi/best-practices/), [rate limiting](https://developers.eveonline.com/docs/services/esi/rate-limiting/))
- Send a user agent with app name/version and contact (email or repo URL). From a browser,
  Chrome drops `User-Agent`, so we send `X-User-Agent`.
- Respect `Expires` / `ETag` (a 304 costs 1 token, a 2xx 2, a 4xx 5). Watch
  `X-Ratelimit-Remaining`; honour `Retry-After` on 429. The legacy error limit (100 non-2xx
  per minute → 420 on every route) still applies; we stop on `X-ESI-Error-Limit-Remain` low.
- ESI answers with CORS headers, so the web app can call it directly. All endpoints we need
  are public (no SSO): `/universe/ids/` (name → id), `/characters/{id}/`,
  `/characters/{id}/corporationhistory/`, `/corporations/{id}/`, `/alliances/{id}/`,
  `/markets/{region}/orders/`, `/markets/{region}/history/`.

### 1.4 Static data (ships, skills, requirements)
CCP now serves the SDE as an API: [sde.evetech.net](https://developers.eveonline.com/docs/services/static-data/)
(JSONL per table, single records as JSON, ETag, `_changes` table). We do not ship the whole
SDE: a build-time script extracts a compact `skills.json` and `ships.json` (required skills
via the dogma attributes requiredSkill1–6 and their levels, skill rank, primary/secondary
attribute) and commits it with the SDE release id. Re-run when CCP releases.

### 1.5 zKillboard ([API wiki](https://github.com/zKillboard/zKillboard/wiki/API-(Statistics)))
- `https://zkillboard.com/api/stats/characterID/<id>/`; trailing slash required; CORS enabled.
- Rules: send `User-Agent` with contact and `Accept-Encoding: gzip`; "do not hammer"; cache
  locally. No numeric limit published. We fetch at most once per character per hour, only on
  request. The current docs page (zkillboard.com/api/docs) is rendered client-side and its
  legal page was unreachable: **verify its terms in a browser before M3**.

### 1.6 Character Bazaar forum (Discourse)
Sources: [Welcome to the Character Bazaar](https://forums.eveonline.com/t/welcome-to-the-character-bazaar/71/1),
[EVE University](https://wiki.eveuniversity.org/Character_Bazaar),
[Character Transfer support article](https://support.eveonline.com/hc/en-us/articles/203465481-Character-Transfer) (updated 2026-03-02).
- `robots.txt` disallows `/search`, `/admin`, `/my`, RSS and a list of SEO bots, but **not**
  category or topic `.json` paths. `/c/marketplace/character-bazaar.json` answers 200 with a
  Discourse `topic_list` (30 per page, title, created/last posted, views, tags). The forum
  guidelines/ToS page could not be read by the fetcher: **verify in a browser before M4**.
- Bazaar rules that feed red flags and reminders: the seller pays the transfer fee
  (currently 20 EUR/USD, card or PayPal); ISK is paid to the character itself, in one
  payment, ISK only; the thread is opened by the character being sold; proof of SP is an
  ESI-verified skill board; the character sits in
  an NPC corp; wallet, kill rights, jump clone locations and character location must be
  disclosed; extracting after advertising counts as a scam; the character must be older than
  14 days; transfer takes 10 hours.
- **Recommended skill boards are SkillQ and QSNA** (added to the rules by ISD on 2023-12-02,
  [topic 430154](https://forums.eveonline.com/t/430154); the older eveisesi Skillboard is no
  longer the one sellers link). Updated 2026-12-22.
- **SkillQ** ([skillq.net](https://skillq.net), source [squizzlabs/skillq](https://github.com/squizzlabs/skillq),
  MIT, active, by the zKillboard author). Everything runs in the browser: a share link carries
  the whole snapshot in the URL fragment (character id, snapshot time, total SP, every skill
  with its level, optionally the queue, wallet, jump clones with implants, notes) plus a short
  signature: `sha256("skillq-share-v2|charId|corpId|corpJoinDate|payload")`. So **we can
  decode a SkillQ link offline, without any request to skillq.net, and verify it against
  public ESI** (current corp and its join date). A signature that no longer matches means the
  character changed corp since the snapshot, or the link was edited: a red flag in itself.
  robots.txt allows reading (`Allow: /`; `ai-train=no`, `use=reference`), and we do not even
  need to read the site.
  - Tested on 2026-12-22 with SkillQ's own decoder on two live Bazaar posts:
    [524171](https://forums.eveonline.com/t/524171) (format 4) decodes to 253 skills and
    57,316,654 SP, exactly what the post claims, signature valid against ESI; it also shows
    the character is in a player corp (98694557), which the Bazaar rules forbid during a sale.
    [518533](https://forums.eveonline.com/t/518533) (format 1, snapshot 2026-09-18) decodes
    to 322 skills and 137,379,862 SP, but its signature no longer matches ESI.
- **QSNA** (qsna.eu): robots.txt allows everything with `Crawl-delay: 10`; the site is a
  JavaScript app, so the skill list sits behind an API we have not looked at, and no terms page
  was found. Deferred: QSNA links are stored as a reference, and the user pastes the list.
- So the skill sheet inputs become, in order: **SkillQ link (decoded locally)**, pasted skill
  list (in-game or EVEMon), manual entry.
- The Discourse JSON is probably not CORS-enabled for other origins, so the later forum
  importer runs as a local Node script (`npm run import:bazaar`), not in the browser.

---

## 2. Existing open source: build on or build new?

| Project | What | License | Activity | Fit |
|---|---|---|---|---|
| [shughes-uk/EveCharacterSearch](https://github.com/shughes-uk/EveCharacterSearch) | Django scraper/indexer of Bazaar threads | MIT | dead since 2017 | Idea reference only (thread → SP/price); old forum, Python |
| [pyfa-org/Pyfa](https://github.com/pyfa-org/Pyfa) | Fitting tool, skill requirements, training | GPL-3.0 | active (Dec 2026) | Reference for formulas; GPL, Python: do not copy code |
| [evemondevteam/evemon](https://github.com/evemondevteam/evemon) | Character/skill planner, skill-plan export format | none stated | last push 2022 | Reference for the EVEMon export format and training-time math |
| [joaomlneto/jitaspace](https://github.com/joaomlneto/jitaspace) | TS monorepo of EVE tools and datasets | MIT | active | Read for ESI/SDE patterns; too large to depend on |
| [lgriffin/ESI.ts](https://github.com/lgriffin/ESI.ts) | Typed ESI client | GPL-3.0 | active | Licence is a burden for a few endpoints |
| [localisprimary/esi](https://github.com/localisprimary/esi) | Generated TS ESI client | **no licence** | active | Cannot be used legally |
| [VladCocan/FitPilotHQ](https://github.com/VladCocan/FitPilotHQ) | Fit/skill readiness in TS | MIT | 2026-04, 1 star | Look at its "can fly" logic; too small to depend on |
| [capsuleers-app/capsuleers.fitting-engine](https://github.com/capsuleers-app/capsuleers.fitting-engine) | Pyfa-parity fitting engine in TS | GPL-3.0 | active | Not needed (we check skills, not fits) |
| Injector calculators (Krylik, nullx27, DevTruce, C4813) | SP/injector math | MIT / none | small | Trivial to write and test ourselves |
| [squizzlabs/skillq](https://github.com/squizzlabs/skillq) | Skill board used on the Bazaar; share-link codec, SDE-derived skill data | **MIT** | active (Dec 2026) | **Reuse**: port its share-link decoder (`js/codec.js`, `share-skill-index.js`) to TypeScript with attribution, and test it against its own fixtures |

**Recommendation: build new, borrow data and specs, not code.** Nothing open source does
Bazaar appraisal, and the pieces that exist are either GPL, unlicensed, dead or a few dozen
lines. What we reuse:
- **CCP's own data**: ESI's OpenAPI spec → typed client generated with
  `openapi-typescript` + `openapi-fetch` (MIT, small; only the ~8 endpoints we call), and the
  official SDE API for skills and ships.
- **SkillQ's share codec** (MIT): ported to TypeScript under `features/skills/data/skillq/`,
  keeping its licence notice; its append-only skill index is copied as data and updated
  from upstream.
- **Formulas** (training time, injector bands) re-implemented from the published rules, with
  tests; Pyfa/EVEMon only as a cross-check.

---

## 3. Architecture

Stack (handbook 30): **Expo + TypeScript, Expo Router, web first**. Feature-first layout;
domain logic is pure TypeScript in `model/`, tested with Vitest without React Native.

```
src/
  app/                      routes: /, /appraise, /comparables, /settings (later /doctrines)
  features/
    skills/      model/ parser (in-game paste, EVEMon export), SP totals, role tags, can-fly
                 data/  skills.json, ships.json (generated from SDE)
    valuation/   model/ extraction floor, injector replacement, comparables band, estimate
    prices/      data/  ESI market client + cache; model/ best bid/ask, fees
    checks/      model/ red-flag rules;  data/ ESI character + corp history, zKillboard
    comparables/ data/  local store; model/ similarity (SP band + role tags)
    listings/    model/ post parser (SP, start bid, buyout, highest bid, status, disclosures)
                 data/  listings.json reader (written by the collector)
    search/      model/ search request, filter, price score, ranking with reasons
  shared/  lib/esi (generated client, user agent, cache, rate-limit guard), errors.ts, i18n/, ui/theme.ts
collector/                 Node + TypeScript, shares features/*/model with the app
  collect.ts               Bazaar JSON → listings.json (+ closed topics → comparables.json)
scripts/
  build-sde.ts             fetch SDE tables → compact JSON (with release id)
```

- **The browser calls ESI and zKillboard directly** (both CORS); prices and lookups are
  cached locally with their `Expires`/`ETag`.
- **The forum is read by a collector, not by the browser** (Discourse very likely sends no
  CORS header for our origin; to be confirmed in M0). See §3.1.
- **Storage:** local only, no telemetry. Handbook default is `expo-sqlite` + Drizzle; on web
  that runs SQLite in WebAssembly. Decide in the stack ADR (risk in §6); IndexedDB via Dexie
  is the fallback for web.
- **State:** TanStack Query for ESI/zKill fetches, component state elsewhere, Zustand only if
  needed.
- **Errors:** one `AppError` (kinds: `parse`, `network`, `rateLimited`, `notFound`), one
  presenter.
- **i18n:** NL and EN keys from day one; light and dark theme via tokens (handbook 30).
- **External data is validated** with zod at every boundary (ESI, zKill, pasted text, SDE).

### 3.1 Search and price scoring (MVP)

**Flow.** Collector (on a schedule) → `listings.json` → app filters it with the search
request → each match gets an appraisal → ranked list with a score and the reasons.

**Collector**, a small Node job, run by a scheduled GitHub Actions workflow (every 3 hours,
about 1 minute per run, so about 240 Actions minutes a month) and runnable by hand:
1. Read `/c/marketplace/character-bazaar.json` (and the next pages while topics are newer
   than the last run). Paths allowed by robots.txt; one request every 3 seconds; ETag /
   If-Modified-Since; user agent with contact.
2. For each new or changed topic, read `/t/<id>.json`: the first post (claims, prices, skill
   board link) and the replies (bids). Never post, never log in.
3. Decode a SkillQ link locally and verify its signature with ESI (§1.6). QSNA or no link:
   the listing keeps the claimed SP only and is marked "skills not verified".
4. ESI per character: age, security status, corp history (the red flags of §4).
5. Write `listings.json` (open topics) and `comparables.json` (closed topics whose title
   shows a sale, per Bazaar rule F.1; marked `confirmed: false` until checked), each with
   the time of the run.

**Search request** (form in the app, and as a JSON file so it can be saved and reused):
SP range, maximum price, required role tags (e.g. "Jump Freighter", "max trade"), ships or
doctrine it must fly now, minimum character age, exclude red flags of level `danger`,
"only verified skill lists".

**Price score** per listing:
- Price used: the buyout if there is one, otherwise the highest bid seen, otherwise the
  starting bid (shown which one).
- `score = fair estimate / price`. Above 1 means cheaper than our fair value. The fair
  estimate is §4's estimate (floor + premium, tuned by comparables).
- Also shown per listing: price as % of the extraction floor and of injector replacement,
  "ISK per useful SP" (only SP in skills the search asks for), and the skills still missing
  with injector cost to close the gap.
- Red flags lower the rank: `danger` goes to the bottom (or out with the filter), `warn`
  is shown next to the score. An unverified skill list never scores above a verified one with
  the same numbers.
- Every score comes with its reasons ("buyout 45B = 2.3 × floor, 0.6 × fair; JF V and
  Rorqual; no flags").

**Where `listings.json` lives** is open question 7: the app must be able to read it, and a
private repo's files are not readable without a token.

**Until the app exists** I can run the same steps by hand in a thread: you give a search
request, I read the current Bazaar listings, decode the SkillQ links and score them. That
also gives us real test data for the parser.

## 4. Data model

```ts
Skill        { typeId, name, groupName, rank, primaryAttr, secondaryAttr, extractable }
Ship         { typeId, name, groupName, requiredSkills: { skillTypeId, level }[] }
SkillSheet   { source: 'skillq' | 'paste-ingame' | 'paste-evemon' | 'manual', rawText,
               skillqSignatureValid?: boolean, snapshotAt?,
               skills: { typeId, level, sp? }[], totalSp, unallocatedSp?, parsedAt,
               unknownLines: string[] }                       // shown, never silently dropped
Character    { characterId?, name, birthday?, securityStatus?, corporationId?, allianceId?,
               corpHistory?: { corporationId, startDate, isNpc }[], zkill?: ZkillSummary,
               fetchedAt }
PriceQuote   { typeId, regionId, locationId?, bestBuy, bestSell, fetchedAt, expiresAt }
FeeSettings  { accountingLevel, brokerRelationsLevel, factionStanding, corpStanding }
Appraisal    { id, character, sheet, prices: PriceQuote[], fees,
               floor:       { extractions, extractionsUpperBound, instant, patient },
               replacement: { injectors, iskAtBuy, iskAtSell },
               comparables: { matches: ComparableId[], low?, median?, high? },
               roleTags: RoleTag[], premium: { tag, rationale }[],
               estimate: { low, fair, high, drivers: string[] },
               flags: RedFlag[], askingPrice?, createdAt }
Comparable   { id, date, totalSp, roleTags, priceIsk, kind: 'bid' | 'buyout' | 'sale',
               sourceUrl?, source: 'manual' | 'forum', confirmed: boolean, note? }
Listing      { topicId, url, title, openedAt, lastPostAt, status: 'open' | 'sold' | 'closed',
               characterName, characterId?, claimedSp?, verifiedSp?, skillBoard:
               'skillq' | 'qsna' | 'other' | 'none', skillqSignatureValid?, startBid?,
               buyout?, highestBid?, disclosures: { wallet?, killRights?, jumpClones?,
               location? }, flags: RedFlag[], collectedAt }
SearchRequest{ name, spMin?, spMax?, maxPrice?, roleTags: string[], mustFly: string[],
               minAgeDays?, excludeDanger: boolean, verifiedOnly: boolean }
ScoredListing{ listing, appraisal, priceUsed: { kind: 'buyout' | 'bid' | 'start', isk },
               score, pctOfFloor, pctOfReplacement, iskPerUsefulSp?, missing:
               { skillTypeId, level, injectorIsk }[], reasons: string[] }
RoleTag      { id, label, rule }        // rule = skills/levels or "can fly any of <ships>"
RedFlag      { id, severity: 'info' | 'warn' | 'danger', message, evidence }
```

Role tags are data (a JSON rule file), not code, so adding "can fly Rorqual" is a data change.

### Estimate logic (first version, will be tuned with real comparables)
- Without comparables: `low = floor.instant`, `fair = floor.patient + premium`,
  `high = min(replacement.iskAtBuy, fair × 1.5)`; drivers say "no comparables".
- With ≥ 3 comparables in the same SP band (±15 %) and overlapping role tags: low / fair /
  high = 25th / median / 75th percentile, clamped to `[floor.instant, replacement.iskAtSell]`.
- The UI always shows all components and which one set each bound.

### Red-flag rules (MVP)
- Security status < −2 → danger. Character age < 14 days → danger (cannot be transferred).
- Corp history: ≥ 3 stints of ≤ 2 days, or only NPC corps for a character older than a year
  → warn; membership of a corp or alliance on a local "known bad" list → danger (list
  maintained by Guus, empty at start).
- Asking price > injector replacement → warn ("cheaper to inject"); asking price
  < 70 % of the instant floor → danger ("possible scam or misread").
- Not in an NPC corp now → warn (must be before transfer).
- Always shown: seller pays the transfer fee; send ISK to the character itself, never to a
  third party; seller claims (remap, implants, jump clones, standings, assets) are listed as
  "unverifiable via public data" unless a public source confirms them.

## 5. Milestones

Every milestone ends with tests green (output shown), `STATUS.md` updated, a PR per feature.

| # | Milestone | Content | Done when |
|---|---|---|---|
| M0 | Project standard | `CLAUDE.md`, `STATUS.md`, `README.md`, `.gitignore`, `.claude/settings.json`, PRODUCT/ARCHITECTURE/stack ADR from this plan, CI (typecheck, lint, Vitest, gitleaks), Dependabot, Expo skeleton | `project-check` reports no open idea/defined items |
| M1 | Domain core (no UI) | SDE build script; price score and ranking; SkillQ link decoder and ESI signature check; skill parser (in-game paste, EVEMon); SP/injector/extraction math; fees; role-tag rules; red-flag rules | Unit tests incl. malformed input; the 50M acceptance numbers reproduced from fixture prices |
| M2 | Collector | Listing post parser (SP, start bid, buyout, bids, status, disclosures); collector job with robots/rate/ETag; ESI checks per character; `listings.json` + `comparables.json`; scheduled workflow | Parser tests on 10+ recorded real topics (incl. cancelled, sold, no link, QSNA); a dry run on the live forum within the rate limit |
| M3 | MVP screens | **Search form → ranked listings with score and reasons**; listing detail = full appraisal (all components, range, flags); single appraisal by SkillQ link, paste or name; live prices with timestamps; comparables table (collected + manual, editable); settings | Both acceptance criteria pass; a saved search ranks recorded listings in the expected order (Playwright on recorded data) |
| M4 | Live checks | zKillboard summary per listing, caching and rate-limit guard in the app | Contract tests on recorded responses; 429/420 handled |
| M5 | Later | Doctrine profiles (YAML) and "value per billion ISK" for a doctrine, ESI price history charts, markdown/PDF report, QSNA decoding (if allowed), notification when a new match appears | Per spec |

## 6. Risks

- **Skill paste formats**: I have no verified sample of today's in-game skill window copy or
  an EVEMon export. SkillQ links cover most Bazaar posts, so this matters less now (Q3).
- **SkillQ format changes**: its share format has had four versions; we pin the ported
  decoder to upstream's fixtures and add a test per version. A link we cannot decode falls
  back to paste.
- **expo-sqlite on web** (WebAssembly, needs special headers for OPFS) can be fragile; the ADR
  may choose IndexedDB for web.
- **Comparables are sparse and noisy** (bids ≠ sales); the estimate stays wide until there are
  enough confirmed sales, and says so.
- **Price spikes**: injector prices move with patches and events; the M4 history chart helps
  judge timing.

- **Forum terms**: the forum's guidelines page could not be read automatically; I check it
  in a browser before the collector runs on a schedule (M2). If automated reading is not
  allowed, the collector stops and search falls back to links you paste.
- **Bid parsing**: bids are free text in replies ("45b", "bid 45 bil", "45.000.000.000");
  the parser shows the raw line next to the number, and a bid it cannot read is not used.

## 7. Open questions for Guus

1. **Profile: tool or app?** You are the only user. As a `tool` (one line in `STATUS.md`)
   the workbench skips the product docs and the design round (UX.md, grey prototype, one
   approval) and we go from M1 straight to working screens. As `app`/`web` (what Expo
   triggers by default), the design round comes before M2. Recommendation: **tool**, web
   only, no store release.
2. **Contact in the ESI/zKillboard user agent**: the repo URL, your EVE character name, or an
   e-mail address? (The repo is private, so a URL alone does not let CCP reach you.)
3. **Samples**: two real SkillQ lists are decoded and saved (§1.6), so this is no longer
   blocking. For the paste fallback I still want one list copied from the in-game skill
   window; it can wait until M1.
4. **Fee defaults**: assume Accounting V and Broker Relations V with zero standings, or your
   trader's real levels?
5. **Starting point for replacement cost**: from 0 SP, or from what a new Omega character
   starts with?
6. **Known-bad list**: do you want to seed it (scam/ganker corps you know of), or start empty?
7. **Where does the collector put `listings.json`?** It is public forum data, but the app
   must read it.
   - (a) A separate **public** repo `eve-bazaar-data` with GitHub Pages: free, and public
     repos get unlimited Actions minutes. Cost: the data (and the collector) are public.
   - (b) This private repo, and the app reads the file with a read-only GitHub token you
     create: nothing public, about 240 Actions minutes a month from your free 2,000.
   - (c) Vercel cron + storage: one more service and account to watch (cost guard).
   Recommendation: **(b)** to start, because it needs nothing public and no new service.
8. **First search request**: which SP range, maximum price and roles or ships? (Also asked
   in the project chat.)
