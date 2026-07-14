# PR Response Doc — CineLog Watchlist Feature

## AI Usage
I used Claude Code (an AI coding assistant) throughout this project, in an interactive, review-every-step way rather than "generate the PR and move on." Specific ways it showed up:

* **Codebase orientation.** I had the AI read `app.py`, `models.py`, `routes/`, and `services/` to understand the app-factory, service-layer structure, and `verb_to_noun` naming convention before making changes. This ensured the rename and dedup logic matched existing project patterns.

* **Pattern mirroring, verified rather than trusted.** For Comment 2, I had it model `add_to_watchlist()` after `add_to_collection()` and then write and run a throwaway script to verify the exception and row count. I relied on the execution results rather than the diff alone.

* **Stress-testing the Comment 4 and 5 design arguments.** The AI drafted the initial reasoning, but I pushed back on Comment 5 to better address consistency with `get_collection()` and acknowledge the counterargument about alphabetical ordering. I reviewed and approved the final reasoning rather than accepting the first draft.

* **Rebase mechanics and catching a silent bug.** The AI rebased onto `origin/main`, resolved the `.gitignore` conflict, and ran the full test suite afterward. That verification uncovered a silent UUID migration issue that had removed the `WatchlistEntry` class, which Git itself did not flag.

* **Final Conventional Commits check.** I had the AI review the commit history for Conventional Commits compliance before I signed off. It identified an over-scoped commit, split it into two focused commits, and I verified the final history myself.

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
**My position:** I'm keeping `WatchlistEntry.public` defaulting to `True`. I'm not making a code change here — this is a documented design decision, per CONTRIBUTING.md's requirement to explain "design decisions made (especially around defaults or behavior choices)."

**Reasoning:** CineLog is a *community* film-tracking app — the README frames the whole product around users building and sharing collections, not a private log. A watchlist is exactly the kind of content that drives the social loop this app depends on: "I want to watch Dune 2" is a low-stakes, shareable signal that invites friends to say "same" or "let's watch together," and it's the kind of activity that populates other users' feeds and makes the app feel alive, especially in the cold-start period before a user has curated any privacy settings at all. If `public` defaulted to `False`, a new user's watchlist would be invisible by default, and they'd have to discover and flip a setting before getting any of the app's social value — most users never touch default settings, so an opt-in default would functionally mean "almost nobody's watchlist is ever public," which undermines the entire point of the feature. Optimizing for `True` here optimizes for *discovery and engagement for the median user who never visits a settings screen*, at the cost of the minority who care enough about privacy to want opt-in.

**Tradeoff acknowledged:** A watchlist is meaningfully different from a `CollectionEntry` in what it reveals: a collection entry says "I already watched and rated this" (already-public-ish, retrospective), while a watchlist entry says "this is what I intend to watch" — which can expose more about a person's current interests, taste, or even things they might not want associated with them publicly (e.g., a niche genre, a film tied to a sensitive topic, or simply "I haven't gotten around to X yet" being mildly embarrassing). Defaulting to public trades user privacy-by-default for network effects, and it means a user's first watchlist add — before they've even seen a privacy setting — is public. If this were a production app rather than a class exercise, I'd want to pair `public=True` with an obvious, early nudge (e.g., surfaced in onboarding or on the first watchlist add) rather than a setting buried in a profile page, so the tradeoff isn't silently imposed on users who'd have chosen otherwise.

## Comment 5 — Sort order
**My position:** I implemented the maintainer's preference: `get_watchlist()` now sorts by `date_added` descending (newest first), matching `get_collection()`. I changed the code (`services/watchlist_service.py`), not just the doc, because I agree with the reasoning and think alphabetical was the wrong original choice — this wasn't a coin flip where I'm picking a side to be agreeable.

**Reasoning:** A watchlist is fundamentally a queue of intent, ordered by *when you decided you wanted to watch something* — that's the information a user actually wants when they open the page: "what did I just add?" and "what have I been meaning to watch for a while?" Alphabetical order throws that signal away and replaces it with an ordering that has nothing to do with the user's relationship to the list; it's only useful if you're trying to find one specific title you already know is there, which isn't what a watchlist landing page is for. Alphabetical is also inconsistent with `get_collection()`, which already sorts newest-first — a user hopping between "watched" and "want to watch" would see two different ordering conventions for what is conceptually the same kind of list (a chronological log of user activity), for no functional reason.

**Engagement with reviewer's point:** If the maintainer's argument was specifically about *consistency* — "we already made this decision for collections, don't reinvent it for watchlist" — I think that's the stronger of two good arguments here, and it's the one I'd lead with if pushed: two nearly-identical endpoints (`/collection/<user_id>` and `/watchlist/<user_id>`) returning differently-ordered lists is the kind of inconsistency that becomes a support/documentation burden even if each ordering is individually defensible. The one case *for* alphabetical I considered and rejected: if a watchlist grows large (50+ films), alphabetical makes a specific title easier to scan for. But that's a search/filter problem, not a default-sort problem — the fix for "I can't find X in my list" is a search box or a `?sort=title` query param (which I did not add here, since it wasn't asked for and would be scope creep beyond these six comments), not silently reordering the default view away from recency. I also fixed a bug this change surfaced: `get_watchlist()` was calling `entry.film`, but `WatchlistEntry` had no `film` relationship defined at all (unlike `CollectionEntry`, which gets one via `Film.collection_entries`'s backref) — so the endpoint would have raised `AttributeError` on any real call. I added the missing `Film.watchlist_entries` relationship (with a `film` backref) to `models.py` to fix this, and verified it with a new test, `test_get_watchlist_returns_newest_first`, that seeds two films added out of alphabetical order and asserts the more-recently-added one comes first — this test would have caught the pre-existing bug too, since it exercises `get_watchlist()` end to end for the first time.

## Comment 6 — Rebase
**What conflicted:** Ran `git fetch origin` then `git rebase origin/main`. There was one *reported* conflict: `.gitignore` (add/add) — both branches independently added a `.gitignore`, `main`'s with an extra `.pytest_cache/` line, mine with an extra `CLAUDE.md` line. There was also one *unreported* conflict that git's line-based merge silently resolved wrong: `main`'s UUID-migration commit (`07ca580`, "refactor: migrate film IDs from integer to UUID") deleted the entire `WatchlistEntry` class from `models.py` — `main` had no knowledge of the watchlist feature, so from its perspective that class was just code sitting in the file, and the refactor's diff happened to remove it along with switching `Film.id`/`CollectionEntry.film_id` to UUIDs. My branch's commits never touch that region of `models.py` (they only add a new class at the end, or later a `watchlist_entries` relationship line elsewhere), so the two diffs didn't textually overlap — git rebased cleanly with zero complaint, and `WatchlistEntry` simply vanished. If I'd only checked `git status` after the rebase (clean, no conflict markers) I would have missed this entirely.

**How I resolved it:** For `.gitignore`, kept both distinguishing lines (`.pytest_cache/` and `CLAUDE.md`) rather than picking one side, since both entries are still needed. For the `WatchlistEntry` disappearance: I only caught it because I ran the full test suite after the rebase reported success instead of trusting "no conflict" to mean "nothing broke" — `pytest tests/` immediately failed with `ImportError: cannot import name 'WatchlistEntry' from 'models'`, which sent me to `git show 07ca580 -- models.py` to find the actual diff that had removed it. I restored the `WatchlistEntry` class in `models.py`, but with `film_id` as `db.String(36)` instead of the original `db.Integer` — matching how `CollectionEntry.film_id` was migrated in the same refactor, since `Film.id` is now a UUID string and a watchlist row must be able to join against it. I also updated the now-outdated "film_id is an integer, pre-refactor" docstring in `services/watchlist_service.py`, the `Body: { "film_id": <int> }` comment in `routes/watchlist/watchlist.py`, and the nonexistent-film fixture in `tests/test_watchlist.py` (from a nonexistent integer to a nonexistent UUID string), since all three were still describing the pre-refactor integer-ID scheme.

**How I verified no conflict remains:** Ran `pytest tests/ -v` after the fix — all 6 tests pass (4 collection + 2 watchlist). Booted the app directly (`create_app()`) to confirm the models still import cleanly and `db.create_all()` succeeds against the corrected schema. Grepped `models.py`, `services/watchlist_service.py`, `routes/watchlist/watchlist.py`, and `tests/test_watchlist.py` for `Integer`/`integer` to confirm no remaining references to the old integer-ID scheme other than unrelated columns (`year`, `rating`) and historical comments describing the *main*-branch refactor itself. Confirmed the branch history is linear with `git log --oneline --merges origin/main..feature/watchlist`, which returned no output — no merge commits exist between `origin/main` and the tip of `feature/watchlist`.

## Commit History Cleanup
Used `git rebase -i origin/main` to clean up history after all six comments were addressed. Two changes from the raw working history:

1. Reworded four non-conventional or unclear messages: the original feature commit (`added watchlist model and endpoint fixed a bug more changes` → `feat: add watchlist model and add_to_watchlist endpoint`), the gitignore commit (`chore:added gitignore` → `chore: add gitignore for generated files`), and two docs commits given more accurate summaries.
2. Split one commit that bundled two unrelated logical changes — a behavior change (sort order) and an unrelated crash fix (missing SQLAlchemy relationship) — into `fix: add missing Film-WatchlistEntry relationship` and `fix: sort watchlist by date_added instead of title`.

Final `git log --oneline origin/main..feature/watchlist` (12 commits, no merge commits — confirmed with `git log --oneline --merges origin/main..feature/watchlist`, which returns nothing):

```
6dc935b docs: document Comment 6 rebase process in pr-response.md
7f73bdd fix: restore WatchlistEntry model with UUID film_id after rebase
8eb9a4d docs: document Comment 4 and Comment 5 responses in pr-response.md
3f9333c fix: sort watchlist by date_added instead of title
789c192 fix: add missing Film-WatchlistEntry relationship
150d9b0 docs: add pr-response.md with comments 1-3 responses
8f3e425 test: add nonexistent-film test for add_to_watchlist
5751788 fix: prevent duplicate entries in add_to_watchlist
fc1fd7b refactor: rename save_to_watchlist to add_to_watchlist
dbd7a0a chore: add gitignore for generated files
c8b8e7d fix: update film retrieval method to use db.session.get in collection and watchlist services
0f95f96 feat: add watchlist model and add_to_watchlist endpoint
```

*(Screenshot to be attached separately — see the AI Usage note above on why this is text, not an image, in this draft.)*

Pushed with `git push origin feature/watchlist --force-with-lease` (safe here since `origin` had no prior `feature/watchlist` branch — the push created it fresh, so there was nothing to accidentally overwrite).

## PR Description

**What this PR does:** Adds a watchlist feature to CineLog — a way for users to save films they intend to watch later, distinct from the existing collection (films already watched). Adds the `WatchlistEntry` model, `GET /watchlist/<user_id>` and `POST /watchlist/<user_id>/add` endpoints, and `add_to_watchlist()`/`get_watchlist()` service functions following the same service-layer pattern as the collection feature.

**Design decisions:**
- **Default visibility (`public=True`):** New watchlist entries default to public. This optimizes for the app's social/discovery loop — most users never change default settings, so an opt-in-to-public default would mean almost no watchlists are ever visible, undermining the feature's point. Tradeoff: a watchlist reveals current intent/taste in a way a collection (already-watched, retrospective) doesn't, so this does trade some privacy-by-default for network effects. See Comment 4 above for the full reasoning.
- **Sort order (`date_added` descending):** `get_watchlist()` returns films newest-added-first, matching `get_collection()`'s existing convention, rather than alphabetically by title. A watchlist is a queue of intent — users care about what they just added or have been meaning to watch, not alphabetical scanning — and consistency with the collection endpoint avoids two different ordering conventions for conceptually similar lists. See Comment 5 above for the full reasoning, including the counterargument considered and rejected.

**How to manually test end-to-end:**
1. `pip install -r requirements.txt && python app.py` (starts on `http://localhost:5000`)
2. Create a user and a film directly against the DB, or via any existing seed/fixture, to get a `user_id` and `film_id` (both UUIDs).
3. `GET /watchlist/<user_id>` → expect `[]` for a new user.
4. `POST /watchlist/<user_id>/add` with body `{"film_id": "<uuid>"}` → expect `201` with the new entry, `public: true`.
5. Repeat the same POST with the same `film_id` → expect `409` (`AlreadyInWatchlistError`).
6. POST with a `film_id` that doesn't exist → expect `404` (`FilmNotFoundError`).
7. Add a second, different film to the same watchlist, then `GET /watchlist/<user_id>` → expect the two films in reverse order of when they were added (most recent first), not alphabetical order.
