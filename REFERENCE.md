# Supplier Scraper — Reference

**Client:** Schion International (Pakistan). **Purpose:** find non-ferrous scrap traders via
the Google Places API, score them, review locally, and email outreach over SMTP.
**Status (2026-12-27):** shipping v1.0.2, **code frozen for 14 weeks.** Last product-code
commit is `fac30b0` (2026-09-22, PR #1 — Places error statuses); all seven commits since are
review notes. Treat "active project" as aspirational until something lands.

## What actually ships

Everything is in `standalone/` (2,254 lines of Python): a single PyInstaller `.exe` (or
`python cli.py`) with a local SQLite DB and a FastAPI/Jinja dashboard on `127.0.0.1:8080`.

| Layer | Reality |
|---|---|
| CLI | Click — `setup`, `serve`, `scrape`, `validate`, `send`, `status` (`cli.py`, 434 ln) |
| Dashboard | FastAPI + Jinja2, server-rendered (`web_server.py`, 801 ln, `templates/`) |
| Scraping | Google Places **(legacy)** Text Search + Place Details via `httpx` (`places_scraper.py:26-27`) |
| Email extraction | plain regex over raw HTML, **no BeautifulSoup** (`website_email_extractor.py`) |
| Scoring | 3-layer keyword/place-type scoring, 0-100 (`keyword_classifier.py`) |
| Email delivery | **SMTP** (`email_sender.py`) — SendGrid removed in `73762a0`. New connection + login **per recipient** |
| Validation | Hunter.io → ZeroBounce, both optional; `True` if neither key is set. **CLI only** — no web route |
| Billing guard | monthly call counters in `call_counts.json`, 10k/month each (`billing_guard.py`) |
| Jobs | in-process daemon threads with cooperative cancellation (`job_registry.py`) |
| Config | `config.ini` (configparser, `interpolation=None`) — gitignored |

`backend/` and `frontend/` are an **abandoned** Celery/Postgres/Scrapy/Selenium/React stack.
Nothing in `standalone/` imports them — candidates for deletion.

## Run it

```bash
cd standalone
python3 -m venv .venv && .venv/bin/pip install -r requirements_standalone.txt
.venv/bin/python cli.py serve                        # → localhost:8080, redirects to /setup
.venv/bin/python cli.py scrape --city "Dallas, TX"
.venv/bin/python cli.py scrape --all-us --resume     # NOT `--resume` alone; that exits 1
.venv/bin/python -m unittest discover tests
```

Needs Python 3 (3.14 works), a Google Places API key **with billing enabled**, and SMTP
credentials — both entered on `/setup`. Deps are pinned, but `beautifulsoup4`/`lxml` are
listed and imported by nothing. **No CI job runs the tests**; without a venv, `discover tests`
collects only the 4 `test_job_registry` cases and errors on the other two modules.

## Data files (beside the exe / in `standalone/`)

`supplier_scraper.db` · `config.ini` (secrets, never commit) · `call_counts.json` ·
`email_template.txt` (body; subject is in config.ini) · `cities_us.txt` (267 lines, 13
duplicates) · `supplier_scraper.log`. `search_terms.txt` is bundled but read by nothing.
Frozen builds resolve all of these from `Path(sys.executable).parent` and only `templates/`
from `sys._MEIPASS` (`web_server.py:31-34`) — so anything the app reads must be in the release
**zip**, not just in the spec's `datas`. `db.py:32-34` is `create_all`: it creates missing
**tables** but never adds **columns**, so a new model field breaks existing client DBs while a
new table is safe.

## Releasing

Bump `standalone/version.py` → commit → `git tag vX.Y.Z` → push tags → Actions builds the exe
→ upload it → edit the public Gist. Manifest filename is **`Supplier_Scraper.json`**
(`update_checker.py:15`); root README still says `version.json` in three places and is wrong.
`update_checker.py:47-48` swallows every exception, so a wrong filename 404s silently. The
banner appears only on next app start — the check runs once at import (`web_server.py:124-130`).

## Current state of play

Works end to end *from source*: scrape → review → validate → send, plus job cancellation, CSV
export, DB backup, duplicate detection, a daily send cap (web only), unsubscribe flagging,
update banner. Five things undercut that, ranked in `TODO.md`:

1. **One SMTP failure writes off the whole send queue.** `send_one` returns the same
   `success: False` for a revoked app password as for a real bounce (`email_sender.py:101-115`
   wraps `login` and `sendmail` in one `except`), and both loops map that to
   `email_status = "bounced"` (`web_server.py:523`, `cli.py:359`). `bounced` is excluded from
   every send query and **nothing in the repo ever resets it**, so a bad password silently
   destroys 200 approved contacts in one run.
2. **A failed Hunter.io call writes off contacts permanently.** `validator.py:18-24` never
   calls `raise_for_status()`; a 401 or quota 402 yields `result=""` → returns `False` →
   `email_valid=False`, and the send filters exclude it while `cli.py:293-294` only re-checks
   `NULL` rows. Hunter's free tier is ~25-50/month against an uncached full-table pass.
3. **The release zip has never contained `cities_us.txt`** (`build-exe.yml:38-41`, four files
   only), so `--all-us`/Resume fail and the Scrape page reads "0 / 0 combinations" on every
   client machine. Dev runs are unaffected, which is why it has survived seven reviews.
4. **`mark_done` runs on cancel (`places_scraper.py:168`), on billing stop (`:183`) and after
   per-place Details failures (`:209`)**, recording half-scraped areas as "done, 0 results".
5. **`--all-us` has no reachable finish line.** 2,136 areas ≈ 128,000 Place Details calls vs a
   10,000/month cap; "Scrape All US" passes `rescrape_days=0` (`web_server.py:685`) so it
   restarts at area 1 every time. Neither mode advances past ~city 21.

Also: no `List-Unsubscribe` header on cold commercial mail at 200/day; the daily cap is off
00:00-05:00 PKT and absent from `cli.py send`; `/contacts/duplicates` is O(n²)
`SequenceMatcher` on the request thread (`web_server.py:280-295`); the scraper targets the
**legacy** Places API, closed to new Cloud projects since 2025-03-01, so the whole thing rides
one grandfathered key.

Tests: 13 in `standalone/tests/` — 8 in `test_core.py` (scoring, email extraction, resume
window, template substitution), 4 in `test_job_registry.py` (lifecycle), 1 in
`test_places_scraper.py` (`REQUEST_DENIED` on Text Search). Nothing covers `validator`,
`billing_guard`, `email_sender.send_one`, `update_checker`, the daily cap, the Place Details
failure path, or any HTTP route.
