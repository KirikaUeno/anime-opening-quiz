# Anime Song Quiz: build plan

(Started as "Shikimori Opening Quiz"; renamed when endings were added. The repository keeps its old name, because renaming it would change the GitHub Pages address.)

A website for a "guess the anime by its opening" game. Players enter their Shikimori profiles (or nicknames). The site finds the anime that all of them have completed, picks random openings from those titles, and plays a 15-second audio clip from each one while a countdown runs. After each clip, it reveals the anime with a few seconds of the actual opening video.

Status: December 2026. A working single-file version is in `index.html`, with multiplayer rooms (section 5). It was tested with SanaFan + Mpenguin: 204 anime, 148 franchises and 268 openings in the pool; clips, countdown, answer options, scoring, reveal and video all worked, with a host and a player in two browser tabs.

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
4. Look up themes on AnimeThemes. Keep themes of the selected types that have an audio link, and pick the **cleanest version** of each:
   - Every video has an `overlap` flag: `NONE` (clean song), `TRANS` (a scene fades in or out at one end) or `OVER` (the song plays over episode scenes, with dialogue on top). **`OVER` versions are never used**: in testing they were about 1 song in 20 (57 endings and 15 openings out of 1465), and players could barely hear the song. If a song only exists as `OVER`, it is left out (36 of 729 songs in the SanaFan + Mpenguin pool); the build log says how many.
   - `NONE` beats `TRANS`; a non-NSFW video beats an NSFW one; a BD source beats others.
   - For `TRANS`-only songs the clip starts at least 15 s from either end.
   - Do **not** drop entries marked `nsfw`: the flag is about the video only. The reveal hides NSFW videos unless the host allows them.
5. Group by Shikimori `franchise`, so one long franchise doesn't dominate the draw. Each round: pick a random franchise, then a random theme within it. No franchise is repeated until all have been used.

**Round**
1. Load the audio and read its duration. The clip countdown follows the audio's own clock (`currentTime − start`), so buffering after the seek doesn't shorten the clip.
2. Start point: uniform in `[4 s, duration − clip − 4 s]`. This avoids the silent start and the fade-out. Later option: prefer the chorus.
3. Two settings set the timing: **time to answer** (the countdown, default 40 s) and **music plays for** (the clip, default 40 s, never longer than the countdown). The clip has 0.4 s volume fades at both ends; after it, the countdown continues in silence.
4. The reveal video is loaded hidden, at the clip's start point, while the countdown runs, so the reveal starts instantly.
5. Reveal: Russian + romaji title, OP number, song and artist, and the video from the same point.
6. Preload the next round's audio during the reveal.

**Answer granularity:** the answer is the franchise/title. For "which season?" fans, show the exact entry (e.g. "Code Geass R2, OP1") in the reveal.

**Players and avatars (done in the prototype):** each player's Shikimori profile picture is loaded automatically (`/api/users/<nick>?is_nickname=1` → `image.x160`). Clicking a picture lets the player choose their own image; it is cropped to a 128×128 square and saved in the browser's `localStorage`, so it stays on that device only. Avatars appear in the player row and in the reveal ("watched by"). Later, with scoring, they can go on the score table.

**Non-Japanese titles:** the pool uses Shikimori IDs, which equal MAL IDs, and MAL does list Chinese donghua (e.g. Link Click = MAL 44074). So Chinese titles enter the pool like any other. Whether they get a song depends only on the song database: Link Click and Link Click II, and Mo Dao Zu Shi seasons 1–2 have openings on AnimeThemes; Mo Dao Zu Shi season 3 and Quanzhi Gaoshou (The King's Avatar) do not.

---

## 4. Screens

1. **Setup (host):** two columns on wide screens. *Song pool* panel: nicknames, "watched by" buttons (Both/Either, or All n / k of n / Any one), and pill toggles for list statuses, OP/ED and anime kinds, then Build. *Game* panel: sliders for rounds, time to answer and music length (music never longer than the answer time), a switch for answer options with buttons 2–8, and a switch for NSFW videos. Settings are remembered in the browser.
2. **Players (host):** host's own name, "play music on every device" switch, Create room, room link with Copy, list of joined players.
3. **Join (player):** opened from the room link; nickname (Shikimori picture loads automatically, or choose your own; "Reset picture" goes back to the Shikimori one), Join. The picture can still be changed after joining; the host passes it on to everyone.
4. **Game (both):** round counter, countdown ring, answer options, who has answered, score table. After the reveal: Next for everyone, "who is ready" pictures. Host also has Reveal, Force next, Replay, Skip (while a song plays), Back. Keys: Space = reveal/next, 1–8 = pick an option. Volume control in the header.
5. **Reveal (both):** title, theme, song, video, "watched by" (who has the anime on their list, with pictures); options in green/red with each player's picture on the option they picked; "Correct! +1" for the player.
6. Still to do: a summary of all rounds with links to the AnimeThemes pages.

---

## 5. Multiplayer rooms (done)

GitHub Pages only serves files, so the players' browsers connect **directly to each other** with WebRTC, using PeerJS (`peerjs@1.5.5` from jsDelivr). PeerJS's free public server only introduces the browsers; the game data never passes through it.

- **The host's browser is the game server.** It builds the pool, picks the rounds and options, collects answers and keeps the score. A room's PeerJS id is `aoq-` + a 4-letter code; the link is `…/#room-CODE`.
- **Answer options:** the correct anime plus *n* − 1 entries (default *n* = 6) from *other* franchises in the shared pool, so every option is a show the players have seen.
- **Similar options (switch, on by default):** wrong options are drawn at random from the franchises most similar to the right answer, so the mood of the song doesn't give the answer away. Similarity = weighted overlap of Shikimori genres/themes (genre 1, theme 0.6, demographic 0.4; "Award Winning" ignored), + 0.1 for the same kind (TV/movie), + up to 0.1 for a close year. From the top ~2.5 × (*n* − 1) franchises, *n* − 1 are picked at random. Example from testing: Mushoku Tensei with Overlord II, Tales of the Abyss and Frieren.
- **Changing answers:** a player can change their answer until everyone has answered; then the round locks.
- **Scoring:** 1 point per correct answer. A round ends when every player who was in the room at its start has answered, or when the countdown runs out (plus 0.8 s for answers still on their way).
- **Next song:** after the reveal everyone presses Next; the next round starts when all have. The host also has **Force next**. Without other players, the host's Next works at once.
- **Sync:** the host loads its own copy of the song to the start point while the players load theirs, and sends "go" only when everyone (or 8 s) is ready.
- **Volume:** a control in the header for everyone, remembered per browser; it applies to clips, fades and the reveal video. iPhones ignore page volume.
- **Pictures over the network:** PeerJS's JSON mode refuses messages over ~16 KB (and the receiver never hears about it), so every message is sent through `sendMsg`, which cuts long ones into 3500-character pieces that the other side joins back. Player lists carry no pictures; each picture travels once, in its own `pic` message, when someone joins or changes it. (Before this, lists with two or three custom pictures could silently go missing.)
- **Animated avatars:** GIFs are decoded (gifuct-js) and re-encoded (gifenc) as a 128×128 animated GIF of at most ~60 frames and ~400 KB, keeping the total length; the two libraries load from jsDelivr only when someone picks a GIF. Other images become a 128×128 JPEG.
- **Appearance (per browser):** six colour themes (accent, text-on-accent and background glow; Amber, Cyan and Silver use dark text on buttons) and a background image kept in IndexedDB (GIFs as they are, other images shrunk to 2560 px), with a "darken" slider; panels get a frosted look over the image.
- **Audio:** in online mode each device plays the clip itself. The host sends the audio link and start point, waits (up to 8 s) until every player reports "ready", then sends "go". In same-room mode only the host plays the music.
- **Phones:** the Join click plays a short silent sound, which lets mobile browsers play the clips later.

Messages (JSON):

| From | Message | Content |
|---|---|---|
| player | `hello` | nickname, picture (small data URL or a Shikimori picture link) |
| player | `ready`, `answer`, `next` | round number; option and answer time (can be sent again to change it); ready for the next song |
| host | `welcome`, `lobby` | player's key; list of players with pictures and scores |
| host | `round`, `go`, `lock` | options, audio/video links, start point, timing; start; time is up |
| host | `pic` | one player's picture (sent once per join or change) |
| both | `piece` | a part of a long message (id, number, count, text) |
| host | `answered`, `reveal`, `nextReady`, `end` | who has answered; correct option, everyone's picks, title, song, scores, last round?; who pressed Next; final scores |

Limitations:
- Some strict networks block direct browser connections. The fix is a TURN relay server (free tiers exist, e.g. Metered or Cloudflare); add its address to the `Peer` options.
- The host's tab must stay open; if it closes, the room ends.
- **Cheating is possible:** AnimeThemes file names contain the anime name, and the player's browser loads them. A fix would need a server that hides the file names; not worth it for games among friends.

---

## 6. Exporting a video (v2)

For a shareable video instead of live play:
- Cut each clip from the `.ogg` and join them with ffmpeg. Draw the countdown with `drawtext` and add a title card per round.
- This has to run on a server or locally: the browser can't `fetch` the media files because of CORS, so ffmpeg.wasm in the page won't work without a proxy.
- Simplest path: a Python script that takes the round list from the web app as JSON (anime, audio link, start time), downloads the `.ogg` files directly, and renders the MP4 with ffmpeg.
- An uploaded video will very likely get Content ID claims for the music.

---

## 7. Optional second source: AnisongDB (AMQ's song library)

AnisongDB (`anisongdb.com`) is a searchable mirror of AnimeMusicQuiz's song library, with an API (`POST /api/mal_ids_request`, up to 500 MAL IDs per request).
- On the shared list it covers a bit more than AnimeThemes: 228 vs 211 titles, 275 vs 268 openings. It also has the Ghibli movies and many OVAs and specials, plus insert songs.
- Caveats: it is keyed by Anime News Network entries, which sometimes merge seasons. As a result some MAL IDs don't match (e.g. Shinsekai yori, Gantz 2nd Stage). Its media are AMQ's own hosted files, so ask the maintainers before using them in another app.
- Suggested use: fallback for titles that AnimeThemes lacks, and only after asking.

---

## 8. Milestones

| # | Milestone | Done when |
|---|---|---|
| M1 | Prototype (`index.html`) ✔ | Two nicknames → pool → rounds play with countdown and reveal |
| M2 | Franchise grouping ✔, player avatars ✔, settings saved in `localStorage` ✔ | Seasons no longer repeat; reload keeps settings |
| M3 | Polish: mobile layout, keyboard shortcuts, summary screen, error messages for private/missing profiles | Usable at a party from a laptop + TV |
| M4 | GitHub Pages deploy ✔; Cloudflare Worker cache | Public link ✔; works when AnimeThemes is slow |
| M5 | Multiplayer rooms with answer options and scoring ✔; TURN relay; ED/insert modes; AnisongDB fallback (if allowed) | — |
| M6 | MP4 export script | One command renders a quiz video |

---

## 9. Open questions

- Should an anime with several openings count once (random OP) or once per opening? (Prototype: once per anime, random OP.)
- Allow MAL/AniList usernames too? (AnimeThemes and AnisongDB both accept those IDs, so it's cheap.)
- Private Shikimori lists return an error; show "list is private" rather than an empty pool.
- Show the anime's poster in the reveal? (Shikimori `image.original`, same-origin restrictions don't apply to `<img>`.)

---

## 10. API cheat sheet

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
