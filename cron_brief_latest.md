# Daily brief — map_scraper_systems — 2026-12-03

## What I looked at

`git log --oneline -30` and `git log -4 --stat` first, which settled the framing: **no
product code has changed since `fac30b0` on 2026-09-22.** The only commits in ten weeks are
three review-notes chores, each touching exactly the same four files this one does.

Since the last four reviews had already walked the scrape path, I spent this one on the
modules they covered least — `website_email_extractor.py`, `email_sender.py`, the send route
in `web_server.py` — and on arithmetic nobody had done: `cities_us.txt` and
`search_terms.txt` against `billing_guard.py`'s caps. I did **not** check it in a browser;
the dashboard is a local FastAPI app rather than a Node frontend, its dependencies aren't
installed here (`import sqlalchemy` fails, no venv checked in), and nothing I found needed a
running server.

## The finding that matters, and it is new

**`--all-us` has no reachable finish line, and the two clocks in this codebase are tuned
against each other.**

267 cities × 8 search terms = **2,136 areas**. Each area walks up to 60 places, one Place
Details call apiece (`places_scraper.py:165-187`) — call it ~128,000 calls for a full pass.
`billing_guard.py:25` caps Place Details at 10,000/month. So a full-US run exhausts the
month's budget at roughly **area 167 of 2,136** — about city 21 of 267 — and one complete
pass needs **~13 months** of free tier. `README.md:74-79` presents `scrape --all-us` as a
single command, and the Scrape page offers it as a button.

That alone is a documentation failure. What makes it a defect is the second clock:
`billing_guard._month_key()` (`:47-48`) resets the counter on the **calendar month**, while
`rescrape_days` is **30** (`config.ini.example:29`). Run the resume once a month — the
obvious cadence, since that's when budget returns — and the first ~167 areas are always just
*over* 30 days stale, so `is_done` (`area_manager.py:13-22`) returns `False` and the whole
new budget goes into re-scraping cities 1-21. **The client never sees a trader from city 22
onward, and nothing in the UI would ever tell them.** Two independently sensible constants,
30 days and one calendar month, quietly multiply into a livelock.

This also retires an argument. Four reviews justified the `mark_done` bug with an exotic
`OVER_QUERY_LIMIT` trip. It isn't exotic: the `BillingLimitError` branch at
`places_scraper.py:181-184` calls `mark_done` on a half-walked area, and per the above that
branch is the *expected monthly outcome* of the flagship mode. The most likely trigger of the
longest-standing bug here is the application working as designed. Task 1 stops being
theoretical.

## What else is proposed, and why

**The opt-out doesn't exist.** `email_sender.py:95-99` sets Subject, From and To — no
`List-Unsubscribe`. The body (`email_template.txt:30`) tells recipients to "reply with
UNSUBSCRIBE in the subject line", and nothing in the repo reads a mailbox: no IMAP, no
poller. Grepping every `.py`/`.html`/`.txt` for unsubscribe handling turns up exactly one
writer of `Trader.unsubscribed` — the button at `web_server.py:228-237`, which
`contacts.html:88` only renders once a contact is already `sent`. So the advertised opt-out
runs entirely on a human noticing a reply in Gmail. This is cold commercial email to US
companies at up to 200/day; an unhonoured opt-out is the CAN-SPAM provision with real
penalties, and Gmail and Yahoo have required `List-Unsubscribe` from bulk senders since
Feb 2024. Two headers, ~10 lines, and deliverability improves the same day — that's the
quick win.

**The daily send cap and the CI gap** carry over unchanged and still deserve slots. The cap
compares *local* midnight against naive-UTC rows (`web_server.py:150-157` vs `:538`), so at
UTC+5 it counts zero between 00:00 and 05:00 PKT, and `cli.py send` — the path `README.md:34`
tells the client to run — has no cap at all. Gmail's ~500/day ceiling is an account
suspension. Meanwhile `build-exe.yml` fires only on version tags and only builds the exe, so
the 13 tests have never run anywhere; I folded the five-review-old `cities_us.txt` packaging
bug into that same task, because a CI assertion on the zip is what stops it recurring a
sixth time.

One thing I found and deliberately left off the list: `send_one` opens a new SMTP connection
and does a full login for **every** recipient (`email_sender.py:101-112`), so a 200-email
campaign is 200 TLS handshakes and 200 AUTH attempts — exactly the pattern Gmail flags as
suspicious — and it re-reads `config.ini` twice per email. Hoisting one connection out of the
loop is ~30 minutes. It didn't make the top five only because the cap bug hits the same
account first.

## Health

The code remains good: readable, sensibly bounded modules, `job_registry` and
`billing_guard` both thoughtful, works end to end from source. But I want to be blunt about
the pattern, because this is the fifth review and the first four produced no code.

Tasks 1 and 5 have now been proposed five times. The honest read is that a ranked list isn't
the bottleneck — nobody is picking the list up. If that's because attention moved elsewhere,
this repo doesn't belong in `01_active_projects`, and saying so is more useful than a sixth
list. If it is still active, the fix is to merge *one* task and let CI prove it, rather than
to re-plan.

And one decision still outranks everything: `places_scraper.py:26-27` is on the **legacy**
Places API, closed to new Cloud projects since 2025-03-01, while `cli.py:79,133` and
`setup.html:42` tell clients to create a new project and enable it. Today's build rests on
one grandfathered key. Two minutes in the Cloud console on a fresh project decides whether
the five tasks above are maintenance or a rewrite — and combined with the ~13-month ceiling,
whether the scrape strategy needs rethinking rather than repairing. Write the answer into
`TODO.md` so review six isn't guessing.
