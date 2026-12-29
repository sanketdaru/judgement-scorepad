# Judgement Scorepad

A scorepad for the card game Judgement. The scorer enters bids and tricks on one phone while everyone else plays with real cards.

The whole app is `index.html`: HTML, CSS and plain JavaScript in one file, with no build step and no dependencies apart from Google Fonts. Keep it that way unless asked otherwise. The site is served by GitHub Pages from the root of `master`, so whatever is on `master` is live.

## Game rules the app follows

- Hand size goes 1, 2, ... max, ... 2, 1. The max is capped at 52 divided by the number of players (2 to 8 players).
- Trump rotates each hand: Spades, Diamonds, Clubs, Hearts.
- The first bidder moves one seat each hand.
- The last bidder cannot make the bids add up to the hand size.
- Score is 10 + bid when tricks won equals the bid, otherwise 0.
- Tricks in a hand must add up to the hand size, so the last player's count fills in by itself.

## Decisions to keep

- Bids and tricks are entered one player at a time, with the calls so far shown large enough to read out to the table.
- The top three are shown only when there are more than two players.
- Opening an unfinished game asks whether to resume it or view the scores. A finished game opens straight to its scores.
- The welcome message appears once, and only if no games are saved. The tip for the last bidder also appears once.
- Themes are Match Device, Light and Dark. Colours are CSS variables at the top of the file, and the dark values are written twice (media query and `data-theme`), so change both.

## Watch out for

- Don't use `alert`, `confirm` or `prompt`. The app also runs in a sandboxed frame that blocks them. Use `showActionModal` or `showConfirm`.
- Games live in `localStorage` under `judgement-games-v1`, and settings under `judgement-settings-v1`. Players have saved games, so any change to that data must still load what is already there.
- Bids or tricks entered part-way through a hand are saved after every tap in an optional `draft` on the round, and removed when the stage is confirmed. Older saved games don't have it. Changes made while correcting a finished hand are not drafted, so they can be cancelled.
- `#modal-overlay` must stay above the other overlays, because confirmations can open from Settings.
- `initSetupScreen` runs on every visit to the setup screen but must attach its listeners only once.
- Player names are typed by users. Pass them through `esc()` before putting them in `innerHTML`.

## Checking a change

Play a short game in a browser at phone width (max hand size 2 gives three hands). Check the last bidder's limit, correcting a finished hand, reloading the page (including part-way through bids and tricks), resuming, deleting a game, Clear All Saved Games, and both themes.
