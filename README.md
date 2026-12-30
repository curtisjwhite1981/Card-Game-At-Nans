# 04 Card Game At Nans

A warm Newfoundland kitchen-table card game collection. The display name is the exact Drive folder name with underscores replaced by spaces, including `04`.

## Run

Node 20+ is the only requirement. No API keys, dependency downloads, or paid services.

```sh
npm start
npm test
npm run build
```

Open `http://localhost:5173`. The build produces `dist/`, which can be served by any static HTTPS host. No deployment is enabled automatically. `PORT=5174 npm start` changes the development port. Do not open index.html directly using a file URL.

## Included

- Six selectable game entries, matching the six game subfolders.
- Warm kitchen artwork, a precise five-card trump emblem, responsive iPad/phone layouts, PWA manifest, and offline caching after first load.
- Auction 120s Rev 03 rule snapshot, searchable through section navigation, with section navigation.
- Working manual score pad with names, configurable provisional endgame settings, bid validation, negative scores, 30 for 60, winner detection, undo, local persistence, and JSON export.
- Pure Auction 120s deck, rank, legal-card, winner, and scoring helpers with automated tests.
- Local house-rule notes for the other five games.

## Build status

This is a **foundation, not the completed six-game playable app**. Digital dealing, bidding, draw, card-play turns, bots and multiplayer are not implemented. The table card fan is explicitly an illustration. The AI Studio build prompt is in `docs/AI-Studio-Build-Prompt.md`.

Only Auction 120s has source rules. The Bitch, Crazy 8s, Crazy 8 Countdowns, Scat and 45s folders were empty when inspected on 29 December 2026 (Newfoundland time). Their house rules must be collected before claiming a correct implementation. Do not infer Bitch's rules from its name.

The 40-card draw-shortage procedure is unresolved: 20 dealt + 4 kitty leaves 16 replacements. Do not allow a digital deal to silently recycle removed cards or invent a draw policy. Future gameplay must make the stock-shortage choice explicit in setup.

## Branding

Icon cards, strongest first with spades as trump: **5♠, J♠, A♥, A♠, K♠**. The heart ace is deliberate; this is not a poker royal flush. The exact card diagram is vector artwork, with PNG exports for iPad home-screen use. The kitchen scene is newly generated original background artwork.

## Storage and privacy

Scores and notes live in this browser's local storage; there is no account, server, telemetry, cloud save, or automated Drive access. Rule text is a bundled snapshot, not a live sync. Clearing website data removes local records. Use Export scores to preserve a record. The service worker caches this app for offline use and requires HTTPS or localhost.

## Repository

Source: https://github.com/curtisjwhite1981/Card-Game-At-Nans

This public repository contains the app foundation and bundled game rules. Private Drive file and folder links are omitted. Local scores and notes are never committed. CI runs the rules tests and static build; no website deployment is enabled.

## Validation performed

The Node rules tests and static build passed. JavaScript syntax, shipped asset references, PNG icon dimensions, rule snapshot and game catalog were checked. A real-browser test was attempted but could not run: this environment has no usable Chromium binary and the official browser download returned HTTP 403. Touch interaction, layout, service-worker installation and offline reload therefore still require real-browser verification. Do not treat this starter as a production release.

## Build reference

See `docs/AI-Studio-Build-Prompt.md` for the next development stages and `docs/Auction-120s-Rules-Rev03.txt` for the bundled rule snapshot. The original editable documents remain in the owner’s private Drive.
