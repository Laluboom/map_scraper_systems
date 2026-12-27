# TODO — Supplier Scraper

Ranked, best first. Reviewed 2026-12-27. **No product code has changed since 2026-09-22**
(`fac30b0`) — 14 weeks, seven consecutive reviews, zero commits that are not review notes.
Task 1 is new this round and outranks everything previously listed. Read "The decision that
outranks this list" at the bottom before starting anything.

---

## 1. [BUG] One bad SMTP password writes off the entire send queue, permanently

This is the same failure shape as task 2 but on the far more expensive side of the pipeline,
and it has not been flagged in six previous reviews.

`email_sender.send_one` returns the **same** `{"success": False, "error": ...}` shape for
every possible failure. `:89-90` returns it before touching the network when config is
missing; `:101-115` wraps connect, `ehlo`, `starttls`, **`server.login`** and `sendmail` in
one `except Exception`. A revoked Gmail app password, a DNS failure and a genuine
"recipient does not exist" are indistinguishable to the caller.

Both send loops then collapse that into one line — `web_server.py:523` and `cli.py:359`:

```python
new_status = "sent" if result["success"] else "bounced"
```

`bounced` is terminal. Both send queries require `Trader.email_status == "pending"`
(`web_server.py:499`, `cli.py:332`). A repo-wide grep for writers of `email_status` returns
exactly three: `web_server.py:235` (unsubscribe, deliberate), `web_server.py:524` and
`cli.py:360`. **Nothing anywhere resets `bounced` → `pending`**, and
`contacts.html:76` hides the approve/reset controls once status is in `('sent', 'bounced')`,
so there is no manual path either.

Concrete failure: the client's Gmail app password is invalidated (Google does this on any
account password change) and they press Send with 200 approved contacts queued.
`server.login` raises on every iteration, neither loop counts consecutive failures, and
twenty minutes later all 200 are `bounced` — zero emails delivered, the entire approved,
validated, ready-to-send list destroyed. Those are the most expensive rows in the system:
each cost a Place Details call plus up to six website fetches
(`website_email_extractor.py:72-86`) and a Hunter.io verification.

The one signal that should expose it is already noise: `web_server.py:235` writes
`email_status = "bounced"` for **unsubscribes** too, so the dashboard's "Bounced" tile
(`:172`) mixes real bounces, unsubscribes and this write-off into one number.

Fix, ~40 min: `smtplib` already raises distinct types. Catch `SMTPAuthenticationError`,
`SMTPConnectError` and `OSError`/`socket.gaierror` separately and return
`{"success": False, "fatal": True, ...}`; let only `SMTPRecipientsRefused` /
`SMTPSenderRefused` produce `bounced`. In both loops, on `fatal` leave `email_status` at
`"pending"` and abort the run (`jobs.mark_failed` / `click.echo` + return) on the first one.

The test that would catch it: patch `smtplib.SMTP` so `login` raises
`SMTPAuthenticationError` and assert the trader's `email_status` is still `"pending"` and
the loop stopped after one attempt.

While in `send_one`: it opens a fresh TCP connection, TLS handshake and `AUTH LOGIN` for
**every single recipient**, and re-reads `config.ini` and `email_template.txt` from disk each
time (`:79-80`, `:92`). 200 logins/day from one IP is exactly what Gmail rate-limits.
Hoisting the connection out of the loop is the obvious follow-up, not part of this hour.

---

## 2. [BUG] A failed Hunter.io call marks every email permanently invalid

`validator.py:18-24` never calls `raise_for_status()` and never distinguishes "the API said
no" from "the API did not answer". On any non-200 — 401 for a bad key, 429/402 for quota —
`r.json().get("data", {})` is `{}`, `result` is `""`, `"" in ("deliverable", "risky")` is
**False**, and the function returns `False`. The `except` at `:25` never fires, because a 401
with a JSON body is not an exception.

That `False` is terminal, for the same reason task 1's `bounced` is. `cli.py:301` writes it to
`Trader.email_valid`, the send queries filter `Trader.email_valid.isnot(False)`
(`web_server.py:501`, `cli.py:334`), and `cli.py:293-294` only ever re-validates rows where
`email_valid == None`. There is **no re-validate route in the web UI at all** — grep confirms
the only writer is `cli.py:301`.

Hunter.io's free tier is ~25-50 verifications/month and `cli.py validate` walks the whole
table in one uncached pass. On a 200-contact list the first ~25 validate correctly and
**contacts 26-200 are all written off** by a quota response. The dashboard then shows
"Email-validated: 25" (`web_server.py:173`) with nothing anywhere saying why.

Fix: `r.raise_for_status()` inside the `try`, and return `None` (unknown) rather than `False`
when the payload has no `data.result` — leaving the row `NULL` so the next `validate` run
retries it. Same treatment for ZeroBounce at `:30-35`. `email_valid` is already
`nullable=True` (`models.py:25`), so no schema change.

Test: patch `httpx.get` to return 402 with `{"errors":[{"details":"quota"}]}` and assert
`validate()` does not return `False`.

~30 min.

---

## 3. [QUICK WIN ~15min] Put `cities_us.txt` in the release zip

Re-confirmed this round. `.github/workflows/build-exe.yml:38-41` copies exactly three files
into `dist\` — `config.ini`, `README.md`, `SETUP_GUIDE.pdf` — and `Compress-Archive -Path`
names exactly four. `cities_us.txt` is in neither. `supplier_scraper.spec:16` bundles it into
`_MEIPASS`, but `web_server.py:31-34` is the only `_MEIPASS` read site and resolves
`templates/` only; `cli.py:28`, `web_server.py:566` and `:627` all read
`Path(sys.executable).parent / 'cities_us.txt'` and find nothing.

Consequence on every shipped build: `--all-us` exits via `cli.py:261`, the dashboard's Scrape
All / Resume buttons bounce to "No cities loaded" (`web_server.py:667-668`), and
`_scrape_page_ctx` computes `num_cities = 0` (`:577-580`) so `scrape.html:46` reads
"0 / 0 combinations". Two of the three scrape modes have never worked for the client. It
survives because the dev path falls back to `Path(__file__).parent`, where the file exists.

Fix is two lines: `Copy-Item "cities_us.txt" "dist\cities_us.txt"` and adding
`"dist\cities_us.txt"` to the `Compress-Archive -Path` list. The assertion that stops it
regressing belongs to task 5.

---

## 4. [BUG] Stop `mark_done` from writing off half-scraped areas

`places_scraper.py:168` (cancel), `:183` (billing limit) and `:209` (fall-through after a
Place Details failure) all record an area as complete when it is not. `ScrapedArea`
(`models.py:48-53`) has no completeness column, so `result_count=0` from an aborted area is
indistinguishable from a city that genuinely had no email-bearing businesses, and `is_done`
(`area_manager.py:13-22`) then skips that city×term for `rescrape_days` (30).

The trigger is the app working as designed, not an exotic API failure: the `BillingLimitError`
path at `:181-184` is a guard this project ships **on purpose**, and the arithmetic below
shows it fires on every full-US run. Cancel at `:166-169` is a button on `scrape.html:27`.

Fix: a local `area_failed` flag; delete the `mark_done` calls at `:168` and `:183`; guard
`:209`. Explicitly **not** a new column — `db.py:32-34` is `create_all`, which creates missing
tables but never adds columns, so a new field raises `no such column` on every client DB
already in the field.

Test, a six-line variation on `tests/test_places_scraper.py:22`: patch `httpx.get` with a
side-effect list (Text Search `OK`, then Details carrying `OVER_QUERY_LIMIT`) and assert
`ScrapedArea` is empty afterwards.

~45 min.

---

## 5. [TEST] A CI job that runs the tests

`build-exe.yml:3-5` triggers only on `v*.*.*` tags and only builds the exe — **nothing
anywhere runs the tests in `standalone/tests/`**. Verified again this round: `python -m
unittest discover tests` in this sandbox errors on `test_core.py:5` and
`test_places_scraper.py:4` (`No module named 'sqlalchemy'`) and runs only the 4
`test_job_registry` cases. `test_places_scraper.py`, which shipped with PR #1 in September,
still has never been executed anywhere.

This is now the task that pays for tasks 1 and 2 — both are single-mock, ten-line tests that
only matter if something runs them.

Fix: a `push`-triggered job that `pip install -r standalone/requirements_standalone.txt` and
runs `python -m unittest discover tests`, plus a post-`Compress-Archive` assertion on the
zip's file list so task 3 cannot silently regress.

~45 min.

---

## The decision that outranks this list

Fourteen weeks, seven reviews, no code. Two things to settle before an eighth:

1. **Is the API dead?** `places_scraper.py:26-27` targets the **legacy** Places API, closed to
   new Google Cloud projects since 2025-03-01, while `cli.py:79,133` and `setup.html:42` all
   tell the client to create a new project and enable it. Today's build works on one
   grandfathered key. Two minutes in the Cloud console on a fresh project settles whether a
   second client can ever be onboarded — and whether tasks 1-5 are maintenance or a rewrite.
   **Write the answer here so review eight is not guessing.**
2. **Is anyone going to do any of this?** If no, say so in `REFERENCE.md`, mark the repo
   frozen, and drop it out of the daily rotation. Seven identical reviews is a worse outcome
   than an honest "not maintained".

## Still true, no slot this round

- **`--all-us` has no reachable finish line.** 267 cities × 8 terms = 2,136 areas, up to 60
  Place Details each ≈ 128,000 calls against `billing_guard.py:25`'s 10,000/month cap — the run
  dies around area 167 of 2,136. "Scrape All US" passes `rescrape_days=0`
  (`web_server.py:685`) and `area_manager.py:20-21` treats 0 as "never skip", so it restarts at
  area 1 every time; Resume's 30-day window collides with `_month_key()`'s calendar-month reset
  (`billing_guard.py:47-48`). No button makes monotonic progress. Needs a product decision, not
  just code.
- **Nothing remembers a dead place.** Only email-bearing places get a `google_place_id` row
  (`places_scraper.py:195-197`, and `:90-95` returns `False` without recording), so every
  repeat re-pays a Details call plus up to six website fetches for a place already rejected.
- **`/contacts/duplicates` is O(n²) `SequenceMatcher` on the request thread**
  (`web_server.py:280-295`), over every non-unsubscribed trader with no limit. 2,000 contacts
  is ~2,000,000 ratio computations — the page is unusable at the scale the scraper is aiming
  for. The exact-email and phone passes above it are fine; only pass 3 needs blocking
  (e.g. bucket by first token) or a row cap.
- **`.format()` on the user-edited template fails all-or-nothing.** One stray `{` anywhere in
  the body makes `build_email_body` (`email_sender.py:72-75`) swallow the error and return the
  template **verbatim**, so `Dear {greeting},` goes out to every prospect.
  `tests/test_core.py:116-119` enshrines that fallback as correct, and only tests a template
  with no `{greeting}` in it, so it does not notice.
- **No `List-Unsubscribe` header** (`email_sender.py:95-99` sets Subject/From/To only). Gmail
  and Yahoo have required it from bulk senders since Feb 2024; this is cold commercial mail at
  200/day. ~15 min — it was the quick win for two rounds and never got done.
- **Daily send cap is off 00:00-05:00 PKT, and absent entirely from the CLI.**
  `web_server.py:151-159` compares `EmailLog.created_at` to *local* midnight while rows are
  written naive-UTC at `:537` and `cli.py:373`; `cli.py:311-384` has no cap at all and
  throttles at 30/min (`:325`) vs the web path's 20 (`web_server.py:491`).
- Dead `[proxy] proxy_url` in `config.ini.example:35-38` — zero readers. `search_terms.txt` is
  bundled by `supplier_scraper.spec:17` and read by nothing (terms come from `config.ini`).
  `beautifulsoup4`/`lxml` pinned in `requirements_standalone.txt`, imported by nothing.
- `TEST_RUN_OUTPUT.txt` still shows SendGrid errors; SendGrid was removed in `73762a0`.
- `backend/` and `frontend/` remain an abandoned Celery/Postgres/Scrapy/React stack that
  nothing in `standalone/` imports.
