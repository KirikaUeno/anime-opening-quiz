# Anime Song Quiz

Guess the anime from a short clip of its opening or ending.

Enter the Shikimori nicknames (or profile links) of the players. The page finds the anime they have watched, picks random openings and endings from them, and plays a short clip of each while a countdown runs. Then it reveals the anime, the song and its video.

**Play:** https://kirikaueno.github.io/anime-opening-quiz/

## Playing together

1. The host clicks **Create room** and sends the room link to the players. (This can also be done after the next step.)
2. The host enters the players' Shikimori nicknames and clicks **Build song pool**.
3. Each player opens the link on their phone or computer, types their nickname and clicks **Join**.
4. The host clicks **Start game**. Every round, everyone picks the anime from 6 options (you can set 2 to 8). An answer can be changed until everyone has answered. A correct answer gives 1 point. The round ends when everyone has answered or the time runs out.
5. After the answer is shown, everyone presses **Next**; the next song starts when all players have. The host can also press **Force next** to move on without waiting.

The host's page runs the game, so it has to stay open. Without a room, the game runs on one screen only, and you can turn the answer options off and simply say the answer out loud.

If everyone is in one room, turn off **Music on every player's device**: the music then plays only on the host's screen, and the phones are just answer buttons.

Everyone has a volume control in the top right corner (on iPhones, use the phone's own volume buttons). Next to it, the palette button changes the colour theme (six presets) and sets a background image, GIF included. These are personal: saved only in that browser, not shown to other players.

## Settings

- **Watched by** — by default, only anime that every player has watched
- **Rounds**, **Time to answer** (the countdown) and **Music plays for** (how long the clip is); 40 each by default
- **Answer options** — whether players choose from options at all, and how many (6 by default)
- **Similar options** — wrong options share genres with the right anime, so the mood of the song doesn't give the answer away (on by default)
- Which list statuses count, openings and/or endings, TV / movies / OVA (by default everything is on)
- Player pictures come from Shikimori; click one to use your own image (saved in that browser only), and **Reset picture** to go back. Animated GIFs stay animated (shrunk to 128×128)

## How it works

Everything runs in the browser; there is no server of our own.

- Lists, profile pictures, franchises and genres: [Shikimori API](https://shikimori.io/api/doc)
- Openings, endings, audio and video files: [AnimeThemes.moe](https://animethemes.moe) GraphQL API
- Rooms: browsers connect directly to each other (WebRTC) through [PeerJS](https://peerjs.com); its free public server only introduces them

Shikimori anime IDs are the same as MyAnimeList IDs, which AnimeThemes uses to look anime up.

Some endings exist only as versions that play over the episode's last scene, with the characters talking over the song. AnimeThemes marks these, and the quiz never uses them.

Some strict networks (some universities, offices and mobile carriers) block direct connections between browsers; then a player can't join the room.

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

See [PLAN.md](PLAN.md) for the design notes and the roadmap.

## Credits

All music and video belong to their owners and are streamed from AnimeThemes.moe. This is a non-commercial fan project.
