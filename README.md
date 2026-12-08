# Opening Quiz

Guess the anime from 15 seconds of its opening.

Enter two or more Shikimori nicknames (or profile links). The page finds the anime that all players have completed, picks random openings from them, and plays a short clip of each while a countdown runs. Then it reveals the anime, the song and a few seconds of the opening video.

**Play:** https://kirikaueno.github.io/anime-opening-quiz/

## Features

- Song pool from the players' Shikimori lists: "watched by all players" by default, or by at least *k* of them
- Openings, and optionally endings, with clip length and extra guessing time you can set
- Seasons of one series are grouped, so a long franchise doesn't come up again and again
- The reveal shows the Russian and romaji title, the song, and the opening video from the same point
- Player pictures: taken from Shikimori automatically; click one to use your own image (saved in your browser only)

## How it works

Everything runs in the browser; there is no server.

- Lists and profile pictures: [Shikimori API](https://shikimori.io/api/doc)
- Openings, endings, audio and video files: [AnimeThemes.moe](https://animethemes.moe) GraphQL API

Shikimori anime IDs are the same as MyAnimeList IDs, which AnimeThemes uses to look anime up.

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

See [PLAN.md](PLAN.md) for the design notes and the roadmap.

## Credits

All music and video belong to their owners and are streamed from AnimeThemes.moe. This is a non-commercial fan project.
