# Dice Roller

Crypto-random dice roller with d4 through d100, custom sides, modifiers, and a scrollable roll history. Uses `crypto.getRandomValues` with rejection sampling — never `Math.random`.

## Features

- Standard dice: d4, d6, d8, d10, d12, d20, d100
- Custom die with any number of sides (2–10,000)
- Modifier field (+/−) added to the total
- Roll multiple dice at once (up to 20)
- Full roll history (last 20 rolls) with timestamps
- Spacebar shortcut to roll
- Dark purple theme

## Usage

Open `index.html` in any modern browser. No build step, no dependencies.
