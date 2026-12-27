# Daily brief — map_scraper_systems (2026-12-27)

## What I looked at

Seventh review. `git log --oneline -30` confirms what the last six said: the newest
product-code commit is still `fac30b0` (2026-09-22, PR #1), and every commit since is this
routine's own review notes. Fourteen weeks.

Rather than re-verify the same five findings a seventh time, I read the send pipeline
end to end — `email_sender.py`, both send loops (`web_server.py:474-551`, `cli.py:311-384`),
`job_registry.py` — plus `validator.py`, `places_scraper.py`, `billing_guard.py`,
`area_manager.py`, `website_email_extractor.py`, `keyword_classifier.py`, `models.py`,
`db.py`, the build workflow and `tests/test_core.py`. I ran `python3 -m unittest discover
tests`. **I did not check it in a browser** — the finding this round is in SMTP error
handling, not markup, and there is no venv checked in.

## What I found

**The send queue has the same self-destruct as the validator, and it is worse.** This is new;
six reviews missed it.

`email_sender.send_one` returns one undifferentiated `{"success": False, "error": ...}`.
`:89-90` returns it before touching the network when config is missing; `:101-115` wraps
connect, `ehlo`, `starttls`, **`server.login`** and `sendmail` in a single `except Exception`.
A revoked Gmail app password and "that mailbox does not exist" look identical to the caller.

Both loops then do `new_status = "sent" if result["success"] else "bounced"`
(`web_server.py:523`, `cli.py:359`). `bounced` is terminal: both send queries require
`email_status == "pending"` (`web_server.py:499`, `cli.py:332`), and a repo-wide grep turns up
exactly three writers of `email_status` — the unsubscribe handler and those two lines. Nothing
resets `bounced` → `pending`, and `contacts.html:76` hides the controls once a contact is in
that state, so there is no manual path either. Neither loop counts consecutive failures.

So: Google invalidates the client's app password (it does this on any account password
change), they press Send with 200 approved contacts queued, and twenty minutes later all 200
are `bounced` with zero emails delivered. Those are the most expensive rows in the system —
each cost a Place Details call, up to six website fetches, and a Hunter.io verification.
The one place this should show up is already noise: `web_server.py:235` marks **unsubscribes**
`bounced` too, so the dashboard's "Bounced" tile mixes three unrelated things.

The fix is small. `smtplib` already raises distinct types — catch `SMTPAuthenticationError`,
`SMTPConnectError` and `OSError` as fatal, leave `email_status` at `"pending"`, abort the run;
let only `SMTPRecipientsRefused`/`SMTPSenderRefused` produce `bounced`. ~40 minutes.

Two smaller things worth recording. `send_one` opens a fresh connection, TLS handshake and
`AUTH LOGIN` for *every* recipient and re-reads `config.ini` and the template from disk each
time — 200 logins/day from one IP is exactly what Gmail throttles. And
`/contacts/duplicates` pass 3 (`web_server.py:280-295`) is O(n²) `SequenceMatcher` on the
request thread with no row cap: 2,000 contacts is ~2,000,000 ratio computations, which makes
the page unusable at precisely the scale the scraper is aiming for.

## What I am proposing

1. **[BUG]** Split SMTP transport/auth failures from real bounces — the finding above.
2. **[BUG]** `raise_for_status()` in `validator.py` and return `None` rather than `False` on an
   unanswered call. Same bug shape, carried from previous rounds, still unfixed.
3. **[QUICK WIN]** Two lines in `build-exe.yml` to put `cities_us.txt` in the release zip.
   Without it, "Scrape All US" and Resume have never worked on a client machine and the Scrape
   page reads "0 / 0 combinations". Seventh round for this one.
4. **[BUG]** Stop `mark_done` recording cancelled and billing-stopped areas as complete
   (`places_scraper.py:168`, `:183`, `:209`).
5. **[TEST]** A CI job that actually runs the tests. `unittest discover tests` here errors on
   `sqlalchemy` and executes only 4 of 13 cases; `test_places_scraper.py` has never run
   anywhere since it shipped in September. Tasks 1 and 2 are each a ten-line mock test that
   only matters if something runs them.

Dropped from the list: the `--all-us` arithmetic and the missing negative cache. Both are still
real and are recorded under "Still true", but they need a product decision about what "scrape
all US" is supposed to mean, not an hour of code.

## Verdict

The code is clean and readable — this is not a sloppy project. But it has a systematic defect:
**every path that can fail silently writes a terminal value, and none of them has a recovery
route.** `email_valid=False`, `email_status="bounced"` and `ScrapedArea.result_count=0` all
mean both "we checked and the answer was no" and "we could not check", and in all three cases
the only way back is editing SQLite by hand. Fixing the shape is cheaper than fixing the three
instances.

The larger question is unchanged and now overdue: seven reviews, fourteen weeks, no code. The
legacy Places API question from `TODO.md` (closed to new Cloud projects since 2025-03-01, so
this build rides one grandfathered key) decides whether any of this is maintenance or a
rewrite, and it takes two minutes in the Cloud console. If nobody is going to answer it or do
any of the work, the honest move is to mark the repo frozen and drop it out of the rotation.
