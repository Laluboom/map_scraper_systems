# TODO — Supplier Scraper

Ranked, best first. Reviewed 2026-12-03. **No product code has changed since 2026-09-22**
(`fac30b0`); tasks 1 and 5 are now on their fifth consecutive review.

---

## 1. [BUG] Stop `mark_done` from writing off half-scraped areas

`places_scraper.py:168` (cancel), `:183` (billing limit) and `:209` (fall-through after a
Place Details failure) all record an area as complete when it isn't. `ScrapedArea`
(`models.py:48-53`) has no completeness column, so `result_count=0` from a failed area is
indistinguishable from a city that genuinely had no email-bearing businesses, and
`is_done` (`area_manager.py:13-22`) then skips that city×term for `rescrape_days` (30).

**What is new this round:** the previous four reviews justified this with an exotic
`OVER_QUERY_LIMIT` trip. It is not exotic. The `BillingLimitError` path at `:181-184` is
the guard this project ships *on purpose*, and task 2 shows it fires on every full-US run.
The most likely real-world trigger of this bug is the application working as designed.

Fix: a local `area_failed` flag; delete the `mark_done` calls at `:168` and `:183`; guard
`:209`. Explicitly **not** a new column — `db.py:32-34` is `create_all`, which creates
missing tables but never adds columns, so a new field raises `no such column` on every
client DB already in the field.

The one test that would have caught it, a six-line variation on `test_places_scraper.py:22`:
patch `httpx.get` with a side-effect list (Text Search `OK`, then Details 200 carrying
`OVER_QUERY_LIMIT`) and assert `ScrapedArea` is empty afterwards.

~45 min.

---

## 2. [DESIGN] `--all-us` cannot finish, and the resume window guarantees it loops

267 cities (`cities_us.txt`) × 8 terms (`search_terms.txt`) = **2,136 areas**, up to 60
Place Details calls each ≈ 128,000 calls. `billing_guard.py:25` caps Place Details at
10,000/month. The run therefore dies around area **167 of 2,136** — roughly city 21 of 267
— and one full pass needs ~13 months of free-tier budget. `README.md:74-79` presents
`scrape --all-us` as a single command with no hint of this.

Worse, the two clocks collide. `billing_guard._month_key()` (`:47-48`) resets the counter on
the **calendar month**; `rescrape_days` is **30** (`config.ini.example:29`). Run the resume
once a month and the first ~167 areas are always just over 30 days stale, so `is_done`
returns `False` and the month's entire budget is spent re-scraping the same first ~21
cities. The client never sees a trader from city 22 onward.

Fix is a decision, not just code: raise `rescrape_days` well past the reset period (90+),
and make `_scrape_page_ctx` / the CLI print the real ceiling before starting
(`areas_remaining × est_calls` vs `calls_left_this_month`) so the ceiling is visible rather
than discovered 10,000 calls in.

~45 min.

---

## 3. [QUICK WIN ~15min] Add `List-Unsubscribe` headers to outgoing mail

`email_sender.py:95-99` sets only Subject/From/To. The body
(`email_template.txt:30`) tells recipients to "reply with UNSUBSCRIBE in the subject line",
but nothing in the repo reads a mailbox — no IMAP, no poller. Grep confirms the only writer
of `Trader.unsubscribed` is the manual button at `web_server.py:228-237`, and
`contacts.html:88` only renders it when `email_status == 'sent'`. So the advertised opt-out
depends entirely on a human noticing a reply in Gmail and clicking.

This is cold commercial email to US companies at 200/day. Gmail and Yahoo have required
`List-Unsubscribe` from bulk senders since Feb 2024, and an unhonoured opt-out is the
CAN-SPAM provision with actual penalties attached. Two headers —
`List-Unsubscribe: <mailto:...?subject=unsubscribe>` and
`List-Unsubscribe-Post: List-Unsubscribe=One-Click` — are ~10 lines and also help
deliverability immediately.

Follow-up (not this task): nothing closes the loop automatically. Worth deciding whether
that mailbox gets polled or the client accepts a manual process.

---

## 4. [BUG] One shared daily send cap, on a UTC day boundary

`web_server.py:150-157` compares `EmailLog.created_at` against **local** midnight
(`datetime.combine(date.today(), min.time())`), but rows are written naive-UTC at
`web_server.py:538` and `cli.py:371`. At UTC+5 (the client is in Pakistan) the cap counts 0
between local 00:00 and 05:00, so both the pre-flight check at `:486` and the in-loop
re-check at `:513` pass unconditionally — a campaign started at 00:30 PKT sends the entire
pending list.

Separately, `cli.py:311-383` applies **no cap at all** — no `_daily_cap()`, no
`_sent_today()`, only throttle pacing at `:325` (30/min vs the web path's 20/min). That is
the path `README.md:34` tells the client to run. Gmail's ~500/day ceiling is an account
suspension, not a soft failure.

Fix: move `_daily_cap`/`_sent_today` somewhere both entry points import, and compare against
`datetime.utcnow()`-derived midnight to match how the rows are written.

~45 min.

---

## 5. [TEST] A CI job that runs the tests and asserts the zip is complete

`build-exe.yml` triggers only on `v*.*.*` tags (`:3-5`) and only builds the exe — **nothing
anywhere runs the 13 tests in `standalone/tests/`**. The `test_places_scraper.py` that
shipped with PR #1 has never been executed; its own PR body says the sandbox lacked
`sqlalchemy`/`httpx`, and that is still true here. This is why a half-fix has looked like a
whole fix for five reviews.

Same job closes the oldest bug in this file: `:38-41` copies exactly `config.ini`,
`README.md` and `SETUP_GUIDE.pdf`, and `Compress-Archive` lists exactly four files —
`cities_us.txt` is not among them. `supplier_scraper.spec:15-16` bundles it into `_MEIPASS`,
but `web_server.py:32` is the only `_MEIPASS` read site and covers `templates/` only, so
`cli.py:28`, `web_server.py:567` and `:631` all read
`Path(sys.executable).parent / 'cities_us.txt'` and find nothing. `--all-us` and Resume have
never worked in a shipped build; the Scrape page reads "0 / 0 combinations" on every client
machine. It survives because the dev path falls back to `Path(__file__).parent`.

Fix: a `push`-triggered job running `python -m unittest discover tests`, one `Copy-Item` for
`cities_us.txt`, and a post-`Compress-Archive` assertion on the zip's contents so it cannot
silently regress again.

~45 min.

---

## Open question that outranks this list

`places_scraper.py:26-27` targets the **legacy** Places API, closed to new Google Cloud
projects since 2025-03-01, while `cli.py:79,133` and `templates/setup.html:42` all instruct
the client to create a new project and enable it. Today's build works on one grandfathered
key. Two minutes in the Cloud console on a fresh project settles whether a second client can
ever be onboarded — and whether tasks 1-5 are maintenance or a rewrite. Write the answer
down here so review six isn't guessing.

## Dropped this round

- `rating` in `DETAILS_FIELDS` / `billing_guard`'s invented free-tier numbers — real, but
  cost-tuning is noise next to task 2's structural ceiling. Revisit after it.
- `beautifulsoup4`/`lxml` in `requirements_standalone.txt` with nothing importing them —
  true, cosmetic.
- `scrape --resume` alone exiting 1 (`cli.py:258-267`) and the README's stale `version.json`
  references — now documented accurately in `REFERENCE.md`; not worth a slot.
