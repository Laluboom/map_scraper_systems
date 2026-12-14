# Daily brief — map_scraper_systems (2026-12-14)

## What I looked at

Six reviews in, I stopped re-litigating the known findings and went looking in the corners
nobody had read: `validator.py`, `website_email_extractor.py`, `job_registry.py`, the
`/scrape` and `/send` routes in `web_server.py`, `config.ini.example`, and `scrape.html`.
I also re-verified every carried claim against the code rather than trusting the previous
`TODO.md`. All of them still hold.

No browser check. `standalone/` is server-rendered FastAPI/Jinja rather than a Node frontend,
and `sqlalchemy`/`httpx`/`fastapi` are not importable in this sandbox — creating a venv needed
an approval an unattended run cannot get. I read the templates directly instead, which is
where two of today's findings come from.

Context worth stating plainly first: the last product-code commit is `fac30b0`, 2026-09-22.
Twelve weeks. Every commit since is a review note. Two of the five tasks below are on their
sixth consecutive round.

## The new finding, and it is the worst one yet

`validator.py:18-24` calls Hunter.io without `raise_for_status()` and with no distinction
between "the API said this address is bad" and "the API did not answer". A 401 for a bad key
or a 402/429 for quota comes back as JSON with no `data.result`, so `result` is `""`,
`"" in ("deliverable", "risky")` is False, and the function returns **`False`**. The `except`
at `:25` never fires — an error response carrying a JSON body is not an exception.

That `False` is terminal. `cli.py:301` writes it to `Trader.email_valid`; both send paths
filter `Trader.email_valid.isnot(False)` (`web_server.py:501`, `cli.py:334`); and
`cli.py:293-294` only ever re-validates rows where `email_valid == None`. I grepped for a
re-validate route and there is none — validation is CLI-only, there is no web entry point at
all. The only way back from a wrongly-invalidated contact is editing SQLite by hand.

This is not an edge case you have to engineer. Hunter.io's free tier is roughly 25-50
verifications a month, `README.md:20` tells the client to get a key, and `cli.py validate`
walks the entire unvalidated table in one pass with no caching. Run it on a 200-contact list
and the first ~25 validate correctly while **contacts 26-200 are written off by a quota
response**. The dashboard then cheerfully reports "Email-validated: 25" — `web_server.py:173`
counts `== True` — and the Send page shows a shrunken ready-count with nothing anywhere
explaining it. The fix is `raise_for_status()` plus returning `None` instead of `False` when
the payload has no verdict, which leaves the row `NULL` so the next run retries it.
`email_valid` is already `nullable=True`, so no schema change. Thirty minutes.

## The second new finding sharpens the old ceiling argument

Previous reviews framed `--all-us` as "13 months per pass." Two things I confirmed today make
that optimistic.

First, nothing in the schema remembers a dead place. `traders.google_place_id` is the only
record of a visited place_id, and `_save_trader` only runs when an email was found
(`places_scraper.py:195-197` skips otherwise) — and even then returns `False` without
recording anything if the place_id or the email already exists (`:90-95`). So every business
with no site email, and every branch office sharing an `info@` with a sibling already in the
table, is invisible to the dedupe check at `:174` forever. Each repeat of an area re-pays a
Place Details call plus up to six website fetches (`website_email_extractor.py:72-86`:
homepage plus five `SUBPAGES`, 8s timeout each) to re-reject a place the last run already
rejected. Given how few Places results carry an email, that is most of the monthly budget.

Second, the "Scrape All US" button *deliberately* turns off the resume window.
`web_server.py:685` passes `rescrape_days if use_resume else 0`, and `area_manager.py:20-21`
reads `0` as "never skip". `scrape.html:71` even advertises it: "iterate all N city × term
combinations **from scratch**." So that button dies around area 167 of 2,136 on the billing
cap, and clicking it again next month restarts at area 1 and dies in the same 21 cities.
Resume is the only mode that advances, and there the 30-day `rescrape_days` collides with
`billing_guard._month_key()`'s calendar-month reset, so a monthly resume re-scrapes the same
first ~167 areas. **No button in the dashboard makes monotonic progress through the US.**

## What I am proposing

Ranked in `TODO.md`: (1) the validator fix, (2) the quick win — two lines in
`build-exe.yml:38-41` to actually put `cities_us.txt` in the release zip, which unbreaks
`--all-us` and Resume on every client machine for ten minutes of work, (3) the carried
`mark_done`-on-aborted-areas bug, (4) the resume-window/negative-cache design task above,
(5) the CI job that runs the 13 tests. I re-confirmed that last one the hard way: no
`sqlalchemy` here, so `test_places_scraper.py` — shipped with PR #1 in September — has still
never been executed anywhere. That is precisely why a Text-Search-only half-fix has read as a
whole fix for six rounds.

`List-Unsubscribe` and the daily-cap timezone bug lost their slots but are recorded as still
true at the bottom of `TODO.md` with their line numbers; `List-Unsubscribe` was the quick win
twice and never got picked up, which is its own data point.

## The honest read

The code is competent and the product works from source. But twelve weeks of identical
reviews is the finding. Two decisions outrank the whole list: whether a fresh Google Cloud
project can still enable the **legacy** Places API this scraper targets — it has been closed
to new projects since 2025-03-01, so the build rides one grandfathered key and a second client
may be impossible to onboard — and whether anyone intends to do any of this. If the answer to
the second is no, the right move is to write that in `REFERENCE.md`, mark the repo frozen, and
pull it out of the daily rotation. A seventh identical review is worse than an honest
"not maintained."
