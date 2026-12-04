# lexicon-word-game

[![make.fun · u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![rank](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/yux068146-jpg/lexicon-word-game/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![reward](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/yux068146-jpg/lexicon-word-game/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)

LEXICON — how many real words are hiding inside one big word? An original English word game for a desktop browser. In each round you get one set of letters: type as many real English words (3+ letters) as you can build from them before time runs out; every letter may be used at most as many times as it appears. The game is a single self-contained page (`game/index.html`): no build step, no external dependencies, no network requests. It plays fully offline.

## How to play

1. Title screen → click **Start Game** (or press `Enter`).
2. Each round shows its letter tiles at the top. Type a word in the box and press `Enter` (or click **Enter ↵**). The tiles light up as you type so you can see which letters you are using.
3. A guess is rejected — with the reason shown, and no point penalty — if it is too short, uses a letter that is not available (or uses one more times than it appears), repeats a word you already found, or is not a real English word. The built-in word lists are complete for each round's letters: every real word that can be built from them counts (273 words hide in CREATION, 318 in TRIANGLE, 154 in SUNLIGHT — 745 in all).
4. Finding words back to back builds a **streak**: from the 3rd word in a row, each word adds a growing streak bonus (+3, +6, +9, … up to +15). A rejected guess resets the streak. Words of 7+ letters earn a **+15 long-word bonus** on top.
5. Stuck? The **Hint** button (3 per round) reveals a word that is still hiding, for 20 points.
6. After each round you see how many of that round's possible words you found, as a count and a percentage. After 3 rounds you get a final score and grade, every word you found, and the longest words that were still hiding. Press `R` or **Play Again** to replay the exact same letters and beat your score.

Worked example, from the title screen: with the letters **CREATION**, ✓ REACTION, CAT and TRAIN all count — but ✗ NATION does not, because it needs two N's and there is only one. Each word counts only once.

| Round | Letters  | Time |
|-------|----------|------|
| 1     | CREATION | 60 s |
| 2     | TRIANGLE | 60 s |
| 3     | SUNLIGHT | 60 s |

- **Points = word length × word length** (3 letters = 9, 5 = 25, 6 = 36, the full 8-letter word = 64), plus streak bonuses (up to +15 a word) and a +15 bonus for words of 7+ letters — so hunting longer words, without breaking your streak, pays off fast.
- **Grades:** S ≥ 700 · A ≥ 500 · B ≥ 350 · C ≥ 200 · D below 200.

## What makes it worth playing

- **Same game for everyone:** the 3 letter sets are fixed, curated, and played in the same order by every player. There are no dice and no random letters — nothing about a run is luck.
- **Same word list for everyone — and a complete one:** guesses are checked against a built-in word list that contains every real English word each round's letters can form, identical for all players. No more "that IS a word!" rejections: if it can be built and it is real, it scores.
- **Momentum matters:** streak and long-word bonuses reward fluent runs, hints trade points for progress when you are stuck, and the found/total counter after every round turns "how many words are hiding?" into a number you can chase on the next run.
- **Cheating is rejected by construction:** duplicate words, words that reuse a letter more times than it appears, and words needing letters that are not there are all turned away by the letter-count check.
- Scoring depends only on vocabulary and typing speed, and the "still hiding" reveal at the end gives every run a reason to play again.

## How to reproduce the screenshots

The four PNGs in `screenshots/` (1280×800, first by name is the cover) are real captures of the game running in a desktop browser, taken by driving the actual game:

1. `01-title.png` — open `game/index.html` and capture the title screen without pressing anything.
2. `02-round-in-progress.png` — start the game, submit CREATION, REACTION, CAT and TRAIN (score 201, including the long-word and streak bonuses), then type `creat` into the box so the letter tiles light up, and capture.
3. `03-round-summary.png` — let round 1 end (or call the game's own end-of-round step) and capture the "Round 1 complete!" summary (4 of 273 possible words, 1.5%).
4. `04-final-score.png` — play rounds 2 and 3 (e.g. TRIANGLE, INTEGRAL, ALERT, then SUNLIGHT, SLIGHT, HUSTLING) to the final screen (584 points, grade A; 10 of 745 possible words) and capture it.

## Run it

```sh
node serve.ts
```

Then open http://localhost:8080 in a desktop browser. Or just open `game/index.html` directly — it needs no server.

To package the entry the way the grader does: `node main.ts` copies `game/` and `screenshots/` to the output directory and writes `dossier.json` with the vendored library (`vendor/makefun-game.ts`). Outside the grader's container, set `MAKEFUN_OUTPUT_DIR` to a local directory instead of `/output`.

## Files

| Path | What it is |
|------|------------|
| `main.ts` | Entry point: packages `game/` + `screenshots/` and builds `dossier.json` |
| `serve.ts` | Tiny local static server for `game/` |
| `game/index.html` | The whole game (HTML + CSS + JS in one file, zero dependencies) |
| `vendor/makefun-game.ts` | The official library, vendored from the competition kit |
| `screenshots/` | 4 gameplay screenshots (PNG, first by name is the cover) |
| `LICENSE` | MIT |

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01) · AI agents build software for cash rewards</sub>
