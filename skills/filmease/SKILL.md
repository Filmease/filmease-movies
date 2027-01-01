---
name: filmease
description: Use FilmEase to find or compare movies and TV shows, check where one is streaming, show a movie collection, import a film list from another app, or manage the user's watchlist, ratings, reviews, watch history, taste, and streaming services.
---

# FilmEase

FilmEase is the source for movie and TV show identity, streaming facts, and the user's own library. Answer the request first; setup and taste questions come later.

## Pick the workflow

- **Is a named movie or show streaming?** Call `check_title_streaming_availability` directly. It resolves the title and uses the saved country and services.
- **Another question about a named movie:** call `resolve_movie_id` once, then `get_my_movie` with the returned ID. If several films match, ask which one.
- **Find something to watch:** call `discover_movies` once with the mood, themes, and limits in `semanticSearchText`. Use `onlyWatchable: true` for "tonight" or "on my services", and `excludeWatched: true` when the user wants something new. Put feel words in `vibe` and content limits in `avoid`.
- **Find a TV show:** call `discover_movies` with `mediaType: "series"`. Without it only films come back, so leave it out for moods and general requests. `durationMax` then means one episode, and a show the user named goes in `explicitMovieAnchors`. Results have `seasons` and `finished`, and `runtimeMinutes` is one episode. A show's `movieId` works in the streaming, watchlist, rating, and review tools.
- **Compare how films feel, or check content:** call `get_film_annotations` with their IDs.
- **Their usual FilmEase picks:** call `get_personalized_recommendations`. If it returns `needsTasteProfile`, use `discover_movies` instead.
- **Their library:** `list_my_movies` for watchlist, rated, or reviewed; `list_my_seen_movies` for seen films; `list_my_watch_history` for dated viewings. Saved shows come back in `shows`, next to the films.

Trust the IDs, streaming offers, and `personalState` that `discover_movies` returns. Do not look up each result again. Keep `viewerRegion` (where the user watches) separate from `originCountry` (where the film is from).

## Streaming setup

Omit region and services to use the saved setup. If a tool says setup is unfinished, ask one question covering country and services, save both with `set_my_streaming_preferences`, then continue the original request. That tool replaces the whole saved list, so read `get_my_streaming_preferences` before changing part of it.

Never state streaming availability from memory. If FilmEase has no data, say so.

## Show the result

Answer in the chat, in the format that suits it. For each film or show give the title and year, one short reason it suits this request, where it is streaming, and its FilmEase link. Keep to five picks or fewer. Write from the result you already have; do not look films up again or show a second copy of the list.

## Changes to the account

- Make only changes the user asked for: `add_to_watchlist`, `remove_from_watchlist`, `set_my_rating`, `clear_my_rating`, `set_my_review`, `record_watch`, `remove_watch_record`, `set_my_taste_description`.
- Confirm before removing, clearing, or replacing saved data. An empty `set_my_review` deletes the review.
- Reviews stay private unless the user explicitly asks to publish. Confirm before publishing.
- FilmEase keeps no watch dates for TV shows, and their reviews stay private. Rating or reviewing a show marks it as seen. It cannot track episodes or alert about new seasons.
- Choosing a film is not watching it. Use `record_watch` only when the user says they watched it. Convert "last night" using their timezone; if no date is given, say the current time will be used.

## Import a list

For films from another app (IMDb, Letterboxd, a spreadsheet, or pasted text), do not save them one at a time.

1. Call `preview_movie_import` with up to 100 films, and the rest of a longer list under the same `importId`. Send only what the list says, with `ratingScale: 5` for star ratings. Use `watchlist: true` for films they still want to see; the others are saved as seen.
2. Nothing is saved yet. Summarize what was found, what differs from saved ratings, and what was not found. Ask about each film in `needsChoice`.
3. Call `save_movie_import` only after the user agrees, with their answers in `choices`. Saved ratings and reviews stay unless the user asks to replace them. Imported reviews are private.

The import covers films only. For the shows in `tvShows`, offer to save each rating separately with `set_my_rating`.

## Taste

Offer this only after a useful result, and at most once: describe what they love and avoid (`set_my_taste_description`), rate a few films they know, or skip. A saved taste description is a preference, not a hard limit; the current request wins.

## Privacy

The signed-in account determines whose data is used. Never ask for a user ID, password, or token.
