---
name: filmease
description: Use FilmEase to find or compare movies, check where a movie is streaming, show a movie collection, or manage the user's watchlist, ratings, reviews, watch history, taste, and streaming services.
---

# FilmEase

FilmEase is the source for movie identity, streaming facts, and the user's own movie data. Answer the request first; setup and taste questions come later.

## Pick the workflow

- **Is a named movie streaming?** Call `check_title_streaming_availability` directly. It resolves the title and uses the saved country and services.
- **Another question about a named movie:** call `resolve_movie_id` once, then `get_my_movie` with the returned ID. If several films match, ask which one.
- **Find something to watch:** call `discover_movies` once with the mood, themes, and limits in `semanticSearchText`. Use `onlyWatchable: true` for "tonight" or "on my services", and `excludeWatched: true` when the user wants something new. Put feel words in `vibe` and content limits in `avoid`.
- **Compare how films feel, or check content:** call `get_film_annotations` with their IDs.
- **Their usual FilmEase picks:** call `get_personalized_recommendations`. If it returns `needsTasteProfile`, use `discover_movies` instead.
- **Their library:** `list_my_movies` for watchlist, rated, or reviewed; `list_my_seen_movies` for seen films; `list_my_watch_history` for dated viewings.

Trust the IDs, streaming offers, and `personalState` that `discover_movies` returns. Do not look up each result again. Keep `viewerRegion` (where the user watches) separate from `originCountry` (where the film is from).

## Streaming setup

Omit region and services to use the saved setup. If a tool says setup is unfinished, ask one question covering country and services, save both with `set_my_streaming_preferences`, then continue the original request. That tool replaces the whole saved list, so read `get_my_streaming_preferences` before changing part of it.

Never state streaming availability from memory. If FilmEase has no data, say so.

## Show the result

Call `render_movies` once with the final films only. Use `detail` for one film, `recommendations` for up to five picks, or `watchlist`, `rated`, `seen`, `history` for a collection. For each film send only `movieId` and `why`: one short sentence on why it suits this request, based on what FilmEase returned. Add the result's `searchId`, and `region` or `services` only if the user named ones other than their saved setup. FilmEase fills in posters, facts, streaming, and saved state, so do not copy them; copying makes the user wait. If cards are not shown, give the same facts as short text with FilmEase links.

## Changes to the account

- Make only changes the user asked for: `add_to_watchlist`, `remove_from_watchlist`, `set_my_rating`, `clear_my_rating`, `set_my_review`, `record_watch`, `remove_watch_record`, `set_my_taste_description`.
- Confirm before removing, clearing, or replacing saved data. An empty `set_my_review` deletes the review.
- Reviews stay private unless the user explicitly asks to publish. Confirm before publishing.
- Choosing a film is not watching it. Use `record_watch` only when the user says they watched it. Convert "last night" using their timezone; if no date is given, say the current time will be used.

## Taste

Offer this only after a useful result, and at most once: describe what they love and avoid (`set_my_taste_description`), rate a few films they know, or skip. A saved taste description is a preference, not a hard limit; the current request wins.

## Privacy

The signed-in account determines whose data is used. Never ask for a user ID, password, or token.
