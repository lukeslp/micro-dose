# Micro Dose Syndicate

I built Micro Dose Syndicate as a browser economy game inspired by calculator-era dealer sims, with a native Pebble adaptation. Run a fictional micro-dose lab, read street intel, tune your purity, and grow an empire while managing heat and cash.

[Play the browser edition](https://dr.eamer.dev/games/micro-dose/), or see the [Pebble edition](appstores/pebble/micro-dose/README.md) for controls, build instructions and validation limits.

## Overview

- **Theme**: a neon take on the calculator-era classic
- **Loop**: scan intel → choose price/purity/cook count/distribution → run the night → parse the Street Wire
- **Goal**: stack cash while balancing cred growth and rising heat

## Core Systems

- **Cred**: social proof of your synthwork. Clean cuts and sell-outs raise it, greed drops it, and higher cred multiplies demand.
- **Heat**: vice attention. High-risk distribution, premium purity, or special events spike it. If it reaches 100, the Task Force busts you.
- **Purity slider**: stretch product down to 60% or go 100% luxury. Changes demand, per-unit cost, and heat gains.
- **Distribution lanes**: solo corners, bike runners, club residencies, or ghost lockers. Each alters upfront costs, reach, and heat.
- **Intel grid**: nightly vibe, flow, and special events (underground raves, vice sweeps, influencer drops) that reshape demand or heat.

## How to Play

1. Serve the folder with `python3 -m http.server 4173` (or any static host) and open `http://localhost:4173/index.html`.
2. Review the intel grid for vibe/flow plus any active event.
3. Set your bag price, how many to cook, desired purity, and distribution lane.
4. Hit **Run Night** and watch the charts/logs update.
5. Track cash, cred, heat, and nightly breakdowns in the **Crew Intel** panel.
6. Pivot between growth and stealth before cash hits zero or heat hits 100.

## Failure States

- **Crew Broke**: cash balance dips below zero.
- **Task Force Bust**: heat reaches 100, triggering a raid.

## Controls

- **Price per bag**: recommended $60–$160; whales pay more but raise heat.
- **Bags to cook**: total product prepped for the night (unsold bags become leftovers).
- **Cut quality**: range input from 60–100% purity.
- **Distribution lane**: radio options for each strategy with reach/heat summaries.
- **Run Night / Restart Game**: simulate or reset the timeline.

## Tech Notes

- Vanilla HTML, CSS, and JavaScript. No build tooling.
- HTML5 Canvas chart for the cash timeline.
- Responsive CSS grid plus glass/neon styling.
- The browser game runs from a local HTTP server without a build step. Progress saves in browser local storage; clearing site data removes it.
- The hosted page requests GoatCounter analytics. The game itself uses the bundled CSS and JavaScript; automatic offline caching is not configured.

## Pebble edition

The native C edition targets Pebble Time 2 (`emery`) and Pebble Round 2 (`gabbro`). It includes the core economy, districts, fronts and career progression. It omits the browser's crew, asset upgrades, rivals, challenges and prestige systems.

With Pebble SDK 4.33.1 and pebble-tool installed:

```sh
cd appstores/pebble/micro-dose
pebble build
sh test/core.sh
```

The host C tests can run without the Pebble SDK. Committed emulator reports cover firmware 4.33.2; physical-watch acceptance and older firmware remain unverified. The [publication receipt](appstores/pebble/micro-dose/release/0.5.2/publication.json) records version 0.5.2 as published.

## Structure

```
micro-dose/
├── index.html              # Browser markup and layout
├── styles.css              # Browser visual theme
├── game.js                 # Browser state and simulation
├── appstores/pebble/micro-dose/
│   ├── src/                # Native C and source art
│   ├── resources/          # Watch images
│   ├── test/               # Host and emulator tests
│   ├── tools/              # Release packaging
│   ├── release/            # Versioned packages and validation evidence
│   └── store/              # Store listings and media
├── docs/                   # Pebble review notes
└── LICENSE
```

## Quick Tips

- Ghost lockers and club residencies spike reach but pump heat. Sprinkle low-profile nights between big pushes.
- Purity above 90% wins cred but costs more and draws attention.
- Solo runs with low inventory bleed off heat if you're in danger of a bust.
- Watch the cash chart slope; sustained dips mean you should drop price or batches immediately.

Have fun rewriting playground legend history.

## License

MIT. See [LICENSE](LICENSE). The Pebble city backdrop is third-party CC0 art by FabinhoSC; its source archive and notices are preserved in [art credits](appstores/pebble/micro-dose/src/art/CREDITS.md).
