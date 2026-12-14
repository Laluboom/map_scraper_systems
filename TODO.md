# TODO — Supplier Scraper

Ranked, best first. Reviewed 2026-12-14. **No product code has changed since 2026-09-22**
(`fac30b0`) — 12 weeks, six consecutive reviews, zero commits that are not review notes.
Task 3 and task 5 are on their sixth round. Read "The decision that outranks this list" at
the bottom before starting anything.

---

## 1. [BUG] A failed Hunter.io call marks every email permanently invalid

`validator.py:18-24` never calls `raise_for_status()` and never distinguishes "the API said
no" from "the API did not answer". On any non-200 — 401 for a bad key, 429/402 for quota —
`r.json().get("data", {})` is `{}`, `result` is `""`, `"" in ("deliverable", "risky")` is
**False**, and the function returns `False`. The `except` block at `:25` never fires, because
a 401 with a JSON body is not an exception.

That `False` is terminal. `cli.py:301` writes it to `Trader.email_valid`, the send queries
filter `Trader.email_valid.isnot(False)` (`web_server.py:501`, `cli.py:334`), and
`cli.py:293-294` only ever re-validates rows where `email_valid == None`. There is **no
re-validate route in the web UI at all** — grep confirms the only writer is `cli.py:301`. So
the only way back from a wrongly-invalidated contact is editing SQLite by hand.

This is not a hypothetical. Hunter.io's free tier is ~25-50 verifications/month, `README.md:20`
tells the client to get a key, and `cli.py validate` walks the whole table in one pass with no
caching. On a 200-contact list the first ~25 validate correctly and **contacts 26-200 are all
written off as invalid** by a quota response. The dashboard then shows "Email-validated: 25"
(`web_server.py:173` counts `== True`) and the Send page shows a shrunken ready-count, with
nothing anywhere saying why.

Fix: `r.raise_for_status()` inside the `try`, and return `None` (unknown) rather than `False`
when the payload has no `data.result` — leaving the row `NULL` so the next `validate` run
retries it. Same treatment for ZeroBounce at `:30-35`. `email_valid` is already
`nullable=True` (`models.py:25`), so this needs no schema change.

The test that would catch it: patch `httpx.get` to return a 402 with
`{"errors":[{"details":"quota"}]}` and assert `validate()` does not return `False`.

~30 min.

---

## 2. [QUICK WIN ~15min] Put `cities_us.txt` in the release zip

`.github/workflows/build-exe.yml:38-41` copies exactly three files into `dist\` —
`config.ini`, `README.md`, `SETUP_GUIDE.pdf` — and `Compress-Archive -Path` names exactly
four. `cities_us.txt` is in neither. `supplier_scraper.spec:15-16` bundles it into `_MEIPASS`,
but `web_server.py:31-34` is the only `_MEIPASS` read site and it resolves `templates/` only;
`cli.py:28`, `web_server.py:566` and `:627` all read
`Path(sys.executable).parent / 'cities_us.txt'` and find nothing.

Consequence on every shipped build: `--all-us` exits via `cli.py:261`, the dashboard's Scrape
All / Resume buttons bounce to "No cities loaded" (`web_server.py:667-668`), and
`_scrape_page_ctx` computes `num_cities = 0` so `scrape.html:46` reads "0 / 0 combinations"
and `scrape.html:71` advertises "iterate all 0 city × term combinations". Two of the three
scrape modes have never worked for the client. It has survived six reviews because the dev
path falls back to `Path(__file__).parent`, where the file is present.

Fix is two lines: one `Copy-Item "cities_us.txt" "dist\cities_us.txt"` and adding
`"dist\cities_us.txt"` to the `Compress-Archive -Path` list. Ten minutes, and it unbreaks a
headline feature. The assertion that stops it regressing belongs to task 5.

---

## 3. [BUG] Stop `mark_done` from writing off half-scraped areas

`places_scraper.py:168` (cancel), `:183` (billing limit) and `:209` (fall-through after a
Place Details failure) all record an area as complete when it is not. `ScrapedArea`
(`models.py:48-53`) has no completeness column, so `result_count=0` from an aborted area is
indistinguishable from a city that genuinely had no email-bearing businesses, and `is_done`
(`area_manager.py:13-22`) then skips that city×term for `rescrape_days` (30).

The likeliest trigger is the app working as designed, not an exotic API failure: the
`BillingLimitError` path at `:181-184` is a guard this project ships **on purpose**, and
task 4 shows it fires on every full-US run. Cancel at `:166-169` is a button on
`scrape.html:27`.

Fix: a local `area_failed` flag; delete the `mark_done` calls at `:168` and `:183`; guard
`:209`. Explicitly **not** a new column — `db.py:32-34` is `create_all`, which creates missing
tables but never adds columns, so a new field raises `no such column` on every client DB
already in the field.

The test, a six-line variation on `tests/test_places_scraper.py:22`: patch `httpx.get` with a
side-effect list (Text Search `OK`, then Details carrying `OVER_QUERY_LIMIT`) and assert
`ScrapedArea` is empty afterwards.

~45 min.

---

## 4. [DESIGN] Nothing remembers a dead place, and "Scrape All US" re-pays for all of them

Two confirmed facts that compound:

**(a) No negative cache.** The only record of a visited `place_id` is
`traders.google_place_id` (`models.py:32`), written solely by `_save_trader`
(`places_scraper.py:97-117`) — which is reached only if an email was found (`:195-197` skips
otherwise) and which also returns `False` without recording anything when the place_id or
email already exists (`:90-95`). So every place with no discoverable email, and every branch
office sharing `info@` with a sibling already in the table, is invisible to the dedupe check
at `:174` forever. Each repeat of that area re-pays **one Place Details call plus up to six
website fetches** (`website_email_extractor.py:72-86`: homepage + five `SUBPAGES`, 8s timeout
each) for a place already known to be useless. Since most Google Places businesses for these
queries have no email on site, the large majority of each month's 10,000-call budget goes to
places the previous run already rejected.

**(b) The "Scrape All US" button sets `rescrape_days=0`.** `web_server.py:685` passes
`rescrape_days if use_resume else 0`, and `area_manager.py:20-21` treats `0` as "never skip".
`scrape.html:71` says so out loud: "iterate all N city × term combinations **from scratch**".

Now the arithmetic. 267 cities (`cities_us.txt`) × 8 terms (`search_terms.txt`) = **2,136
areas**, up to 60 Place Details each ≈ 128,000 calls against `billing_guard.py:25`'s
10,000/month cap — the run dies around area **167 of 2,136**, roughly city 21 of 267. Click
"Scrape All US" again next month and it starts at area 1 and dies in the same 21 cities. The
only mode that advances is Resume, and there `billing_guard._month_key()` (`:47-48`) resets on
the calendar month while `rescrape_days` is 30 (`config.ini.example:29`) — so a monthly resume
finds the first ~167 areas just over 30 days stale and spends the whole budget re-scraping
them. **No button in the dashboard makes monotonic progress through the US.**

Fix is a decision plus code: raise `rescrape_days` well past the reset period (90+), stop
`mode=all` from zeroing it (or relabel that button "Re-scrape everything"), record
email-less places so they are skipped on the next pass, and print the real ceiling before
starting (`areas_remaining × est_calls` vs `calls_left_this_month`) so it is visible rather
than discovered 10,000 calls in.

~45 min for the `rescrape_days` half; the negative cache needs a table, so check
`db.py:32-34` — a *new table* `create_all` will add, unlike a new column.

---

## 5. [TEST] A CI job that runs the tests

`build-exe.yml:3-5` triggers only on `v*.*.*` tags and only builds the exe — **nothing
anywhere runs the 13 tests in `standalone/tests/`**. Confirmed again this round: this sandbox
has no `sqlalchemy`, so `test_places_scraper.py`, which shipped with PR #1 in September, still
has never been executed anywhere. That is exactly why a half-fix (Text Search statuses only,
task 3) has looked like a whole fix for six reviews.

Fix: a `push`-triggered job that `pip install -r standalone/requirements_standalone.txt` and
runs `python -m unittest discover tests`, plus a post-`Compress-Archive` assertion on the
zip's file list so task 2 cannot silently regress.

~45 min.

---

## The decision that outranks this list

Twelve weeks, six reviews, no code. Two things to settle before a seventh:

1. **Is the API dead?** `places_scraper.py:26-27` targets the **legacy** Places API, closed to
   new Google Cloud projects since 2025-03-01, while `cli.py:79,133` and `setup.html:42` all
   tell the client to create a new project and enable it. Today's build works on one
   grandfathered key. Two minutes in the Cloud console on a fresh project settles whether a
   second client can ever be onboarded — and whether tasks 1-5 are maintenance or a rewrite.
   **Write the answer here so review seven is not guessing.**
2. **Is anyone going to do any of this?** If the answer is no, say so in `REFERENCE.md`, mark
   the repo frozen, and drop it out of the daily rotation. Six identical reviews is a worse
   outcome than an honest "not maintained".

## Still true, no slot this round

- **No `List-Unsubscribe` header** (`email_sender.py:95-99` sets Subject/From/To only). The
  body's "reply with UNSUBSCRIBE" is honoured only by a human clicking
  `web_server.py:228-237`; nothing polls a mailbox. Gmail/Yahoo have required the header from
  bulk senders since Feb 2024 and this is cold commercial mail at 200/day. ~15 min whenever
  there is a slot — it was the quick win for two rounds and never got done.
- **Daily send cap is off 00:00-05:00 PKT, and absent entirely from the CLI.**
  `web_server.py:151-159` compares `EmailLog.created_at` to *local* midnight while rows are
  written naive-UTC at `:537` and `cli.py:373`; `cli.py:311-384` has no cap at all and
  throttles at 30/min vs the web path's 20.
- Dead `[proxy] proxy_url` in `config.ini.example:35-38` — grep confirms zero readers.
  `beautifulsoup4`/`lxml` pinned in `requirements_standalone.txt` with nothing importing them.
- `TEST_RUN_OUTPUT.txt` still shows SendGrid errors; SendGrid was removed in `73762a0`.
  Delete the file or regenerate it.
- `backend/` and `frontend/` remain an abandoned Celery/Postgres/Scrapy/React stack that
  nothing in `standalone/` imports.
