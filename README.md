# Godzilla Paper Scissors

**You vs. Godzilla in an epic battle of rock paper scissors**, played inside a giant ASCII-art Godzilla, with homemade sound effects and artificial unintelligence.

### [Play it live: aaronmullan.github.io/rockpaper](https://aaronmullan.github.io/rockpaper/) (sound up!)

<img width="831" height="755" alt="Screenshot 2026-12-02 at 3 09 49 PM" src="https://github.com/user-attachments/assets/a1f47cc4-b3d5-40d8-83ce-974d5450cde6" />


## About

I built this in October 2019 at a coding bootcamp, by hand, in plain HTML, CSS and JavaScript. It has no framework, no build step and no bundler, and it was written before AI coding tools existed. Every line of game logic, every bit of layout around the ASCII Godzilla and every sound effect was put there on purpose.

The twist is the opponent. Godzilla plays like a *bad human player*: when he wins a round, he throws the same thing again. Spot that habit and you can beat him, so the game doubles as a trainer for your real-life rock-paper-scissors.

## Features

- **The UI is the art.** The title, the weapon picker, the ATTACK!!! button and both scoreboards sit inside a 100-column ASCII Godzilla.
- **Seven homemade sound effects**: page load, weapon select, point scored (each side), tie, and a victory sting for each side.
- **Artificial unintelligence**: an opponent with a readable, exploitable strategy (see below).
- **First to 100 wins** (each round is worth 10 points), then hit TRY AGAIN for a rematch.
- A retro look: Press Start 2P pixel font, red for you, terminal green for Godzilla, and a bounce on load.

## How it's built

- **The ASCII art is just HTML.** `body { white-space: pre }` keeps every hand-placed character in line, and the interactive elements are inlined into the rows of the art, padded so the columns still line up.
- **Invisible radio buttons.** The rock, paper and scissors inputs are zero-size and transparent. A `:checked + span` selector turns the chosen word orange, so the choice works without JavaScript styling. The attack button is a `<button>` with its chrome stripped so that it reads as text.
- **Fixed-width scoreboard.** Scores and Godzilla's move are written with `padEnd()` so that updating a number never shifts the art around it.
- **Audio** uses plain `new Audio('assets/*.wav')` elements, one per event, played from the click handlers.
- **Game logic** is split into ES modules: `battlefunctions.js` scores a round as `1`, `0` or `-1`, `godzillaAttackCalculator.js` picks Godzilla's next move and `app.js` wires up the DOM.
- **Godzilla's brain** (`evaluateGodzillaStatusAndPlanAttack`) is win-stay, lose-shift. He opens with rock. If he wins, he repeats his move. If he loses, he switches at random to one of the other two. If it's a tie, he picks at random from all three.
- **Tooling, circa 2019:** ESLint, QUnit and Travis CI. The only outside code is [animate.css](https://animate.style/) (vendored) for the intro bounce.

## Run it locally

The scripts are ES modules, which browsers won't load over `file://`, so serve the folder rather than double-clicking `index.html`:

```sh
git clone https://github.com/AaronMullan/rockpaper.git
cd rockpaper
python3 -m http.server 8000   # or: npx serve
```

Then open <http://localhost:8000>. You'll need an internet connection for the Google Fonts.

## Credits

- Code, layout and **all sound effects**: Aaron Mullan
- Fonts: [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P) by CodeMan38 via Google Fonts
- Intro animation: [animate.css](https://github.com/animate-css/animate.css) by Daniel Eden (MIT)
- Godzilla: Toho's, not mine. This is a fan-made tribute.
