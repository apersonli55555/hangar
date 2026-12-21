# Hangar: handoff

Written 2026-12-21. Read this first if you're picking the project up, then
`AGENTS.md` (rules for anyone changing the code) and `README.md` (architecture).

## What Hangar is

A free aerospace & defense investing research site, built by a high-school
student who wants to become a long/short equity analyst.

- **Live site:** https://apersonli55555.github.io/hangar/
- **Code and data:** https://github.com/apersonli55555/hangar
- Static HTML built by Python, hosted on GitHub Pages, updated twice a day by
  GitHub Actions. No server, no database, no JavaScript, no paid data.

## Status (2026-12-21)

All three phases are built and live. The daily job has been running on its own;
the last data update in `main` is 2026-12-19.

| Phase | What it does | Status |
|---|---|---|
| 1. Contracts | Department of War daily contract announcements (≥ $7.5M) parsed into `data/awards.csv`, mapped to tickers, shown per company with totals by branch over time | Live: 708 daily pages, 14,525 records (Jan 2, 2024 to Dec 16, 2026), 258 flagged for review (1.8%) |
| 2. Backlog | Remaining performance obligations (RPO) and revenue from SEC EDGAR; each award's size as % of RPO and revenue ("materiality") | Live; TDG and HWM show "not reported" (no RPO tag in XBRL) |
| 3. Pitches | Five timestamped pitches (HII, KTOS, LMT, NOC long; GE short, closed), SHA-256 fingerprints, Internet Archive copies, dated updates with EV/sales, EV/EBITDA, guidance and price targets, scored against SPY | Live; score shows entry prices only so far (no monthly prices typed in yet) |
| Design | "Flight line" redesign, CSS-only motion and scroll reveal | Merged (PR #1 of the recreated repo) |

Tests: `python -m pytest -q` → 424 passed on 2026-12-21.

## What's next

1. **Monthly pitch prices.** Add one line per open pitch plus SPY to
   `data/pitch_marks.csv` about once a month (instructions in
   `pitches/README.md`). Only the 2026-11-06 entry prices exist so far, so no
   returns are shown yet.
2. **Analytics.** GoatCounter is wired in but off: create a free account at
   goatcounter.com, then add the repo variable `GOATCOUNTER_CODE`
   (Settings → Secrets and variables → Actions → Variables).
3. **Data audit.** Work through `REVIEWING.md`: the 44-record audit sample
   (`python -m scripts.audit_sample`) and the $10B+ amounts held for human
   confirmation (`python -m scripts.review`). `data/reviewed.csv` is still empty.
4. **Ticker rules marked "(verify)".** 14 rules in `data/ticker_aliases.csv`
   came from general knowledge; check each against the parent's 10-K
   Exhibit 21 on SEC EDGAR.
5. **Price data permission.** A request to Tiingo is drafted in
   `docs/tiingo_permission_request.md` (status unknown: check whether it was sent).

## Key decisions and why

- **War.gov blocks bots, so we read Internet Archive copies.** We never get
  around bot protection. The RSS feed lists the daily pages; the archive's copy
  supplies the text. Every award links to both.
- **Every number links to its source.** Clicking an award amount opens the
  archived government page with that figure highlighted. Tests enforce source
  links on every page.
- **Never guess.** When a parsing rule can't extract a value cleanly, the field
  stays empty and `review_reasons` says why. Typos in the government's text are
  flagged, never "fixed".
- **Contract value ≠ revenue.** Totals split *definite* awards from *potential*
  (ceilings, maximums, new IDIQ contracts). Shared pools, repeats, corrections
  and flagged records are never counted.
- **No price data on the site.** The free price APIs checked (Tiingo,
  Massive/Polygon, Alpha Vantage, Twelve Data, EODHD, Finnhub, FRED's S&P 500)
  forbid public display. Awards link out to Yahoo Finance instead. Pitch returns
  are calculated only from closing prices the author types in by hand.
- **Pitches are locked.** Published text is fingerprinted; editing it fails the
  tests and stops the site from updating. New thoughts go in dated
  `## Update` / `## Closed` sections.
- **Honest User-Agent with a project contact.** All SEC and archive requests
  carry the `HANGAR_CONTACT` contact; the daily job refuses to run without it.
- **Python standard library + Jinja2 + pytest only.** Easy to explain, nothing
  to break.
- **No AI co-author credit in commits.** Turned off in Claude Code's settings
  on the author's computer; the repo was recreated on 2026-11-14 with clean
  history.

## How to run it

Requirements: Python 3.12, Git. Any laptop works; no special hardware.

```bash
pip install -r requirements.txt                  # jinja2, pytest
python -m pytest -q                              # all tests (run before every push)
python -m pipeline.run build                     # re-parse cached pages into data/*.csv
python -m pipeline.site                          # build the website into site/
python -m http.server 8765 --directory site      # preview at http://localhost:8765
```

Commands that make network requests need the contact set first (PowerShell):

```powershell
$env:HANGAR_CONTACT = "Hangar student research project, <project email>"
python -m pipeline.run daily                     # fetch new announcements
python -m pipeline.edgar fetch                   # refresh SEC data
python -m scripts.valuation LMT NOC              # trailing-12-month EBITDA with filing links
```

GitHub Actions (`.github/workflows/daily.yml`) runs tests → fetch → build →
site checks → commit data → deploy, twice a day Monday to Saturday. A failed
step publishes nothing, and GitHub emails the repo owner.

## Secrets and settings (values not stored here: needs re-entry if the repo moves)

| Name | Where | Needed for |
|---|---|---|
| `HANGAR_CONTACT` | GitHub repo secret | Contact in the User-Agent for war.gov RSS, Internet Archive and SEC requests; the daily job stops without it |
| `GOATCOUNTER_CODE` | GitHub repo variable (not set yet) | Privacy-friendly visitor counts |
| GitHub Pages source = "GitHub Actions" | Repo Settings → Pages | Publishing the site |

No API keys, tokens, passwords or `.env` files are used or committed.

## Open bugs and questions

- **36 business days have no archived announcement.** 28 are the Oct 1 – Nov 11,
  2025 government shutdown (pages resume Nov 12, 2025; not confirmed from an
  official source). Two recent days are waiting for the archive's copy.
- **258 flagged records (1.8%)** have no reliable headline amount or company;
  most are genuine gaps in the source text.
- **Component makers barely appear.** TDG and HWM sell mostly through prime
  contractors; subcontracts are never announced, so contract data says little
  about them. The TransDigm subsidiary list is also incomplete.
- **`hangar-bot` commit identity.** The daily job signs data commits as
  `hangar-bot@users.noreply.github.com`, which GitHub matches to an unrelated
  account. Switching to `github-actions[bot]` is a one-line workflow change, not
  done yet.
- **Northrop's price target ($561) is above both EV/EBITDA cross-checks
  ($491–543).** Noted in its 2026-11-10 update; worth revisiting with the
  Q4 2026 results.
- **Kratos' EV/EBITDA is about 63x** on reported numbers (adjusted EBITDA
  excludes stock pay). Its pitch now says the call is wrong if 2027 operating
  income stays under $50 million.
