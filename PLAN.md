# Shikimori Opening Quiz: build plan

A website for a "guess the anime by its opening" game. Players enter their Shikimori profiles (or nicknames). The site finds the anime that all of them have completed, picks random openings from those titles, and plays a 15-second audio clip from each one while a countdown runs. After each clip, it reveals the anime with a few seconds of the actual opening video.

Status: draft, December 2026. A working single-file prototype is in `index.html`. It was tested with SanaFan + Mpenguin: 204 anime, 148 franchises and 268 openings in the pool; clips, countdown, reveal and video all worked.

It is published with GitHub Pages (see `README.md`). To run it locally instead, serve the folder over HTTP (opening the file directly may block the API calls):

```bash
python3 -m http.server 8000     # then open http://localhost:8000
```

---

## 1. What has been checked

These were tested on 2026-12-08 with the lists of SanaFan and Mpenguin.

| Fact | Result |
|---|---|
| Shikimori REST API returns a whole completed list in one request | yes: `GET /api/users/<nick>/anime_rates?status=completed&limit=5000&is_nickname=1` (475 and 346 titles) |
| Shikimori anime IDs equal MyAnimeList IDs | yes; AnimeThemes looks them up as `site: MAL` |
| AnimeThemes covers the shared list | 211 of 245 shared titles; 204 have an opening with audio (268 openings); **all 184 shared TV series** have an opening |
| What AnimeThemes lacks | only movies, specials and OVAs (Ghibli films, some franchise movies) |
| AnimeThemes REST API (`api.animethemes.moe`) | **down (HTTP 503)** during testing |
| AnimeThemes GraphQL API (`graphql.animethemes.moe`) | works; one query takes a list of MAL IDs |
| Cross-origin requests from a third-party page | allowed by Shikimori (`shikimori.io/api/...` and `/api/graphql`) and by AnimeThemes GraphQL, so **no backend is needed for v1** |
| Shikimori GraphQL gives a `franchise` field | yes (`code_geass`, `fate`, ...), used to group seasons |

Media files: audio `https://a.animethemes.moe/<Name>-OP1.ogg`, video `https://v.animethemes.moe/<Name>-OP1.webm`. They play in `<audio>`/`<video>` elements without CORS. Reading them with `fetch` (needed for Web Audio or for cutting files) is blocked by CORS, so the live game uses media elements only.

---

## 2. Architecture

```
Browser (static site, e.g. GitHub Pages)
 ├─ Shikimori REST     → completed lists (one request per player per status)
 ├─ Shikimori GraphQL  → franchise + Russian title for pool anime (50 IDs per request)
 ├─ AnimeThemes GraphQL→ themes, song names, audio + video links (40 MAL IDs per request)
 └─ <audio>/<video>    → plays a.animethemes.moe / v.animethemes.moe files directly
```

- **v1: static only.** One HTML/JS page with no server. Free hosting on GitHub Pages.
- **v1.5: small cache (optional).** A Cloudflare Worker that caches the MAL ID → themes lookup for a day. It protects the game from AnimeThemes outages like the REST one above, reduces load on their API, and can add a custom `User-Agent` to Shikimori calls (Shikimori asks API clients to identify themselves; browsers cannot set this header).
- Shikimori rate limit: 5 requests/s, 90/min. Fetch players one after another with a ~250 ms gap.

---

## 3. Game logic

**Input**
- 2+ players, each as a nickname or profile URL (`https://shikimori.io/<nick>/list/anime...` → `<nick>`).
- Which list statuses count as "watched": `completed` by default, optionally `rewatching`, `watching`, `on_hold`.

**Pool**
1. For every anime ID, count how many players have it.
2. Keep IDs with count ≥ *k*. *k* = number of players (strict "watched by all") by default; *k* = 1 gives AMQ-style "watched by anyone".
3. Optional kind filter (TV only, TV + movies, everything).
4. Look up themes on AnimeThemes. Keep themes of the selected types (OP by default, ED optional) that have an audio link. Do **not** drop entries marked `nsfw`: the flag is about the video, and dropping them removed 17 of the 204 shared anime in testing. Prefer a non-NSFW version when one exists, and hide the reveal video for NSFW ones unless the host allows it.
5. Group by Shikimori `franchise`, so one long franchise doesn't dominate the draw. Each round: pick a random franchise, then a random theme within it. No franchise is repeated until all have been used.

**Round**
1. Load the audio and read its duration. The clip countdown follows the audio's own clock (`currentTime − start`), so buffering after the seek doesn't eat into the 15 s.
2. Start point: uniform in `[4 s, duration − clip − 4 s]`. This avoids the silent start and the fade-out. Later option: prefer the chorus.
3. Play the clip (default 15 s) with 0.4 s volume fades at both ends; the countdown runs at the same time.
4. Optional extra guessing time after the clip (default 0 s).
5. Reveal: Russian + romaji title, OP number, song and artist, and the video from the same point for about 6 s.
6. Preload the next round's audio during the reveal.

**Answer granularity:** the answer is the franchise/title. For "which season?" fans, show the exact entry (e.g. "Code Geass R2, OP1") in the reveal.

**Players and avatars (done in the prototype):** each player's Shikimori profile picture is loaded automatically (`/api/users/<nick>?is_nickname=1` → `image.x160`). Clicking a picture lets the player choose their own image; it is cropped to a 128×128 square and saved in the browser's `localStorage`, so it stays on that device only. Avatars appear in the player row and in the reveal ("watched by"). Later, with scoring, they can go on the score table.

**Non-Japanese titles:** the pool uses Shikimori IDs, which equal MAL IDs, and MAL does list Chinese donghua (e.g. Link Click = MAL 44074). So Chinese titles enter the pool like any other. Whether they get a song depends only on the song database: Link Click and Link Click II, and Mo Dao Zu Shi seasons 1–2 have openings on AnimeThemes; Mo Dao Zu Shi season 3 and Quanzhi Gaoshou (The King's Avatar) do not.

---

## 4. Screens

1. **Setup:** player fields, status checkboxes, *k* slider, rounds, clip length, OP/ED toggles, Build button. After building: pool size, number of openings, and a per-player count.
2. **Game:** round counter, large countdown ring, Pause/Replay/Skip buttons, keyboard shortcuts (Space = reveal/next).
3. **Reveal:** title, theme, song, video, a Next button, and "who has it" (player names).
4. **Summary:** list of all rounds with links to the AnimeThemes pages.

Scoring is not needed for v1: people playing in the same room shout the answers. Later: a "who guessed" tap per round and a score table.

---

## 5. Exporting a video (v2)

For a shareable video instead of live play:
- Cut each clip from the `.ogg` and join them with ffmpeg. Draw the countdown with `drawtext` and add a title card per round.
- This has to run on a server or locally: the browser can't `fetch` the media files because of CORS, so ffmpeg.wasm in the page won't work without a proxy.
- Simplest path: a Python script that takes the round list from the web app as JSON (anime, audio link, start time), downloads the `.ogg` files directly, and renders the MP4 with ffmpeg.
- An uploaded video will very likely get Content ID claims for the music.

---

## 6. Optional second source: AnisongDB (AMQ's song library)

AnisongDB (`anisongdb.com`) is a searchable mirror of AnimeMusicQuiz's song library, with an API (`POST /api/mal_ids_request`, up to 500 MAL IDs per request).
- On the shared list it covers a bit more than AnimeThemes: 228 vs 211 titles, 275 vs 268 openings. It also has the Ghibli movies and many OVAs and specials, plus insert songs.
- Caveats: it is keyed by Anime News Network entries, which sometimes merge seasons. As a result some MAL IDs don't match (e.g. Shinsekai yori, Gantz 2nd Stage). Its media are AMQ's own hosted files, so ask the maintainers before using them in another app.
- Suggested use: fallback for titles that AnimeThemes lacks, and only after asking.

---

## 7. Milestones

| # | Milestone | Done when |
|---|---|---|
| M1 | Prototype (`index.html`) | Two nicknames → pool → rounds play with countdown and reveal |
| M2 | Franchise grouping ✔, player avatars ✔, settings saved in `localStorage`, shareable URL with players | Seasons no longer repeat; reload keeps settings |
| M3 | Polish: mobile layout, keyboard shortcuts, summary screen, error messages for private/missing profiles | Usable at a party from a laptop + TV |
| M4 | Cloudflare Worker cache + GitHub Pages deploy | Works when AnimeThemes is slow; public link |
| M5 | Scoring, ED/insert modes, AnisongDB fallback (if allowed) | — |
| M6 | MP4 export script | One command renders a quiz video |

---

## 8. Open questions

- Should an anime with several openings count once (random OP) or once per opening? (Prototype: once per anime, random OP.)
- Allow MAL/AniList usernames too? (AnimeThemes and AnisongDB both accept those IDs, so it's cheap.)
- Private Shikimori lists return an error; show "list is private" rather than an empty pool.
- Show the anime's poster in the reveal? (Shikimori `image.original`, same-origin restrictions don't apply to `<img>`.)

---

## 9. API cheat sheet

```http
# Shikimori: completed list
GET https://shikimori.io/api/users/SanaFan/anime_rates?status=completed&limit=5000&is_nickname=1

# Shikimori GraphQL: franchise
POST https://shikimori.io/api/graphql
{ animes(ids: "1575,2904", limit: 50) { id name russian franchise kind } }
```

```graphql
# AnimeThemes GraphQL (POST https://graphql.animethemes.moe/)
{ findAnimeByExternalSite(site: MAL, id: [1575, 2904]) {
    title { romaji english }
    resources { nodes { site externalId } }      # map results back to MAL IDs
    animethemes { type sequence
      song { title { romaji } performances { artist { name { main } } } }
      animethemeentries { nsfw spoiler
        videos { nodes { link audio { link } } } } } } }
```

```http
# AnisongDB (optional)
POST https://anisongdb.com/api/mal_ids_request
{ "mal_ids": [1575, 2904] }
```
