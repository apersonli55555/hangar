# Hangar: handoff

Written 2026-12-21, last updated 2026-12-27, so a new assistant (or person)
with no memory of earlier work can pick up exactly where it stopped. Read this, then `AGENTS.md` (rules
for anyone changing the code) and `README.md` (architecture in depth).

- **Live site:** https://apersonli55555.github.io/hangar/
- **Repository:** https://github.com/apersonli55555/hangar (branch `main`)
- **Local folder:** `C:\Users\apers\Hangar` (Windows 11)

## 1. Project summary

Hangar is a free aerospace & defense investing research site, built by a
high-school student who wants to become a fundamental long/short equity
analyst and needs to explain every part of it in interviews. Each company page
combines:

1. **Contracts:** every Department of War (formerly Defense) contract
   announcement of $7.5M or more, parsed from war.gov's daily text, matched to
   the public company that won it, with totals by branch over time.
2. **Backlog:** remaining performance obligations (RPO) and revenue from SEC
   EDGAR's free XBRL "companyfacts" API, plus each award's size as a % of RPO
   and revenue ("materiality").
3. **Pitches:** timestamped long/short pitches that can't be rewritten
   (SHA-256 fingerprints + Internet Archive copies), with valuation updates and
   a score against SPY.

**Tech:** Python 3.12.10 (standard library) + Jinja2 3.1.6 + pytest; static
HTML/CSS (no JavaScript); GitHub Actions twice a day; GitHub Pages hosting.
Git 2.56.0 (Windows, at `C:\Program Files\Git\cmd\git.exe`). No server, no
database, no paid data, no special hardware.

## 2. What was done, in order

1. **Competitor research and Phase 1 plan.** Compared USAspending.gov (DoD data
   delayed 90 days), GovTribe/HigherGov/GovWin (built for bidders), Quiver
   Quantitative (closest overlap), Koyfin/TIKR, SumZero. Differentiator chosen:
   same-week awards with tickers + materiality vs backlog + every number linked
   to its source. Found that war.gov returns **HTTP 403** to honest automated
   readers; its RSS feed works, so pages are read from Internet Archive copies.
2. **Step 1a: parser.** `pipeline/parse.py` built against 12 real days saved in
   `tests/fixtures/pages/`. Handles shared pools ("will compete for each order
   of the $X"), each-company lists, corrections, two awards in one paragraph,
   and malformed figures such as `$42,758,8967` (flagged, never read).
3. **Step 1b: backfill and tickers.** 680 daily pages (Jan 2024 – Nov 2026)
   downloaded through `pipeline/run.py backfill`. Repeated rounds of review on
   real data added ~20 more parsing rules (e.g. "is being awarded", amounts in
   a later sentence, single-company multiple-award ceilings such as a
   $55,000,000,000 vehicle, repeated paragraphs on later days marked
   `kind=repeat`). Flag rate fell from 26% to 1.7%. Ticker rules with effective
   dates in `data/ticker_aliases.csv`.
4. **Data audit.** `scripts/audit_sample.py` (44-record stratified sample),
   `REVIEWING.md`, and a rule that holds any single firm amount of $10B+ for
   human confirmation (`data/reviewed.csv` clears it; numbers are never edited).
5. **Step 1c: website.** `pipeline/metrics.py` (definite vs potential vs
   excluded), `pipeline/site.py`, Jinja2 templates in `site_src/`. Every amount
   links to the archived page with a text fragment (`#:~:text=10,309,201`) that
   highlights the figure. Checked at 375px and in dark mode.
6. **Price data.** Stooq added a browser check; Tiingo, Massive/Polygon and
   Alpha Vantage free tiers forbid public display (later also Twelve Data,
   EODHD, Finnhub, FRED's S&P 500). Decision: no price data on the site; link
   out to Yahoo Finance. A permission request to Tiingo was drafted.
7. **Launch.** Project moved to `C:\Users\apers\Hangar`, Git installed via
   winget, pushed to GitHub, Pages turned on, `HANGAR_CONTACT` secret added.
8. **Phase 2 (backlog) and a visual redesign** were built in separate Claude
   sessions and merged. `AGENTS.md` and `docs/phase2_task.md` were written so
   other assistants (ChatGPT/Codex) follow the same rules.
9. **Removing AI credit.** Earlier commits carried `Co-Authored-By: Claude`
   lines. History was cleaned, Claude Code's attribution was turned off in the
   author's global settings, and the repository was recreated on 2026-11-14
   with clean history (old pull-request copies kept Claude in GitHub's
   contributor list).
10. **Second brief, phase (a): pitches.** `pipeline/pitch_returns.py` (score vs
    SPY from typed-in prices), `scripts/valuation.py` (trailing-12-month EBITDA
    from SEC filings), dated 2026-11-10 updates to HII, KTOS, LMT, NOC with
    EV/EBITDA vs peers and company guidance. Codex reviewed the code; its four
    findings (non-finite prices, alternate date spellings like `2026-W45-5`,
    overlapping fiscal periods, near-match D&A periods) were fixed with tests.
11. **CSS-only motion:** scroll reveal for every section (merged as PR #1 of
    the recreated repo, 2026-11-13).
12. **This handoff** (2026-12-21).
13. **Bot identity** (2026-12-31): the daily job now commits as
    `github-actions[bot]`, GitHub's own bot account, instead of `hangar-bot`.
14. **First monthly pitch prices** (2026-12-31): closes for 2026-12-04 added to
    `data/pitch_marks.csv`, so the four open pitches show returns against SPY.

## 3. Current status

**Works (live):**
- Daily job, twice a day Mon–Sat; last data commit in `main` when checked on
  2026-12-27: 2026-12-26.
- Contracts: 711 daily pages, 14,671 records (2024-01-02 to 2026-12-23),
  262 flagged for review (1.8%). These grow with every daily run.
- Backlog charts and materiality for the core tickers (LMT, RTX, NOC, GD, LHX,
  BA, HII, GE, TDG, HWM, KTOS); TDG and HWM show "not reported in XBRL".
- Five pitches (HII, KTOS, LMT, NOC long; GE short closed 2026-11-09), all
  fingerprinted and archived; score sections live.
- Tests: **424 passed** (2026-12-27), after building the site with
  `python -m pipeline.site`. On a fresh clone `site/` doesn't exist yet, so the
  site checks are skipped and pytest reports **205 passed, 5 skipped**.

**Half-done:**
- Pitch scores run through 2026-12-04. The next monthly prices are due in
  January 2027 (section 5).
- Analytics: GoatCounter is wired into `site_src/templates/base.html` but off
  (no `GOATCOUNTER_CODE`).
- `data/reviewed.csv` is empty: the $10B+ amounts are still held back.
- 14 ticker rules marked "(verify)" not yet checked against 10-K Exhibit 21.

**Broken:** nothing known. Coverage gaps are listed in section 7.

## 4. Key decisions (and rejected approaches)

| Decision | Why | Rejected |
|---|---|---|
| Read war.gov pages from Internet Archive copies | war.gov answers 403 to bots; we never bypass bot protection | Spoofing a browser User-Agent (against the rules); USAspending as main source (90-day DoD delay) |
| Every number links to its source, text fragment highlights it | User's core rule; tested in `tests/test_site.py` | Showing numbers without proof |
| Never guess: empty field + `review_reasons` | A wrong number is worse than a missing one | Estimating or "fixing" government typos |
| Definite vs potential vs excluded totals (`pipeline/metrics.py`) | Ceilings and IDIQ maximums dwarf real awards; contract value ≠ revenue | One combined total |
| Shared pools never credited to one company | Would count the same dollars once per company | Splitting pools evenly |
| No price data; Yahoo link-outs; pitch prices typed by hand | All free price APIs checked forbid public display | Stooq (browser check), Tiingo/Massive/Alpha Vantage (terms), IEX HIST (raw files, not official closes) |
| Pitches locked by fingerprint, updates appended | A track record is only worth something if it can't be rewritten | Editable pitch text |
| Stdlib + Jinja2 + pytest only; no JavaScript | Simple to explain, nothing to break, fast pages | Web frameworks, chart libraries, sortable JS tables |
| SVG charts drawn in Python | No JavaScript, works on phones | Chart.js etc. |
| Honest User-Agent from `HANGAR_CONTACT`; job refuses to run without it | war.gov/SEC/archive etiquette | Personal email in code |
| No AI co-author lines; clean repo | The author shows the repo to interviewers | Keeping Claude in history |

## 5. Next steps (priority order)

1. **Type in monthly pitch prices** (first Friday of each month): one line per
   open pitch (HII, KTOS, LMT, NOC) plus SPY in `data/pitch_marks.csv`. See
   `pitches/README.md`. Run the tests before pushing. December (2026-12-04) is
   done. The first Friday of January 2027 is New Year's Day (market
   closed), so use another trading day, such as Monday 2027-01-04.
2. **Turn on analytics:** create a GoatCounter account, add repo variable
   `GOATCOUNTER_CODE`, run the workflow.
3. **Confirm the $10B+ amounts** (`python -m scripts.review`) and add lines to
   `data/reviewed.csv`; then do the 44-record audit (`REVIEWING.md`).
4. **Verify the 14 "(verify)" ticker rules** against each parent's 10-K
   Exhibit 21 (could be automated from SEC EDGAR). Needs access to `sec.gov`
   and `HANGAR_CONTACT` set; the cloud session of 2026-12-31 had neither.
5. **Revisit pitches after Q4 2026 results** (late January 2027), as new dated
   updates; check the Tiingo request status (`docs/tiingo_permission_request.md`).

## 6. How to run, build and test

```bash
pip install -r requirements.txt                  # jinja2==3.1.6, pytest
python -m pipeline.run build                     # re-parse cached pages into data/*.csv
python -m pipeline.site                          # build the website into site/
python -m pytest -q                              # all tests; build the site first or its checks are skipped
python -m http.server 8765 --directory site      # preview at http://localhost:8765
python -m pipeline.pitches check                 # verify locked pitch text
python -m scripts.review                         # data-quality report
python -m scripts.audit_sample                   # 44-record audit sample
```

Network commands need the contact first (PowerShell):

```powershell
$env:HANGAR_CONTACT = "Hangar student research project, <project email>"
python -m pipeline.run daily                     # fetch new announcements, rebuild data
python -m pipeline.edgar fetch                   # refresh SEC companyfacts (cached in data/edgar/, gitignored)
python -m scripts.valuation LMT NOC              # trailing-12-month EBITDA with filing links
```

Note: `python -m pipeline.edgar fetch <TICKERS>` rewrites
`data/edgar_companies.csv` with only the tickers given; for ad-hoc peers, use a
scratch folder instead.

**CI:** `.github/workflows/daily.yml` runs tests → fetch → build → site checks →
commit `data/` → deploy to Pages, at 14:00 and 23:30 UTC Mon–Sat, and on
"Run workflow". A failed step publishes nothing.

**Workflow rules (from `AGENTS.md`):** branch + pull request to `main`, rebase
first (the bot commits to `main`), user merges. No `Co-Authored-By` lines.

## 7. Open questions and known issues

- **37 business days with no archived announcement** (36 on 2026-12-21).
  28 are 2025-10-01 to 2025-11-11 (the government shutdown; pages resume
  2025-11-12, not confirmed officially). The newest is 2026-12-24. No page is
  `waiting_for_archive` as of 2026-12-27.
- **262 flagged records (1.8%):** mostly no dollar figure in the source, an
  agency as subject ("USTRANSCOM has awarded…"), or shared pools whose amount
  changes "from $X to $Y".
- **$51,384,801,016 Tyto Government Solutions award (2026-04-01)** looks like a
  government typo; held back as "confirm against the source".
- **Component makers (TDG, HWM) barely appear:** they sell through primes and
  subcontracts aren't announced; the TransDigm subsidiary list is incomplete.
- **`Gentex Corp.` deliberately unmapped:** the Pennsylvania helmet maker is
  private; Nasdaq GNTX is an unrelated company.
- **Pitch judgment calls:** NOC target $561 is above both EV/EBITDA
  cross-checks ($491–543); KTOS is ~63x reported EBITDA, and its pitch says it's
  wrong if 2027 operating income stays under $50M.
- **Known tool quirks:** PowerShell here-strings and `-F -` mangled commit
  messages (use a message file); asking Codex to run "python -m pytest" made it
  read `-m` as a model flag (`The 'pytest' model is not supported…`): write
  "run the tests with pytest" instead.
- **Tiingo permission request:** unknown whether it was sent.

## 8. Important files

| Path | What it does |
|---|---|
| `pipeline/http.py` | `get()`: polite requests (2 s per host, 4 s for archive.org), honest User-Agent, gzip handling, stops on 403 |
| `pipeline/sources.py` | `list_announcements()` (war.gov RSS), `list_archived_pages()` and `list_captures()` (archive CDX), `archived_copy()`, `raw_archive_url()` |
| `pipeline/parse.py` | `parse_page()` → `split_awards()` → `parse_chunk()` / `split_parties()` / `parse_party()`; money, date and contract-number (PIID) rules; `review_reasons` vs `notes` |
| `pipeline/run.py` | `backfill` / `daily` / `build` commands; `fetch()`, `mark_repeats()`, `apply_reviews()`, coverage calendar `us_federal_holidays()` |
| `pipeline/tickers.py` | `TickerMapper.match(name, date)` using `data/ticker_aliases.csv`; joint ventures never mapped |
| `pipeline/metrics.py` | `classify()` → definite / potential / excluded; `summarize()`, quarterly chart data |
| `pipeline/edgar.py` | SEC companyfacts fetch and RPO/revenue extraction into `data/financials.csv`, `data/edgar_coverage.csv` |
| `pipeline/site.py` | `build()`: all pages, `bar_chart_svg()`, `price_link()` (Yahoo link-outs), per-ticker CSVs |
| `pipeline/pitches.py` | Pitch parsing, fingerprints (`sha256()`), `check()` / `record()` / `archive()` against `data/pitch_ledger.csv` |
| `pipeline/pitch_returns.py` | `load_marks()` validates `data/pitch_marks.csv`; `score()` pitch return, SPY return, difference |
| `scripts/valuation.py` | `ttm()` and `ebitda()`: trailing-12-month operating income + D&A from SEC filings, with links |
| `scripts/review.py`, `scripts/audit_sample.py` | Data-quality report; stratified audit sample |
| `site_src/templates/*.html`, `site_src/static/style.css` | Jinja2 templates and the single stylesheet (light/dark, CSS-only motion) |
| `data/awards.csv` | One row per award (columns documented in `README.md`) |
| `data/raw/<year>/*.html.gz` | Archived pages exactly as downloaded (re-parse without re-downloading) |
| `data/ticker_aliases.csv`, `data/reviewed.csv`, `data/pitch_marks.csv` | Hand-maintained inputs |
| `pitches/*.md` | The pitches (locked; add `## Update YYYY-MM-DD` sections only) |
| `tests/` | 424 tests (once the site is built); `tests/fixtures/` holds real saved pages and SEC data |
| `.github/workflows/daily.yml` | The twice-daily pipeline and deploy |
| `AGENTS.md`, `README.md`, `REVIEWING.md`, `LAUNCH.md` | Rules for assistants, architecture, audit checklist, launch steps |

## 9. Secrets and settings (names only: re-enter if the repo moves)

| Name | Type / where | Used for |
|---|---|---|
| `HANGAR_CONTACT` | GitHub Actions **secret** | Project contact in the User-Agent for war.gov RSS, Internet Archive and SEC requests; the daily job stops without it. Set it locally as an environment variable for network commands. |
| `GOATCOUNTER_CODE` | GitHub Actions **variable** (not set yet) | Privacy-friendly analytics |
| GitHub Pages source = "GitHub Actions" | Repo Settings → Pages | Publishing the site |

No API keys, tokens, passwords or `.env` files are used or committed.
