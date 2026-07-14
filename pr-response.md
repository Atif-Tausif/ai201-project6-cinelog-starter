# PR Response Doc — CineLog Watchlist Feature

## AI Usage
<!-- Fill in at the end — how you used AI tools during this project -->

## Comment 1 — Rename
**What I did:** Renamed `save_to_watchlist()` to `add_to_watchlist()` in `services/watchlist_service.py` to match the project's `verb_to_noun` naming convention (`add_to_collection`, `remove_from_collection`, `get_collection` — see CONTRIBUTING.md). Updated the one call site in `routes/watchlist/watchlist.py`: the `from services.watchlist_service import ...` line and the `entry = save_to_watchlist(...)` call.
**How I verified:** Rather than trust that I'd found every reference by eye, I ran a project-wide search for the old name: `grep -rn "save_to_watchlist"` (I used the Grep tool, which is a ripgrep search over the whole repo, not just the two files I already knew about — so it would have caught a stray reference in `tests/`, docs, or anywhere else). That returned exactly two matches before the change (the `def` in `services/watchlist_service.py` and the call in `routes/watchlist/watchlist.py`) and zero matches after. I did not rely on the two files "looking done" — the zero-match grep is what actually confirmed there were no missed call sites. Committed on its own (`d3cd96e`), no behavior change, so no test run was required beyond a sanity `pytest tests/ -v` pass.

## Comment 2 — Deduplication
**What I did:** Used `add_to_collection()` in `services/collection_service.py` as the direct model — I opened that function side-by-side with `add_to_watchlist()` before writing anything. Its shape is: look up the film (404 if missing) → query for an existing entry with the same `(user_id, film_id)` → raise a domain-specific "already exists" error if found → otherwise create, add, commit. I copied that exact shape into `add_to_watchlist()`: added an `AlreadyInWatchlistError` exception (the watchlist counterpart to `AlreadyInCollectionError`) and a `WatchlistEntry.query.filter_by(user_id=user_id, film_id=film_id).first()` check before the insert. I also updated `routes/watchlist/watchlist.py` to catch `FilmNotFoundError` (404) and `AlreadyInWatchlistError` (409) — before this change, neither exception was caught in the route at all (the import existed but was unused), so both a missing film and a duplicate add would have surfaced as an unhandled 500 rather than the intended error response. This mirrors how `routes/collection.py`'s `add_film` catches both `FilmNotFoundError` and `AlreadyInCollectionError`.
**How I verified:** Two levels. First, regression: ran `pytest tests/ -v` and confirmed all 4 pre-existing collection tests still pass. Second, and more importantly, I actually exercised the new dedup path directly rather than just eyeballing the diff — I ran a one-off script against an in-memory DB that (1) creates a user and a film, (2) calls `add_to_watchlist()` once and confirms it succeeds, (3) calls it a second time with the same `user_id`/`film_id` and confirms it raises `AlreadyInWatchlistError`, and (4) queries `WatchlistEntry` afterward and confirms the row count is still `1` (i.e. no duplicate was silently written before the exception). Output:
```
first add ok: 0f8ee063-b896-4bbd-8ba3-f9e1834e36be
second add correctly raised AlreadyInWatchlistError: Film '1' is already in this user's watchlist
entry count after duplicate attempt: 1
```
Committed separately from the rename (`1dc8a9c`).

## Comment 3 — Missing test
**What I did:** Modeled the new test directly on `test_add_to_collection_nonexistent_film_raises` in `tests/test_collection.py` (that's the specific test the review comment pointed at, and the one CONTRIBUTING.md calls out as the "nonexistent ID" case required for any new service function). Created `tests/test_watchlist.py` with `test_add_to_watchlist_nonexistent_film_raises`, reusing the same `app` and `sample_user` fixtures verbatim (isolated in-memory SQLite app, same teardown). The one deliberate deviation from the collection test: on this branch `Film.id` is still a plain `Integer` (this PR predates the UUID migration on `main`), so the "fake" film id is a nonexistent integer (`999999`) instead of a nonexistent UUID string like `"00000000-0000-0000-0000-000000000000"` — using a UUID string here would have been copying the *literal* value instead of the *intent* of the model test.
**How I verified:** Ran the new test in isolation first — `pytest tests/test_watchlist.py -v` — to confirm it actually exercises the `FilmNotFoundError` path and isn't a false-positive (e.g. failing to collect, or passing for the wrong reason). Then ran the full suite, `pytest tests/ -v`, confirming all 5 tests (4 existing + 1 new) pass together with no fixture interference. Committed separately (`cc54fea`).

## Comment 4 — Default visibility
**My position:**
**Reasoning:**
**Tradeoff acknowledged:**

## Comment 5 — Sort order
**My position:**
**Reasoning:**
**Engagement with reviewer's point:**

## Comment 6 — Rebase
**What conflicted:**
**How I resolved it:**
**How I verified no conflict remains:**

## PR Description
<!-- Written at the end — feature overview, design decisions, manual testing steps -->
