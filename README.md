# Table Trivia — Curry Student Center

A fast, social trivia game for ARTG 3400, designed for the tables at Curry Student
Center. Pick a category, race a 20-second timer, and faster correct answers score
more. A local leaderboard ranks the teams.

Part of the Play Observations project: Curry is where the data recorded play
breaking out at a table (a club meeting turning into poker, teammates painting
together), so this turns that table into a game anyone sitting down can start.

## Categories

- **Northeastern** — campus-insider questions (Wolly's, founding, the T).
- **Boston** — known-but-tricky local trivia.
- **Wild Card** — this year's Grammy and box-office winners, history, a riddle
  (type-in), and an emoji-to-movie guess.

## Play

- Enter a **team name**, hit the 🎲 for a random one, or leave it blank to be
  auto-assigned one (no duplicate "Team" entries).
- Each question has a 20-second ring. Correct = 50 points + up to 50 for speed.
  The riddle is a typed answer worth full points.
- The end screen shows your score and the leaderboard.

## Run it

Single static page. Open `index.html` in a browser, or host with GitHub Pages
(Settings → Pages → deploy from `main`, root). Fonts load from a CDN.

## Status

The leaderboard is currently stored **locally in each browser** (no shared
backend yet), so it ranks whoever plays on that one device. A shared cross-device
daily leaderboard is the next step, using the same backend planned for Tidepool.
