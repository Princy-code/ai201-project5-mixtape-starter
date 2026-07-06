# Project 5: Mixtape Bug Hunt — Submission

## AI Usage

I used an AI assistant (Claude) throughout this project, mostly for **codebase navigation and understanding**, and I verified every diagnosis by reading the code and running it myself before committing a fix.

Where AI helped:
- **File summaries during orientation.** I pasted each `services/` file and asked what the module was responsible for and what each function returned. This sped up building the codebase map, but I cross-checked every claim against `models.py` (e.g., the AI initially referred to a `PlaylistSong` model with an `order` column, which is what the project brief's example uses — but this repo actually uses a `playlist_entries` association table with a `position` column. I caught that by reading `models.py` directly.)
- **Explaining unfamiliar behavior.** For Issue #3 I asked why a query with an `outerjoin` against a tag table might or might not duplicate rows. The AI explained SQLAlchemy's identity-map de-duplication for full-entity ORM results, which I then verified myself (see Issue #3 note below).
- **Comparing two similar code paths.** For Issue #4 I asked "what's the structural difference between `add_to_playlist` and `rate_song`?" to confirm the notification pattern that was present in one and missing in the other. I read both functions myself to confirm before writing the fix.

Where I had to verify or override AI:
- The AI was confident Issue #3 (duplicate search results) would reproduce. It did **not** in this environment. I only trusted that after reproducing it myself: raw SQL returns 3 rows, but the ORM query and the live HTTP endpoint both return 1 unique song. I documented this rather than "fixing" a bug I couldn't trigger.
- The AI's first read of the streak bug described it as "not handling Sundays correctly," which is surface-level. I traced the actual control flow to the specific `weekday() != 6` guard on the increment branch.

I did **not** use AI to auto-generate fixes without reading the code. Every fix is one or two lines I understand and can defend.

---

## Codebase Map

### Main files and their roles

- **`app.py`** — Flask application factory (`create_app`). Initializes SQLAlchemy, registers four blueprints (`/songs`, `/playlists`, `/users`, `/feed`), and calls `db.create_all()`. The `db` object is defined here and imported everywhere else.
- **`models.py`** — SQLAlchemy models: `User`, `Tag`, `Song`, `ListeningEvent`, `Rating`, `Playlist`, `Notification`. Plus three association tables: `friendships` (self-referential M2M on User), `song_tags` (Song↔Tag M2M), and `playlist_entries` (Playlist↔Song M2M **with a `position` integer column** — songs have an explicit order, not just insertion order). Note: there is no `PlaylistSong` model and no `order` column — the join table is `playlist_entries` with `position`.
- **`routes/`** — Thin HTTP layer. Each route parses input, calls exactly one service function, and formats the JSON response. No business logic lives here.
  - `songs.py` — `/songs/search`, `/songs/<id>`, `/songs/<id>/rate` (POST), `/songs/<id>/listen` (POST)
  - `playlists.py`, `users.py`, `feed.py` — same pattern for their domains.
- **`services/`** — All business logic. This is where the five bugs live.
  - `streak_service.py` — listening-streak increment/reset logic
  - `feed_service.py` — "friends listening now" (24h window) and general activity feed
  - `search_service.py` — song search by title/artist with tags
  - `notification_service.py` — notification creation + the `add_to_playlist` / `rate_song` actions that generate them
  - `playlist_service.py` — playlist creation and ordered song retrieval
- **`seed_data.py`** — Drops and recreates the DB, then populates 5 users with friendships, 13 songs (with 0 / 1 / 3+ tags), 3 playlists, listening events (recent + old), streaks, and one sample notification.

### Data flow traced: a user rates a song

`POST /songs/<song_id>/rate` (`routes/songs.py:rate`) parses `user_id` and `score` from the JSON body and calls `notification_service.rate_song(user_id, song_id, score)`. That function validates the score range, loads the `Song` and rater `User`, upserts a `Rating` row (unique per user+song via a table constraint), commits, and — after my fix — creates a `song_rated` `Notification` for `song.shared_by` unless the rater is the sharer. The rating is stored directly as a `Rating` row; there is no aggregate rating field on `Song`.

### Pattern noticed

Every route delegates immediately to a single service function; routes do input parsing and response formatting only, all business logic lives in `services/`. Notifications follow a consistent "notify the sharer, but not if the actor is the sharer" pattern — which is exactly what was missing in `rate_song`.

---

## Root Cause Analysis

### Issue #1 — My listening streak keeps resetting

**How I reproduced it:** In a Python shell I called `update_listening_streak(user, saturday)` then `update_listening_streak(user, sunday)` with `saturday = 2024-06-15` (weekday 5) and `sunday = 2024-06-16` (weekday 6). After the Sunday call the streak was still 1 instead of 2. The provided `test_streak_increments_on_sunday` test also failed, confirming the behavior.

**How I found the root cause:** I read `update_listening_streak` in `streak_service.py` top-down. The `days_since_last == 0` (same day) and `else` (reset) branches were correct. The increment branch read `elif days_since_last == 1 and today.weekday() != 6:`. I traced what happens when `today` is Sunday: `days_since_last == 1` is true, but `today.weekday() != 6` is false, so the whole `elif` is false and execution falls into the `else` reset branch. That's the exact moment I was confident — the increment was gated on "not Sunday" for no legitimate reason.

**The root cause:** Python's `datetime.weekday()` returns 6 for Sunday. The increment branch had an extra `and today.weekday() != 6` condition, so any consecutive-day listen that happened to fall on a Sunday failed the increment check and fell through to the reset branch, setting the streak back to 1. There is no business rule that streaks should behave differently on Sundays — the guard was simply wrong.

**My fix and side-effect check:** Removed the `and today.weekday() != 6` clause so the branch is just `elif days_since_last == 1:`. I re-ran all of `test_streaks.py` (5 tests, all pass), specifically confirming that `test_streak_resets_after_skipped_day` still passes — so the reset path (which shares the same `else` branch) was not broken by the change.

---

### Issue #4 — I got notified when a friend added my song to a playlist but not when they rated it

**How I reproduced it:** In a Python shell, I had `darius` rate a song shared by `nova` via `rate_song(darius.id, novas_song.id, 5)`, checking `get_notifications(nova.id)` before and after. The count stayed the same — no notification was created. By contrast, `add_to_playlist` did create one for the equivalent action.

**How I found the root cause:** The issue text points directly at the asymmetry between two actions, so I read both `add_to_playlist` and `rate_song` in `notification_service.py` side by side. `add_to_playlist` ends with a `if song.shared_by != added_by_user_id: create_notification(...)` block. `rate_song` ended right after `db.session.commit()` with no notification call at all. That side-by-side comparison was the confirming moment — same module, same notification pattern, one function just omits it.

**The root cause:** `rate_song` persisted the `Rating` but never called `create_notification`, so the song's original sharer was never told about the rating. It's an architectural omission (a missing step), not a typo — the notification pattern exists in the module but wasn't applied to the rating action.

**My fix and side-effect check:** After the commit in `rate_song`, I added a `create_notification` call with `notification_type="song_rated"`, guarded by `if song.shared_by != user_id` so users aren't notified for rating their own songs — mirroring the existing `add_to_playlist` guard. I verified three cases manually: (1) a friend rating your song creates exactly one notification; (2) rating your own song creates none; (3) updating an existing rating still notifies. I also ran the full test suite (13 tests) to confirm no regression in the rating upsert path.

![git log showing the commit history for the Issue #4 fix](./git-log.png)

---

### Issue #5 — The last song in a playlist never shows up

**How I reproduced it:** I called `get_playlist_songs(playlist_id)` on a seeded playlist that has 6 entries and got back 5 songs. The provided `test_playlist_returns_all_songs` (expects 5 for a 5-song playlist) and `test_playlist_returns_songs_in_order` both failed, each showing the list was missing its final element.

**How I found the root cause:** I read `get_playlist_songs` in `playlist_service.py`. The query joins `playlist_entries`, filters by `playlist_id`, and orders by `position` ascending — all correct. The return line read `return [song.to_dict() for song in songs[:-1]]`. The `[:-1]` slice drops the last element of an already-correct, correctly-ordered list. That was the specific cause — not the query, just the slice.

**The root cause:** The function sliced the result with `songs[:-1]`, which excludes the final element of the list. Because the songs were ordered by `position` ascending, the dropped element was always the last song in the playlist.

**My fix and side-effect check:** Changed `songs[:-1]` to `songs` so the full ordered list is returned. I re-ran `test_playlists.py` (3 tests, all pass), including `test_empty_playlist_returns_empty_list` — the empty case was never wrong (`[][:-1]` is also `[]`), and it still returns `[]` after the fix, confirming I didn't break the empty-playlist boundary.

---

## Issues I investigated but did not fix (and why)

### Issue #2 — Friends Listening Now shows people from yesterday

I could not reproduce this. `feed_service.get_friends_listening_now` computes `cutoff = now - timedelta(hours=24)` and filters `ListeningEvent.listened_at >= cutoff`. I tested it by inserting events 30 hours old (both alone and mixed with recent events), calling the service directly and hitting `GET /feed/<user_id>/listening-now` over HTTP. In every case, stale events were correctly excluded. The 24-hour window logic works as written in this codebase, so there was nothing to fix. I chose to fix issues I could reproduce and verify (#1, #4, #5) instead.

### Issue #3 — The same song keeps showing up twice in search

`search_songs` does an `outerjoin` against `song_tags` without a `.distinct()`, which is a real code smell — at the raw-SQL level the join produces one row per tag (I confirmed a 3-tag song yields 3 raw rows). However, the function returns `db.session.query(Song)...all()`, and SQLAlchemy 2.0's ORM collapses duplicate full-entity rows that share a primary key via its identity map. I verified this three ways: the ORM query returns 1 unique `Song` object, the live `/songs/search` endpoint returns `"count": 1`, and the provided `test_search_no_duplicates_multi_tag_song` passes unmodified. The duplicate never reaches the user in this configuration, so I did not change it. (If the query were later rewritten to select columns/tuples instead of full entities, the de-duplication would no longer apply and an explicit `.distinct()` would be needed — worth noting, but not a fix I'd make without a reproducible failure.)
