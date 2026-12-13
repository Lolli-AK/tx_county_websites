> This is the earlier, full-length README, kept for the detail behind each
> design choice. Counts and dates in it are from when it was written (mostly
> August–October 2026) and are not kept up to date. For using the repo, start
> with the main [README](../README.md).

# tx-county-watch

Snapshots a fixed set of **Texas county election web pages** on a schedule and
stores each run as a **git commit**, so their content can be **diffed over time** —
specifically to see how pages change **before and after an election**.

This is the ["git scraping"](https://simonwillison.net/2020/Oct/9/git-scraping/)
pattern: one commit per run, `git diff` / `git log` are the history UI.

Design priorities (in order):

1. **Lightweight, text-based, diff-friendly artifacts.** No PDFs, screenshots, or WARC.
2. **Deterministic output** — re-running against an unchanged site produces a **zero diff**.
3. **Git is the datastore.** History lives in commits, not dated folders.

Scope: **all 254 Texas counties** — the complete set. Counties carry a `batch`
label recording only how their homepage was obtained; the running code treats all
254 uniformly from `manifest/targets.csv`.

| batch | counties | Phase 1 starting point |
|---|---|---|
| **1** | 24 | homepages pre-verified; only the 4 election page types needed discovery |
| **2** | 100 | nothing verified — homepage *and* 4 election pages discovered |
| **3** | 130 | nothing verified — homepage *and* 4 election pages discovered |

Everything after Phase 1 — artifacts, normalization, rendering, storage, cadence —
is **identical for every batch**; they all run through the same pipeline.

**Nothing hardcodes a county list or count.** `manifest/counties.csv`
(`county, seat, batch, homepage`) is the seed of truth and `manifest/targets.csv`
is what the pipeline iterates; the count is always `len(manifest)`. Adding,
removing or correcting a county is a **manifest edit, not a code change** — see
[Editing the manifest](#editing-the-manifest). (The two `scripts/_build_*.py`
files are one-shot generators kept as provenance for how the seed was assembled;
they are not part of any run.)

---

## What it captures

Six target page types per county:

| type | what |
|---|---|
| `homepage` | county front page (alert banners, election countdowns) |
| `elections` | elections / voter-info landing page |
| `voter_registration` | how to register / update a registration — **often on the tax office**, see below |
| `polling` | polling locations / vote centers |
| `early_voting` | early voting schedule & locations |
| `results` | election results / returns — **usually a third-party portal on another domain, JS-rendered** (tagged `external`) |

`voter_registration` was added last, after the other five had been snapshotting
for months, to make the non-citizen-voting flag answerable — see
[The non-citizen-voting flag](#the-non-citizen-voting-flag). It is discovered by
its own script (`discover_registration.py`), not by re-running
`discover_pages.py`, so retuning the scoring for it cannot churn five page types
that are already stable and audited.

**The Texas trap in this page type.** In most counties the Tax
Assessor-Collector is also the voter registrar, so the registration page lives
inside a tax office that *also* registers motor vehicles, boats and trailers.
Unweighted, a crawl for "registration" lands on vehicle renewals far more often
than on voters, and the negative weights in `PATTERNS["voter_registration"]`
exist almost entirely to prevent that. When it works, it works well: Harris
resolves to `hctax.net/Voter/Registration` and Travis to
`tax-office.traviscountytx.gov/voters`, which is genuinely where those counties
put it.

**Why this type needs four gates and the other five don't.** Its first 254-county
sweep found 139 pages and about 66 of them were wrong. Link text and a URL are
enough to *find* a candidate and never enough to *accept* one, because the word
"register" is load-bearing in three other parts of a county's website:

| gate | what it rejects | scale of the problem |
|---|---|---|
| negative weights | a county auditor's monthly **check register** — the list of cheques the county wrote — plus payroll and EFT registers, vendor registration, storm-shelter registries, reverse-911 sign-up | 25 counties were assigned an accounting page |
| non-county hosts | `txapps.texas.gov` (the state's own application), `www.texas.gov`, advocacy and commercial explainers, Laserfiche/Acrobat document viewers | 14 counties shared one statewide URL |
| the page's own prose | anything whose text, with every `<a>` removed, never discusses registering to vote | a county CMS repeats "Voter Registration" in the sidebar of *every* page, so a check register mentions it as often as the real page |
| whose page it is | another county's registration page | Van Zandt was assigned Henderson County's; Starr got Harris County's tax office |

Two of those are subtler than they look. The statewide hosts are matched **with
their prefix** (`www.texas.gov`, not `texas.gov`) because the state domain also
hosts real county sites — `hoodcounty.texas.gov`, `wheelercounty.texas.gov`. And
the last gate cannot be a URL test: Harris County's own registrar really is
`hctax.net`, which names neither the county nor its seat, and Starr County linked
that very page. Only the prose separates them, because it says "Harris County" and
never "Starr".

Every one of those false positives scored 5–6 against a threshold of 12 and was
accepted anyway, marked `weak-score`. For this page type a sub-threshold match is
noise rather than something to review, which is why the gates reject instead of
flag. The one exception is a page whose body is entirely links — Waller's
"Quicklinks" page leaves 183 characters of address and copyright after the anchors
come out — where an explicit `voter.registration` in the county's own URL path
counts as the evidence. Bare "register" never does.

Not every county has a distinct page for every type. Small rural counties often
fold everything into one page or post PDFs (out of scope). **A missing target is
expected data, not an error** — it's recorded as a gap in the manifest.

## Coverage

**254 counties · 1,524 manifest rows · 830 pages captured · 694 recorded gaps.**

How many counties have each page type:

| page type | captured | b1 (24) | b2 (100) | b3 (130) | `external` | why the rest are gaps |
|---|---|---|---|---|---|---|
| `homepage` | **254 / 254** | 24 | 100 | 130 | 0 | — every county has one |
| `elections` | **250 / 254** | 23 | 98 | 129 | 22 | King publishes no HTML election pages at all; 3 others have no distinct page |
| `voter_registration` | **74 / 254** | 16 | 24 | 34 | 17 | in most counties the Tax Assessor-Collector is the registrar and publishes only a PDF form — see below |
| `polling` | **84 / 254** | 15 | 33 | 36 | 23 | usually folded into the elections page, or published only as a per-election PDF |
| `early_voting` | **75 / 254** | 10 | 32 | 33 | 21 | same — vote-center counties often have no standalone EV page |
| `results` | **93 / 254** | 16 | 30 | 47 | 32 | small counties post PDFs; metros use Clarity ENR portals (hence the high `external` count) |

Per-county completeness — most counties are *not* 6/6, and that is the expected
shape of Texas, not under-discovery:

| pages captured | counties | typical profile |
|---|---|---|
| 6 / 6 | 37 | metros & large counties with a dedicated elections operation |
| 5 / 6 | 27 | usually missing a standalone `early_voting` page |
| 4 / 6 | 28 | mid-size counties |
| 3 / 6 | 38 | mid-size counties without a registration page of their own |
| 2 / 6 | **123** | rural — homepage + one elections page, everything else in PDFs |
| 1 / 6 | 1 | homepage only (King County publishes nothing else as HTML) |

Texas is mostly rural, so **captured pages grow sublinearly with county count**:
going from 124 to 254 counties roughly doubled the counties but took captured pages
from 381 to 756, because the added counties are overwhelmingly 2/6.

The 694 gaps break down as: 511 "no distinct page found" (folded into another
page), 116 non-HTML (PDF-only), 25 where the homepage couldn't be crawled at
discovery time, 5 that resolved to a page already captured under a different type,
and a tail of 37 one-offs (an auth-walled SharePoint library, a county linking a
national site through Google Translate, a county whose only registration link is
the state's own application). **Every gap row carries its
reason in `notes`** — a gap is recorded data, not a failure.

## What it stores (per captured page)

Three text artifacts per page, under `snapshots/<county>/<page_type>/`:

| file | what | typical size |
|---|---|---|
| **`page.html`** | cleaned, normalized HTML — the structural-diff artifact | ~45 KB |
| **`page.txt`** | visible text only — the primary, lowest-noise human-readable diff | ~4 KB |
| **`meta.json`** | metadata sidecar: requested/final URL, redirect chain, HTTP status, content type, render mode, `external` flag, `fetched_at`, `html_sha256`, `text_sha256`, byte size, title, `noncitizen_voting`, `uocava`, error | ~0.7 KB |

`meta.json` is what catches "page moved / went down / changed vendor" — changes that
leave no trace in the body.

> The fetch timestamp lives **only** in `meta.json` (`fetched_at`), never in
> `page.html`/`page.txt` — otherwise every run would diff. `meta.json` therefore
> updates every run by design; the stable `html_sha256` / `text_sha256` fields let
> you tell a real content change from a mere re-fetch.

## The non-citizen-voting flag

Every `meta.json` carries:

```json
"noncitizen_voting": { "present": false, "terms": [], "count": 0 }
```

`present` is a binary yes/no for whether the page references non-citizen voting.
`terms` names which families matched, because a bare `true` that can't be
explained six months later is barely better than no flag.

**It is a tripwire, and `false` is the expected reading.** Across the 1,070
pages this repo and `fl-county-watch` had captured when the flag was added, the
term appeared **zero times in any spelling** — and zero times in all 27,991
page-observations in this repo's history. A single `true` is therefore worth
reading, which only stays true if the term set stays narrow.

What is matched, and what deliberately isn't, is in `scripts/noncitizen.py`.
Two decisions carry most of the weight:

- **Curated variants, not fuzzy matching.** An edit-distance score over full
  page text at this specificity produces hits nobody can explain. The variants
  that matter aren't typos — they're different vocabulary for the same policy
  ("documentary proof of citizenship", the SAVE database). Spelling slack is
  applied only where it really occurs: the hyphen in *non-citizen*.
- **Eligibility boilerplate is excluded.** "You must be a U.S. citizen" and bare
  "citizenship" appear on ordinary registration pages and would fire on most of
  the new `voter_registration` targets — 20 pages in this repo already match
  "must be a citizen". The cost is that a page saying only "only citizens may
  vote" reads `false`, which is the intended reading: that states who may vote,
  it does not discuss non-citizen voting as a subject.

Computed from `page.txt`, never from the live response, so it is reproducible
for any past commit:

```bash
python scripts/scan_noncitizen.py                    # working tree
python scripts/scan_noncitizen.py --history          # every snapshot commit
python scripts/scan_noncitizen.py --history --csv /tmp/panel.csv
```

The history sweep is keyed on blob hashes rather than paths — an unchanged page
keeps its blob across runs, so 27,991 page-observations collapse to about 2,200
distinct blobs and the sweep takes under four seconds.

### How the data is laid out on disk

One directory per county, one subdirectory per page type, three files in each.
**A gap creates no directory** — so a county's tree shows at a glance what it
publishes. Current tree: **254 county dirs → 830 page dirs → 2,490 files**.

```
tx-county-watch/
├── manifest/
│   ├── counties.csv                 ← seed of truth: 254 counties (county, seat,
│   │                                   batch, homepage)
│   └── targets.csv                  ← what the pipeline reads: 1,524 rows
│                                      (county, batch, page_type, url, external,
│                                       notes + 6 audit columns)
└── snapshots/                       ← overwritten in place every run; history is in git
    │
    ├── harris/                      
    │   ├── homepage/
    │   │   ├── page.html            ← normalized HTML   (structural diff)
    │   │   ├── page.txt             ← visible text      (content diff)
    │   │   └── meta.json            ← status/URL/hashes (metadata diff)
    │   ├── elections/
    │   │   ├── page.html
    │   │   ├── page.txt
    │   │   └── meta.json
    │   ├── polling/                 ← page.html · page.txt · meta.json
    │   ├── results/                 ← page.html · page.txt · meta.json
    │   └── (no early_voting/)       ← GAP: Harris posts EV only as a PDF,
    │                                  so the directory is simply absent
    │
    ├── loving/                      
    │   ├── homepage/
    │   ├── elections/
    │   └── (no polling/, early_voting/ or results/)
    │
    ├── king/                        
    │   └── homepage/
    │
    └── … 251 more counties
```

Because each page type is its own directory, `git log -p -- 'snapshots/*/early_voting/page.txt'`
gives you every early-voting change across all 254 counties in one stream.

---


## The UOCAVA flag

Every `meta.json` also carries:

```json
"uocava": { "present": true, "terms": ["uocava_form", "military_overseas_voter"], "count": 7 }
```

`present` is a binary yes/no for whether the page carries information for
military and overseas voters — the audience covered by the Uniformed and
Overseas Citizens Absentee Voting Act. Same shape as `noncitizen_voting`, so
both read through the same code.

**It is a measurement, not a tripwire, and that inverts how it is read.** The
non-citizen flag is expected `false` everywhere, so one `true` is the whole
signal. This one reads `true` on **403 of 1,082 captured pages (37%)** — 60%
in Florida against 28% in Texas — so the question is comparative: which
counties publish this material, and which of the labels they use. A county
matching only `military_overseas_voter` has *mentioned* these voters; one
matching `uocava_form` is telling them how to actually cast a ballot.

What is matched, and what deliberately isn't, is in `scripts/uocava.py`.
Two decisions carry most of the weight:

- **Adjacency, not proximity.** Three false-positive families all sit within a
  clause of a voting word, so the 60-character window `noncitizen.py` uses
  would swallow every one: *military ID* as an accepted photo-ID document,
  *DD-214 Military Discharge Records* (a county clerk recording service), and
  **Overseas Highway** — US-1 through the Keys, which appears as a Monroe
  County *polling place address*. Requiring the noun to sit directly against a
  voting word excludes all three without an exclusion list.
- **Spelling slack where it actually occurs.** These counties write the act's
  name with an **ampersand** ("Uniformed & Overseas Citizens Absentee Voting
  Act"); matching only *and* finds it zero times. Both spellings of *Post
  Card*/*Postcard* appear. Acronyms are matched case-insensitively because
  UOCAVA, FPCA, FWAB and FVAP are not English words — but `MOVE Act` is
  case-sensitive, like `SAVE`, because "if you move, update your address" is
  on every registration page.

Computed from `page.txt`, never from the live response, so it is reproducible
for any past commit:

```bash
python scripts/scan_uocava.py                        # working tree
python scripts/scan_uocava.py --history              # every snapshot commit
python scripts/scan_uocava.py --history --csv manifest/uocava-panel.csv
```

Read a `false` narrowly: it means the captured page types carry nothing, not
that the county publishes nothing. Pinellas, Palm Beach and Miami-Dade each
read `false` on all five original page types and each runs a dedicated
Military & Overseas Voters page that nothing in the manifest pointed at.
`scripts/discover_uocava.py` finds that page and adds it as a `uocava` target;
see the note in its `append_to_targets()` before appending, because
`tests/test_manifest.py` hard-codes the page-type list.

## Install

```bash
cd tx-county-watch
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python -m playwright install chromium
```

Requires Python 3.11+ and `git`.

## Run

```bash
# Snapshot every target in the manifest, then make one git commit:
.venv/bin/python scripts/snapshot.py

# Useful flags:
.venv/bin/python scripts/snapshot.py --no-commit            # write artifacts, don't commit
.venv/bin/python scripts/snapshot.py --workers 12           # more concurrent PLAIN fetches
.venv/bin/python scripts/snapshot.py --batch 3              # one batch only
.venv/bin/python scripts/snapshot.py --resume               # continue an interrupted run
.venv/bin/python scripts/snapshot.py --county harris        # one county (repeatable)
.venv/bin/python scripts/snapshot.py --county harris --page-type results
.venv/bin/python scripts/snapshot.py --no-headless          # never escalate (offline/debug)
```

Each run overwrites the files under `snapshots/` and makes **one commit**. Logs
go to `logs/run-<timestamp>.log` (git-ignored).

---

## How it works

### Fetch strategy — plain-first, escalate-on-empty

1. Fetch with a plain HTTP client (`httpx`), realistic User-Agent, follow redirects.
2. Detect an **empty JS shell**: after cleaning, if visible text < ~500 chars, or
   an "enable JavaScript" marker is present → escalate.
3. Also escalate if the plain fetch **failed outright** — some county sites (e.g.
   Webb) reset non-browser clients via bot protection but serve a real browser fine.
4. **Escalate** to a headless Chromium render (Playwright) that waits for network
   idle, then capture the rendered DOM.
5. The path used is recorded in `meta.json.render_mode` (`plain` | `headless`). A
   page flipping plain↔headless between runs is itself a meaningful change.

Static rural `co.*.tx.us` sites stay on the plain path; big metros and all
`results` portals typically use headless.

### Normalization (why diffs stay clean)

`scripts/normalize.py` applies the **same deterministic transform every run**.
Every rule below was added because it was caught diffing an unchanged site:

- Removes `<script>`, `<style>`, `<noscript>`, `<svg>`, `<iframe>`, `<template>`,
  and HTML comments.
- Strips **ASP.NET WebForms** volatile hidden inputs (`__VIEWSTATE`,
  `__EVENTVALIDATION`, …) — huge and change every request.
- Strips **CSRF / token hidden inputs** (`authenticity_token`, …) and
  `<meta name="csrf-token">`; nulls the `value` of **all other hidden inputs**
  (form/session state, e.g. anti-bot `name="ht"` tokens with embedded timestamps).
- Drops per-request token attributes (`nonce`, `integrity`, `crossorigin`, and any
  attr whose name contains `csrf`/`token`/`nonce`/`session`/`viewstate`).
- Drops inline **`style`** attributes — JS carousels/sliders rewrite
  `left`/`z-index`/`display` as they animate, so the captured DOM would otherwise
  reflect a random animation frame.
- Neutralizes **Cloudflare email obfuscation** (`/cdn-cgi/l/email-protection#…`
  hrefs and `data-cfemail` attrs) and **Akamai edge Reference #** ids on "Access
  Denied" pages — both re-generated per request.
- Removes **stylesheet and resource-hint `<link>`s** — `<style>` is already
  stripped, so these carry no content, and WordPress/Elementor emits per-post CSS
  files inconsistently between renders. Normalizes **randomized widget ids**
  (`gt-wrapper-<n>` GTranslate, `ivs-gallery-<hex>`).
- Replaces **rotating image hero carousels** (class `slideshow`/`carousel` with an
  image/background-image) with a stable placeholder — some homepages (Lubbock)
  randomize the banner subset *server-side*, which no client stub can fix.
  Text-only alert/countdown banners are left intact.
- Canonicalizes **per-render opaque identifiers** in `id`/`class`/`aria-*`/`data-*`:
  GUIDs (CivicPlus `widgetFAQ(194)<guid>`), long hex (Drupal
  `js-view-dom-id-<hash>`, Travis's `tc-search-<hex>`), and embedded
  **server timestamps** (Elementor's `schedule_server_datetime`). Drops
  always-random `data-drupal-selector`.
- Strips **cache-busting query params** from asset/form URLs (`?ver=` on WordPress
  stylesheets, `?cdv=` on DotNetNuke) and per-session tokens — SharePoint's Office
  viewer packs ~6 session GUIDs plus an epoch stamp into one form `action`.
- Removes **asynchronously injected accessibility overlays** (AudioEye, accessiBe,
  UserWay), which appear or vanish depending on capture timing, and **JS load-state
  classes** on `<html>`/`<body>` (`js`, `fontawesome-i2svg-active`, `wf-active`).
- Drops CivicPlus widget **size classes** (`wide`/`narrow`), which are measured at
  runtime and flap between captures.
- Collapses whitespace and pretty-prints line-oriented HTML for readable `git diff`.

The headless path additionally **neutralizes `setInterval` and pins `Math.random`**
(via a Playwright init script) before page scripts run, so animation loops and
JS-shuffled galleries/ids never vary; **pins the viewport** to 1280x900 so
responsive class names can't flap; and waits `hydration_settle_ms` (default 1500)
after network idle so capture can't land mid-render — Cochran's homepage was
otherwise snapshotted with its literal `{{YEAR}}`/`{{COUNTY}}` template
placeholders still un-interpolated. Non-HTML responses (PDFs) are not parsed —
they're recorded in `meta.json` and left out of the body artifacts. `fetch_plain`
retries on 5xx, since a few county servers (Childress) return intermittent 500s.

> **Site flakiness vs. tool determinism.** A handful of county servers are
> genuinely unstable — Childress alternates 200/404/500 within seconds. When such a
> page diffs between runs, that's the site changing, not normalization leaking:
> check `meta.json.http_status` to tell the two apart.

`page.txt` is `get_text()` with blank-line runs collapsed.

### Determinism test (must pass)

Fetch a page, commit, fetch again immediately (site unchanged) → `git status` must
show **no change** to `page.html` / `page.txt`. Only `meta.json` (timestamp) changes.

```bash
.venv/bin/python scripts/snapshot.py --county loving --county harris --no-commit
git add -A && git commit -m baseline
.venv/bin/python scripts/snapshot.py --county loving --county harris --no-commit
git diff --stat -- '*page.html' '*page.txt'   # <- expect empty
```

**Status at 254 counties (830 fetched targets).** Systematic volatility is handled —
about two dozen distinct classes of it were found and fixed by running this test
repeatedly and chasing every diff (see the normalization list above). Scaling from
124 to 254 counties surfaced three more — a Wix publish counter, `pbckid<hex>`
render ids, and a date-picker pre-filled with the **server clock** — each fixed the
same way. On a back-to-back full run, the artifacts that still differ fall into two
buckets, and neither is normalization leaking:

- **Genuine content changes.** Counties really do publish things between runs —
  Brazos posted a public-hearing notice, Hill an office-closure notice. Detecting
  these *is the point of the tool*.
- **Access variance on bot-protected sites.** Delta (Cloudflare) and Aransas
  (Imperva) sometimes serve a challenge or a 403 instead of the page; Childress
  returns intermittent 500s. `meta.json.http_status` tells you immediately when a
  diff is this rather than real content.

So expect a small number of changed files on any given re-run, and read
`meta.json` before concluding a page changed. If a diff is neither of the above,
something volatile survived normalization — find and strip it.

If `page.html`/`page.txt` diff on an unchanged site, something volatile survived
normalization — find and strip it in `normalize.py`.

---

## Reading the diffs

```bash
git log --oneline                      # one line per snapshot run
git show <commit>                      # everything that changed in a run
git log -p -- snapshots/harris/elections/page.txt   # content history of one page

# What changed across an election (pick commits before/after election day):
git diff <before> <after> -- 'snapshots/**/page.txt'

# Ignore the always-changing timestamp; focus on real content:
git diff <before> <after> -- 'snapshots/**/page.txt' 'snapshots/**/page.html'
```

`page.txt` is the best starting point (lowest noise). Drop to `page.html` for
structural changes (links, layout), and check `meta.json` for status/redirect/
render-mode/vendor changes when the body didn't move.

---

## Editing the manifest

Two CSVs, and **no code changes** are ever needed to add, remove or correct a county.

**`manifest/counties.csv`** — the seed of truth. One row per county:

| column | meaning |
|---|---|
| `county` | county name, exactly as it should appear everywhere |
| `seat` | county seat — used as a second identity signal when verifying a site |
| `batch` | `1`, `2` or `3` (provenance of the homepage only) |
| `homepage` | filled for batch 1; blank for batches 2/3, which discover it |

**`manifest/targets.csv`** — what the pipeline actually reads. One row per
(county × page type), so 6 rows per county. Columns are documented in
[Verifying / auditing the manifest](#verifying--auditing-the-manifest); the audit
columns (`verify_status` … `flag_for_review`) are written by `audit_targets.py`
and ignored by the pipeline.

Common edits:

```bash
# Fix one URL: edit that row's `url` in manifest/targets.csv, then re-verify it
.venv/bin/python scripts/audit_targets.py --county hays

# Record that a page type doesn't exist: blank the `url` and say why in `notes`
#   (a row with an empty url is a GAP; notes must explain it — a test enforces this)

# Re-discover a county from scratch
.venv/bin/python scripts/discover_homepages.py --county Hays --batch 2
.venv/bin/python scripts/discover_pages.py --county Hays --batch 2
.venv/bin/python scripts/merge_batch2.py --batch 2

# Then confirm the manifest is still internally consistent
.venv/bin/python -m pytest tests/ -q
```

To add a county beyond the current 254, add a row to `counties.csv`, run discovery
+ merge for its batch, and update `TEXAS_COUNTY_COUNT` in
`tests/test_manifest.py` (the only place a count is asserted — deliberately, so
the scope can't drift silently).

## Tests

```bash
.venv/bin/python -m pytest tests/ -q
```

26 tests, no network required. They assert the invariants everything else relies on:

- **254 unique counties**, and the three batch labels **partition** them with no
  overlap and nothing left over
- `targets.csv` covers every seeded county with exactly one row per page type
- batch labels agree between the seed and the manifest
- every gap row explains itself in `notes`; `external` is boolean; URLs are http(s)
- artifacts on disk agree with the manifest (3 files per captured page, **no
  directory for a gap**), `meta.json` is well-formed and matches its row
- the fetch timestamp never leaks into `page.html`/`page.txt`
- identity-verification regressions: Harris County's site must not verify as
  "Houston County", Smith County's must not verify as "Tyler County", "Deaf Smith
  County" must not match "Smith County", a staff surname like "Brown" must not be
  read as "Brown County", and tourism/EDC/commercial sites must be rejected

## Phase 1: the manifest

`manifest/targets.csv` (`county, batch, page_type, url, external, notes` + audit
columns) is the foundation. Rows with an empty `url` are **recorded gaps** — the page
type doesn't exist as a distinct HTML page for that county (very common for rural
counties, which publish polling/early-voting as PDFs or fold them into one page).

### Batch 1 (24 counties, homepages known)

`scripts/discover.py` crawls each homepage and scores links to **suggest** candidate
URLs (output: `logs/discover-candidates.json`); a human then curates. The curated
result is reproduced by `scripts/_build_manifest.py`.

```bash
.venv/bin/python scripts/discover.py                # all counties
.venv/bin/python scripts/discover.py --county kerr
```

### Batches 2 and 3 (230 counties, nothing known)

Three steps, run in order:

```bash
# 1. Find + verify each county's official homepage (--batch selects from counties.csv)
.venv/bin/python scripts/discover_homepages.py --batch 3 --workers 10
# 2. Crawl each homepage for the 4 election page types
.venv/bin/python scripts/discover_pages.py --batch 3 --workers 8
# 3. Merge into manifest/targets.csv (idempotent — replaces that batch's rows)
.venv/bin/python scripts/merge_batch2.py --batch 3
```

Results: pattern-probing resolved **90/100** of batch 2 and **115/130** of batch 3;
the ~30 residual counties were finished with targeted web searches.

**`discover_homepages.py`** avoids a web search per county by probing the handful of
domain patterns Texas counties actually use (`co.<county>.tx.us`,
`<county>countytx.gov`, `<county>county.texas.gov`, …), then **verifying the content
is really that county's government site**: county name + Texas/seat signal + at least
one or two *county-government* signals (commissioners court, county judge/clerk,
sheriff, courthouse). That last check matters — without it,
`burnetcountytx.com` (a process-server site) and squatted domains pass a naive
name-match. Unresolved counties are reported for a targeted web search rather than
guessed at.

**`discover_pages.py`** escalates through six strategies, because a plain
homepage crawl alone finds barely half the pages:

1. score links on the homepage;
2. re-render the homepage **headless** (some sites build their whole nav in JS);
3. walk a "Departments"/"Government"/"County Offices" nav page;
4. try the top *four* candidates, not just the best (county sites carry stale 404 links);
5. **promote a dedicated elections portal** when the elections page hands off to one
   (`votedenton.gov`, `burnetcountyelections.com`, `elections.brazoscountytx.gov`);
6. crawl per-election **"Current Elections"** hub pages — on CivicPlus-style county
   sites that's where polling and early-voting detail actually lives.

Statewide and national portals (`sos.state.tx.us`, `votetexas.gov`, `vote411.org`,
`ballotpedia.org`, …) are **rejected** as candidates: they're identical for every
county, so capturing them 100× would add no per-county signal and would
misrepresent a county as having a page it doesn't have.

> **Batches 2 and 3 need a human pass** — ~230 auto-discovered homepages plus their
> election pages. Start from `manifest/audit-report.md`, which groups everything by
> batch and page type; then sort `targets.csv` by `flag_for_review` and skim
> `audit_confidence` / `audit_reason`. Treat notes containing `weak match — review`
> or `using per-election hub page` as the next tier to check.

**What the verifier already catches, so you don't have to.** Auto-discovery on this
scale attracts specific false positives, each of which produced a real wrong answer
before being guarded:

| trap | real example |
|---|---|
| Another county's site (12 counties share a name with a different county's *seat*) | Harris County's site matching **Houston County**; Smith County's matching **Tyler County** |
| Nested county names | "Deaf Smith County" contains the string "Smith County" |
| Staff surnames (counties are named after people) | "Brown" + "County Clerk" on adjacent nav lines read as "Brown County" |
| Tourism / economic-development / chamber sites | `libertycounty.org` is a **visitor** site; `woodcountytx.com` is an **EDC** |
| Private listing directories | `polkcountytx.com` is a listing service, not `polktx.gov` |
| Commercial sites carrying the county name | `burnetcountytx.com` is a **process server** |
| Squatted / expired domains | `childresscountytexas.us` redirects to a law-marketing page |
| Wrong-state counties | Anderson, Montgomery, Johnson, Hunt, Jack, Knox, Polk, Wood all exist in other states |

### Verifying / auditing the manifest

`scripts/audit_targets.py` re-fetches every URL fresh (plain→headless, same as the
pipeline) and audits whether the content actually belongs to the intended county +
page type, by checking for identity keywords (county name, county seat) and
page-type keywords. It writes the findings **back into `targets.csv`** as extra
columns (the pipeline ignores unknown columns):

| column | meaning |
|---|---|
| `county` / `batch` | county name; `1`, `2` or `3` (see the batch table at the top) |
| `page_type` | `homepage` · `elections` · `voter_registration` · `polling` · `early_voting` · `results` |
| `url` | the target; **empty = a recorded gap**, with the reason in `notes` |
| `external` | `true` when the URL's registered domain differs from the county homepage's |
| `notes` | provenance: how the URL was found, or why the row is a gap |
| `verify_status` | `ok` (live) · `broken` (4xx/5xx/error/PDF) · `gap` (no URL) |
| `http_status` | HTTP status of the (final) response |
| `final_url` | filled only when the request redirected elsewhere |
| `audit_confidence` | `confident` · `likely` · `uncertain` · `broken` · `gap` |
| `audit_reason` | why it looks right/wrong (which keywords matched, title, warnings) |
| `flag_for_review` | `yes` when a human should eyeball it |

```bash
.venv/bin/python scripts/audit_targets.py            # audit all, rewrite CSV
.venv/bin/python scripts/audit_targets.py --county hidalgo
```

A human-readable summary of broken + flagged rows is written to
`manifest/audit-report.md`. `confident`/`likely` rows matched both an identity and
a topic signal; `uncertain`+`flag_for_review=yes` rows need a look (typically JS
map/lookup apps that have no verifiable text, or blocked pages).

> **Per-election URL caveat:** some results portals (Clarity ENR, LiveVoterTurnout)
> use per-election numeric IDs that change each election. Where possible the manifest
> uses the stable portal *index* URL; check `notes` and refresh IDs each cycle.

---

## Running at 254-county scale

A full run touches **830 targets** and, counting retries and headless escalations,
makes well over a thousand requests against small county servers. Three things make
that sustainable:

**Bounded concurrency on the plain path only.** `--workers` (default 8) parallelizes
plain HTTP fetches — measured **3.6× faster** on a sample. Headless renders stay
**serialized behind a lock**, deliberately: Playwright's sync API isn't thread-safe,
and parallel Chromium renders contend for CPU, which shifts hydration timing. That
timing is exactly what the determinism work depends on, so speed does not get to
compromise it. Verified: two consecutive 8-worker runs produce a zero diff.

**Politeness.** Every fetch waits `request_delay_ms` (250) plus up to
`request_jitter_ms` (250) of jitter. The jitter matters with a worker pool —
without it, workers synchronize into bursts.

**Resumability.** Progress is written to `logs/checkpoint.json` as each target
completes. If a run dies part-way, `--resume` skips what already finished instead of
refetching everything; a clean finish deletes the checkpoint. The Actions workflow
retries once with `--resume` on failure.

| knob (`config.json` → `fetch`) | default | what it does |
|---|---|---|
| `workers` | 8 | concurrent plain fetches (headless always serial) |
| `request_delay_ms` / `request_jitter_ms` | 250 / 250 | politeness pause before each fetch |
| `plain_retries` | 2 | plain attempts; also retries 5xx |
| `hydration_settle_ms` / `hydration_max_wait_ms` | 2000 / 6000 | post-networkidle DOM-quiescence window |
| `interstitial_max_wait_ms` | 45000 | how long to wait out a bot challenge |
| `js_shell_min_chars` | 500 | below this, escalate to headless |

Timings and storage, measured:

| | 124 counties | 254 counties |
|---|---|---|
| targets captured | 381 | **830** |
| run time (Actions, serial) | ~10.5 min | ~22 min projected |
| run time (8 plain workers) | — | substantially lower; headless is the floor |
| growth per run | ~0.1 MB | ~0.2–0.9 MB |
| 1 year daily | ~45–167 MB | **~90–330 MB** |

GitHub recommends staying under 1 GB, so a year of daily snapshots is comfortable.
`.git` compresses aggressively because unchanged pages reuse the same blob — which
is precisely why the normalization work matters: volatile markup would mint a new
blob for every page on every run.

## Bot protection, and what actually fixes it

County sites sit behind Akamai, Cloudflare, Imperva and Granicus. Three client
settings turned out to matter far more than any clever workaround, and each was
found by measurement:

| setting | why | measured effect |
|---|---|---|
| **Try HTTP/2 *and* HTTP/1.1** | neither works everywhere, and you can't tell which from the URL | **took broken pages from 15 to 0.** Akamai-fronted sites (Galveston, Brazoria, Henderson, Johnson, Nueces, Reeves) 403 on 1.1 and 200 on h2; Wichita County and Delta's results page do the exact opposite. |
| **A complete browser header set** | protection fingerprints the whole request, not the User-Agent alone | Aransas: 212-byte Imperva stub → 33 KB page. Delta: 403 → 104 KB. |
| **`brotli` installed** | we advertise `br`, so we must be able to decode it | avoids undecodable bodies |

`fetch_plain()` therefore tries h2 first (what a modern browser negotiates) and
falls back to 1.1 on any 4xx; a 5xx is retried on the same protocol, since that's a
transient server fault rather than a protocol mismatch.

The lesson worth remembering: **a 403 usually meant our client was unusual, not
that the county was blocking research.** Every page that once looked
permanently blocked was reachable once the client behaved like a browser — check
protocol and headers before recording a block.

> **A note on how far to take this.** These are three ways of being a *normal,
> standards-compliant* client, and they are where the effort belongs. Going
> further — TLS/JA3 fingerprint impersonation (`curl-impersonate`, `curl_cffi`),
> stealth browser patches, CAPTCHA solving — means actively defeating a site's
> access controls, which this project does not do. If pages remain blocked, the
> better routes are: run from a normal network (see below), ask the county's
> elections office to allow a research crawler, or record the block honestly.

### Where the pipeline runs still changes what some sites return

Actions runners use datacenter IPs, which bot protection treats more suspiciously
than a residential connection. Measured by diffing a local run against a CI run:

| effect | what it means |
|---|---|
| `HTTP 202` on Clarity ENR results portals | **Benign.** Content is complete and byte-identical to the local run — Clarity just answers `202`. Don't read these as failures. |
| `HTTP 403` then challenge **cleared** | **Content is fine.** The first navigation was refused, the security check then passed, and the real page was captured. `http_status` stays `403` because that was the genuine first response. |
| `HTTP 403` and challenge **never cleared** | **Real data loss.** The captured body is the security-check page. |

> **Filter on `error`, not on `http_status`.** Because a challenge can clear *after*
> a 403, status alone can't separate good data from junk. The reliable test is
> `meta.json.error == "bot_challenge_not_cleared…"` → discard; `error == null` →
> the body is real content whatever the status says.

`interstitial_max_wait_ms` (default 45s) is the budget for waiting a challenge out
— deliberately much longer than the ~2s these take locally. If a county is blocked
only on CI, run it locally and push; the artifacts are identical in shape:

```bash
.venv/bin/python scripts/snapshot.py --county delta && git push
```

## Phase 3: scheduling

Cadence is **not hardcoded** in the pipeline — the scheduler decides frequency.

**GitHub Actions** (`.github/workflows/snapshot.yml`): a daily baseline cron that
always runs, plus an every-3-hours cron gated on the repository variable
`ELECTION_WINDOW`. Set `ELECTION_WINDOW=true` (Settings → Secrets and variables →
Actions → Variables) to raise cadence for the election window; set it back to `false`
afterwards. No code change. `config.json` documents the crons and the fetch knobs.

**Local cron** alternative:

```cron
# daily baseline at 08:00
0 8 * * * cd /path/to/tx-county-watch && .venv/bin/python scripts/snapshot.py >> logs/cron.log 2>&1
# election window: every 3 hours (enable by uncommenting)
# 0 */3 * * * cd /path/to/tx-county-watch && .venv/bin/python scripts/snapshot.py >> logs/cron.log 2>&1
```

---

## Layout

```
tx-county-watch/
  manifest/
    counties.csv             # seed of truth: 254 counties (county, seat, batch, homepage)
    targets.csv              # THE manifest: 254 counties x 6 page types = 1,524 rows
    audit-report.md          # broken + flagged rows from the last audit
    voter_registration_draft.csv # Phase 1 (6th page type) intermediate: one row per county
    batch2_homepages.csv     # Phase 1 (batch 2) intermediate: discovered homepages
    batch2_targets_draft.csv # Phase 1 (batch 2) intermediate: discovered election pages
  snapshots/<county>/<page_type>/{page.html,page.txt,meta.json}
                             # 254 county dirs -> 747 page dirs -> 2,241 files
                             # (see "How the data is laid out on disk" above)
  scripts/
    snapshot.py              # main: fetch -> normalize -> write -> commit
    normalize.py             # shared deterministic cleaning transform
    audit_targets.py         # verify + content-audit every manifest URL
    discover.py              # Phase 1 helper (link scoring)
    discover_homepages.py    # Phase 1: find + verify county homepages (--batch N)
    discover_pages.py        # Phase 1: find the 4 election pages (--batch N)
    merge_batch2.py          # merge a batch's discovery into targets.csv (--batch N)
    _build_counties_seed.py  # one-shot: generated manifest/counties.csv (provenance)
    _build_manifest.py       # one-shot: reproduces the curated batch 1 rows
  tests/
    test_manifest.py         # 254-county partition, manifest/artifact invariants
    test_verification.py     # identity-verification regressions (name collisions)
  config.json                # cadence + fetch knobs
  logs/                      # run logs (git-ignored)
  .github/workflows/snapshot.yml
```

## Out of scope

PDF capture/parsing, screenshots/visual diffing, full-site crawling, and alerting
(diffs are reviewed via git).

Texas's 254 counties are the **complete** set, so there is no further batch. The
code stays data-driven regardless: any future manifest edit — a corrected URL, a
new page type, even a different state — needs no code change.
