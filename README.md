# WatWot

Multiplayer word game for up to 20 players. Letters and syllables rain down every screen. Tap them to build a word in the orange box, then submit it.

## Rules
- A round lasts 20 seconds. Every player sees the same tiles and the same timer.
- A word counts if it has at least 5 characters and is in the English dictionary, the German dictionary, or the Amazon word list.
- Each round hides three words in the rain: syllables of an Amazon word, syllables of another word, and the letters of a third word. Extra letters and decoy syllables are mixed in. No tile is a finished word by itself. Any other word you can build also counts.

| Event | Points |
|---|---|
| First valid word of the round | +20 |
| Other valid word | +15 |
| Longest valid word of the round (earliest wins a tie), on top of the points above | +40 |
| Wrong or incomplete word | -10 |
| Word already submitted in an earlier round (or earlier by you this round) | -10 |

- The last 10 seconds play a falling tick each second. When time is up a game-over sound plays and everyone switches to a results screen with every submitted word and who submitted it, then the next round starts after 10 seconds.
- The host ends the game at any time. The final screen shows the ranking and all words of all rounds. Use the speaker button to mute.
- The top 3 are shown on every screen.

## Hosting on GitHub Pages
1. Commit `index.html`, `words.js` and the `dict/` folder to the repo.
2. In the repo, open Settings > Pages and set the source to the main branch, `/ (root)`.
3. Open `https://<user>.github.io/<repo>/`, enter a name, and click **Host a new game**, then **Start game**.
4. Share the room code or the invite link (`...?room=ABCDE`).

GitHub Pages cannot run a game server, so the host's browser acts as the server and players connect peer-to-peer through PeerJS (WebRTC). Keep the host tab open and in front. If it closes, the game ends. Some strict company networks block WebRTC, since no relay server is used.

## Test locally
`python -m http.server 8000`, then open `http://localhost:8000` in two browser tabs (one hosts, one joins). Opening `index.html` directly from disk will not load the dictionaries.

## Dictionaries
`dict/en.txt` (about 78,000 words) and `dict/de.txt` (about 268,000 words) are Hunspell dictionaries expanded into plain word lists, one lowercase word per line. Only the host loads them. Rebuild them with `powershell -ExecutionPolicy Bypass -File tools\build-dicts.ps1`.

- English: en_US from the wooorm/dictionaries collection (SCOWL-based, permissive license).
- German: de_DE from igerman98 by Bjoern Jacke, licensed GPLv2/GPLv3. Keep this notice if you publish the repo.
- German compound words that are not stems in the dictionary (for example Haustuer) only count if they are in `words.js`.

## Words
`words.js` holds about 300 words with hyphens between syllables (`amazon`, `english`, `german`). They supply the syllables for the rain and always count as valid. `AMAZON_TERMS` lists single-word Amazon and AWS terms that also always count.