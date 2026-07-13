# PR Response Doc — CineLog Watchlist Feature

## AI Usage

I used Claude Code throughout this project in the following ways:

- **Codebase orientation:** I had it summarize `models.py`, `services/collection_service.py`, and `tests/test_collection.py` before reading the review comments, so I understood the `verb_to_noun` naming convention, the deduplication pattern (`AlreadyInCollectionError` + 409), and the fixture structure the tests share.
- **Implementation assistance:** The rename, deduplication, tests, and stretch features were implemented with AI assistance, but every change deliberately mirrors an existing pattern in `collection_service.py` / `test_collection.py`, and I verified each one by running the full test suite and exercising the live endpoints with `curl`.
- **Stress-testing design arguments (Comments 4 and 5):** I drafted positions and asked what counterarguments a careful reviewer would raise. For Comment 4, this surfaced the point that "public by default" and "no way to opt out" are very different situations — which is why this PR also adds an explicit `public` parameter so the default is a starting point, not a trap. For Comment 5, it pushed me to engage with when alphabetical actually *is* better (long-list scanning), which I now address via a proposed future `?sort=` param rather than by changing the default.
- **Commit hygiene:** I used it as a final check that every commit message follows Conventional Commits and represents one logical change, then verified against `CONTRIBUTING.md` myself.

Everything AI produced was verified against the actual code: the full pytest suite (11 tests) and a manual `curl` walkthrough of every endpoint (add, duplicate add, nonexistent film, get, remove, re-remove).

---

## Comment 1 — Rename

> `save_to_watchlist()` should follow the project's naming convention. Compare with `add_to_collection()` — the pattern here is `verb_to_noun`. Please rename to `add_to_watchlist()` and update all call sites.

**What I did:** Renamed `save_to_watchlist()` to `add_to_watchlist()` in `services/watchlist_service.py`, and updated both call sites in `routes/watchlist/watchlist.py` (the import on line 8 and the call inside the `add_film` route). `CONTRIBUTING.md` explicitly documents the `verb_to_noun` convention (`add_to_collection`, `remove_from_collection`, `get_collection`), so this was the right call — no pushback.

**How I verified:** Ran a project-wide search (`grep -rn "save_to_watchlist" --include="*.py" .`) before and after the change. Before: two call sites in `routes/watchlist/watchlist.py`. After: zero matches anywhere in the repo. Full test suite passes.

## Comment 2 — Deduplication

> What happens if a user calls this with a film that's already on their watchlist? The current implementation would add a duplicate entry. Please handle this case.

**What I did:** Followed the exact pattern `add_to_collection()` uses in `services/collection_service.py`: query for an existing entry with the same `(user_id, film_id)`, and raise a dedicated exception if one exists. I added an `AlreadyInWatchlistError` exception class (mirroring `AlreadyInCollectionError`) and the existence check in `add_to_watchlist()`. I also updated the route to translate service exceptions into proper HTTP responses — `404` for `FilmNotFoundError` and `409` for `AlreadyInWatchlistError` — matching how `routes/collection.py` handles the same two cases. (Before this change the route imported `FilmNotFoundError` but never caught it, so a bad film id produced a 500.)

**How I verified:** `test_add_to_watchlist_duplicate_raises` asserts the second add raises and that exactly one entry exists in the database afterward. I also hit the live endpoint twice with the same film id: first call returned `201`, second returned `409` with a descriptive error body.

## Comment 3 — Missing test

> Please add a test for the case where `film_id` doesn't exist in the database. Look at the existing tests in `test_collection.py` — the pattern is there.

**What I did:** Created `tests/test_watchlist.py` using `test_add_to_collection_nonexistent_film_raises` as the model — same `app` / `sample_user` / `sample_film` fixture structure, same in-memory SQLite setup, same `pytest.raises` assertion style. The new `test_add_to_watchlist_nonexistent_film_raises` passes a UUID that doesn't exist and asserts `FilmNotFoundError` is raised. Since `CONTRIBUTING.md` asks for happy path + duplicate + nonexistent-ID coverage for any new service function, the file also includes a happy-path test and the duplicate test from Comment 2.

**How I verified:** `pytest tests/test_watchlist.py -v` — all tests pass — then the full suite (`pytest tests/ -v`, 11 passed) to confirm nothing else broke.

## Comment 4 — Default visibility

> I notice watchlists default to `public=True`. We don't have a documented decision on default visibility for user lists. Before I can approve this, I need you to add a note to your PR description explaining your reasoning.

**My position:** Keep `public=True` as the default — but make it an explicit, documented decision and give callers a way out. This PR now accepts an optional `public` field on the add endpoint so the default is a choice, not a trap.

**Reasoning:** CineLog is a community film tracking app, and the watchlist is its most shareable, least sensitive data type. A watchlist expresses *intent to watch* — not ratings, not reviews, not viewing history. The social value of the feature (friends seeing what you plan to watch, discovering films through other people's queues) only exists if watchlists are visible; a private-by-default watchlist is functionally a personal notes field, and the network effects that make a community app worth using never materialize. This default is also consistent with how CineLog already treats user lists: `GET /collection/<user_id>` returns any user's collection today with no visibility flag at all, so a public-by-default watchlist doesn't expose a new category of data — it's actually the *first* user list in the app that can be made private.

**Tradeoff acknowledged:** Privacy-by-default is the safer principle in general, and a user who doesn't realize their watchlist is public may be surprised — taste in films can be more revealing than it sounds. Two mitigations: (1) the endpoint now takes an explicit `public` parameter, so clients can surface a visibility toggle at add-time and any caller can opt out per-entry; (2) flipping the default later is a small, well-contained change — one keyword default — if CineLog adds real user accounts/profiles and the privacy calculus changes. I'd rather launch with discovery working and an easy opt-out than launch with an invisible feature and hope users find the "make public" switch.

## Comment 5 — Sort order

> I'd prefer watchlists to default to "date added" order rather than alphabetical. Most users want to see what they added recently. I'm open to discussion if you see it differently — but let's make a decision and document it.

**My position:** Agree — implemented date-added, newest first.

**Reasoning:** Two arguments, and the second one is stronger than the "recency" point on its own. First, the recency argument is right for this data: a watchlist is a queue of recent intent. The most common read pattern is "did that film I just added make it on?" and "what have I been meaning to watch lately?" — both are recency queries. Second, and more decisive: `get_collection()` already returns newest-first (`CollectionEntry.date_added.desc()`, with a test pinning that behavior). CineLog's two user-facing lists should not sort differently — same mental model for users, same handling code for API clients. Alphabetical would make the watchlist the odd one out for no benefit at this list size.

**Engagement with reviewer's point:** The one case where alphabetical genuinely wins is scanning a *long* list for a specific title ("is Dune already on here?"). But that need is already served by the deduplication check from Comment 2 — adding a film that's present returns a clean 409 instead of a duplicate — and if users eventually want client-controlled ordering, the right shape is a `?sort=` query parameter on `GET /watchlist/<user_id>`, not a different default. I kept the default aligned with the maintainer's preference and the collection's behavior, and added `test_get_watchlist_returns_newest_first` so the decision is pinned by a test the same way the collection's is.

## Comment 6 — Rebase

> A refactor merged to `main` that changed film IDs from integers to UUIDs. Your watchlist code still references integer IDs. Please rebase on `main` and update accordingly.

**What conflicted:** This one was sneakier than a textbook conflict. `git rebase origin/main` completed **without any textual conflict** — which was the dangerous part. The `main` refactor didn't just change `Film.id` from `Integer` to `String(36)`; it also **removed the `WatchlistEntry` model** from `models.py` entirely (the model had been sitting in the shared initial commit). Because my branch commits barely touched `models.py`, git's three-way merge silently accepted main's deletion. The result was a branch that rebased "cleanly" but couldn't even import: `ImportError: cannot import name 'WatchlistEntry' from 'models'`.

**How I resolved it:** Restored the `WatchlistEntry` model in `models.py`, updated for the new world: `film_id` is now `db.String(36)` with the same FK to `film.id` (matching how `CollectionEntry.film_id` was migrated), and kept the `public` flag and `date_added` fields. I also updated the watchlist service docstrings and route docs that still described `film_id` as an integer. This is its own commit — `fix: restore WatchlistEntry model with UUID film_id after main branch refactor` — so the semantic conflict resolution is visible in history rather than buried.

**How I verified no conflict remains:** Three checks. (1) `pytest tests/ -v` — all 11 tests pass on the rebased branch, including the watchlist tests, which exercise UUID film ids end to end (the `sample_film` fixture now produces UUID ids via the refactored model). (2) Manual `curl` run against the live app: created a user and film (both UUID ids), added to watchlist, confirmed duplicate returned 409, nonexistent UUID returned 404, get returned the film, remove returned 200. (3) `git log --merges origin/main..HEAD` is empty — linear history, no merge commits.

---

## Stretch Features

### `remove_from_watchlist()`

Implemented following `remove_from_collection()`'s exact shape: `verb_to_noun` name, a dedicated `NotInWatchlistError` (mirroring `NotInCollectionError`), returns `True` on success, and a `DELETE /watchlist/<user_id>/remove` endpoint that maps the error to `404`. Covered by `test_remove_from_watchlist_deletes_entry` (verifies the row is gone) and `test_remove_from_watchlist_not_on_list_raises`.

### Second test — empty watchlist

`test_get_watchlist_empty_returns_empty_list`: a user with no entries gets `[]`, not `None` and not an error. I chose this case because it's the very first state every new user hits — an "empty state" bug ships to 100% of users on day one — and because nothing in the review or the existing collection tests covered the read path's zero-row behavior. It also pins the API contract (`[]` serializes to an empty JSON array) that any future frontend will rely on.

### Visibility toggle

`add_to_watchlist()` now takes `public=True` as a keyword argument, and `POST /watchlist/<user_id>/add` accepts an optional boolean `public` field (validated — non-boolean values get a `400`). Default unchanged (see Comment 4), so existing callers are unaffected. Verified via `curl` with `"public": false` — the created entry and the subsequent `GET` both report `public: false`.

### Bonus bug fix found while implementing Comment 5

While changing the sort order I discovered `get_watchlist()` was broken on this branch independent of anything in the review: it calls `entry.film.to_dict()`, but `WatchlistEntry` had no `film` relationship — only `CollectionEntry` got one via the `backref` on `Film.collection_entries`. Any call to `GET /watchlist/<user_id>` with at least one entry raised `AttributeError: 'WatchlistEntry' object has no attribute 'film'`. I reproduced it with a small script, added `Film.watchlist_entries = db.relationship("WatchlistEntry", backref="film", lazy=True)` mirroring the collection's relationship, and committed it separately (`fix: add film relationship to WatchlistEntry so get_watchlist can serialize films`). The sort-order and empty-list tests now cover this read path.

---

## Final Commit History

```
$ git log --oneline origin/main..HEAD
docs: add pr-response.md documenting review responses and design decisions
fix: restore WatchlistEntry model with UUID film_id after main branch refactor
test: add tests for remove_from_watchlist
feat: add remove_from_watchlist service function and endpoint
feat: add public visibility parameter to add_to_watchlist endpoint
test: add tests for watchlist sort order and empty watchlist
fix: default watchlist sort to date added (newest first)
fix: add film relationship to WatchlistEntry so get_watchlist can serialize films
test: add watchlist tests for happy path, duplicates, and nonexistent film
fix: add deduplication check to prevent duplicate watchlist entries
fix: rename save_to_watchlist to add_to_watchlist per naming convention
fix: update film retrieval method to use db.session.get in collection and watchlist services
feat: add watchlist service and endpoints
```

<!-- SCREENSHOT: replace this comment with your actual screenshot of `git log --oneline` from your terminal, e.g.:
![git log screenshot](git-log.png)
-->

---

## PR Description

### What this feature does

Adds a watchlist to CineLog: users can save films they want to watch later, separate from the collection of films they've already logged. The feature includes a `WatchlistEntry` model (UUID film ids, per-entry visibility flag), service functions (`add_to_watchlist`, `remove_from_watchlist`, `get_watchlist`) following the project's `verb_to_noun` convention, and REST endpoints under `/watchlist`.

### Design decisions

1. **Default visibility — `public=True`.** Watchlists are CineLog's most shareable, least sensitive list type, and the app's other user list (the collection) is already fully readable via the API. Public-by-default keeps the discovery/social value of the feature alive, and the add endpoint accepts an explicit `public` boolean so any caller can opt out per-entry. Full reasoning under Comment 4 above.
2. **Sort order — date added, newest first.** Matches the maintainer's preference, matches `get_collection()`'s existing behavior (consistency across both list endpoints), and fits the watchlist's read pattern as a queue of recent intent. Pinned by a test. Full reasoning under Comment 5 above.

### How to manually test

```bash
# Setup
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# Run the test suite (11 tests)
pytest tests/ -v

# Start the app (use port 5001 on macOS — AirPlay occupies 5000)
flask --app app run --port 5001
```

In a second terminal, create a user and a film, then exercise the endpoints:

```bash
# Seed a user and film; prints "<user_id> <film_id>"
python -c "
from app import create_app, db
from models import User, Film
app = create_app()
with app.app_context():
    u = User(username='demo', email='demo@example.com')
    f = Film(title='Dune', year=2021)
    db.session.add_all([u, f]); db.session.commit()
    print(u.id, f.id)
"

# Substitute the printed ids below
USER=<user_id> FILM=<film_id>

# 1. Add to watchlist (optionally private)     → 201 with the entry
curl -X POST http://127.0.0.1:5001/watchlist/$USER/add \
  -H 'Content-Type: application/json' -d "{\"film_id\": \"$FILM\", \"public\": false}"

# 2. Add the same film again                   → 409 duplicate error
curl -X POST http://127.0.0.1:5001/watchlist/$USER/add \
  -H 'Content-Type: application/json' -d "{\"film_id\": \"$FILM\"}"

# 3. Add a nonexistent film                    → 404
curl -X POST http://127.0.0.1:5001/watchlist/$USER/add \
  -H 'Content-Type: application/json' \
  -d '{"film_id": "00000000-0000-0000-0000-000000000000"}'

# 4. View the watchlist (newest first)         → JSON array with the film
curl http://127.0.0.1:5001/watchlist/$USER

# 5. Remove it                                 → 200
curl -X DELETE http://127.0.0.1:5001/watchlist/$USER/remove \
  -H 'Content-Type: application/json' -d "{\"film_id\": \"$FILM\"}"

# 6. Remove it again                           → 404
curl -X DELETE http://127.0.0.1:5001/watchlist/$USER/remove \
  -H 'Content-Type: application/json' -d "{\"film_id\": \"$FILM\"}"
```
