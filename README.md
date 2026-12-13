# Awesome AI Mini Games

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![made with love](https://img.shields.io/badge/made%20with-curiosity-orange.svg)](#)

> A curated list of the most popular **casual & puzzle mini-games** built with AI —
> **3D games powered by OpenAI's Astra**, and **2D games powered by Google's Gemini**.

This list focuses on **small, pick-up-and-play games** — arcade, puzzle, and casual titles you can open in a browser and enjoy in a few minutes. Big open-world experiments are intentionally kept to a minimum. Every entry tells you which model made it, who made it, and where to play or watch it.

Inspired by [sindresorhus/awesome](https://github.com/sindresorhus/awesome).

## Contents

- [Astra — 3D Mini Games](#astra--3d-mini-games)
  - [Racing & Driving](#racing--driving)
  - [Arcade & Action](#arcade--action)
  - [Puzzle & Exploration](#puzzle--exploration)
  - [Sandbox & World Builds](#sandbox--world-builds)
- [Gemini — 2D Mini Games](#gemini--2d-mini-games)
  - [Google I/O 2026 Puzzle Series](#google-io-2026-puzzle-series)
  - [Classic Arcade & Casual](#classic-arcade--casual)
  - [One-Prompt Classics](#one-prompt-classics)
  - [Puzzle Games](#puzzle-games)
  - [Also by Gemini (2.5D / 3D)](#also-by-gemini-25d--3d)
- [Tools & Platforms](#tools--platforms)
- [Articles & Deep Dives](#articles--deep-dives)
- [Contributing](#contributing)
- [License](#license)

---

## Astra — 3D Mini Games

> OpenAI's **GPT-6.x Astra** family is the model most associated with 3D game creation. Most builds run entirely in the browser via Three.js or a single self-contained HTML file.

### Racing & Driving

- **[Meridian](https://meridian-futuristic-race.openai.chatgpt.site/)** — Futuristic anti-gravity racer with four hover-cars (Soléa, Parallax, Impulse, Vesper) racing a night-city circuit. OpenAI's official GPT-6.2 Astra launch demo. `GPT-6.2 Astra` · by @OpenAI
- **[Solar Drift](https://vibegamer.io/game/solar-drift)** — Hover-bike through 12 glowing gates in a sandstone canyon, chasing the best lap time. `GPT-6.2 Astra` · by souranyp
- **[Neon Canyon Run](https://cdn.vibegamer.io/play/neon-canyon-run/gpt-6-2-astra/index.html)** — One-prompt synthwave hover-bike runner: dodge pillars, jump, collect orbs, speed keeps climbing. Pseudo-3D drawn on a 2D canvas, just **20 KB**, built in **3.8 min**. `GPT-6.2 Astra` · by @vibegamer
- **[Cyberpunk Driving Game](https://x.com/MengTo/status/2124015852592988367)** — A three.js cyberpunk city driver inspired by threejspunk.com. ~1,000 likes. *[video only — no public play link]* `GPT-6.2 Astra` · by @MengTo
- **Desert Rally** — A truck and desert rally built with Tripo assets in **25 min / $15.45**. *[video]* `GPT-6.2 Astra` · by @NinjaCodex

### Arcade & Action

- **[Pixel-art Jet Game](https://x.com/vib3coded/status/2122800268706259244)** — A complete pixel-art jet game in one HTML file: afterburners, barrel rolls over a lake, cockpit view, and missiles. **36 min / $5.31**. *[video]* `GPT-6.2 Astra` · by @vib3coded
- **[Thornbound](https://vibegamer.io/game/thornbound-gpt-6-2-astra-ultra)** — Build rage by getting close to enemies, then ricochet your shield between orcs. `GPT-6.2 Astra Ultra` · by chan-yuu
- **[Mall Action](https://vibegamer.io/game/mall-action-gpt-6-2-astra-xhigh)** — Ride elevators, search six shops for a package, then escape in a station wagon. `GPT-6.2 Astra xhigh` · by rlorca
- **Giant Robot vs Giant Cat** — A 3D fighting demo with detailed models and a destructible city (played in the AA-3D Explorer comparison). `GPT-6.2 Astra` · via AA-3D Explorer
- **Attack on Titan (iPad)** — A playable Attack on Titan mini-game that runs on iPad Pro, made in under an hour. *[video]* `GPT-6.3 Astra` · by @Hakm

### Puzzle & Exploration

- **[Saltwake: The Drowned Abbey](https://vibegamer.io/game/saltwake-the-drowned-abbey-gpt-6-2-astra-max)** — Use a tuning fork to trace the bell that once belonged to your sister through a flooded abbey. Atmospheric sound-driven puzzle/exploration. `GPT-6.2 Astra Max` · by chojondocho
- **[Cathedral Walk](https://cathedral-walk.openai.chatgpt.site/)** — Walk through a browser-rendered Notre-Dame: nave, rib vaults, rose window, and stained-glass light. A relaxing exploration rather than a game with goals. `GPT-6.2 Astra` · by @OpenAI
- **3D Pinball** — A playable 3D pinball table (ball, flippers, table layout) from the AA-3D Explorer model bake-off. `GPT-6.2 Astra` · via AA-3D Explorer

### Sandbox & World Builds

- **Minecraft Clone** — A one-shot Minecraft-style voxel clone. *[video]* `GPT-6.3 Astra` · by @Angel
- **Sunflower Garden Bike Ride** — A boy biking through a sunflower field, packed into **under 15 MB**. *[video]* `GPT-6.3 Astra` · by @TokenGremlin
- **[Ocean Storm Survival](https://x.com/TokenGremlin/status/2123973599488798865)** — A survival game set in a stormy sea, delivered as a single HTML file. ~155 likes. *[video]* `GPT-6.2 Astra` · by @TokenGremlin
- **Dark Fantasy RPG** — Three.js dungeon RPG with Blender-generated assets: a knight with 56 bones and a 35-bone dynamic cape, packed into **9.3 MB**. *[video]* `GPT-6.3 Astra` · by @TokenGremlin
- **Train Model Simulator** — Three prompts produced a train model with a garage backdrop. *[video]* `GPT-6.3 Astra` · by Matthew Berman
- **Town-Building Game** — A "Town to Star"-style town builder made by calling Tripo P2.0 and Blender from Astra, based on a reference image. `GPT-6.x Astra` · by @白头乌鸦

---

## Gemini — 2D Mini Games

> Google's **Gemini** (3.x / 4.x) has produced a large number of browser-based 2D casual and puzzle games — including an entire puzzle series for Google I/O 2026 and a full AI-built arcade.

### Google I/O 2026 Puzzle Series

Six small games built with Gemini for the I/O 2026 "save the date" puzzle. Free to play, no sign-in required: [io.google/2026/puzzle/play](https://io.google/2026/puzzle/play/).

- **Hole in One** — Mini golf where Gemini acts as a live AI caddy, giving contextual tips and comments based on your shots.
- **Nonogram** — Number-logic picture puzzles; levels 2 and 3 are generated dynamically by Gemini, so every playthrough is fresh.
- **Word Wheel** — Build valid English words from a circle of letters; Gemini generated 100+ levels with tuned difficulty.
- **Supersonic Bot** — Speak or make noise into the microphone; volume controls how high the Android mascot flies.
- **Stretchy Cat** — A route puzzle using **Hamiltonian paths** so Gemini can generate random-but-always-solvable levels.
- **Dino Pal** — A hidden easter egg unlocked after all five games; Gemini gives your virtual dinosaur a unique personality based on how you played.

### Classic Arcade & Casual

From the [Trusty AI Arcade](https://www.trustyetc.com/AI/) — a collection of browser games built with Gemini, with weekly leaderboards.

- **[Gemini Tetris](https://www.trustyetc.com/AI/Tetris/)** — Neon Tetris with ghost positioning, next-piece preview, and high-score tracking. `Gemini`
- **[wAIrdle](https://www.trustyetc.com/AI/wAIrdle/)** — A daily word-guessing game ("when AI creates the game, it's called W-AI-RDLE"). `Gemini`
- **[Tower Ascent](https://www.trustyetc.com/AI/TowerAscent/)** — Physics puzzler: remove the blue brick without collapsing the tower. `Gemini`
- **[2048](https://www.trustyetc.com/AI/2048/)** — The classic sliding-number puzzle, mobile-friendly. `Gemini`
- **More from the arcade** — [Snake](https://www.trustyetc.com/AI/Snake/), [Asteroids](https://www.trustyetc.com/AI/Asteroids/), [Space Invaders](https://www.trustyetc.com/AI/SpaceInvaders/), [Centipede](https://www.trustyetc.com/AI/Centipede/), [Pacman](https://www.trustyetc.com/AI/Pacman/), [Frogger](https://www.trustyetc.com/AI/Frogger/), [Pinball](https://www.trustyetc.com/AI/Singularity/), [Lunar Lander](https://www.trustyetc.com/AI/LunarLander/), [Brick Crush](https://www.trustyetc.com/AI/Brickcrush/), [Klondike](https://www.trustyetc.com/AI/Klondike/), [Lode Runner](https://www.trustyetc.com/AI/Loderunner/), [TRON](https://www.trustyetc.com/AI/Tron/)

### One-Prompt Classics

Single self-contained HTML files generated from one prompt, catalogued by [OneShotLM](https://oneshotlm.com).

- **[2048 · gemini-3-flash-preview](https://oneshotlm.com/r/game-2048-google-gemini-3-flash-preview)** — Arrow-key sliding, smooth animations, score, win/lose states. **$0.0213 / 42 s**. `Gemini 3 Flash`
- **[2048 · gemini-3.1-flash-lite](https://oneshotlm.com/r/game-2048-google-gemini-3-1-flash-lite)** — Same prompt, lighter model. **$0.005 / 20 s**. `Gemini 3.1 Flash-Lite`
- **[Snake · gemini-3-flash-preview](https://oneshotlm.com/r/snake-game-google-gemini-3-flash-preview)** — Canvas Snake with growing tail, food, score, and restart. **$0.0114 / 24 s**. `Gemini 3 Flash`
- **[Snake · gemini-3.8-flash](https://xsctbench.com/testcase/w_game_003/models/gemini-3.8-flash)** — A benchmarked Snake with gradient body, pause, and restart; scored **93.5/100**. `Gemini 3.8 Flash`

### Puzzle Games

- **[Gem Cascade](https://ideatogame.com/play/gem-cascade-740377)** — Match-3 jewel swapping with cascading combos and a multiplier meter, rendered on a smooth 2D canvas. `Gemini 3.5 Flash-Lite` · via IdeaToGame
- **[4x4-1](https://www.trustyetc.com/AI/4x4-1/)** — A high-speed 15-puzzle with zero unsolvable boards and a verified leaderboard. `Gemini`
- **[Moon Golf](https://www.trustyetc.com/AI/MoonGolf/)** — Low-gravity mini golf across neon lunar valleys; the lower your strokes, the higher you climb. `Gemini`
- **[SuperDefense](https://www.trustyetc.com/AI/SuperDefense/)** — Draw the enemy's path yourself in a high-stakes tower-defense grid. `Gemini`

### Also by Gemini (2.5D / 3D)

Not strictly 2D, but popular enough to be worth a mention:

- **[NEON SCRAMBLE](https://neon-scramble.ai.studio/)** — 3D arcade runner where Pegman sprints through a night-time Shibuya generated from real OpenStreetMap data. Gemini 4 Neon's launch demo. `Gemini 4 Neon` · by @Google
- **Overwound** — 2.5D run-and-gun: a clockwork soldier fights through ten toybox stages and four bosses on a swinging ruler bridge. `Gemini 4 Neon` · via VibeCode Games
- **Ship Quest** — 3D point-and-click comedy about a vibe coder with no power, no Wi-Fi, and a bossy pigeon. `Gemini 4 Carbon` · via VibeCode Games

---

## Tools & Platforms

- **[Google AI Studio](https://aistudio.google.com/)** — Sandbox where the I/O 2026 games were first prototyped; source prompts are shared for remixing.
- **[Google Antigravity](https://antigravity.google/)** — The platform used to polish the early game concepts into the final I/O releases.
- **[VibeGamer](https://vibegamer.io/)** — Catalog of AI-made games with per-game model labels and a popularity ranking.
- **[VibeCode Games](https://vibecodegames.com/games)** — "Which AI made which game" — 12 titles each tagged with its model, engine, and build video.
- **[Trusty AI Arcade](https://www.trustyetc.com/AI/)** — A full arcade of Gemini-built browser games with weekly leaderboards.
- **[IdeaToGame](https://ideatogame.com/)** — Type one sentence, get a playable HTML5 game in ~30 seconds.
- **[OneShotLM](https://oneshotlm.com/)** — One-prompt game generations with cost, runtime, and full transcripts.
- **[Pillowfort](https://labs.google/)** — Google Labs experiment (with ustwo studios and plai) to create shareable 2D/3D games by chat, sketches, or scribbles, powered by Gemini 4.
- **[Tripo](https://www.tripo3d.com/)** — AI 3D asset generation, commonly paired with Astra in 3D game workflows.

## Articles & Deep Dives

- [Vibe Coding Game Ranking: the 15 most-played AI-made games (2026)](https://vibegamer.io/zh/blog/best-vibe-coded-games) — real player-data ranking with models and authors *(Chinese)*.
- [GPT-6.2 Astra Games: play 3 online, made with Astra](https://vibegamer.io/model/gpt-6-2-games) — though "all" here is 11 games/demos, with cost and build times.
- [Google's 5 Gemini mini-games for I/O 2026](https://www.koc.com.tw/?p=633473) — gameplay breakdown of all five games plus the Dino Pal easter egg *(Chinese)*.
- [Google teams up with Monument Valley's studio to make game-making a game](https://36kr.com/p/4097218019361792) — the Pillowfort announcement *(Chinese)*.
- [It's time to start creating in 3D](https://developers.tripo3d.com/zh/blog/time-to-create-in-3d) — Astra + Tripo 3D creation workflows and community examples *(Chinese)*.
- [AA-3D Explorer: play and compare AI-generated 3D games](https://gigxzine.net/post/aa-3d-explorer-lets-you-play-and-compare-ai-generated-3d-games-frontier-models-excel-local-models-hold-their-own) *(Chinese)*.

## Contributing

Contributions are very welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for the submission rules.

In short, a good entry here is:

- A **small, casual, or puzzle** game (not a large open-world project)
- Built primarily by an **Astra** model (3D) or a **Gemini** model (2D)
- Playable in a browser, or at least with a public build video/post
- Listed with its **model**, **author**, and a **working link**

## License

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

[MIT](LICENSE) © Awesome AI Mini Games contributors
