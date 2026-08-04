# Carabao Baby — project handoff

## What this project is
A single-file web/mobile virtual pet game (Tamagotchi-style) called Carabao Baby, built for Lukas Brkovic Leighton (GitHub: LukasCS). The player raises an orphaned baby carabao (Philippine water buffalo) left behind by its parents in the rice paddies. The whole game is ONE file: carabao-pet.html (HTML + CSS + JS, no build step, no dependencies except Google Fonts). It currently lives at F:\PROGRAMACION\CarabaoPet\carabao-pet.html.

## Current immediate task
Publish the file as a new standalone GitHub Pages site:
- New public repo "carabao-baby" under the LukasCS account (do NOT touch the existing lukascs.github.io repo or any other repo)
- File renamed to index.html at repo root
- GitHub Pages enabled on main branch, root
- Expected final URL: https://lukascs.github.io/carabao-baby/

## How the game works (v4 — current version)
The game is a faithful adaptation of the original 1997 Tamagotchi P1 rules, running on the real clock, with Philippine carabao theming. Implemented mechanics:

- Real-time life: egg hatches 5 real minutes after start; Baby stage lasts 65 real minutes and includes one 10-minute nap at the 30-minute mark (nap timing is approximate; everything else follows documented P1 values); Child until age 3; Teen until age 6; Adult at age 6.
- Age: +1 year at every wake-up, naps included. Death by old age at roughly age 14 minus care mistakes (minimum 8).
- Hearts: Hunger and Happy are 0-4 heart meters. Meals fill 1 hunger heart, +1 kg, refused when full. Snacks (turón) fill 1 happy heart, +2 kg, never refused.
- Weight: shown in kg; changes the carabao's rendered size continuously; games reduce it by 1 kg win or lose; heavy carabao are slower in the race game.
- Care mistakes: an attention call (empty hunger, empty happiness, or lights left on at bedtime) ignored for 15 real minutes = 1 care mistake. Mistakes shorten lifespan and decide the adult form.
- Misbehaving/discipline: the pet sometimes calls with no real need for 15 minutes and refuses meals and games during it; scolding then = +25% discipline; ignoring it = a discipline mistake. Scolding an innocent pet does nothing.
- Poop: appears on a schedule (faster when young, ~every 3 hours as adult), up to 4 on screen, no attention call; 3+ poops cause sickness. The Clean (duck) button washes all at once.
- Sickness: happens once per life stage plus from poop; shows 🤒; no call and no care mistake, but ~6 untreated hours = death. Medicine is given repeatedly until cured (random 50% per dose).
- Sleep: real-clock schedules — Child 8PM-9AM, Teen 9PM-9AM, Adult 10PM-9AM. At bedtime a lantern appears; the player must tap it within 15 minutes to turn lights off or take a care mistake. No energy stat exists (the original had none).
- Pause: tapping the clock chip pauses all life functions (the original's clock-set pause).
- Adult forms (evolution): decided at adulthood by care mistakes + discipline — Glossy (≤1 mistake, ≥75% discipline), Racer (middle), Muddy (5+ mistakes). Secret form: Bantay, a white guardian carabao — a Glossy adult transforms at age 8+ with 0 mistakes, 100% discipline, and healthy weight (8-18 kg). Unlocked forms appear in an album (❔ silhouettes until earned).
- Generations: a well-raised carabao that dies of old age leaves a new egg carrying its form as heritage (visible marker on the next pet); Gen counter increments; coins/items persist.
- Minigames (all follow original rewards: win = +1 happy heart, -1 kg win or lose):
  1. Guess (👀): the original left/right game — 5 rounds, guess which way the carabao looks, 3+ wins = victory.
  2. Guava picking (🌳): tap falling guavas for 20 seconds; guavas become food stock.
  3. Carabao race (🏁): tap-mash against two AI rivals; win pays 8 coins.
- Economy: coins from games buy foods, medicine, a salakot hat, and a brass bell in the shop (opened by tapping the hut 🛖). Hat and bell render on the pet.
- Extras: pet naming at hatch; Web Audio sound effects with mute toggle; in-tab browser notifications ("Enable attention alerts" in shop — works only while the page is open); intro cinematic (parents lose the egg in the fog) and adult-stage ending cinematic (parents return); day/night sky; brushing and mud-wallowing as Filipino-flavor happy/clean actions.
- Saving: localStorage under key "carabao-save4", with an in-memory fallback. Saves work on a normal website (GitHub Pages) but NOT inside the Claude chat artifact preview.

## Version history (same file, rewritten each time)
- v1: core care loop, guava game, 3 evolutions, 4-minute days
- v2: hearts, poop, sickness/medicine, discipline, sleep lantern, death, egg stage, generations
- v3/v3.1: naming, sounds, weight, secret Bantay, heritage, race game, internal 6-min game clock, care-mistake system
- v4 (current): full switch to real-time original Tamagotchi P1 values as described above

## Known limitations / next ideas (not yet requested)
- Nap timing is an estimate (exact original minutes undocumented)
- Notifications only fire while the page is open in a background tab; true closed-app push needs a service worker + PWA manifest
- Possible future: PWA install, more accessories, festival event days, rice-paddy plowing job for coins

## Owner context
Lukas is a CS student and game developer; the game may later be linked from his portfolio. Keep everything in this one file unless he asks otherwise.
