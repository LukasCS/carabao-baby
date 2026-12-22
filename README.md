# Carabao Baby 🐃

A virtual pet game in a single HTML file. You raise an orphaned baby carabao (Philippine water buffalo) left behind in the rice paddies — feed it, clean up after it, discipline it, play games with it, and see which adult it grows into.

**Play it here: https://lukascs.github.io/carabao-baby/**

Works in any modern browser, desktop or phone. No install, no build step, no dependencies.

## Faithful to the original 1996 Tamagotchi

This is not a loose homage. The game's rules were reverse-engineered from the original Tamagotchi P1 ROM (using the public [disassembly](https://github.com/agg23/tamagotchi-disassembled) and the [TamaLib](https://github.com/jcrona/tamalib) emulator), including values that were never published anywhere:

- **Exact heart decay rates** per life stage, read from the ROM's character table (a baby loses a hunger heart every 3 minutes; adults range from 45 to 91 minutes depending on form)
- **Exact sickness timing** — sickness runs on a hidden per-character countdown, not randomness; snacks shorten it; too much poop zeroes it
- **Exact discipline mechanics** — the pet cries for no reason after a set number of hearts drain; scold it for +25% discipline; ignore it and the miss counts against its evolution
- **Real sleep schedules** (8/9/10 PM bedtimes by stage, 9 AM wake), the 15-minute care-mistake window (2 minutes for babies!), the 12-hour starvation timer, weight floors per stage
- **Every sound rebuilt note-for-note** from the ROM's melody table, using only the 8 square-wave tones the original buzzer could physically produce — button blips, the attention call, the evolution melody, the death beeps

## Features the original never had

- **Cloud saves** — sign in with Google and your carabao follows you across devices
- Local saves with an hourly fallback copy, plus a copyable backup code
- Offline catch-up: nights that pass while the page is closed still count
- Three minigames (the original left/right guessing game, guava picking, carabao racing), a coin economy, a shop with accessories that render on your pet
- Generations: a well-raised carabao that dies of old age leaves an egg carrying its heritage
- An album of unlockable adult forms — including one secret form
- Filipino theming throughout: turón snacks, a salakot hat, mud wallowing, a lantern at bedtime

## How to play

| Button | What it does |
|---|---|
| 🍈 Feed | Meal: +1 hunger heart, +1 kg. Refused when full. |
| 🍡 Snack | +1 happy heart, +2 kg. Never refused — but sweets invite sickness. |
| 🦆 Clean | Washes away all poop. |
| 💊 Medicine | Cures sickness. |
| ☝️ Scold | Only works when the pet is crying for no reason. Builds discipline. |
| 👀 / 🌳 / 🏁 | Minigames. Winning adds a happy heart; playing always burns 1 kg. |
| 🏮 Lantern | Tap at bedtime to turn the lights off. |
| 🕐 Clock | Tap to pause (the original's clock-set trick). |
| 🛖 Hut | Shop, cloud sign-in, backup codes. |

Care mistakes and missed discipline calls decide which adult you get. Perfect care unlocks better forms — and perhaps something legendary.

## Tech

One file: `index.html` (HTML + CSS + vanilla JS). Saves to localStorage; optional cloud saves via Google Sign-In talking to a small Node server. Hosted on GitHub Pages.

## Acknowledgements

- [agg23/tamagotchi-disassembled](https://github.com/agg23/tamagotchi-disassembled) — P1 ROM disassembly
- [jcrona/tamalib](https://github.com/jcrona/tamalib) — P1 emulation library (buzzer tone table)
- The Tamagotchi fan community (TamaTalk, Tamagotchi Wiki, Thaao's care guides) for decades of careful observation

Tamagotchi is a trademark of Bandai. This is a non-commercial fan project with original art and code.

## Screenshots

![The live page, screenshot 1](shots/page-1.png)

![The live page, screenshot 2](shots/page-2.png)
