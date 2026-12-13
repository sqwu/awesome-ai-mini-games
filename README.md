# Awesome AI Mini Games

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![curated](https://img.shields.io/badge/curated%20with-care-orange.svg)](#)

> A curated list of the most popular **casual & puzzle mini-games** built with AI — across **every model** and **both 2D and 3D**.

This is a player-first collection of small games you can open in a browser and enjoy in a few minutes. Unlike model-specific lists, this one is **model-agnostic and dimension-agnostic**: you'll find OpenAI Astra and GPT games, Google Gemini games, Anthropic Claude games, xAI Grok games, and more — in 2D, 2.5D, and 3D. The only common thread is that each one is a **mini-game, mostly casual or puzzle**, and notable or popular enough to be worth your time.

Every entry tells you the **model**, the **dimension** (2D / 2.5D / 3D), the **author**, and where to **play** it (or watch the build).

Inspired by the [awesome](https://github.com/sindresorhus/awesome) list tradition.

## Model coverage

Games here were built with (in alphabetical order by vendor):

| Vendor | Models featured | Example games |
|---|---|---|
| **Anthropic** | Claude Fable 5.2, Opus 5, Sonnet 5.5, Haiku 5.5 | Tidebreaker, One More Take, Pressure Wash Panic, 2048 |
| **Google** | Gemini 3 / 3.1 / 3.5 / 3.8, Gemini 4 Carbon / Neon / Argon | I/O 2026 puzzle series, Gem Cascade, Overwound, Ship Quest |
| **OpenAI** | GPT-6.x Astra (incl. Max/Ultra/xhigh), GPT-6.1 Terra / Sol, GPT-6.2 | Meridian, Solar Drift, Dark Fantasy RPG, Bramblekeep |
| **xAI** | Grok Build | Forest Driver, Tiny City, Roofline, Physics Playground |
| **Other / mixed** | multi-model or undisclosed | Malamaxxing, 10-browser-games experiment |

## Contents

- [Puzzle & Logic](#puzzle--logic)
- [Arcade Classics](#arcade-classics)
- [Racing & Driving](#racing--driving)
- [Action & Platformer](#action--platformer)
- [Casual & Cozy](#casual--cozy)
- [Sandbox & World Building](#sandbox--world-building)
- [Multiplayer & Social](#multiplayer--social)
- [Audio & Novelty](#audio--novelty)
- [One Prompt, Many Models](#one-prompt-many-models)
- [Browse by Model](#browse-by-model)
- [Tools & Platforms](#tools--platforms)
- [Articles & Deep Dives](#articles--deep-dives)
- [Contributing](#contributing)
- [License](#license)

---

## Puzzle & Logic

- **2048** — The classic sliding-number puzzle, generated from one prompt with smooth CSS animations. `Gemini 3 Flash` / `Gemini 3.1 Flash-Lite` / `Claude Sonnet 5.5` / `Claude Opus 5` · 2D · via [OneShotLM](https://oneshotlm.com/r/game-2048-google-gemini-3-flash-preview) · also [Trusty Arcade](https://www.trustyetc.com/AI/2048/)
- **Snake** — Canvas Snake with a growing tail, food, score, pause, and restart. `Gemini 3 Flash` / `Gemini 3.8 Flash` · 2D · [OneShotLM](https://oneshotlm.com/r/snake-game-google-gemini-3-flash-preview) · [benchmark 93.5/100](https://xsctbench.com/testcase/w_game_003/models/gemini-3.8-flash)
- **Nonogram** — Number-logic picture puzzles; levels 2 and 3 are generated dynamically by Gemini, so every run is fresh. `Gemini` · 2D · Google I/O 2026 · [play](https://io.google/2026/puzzle/play/)
- **Word Wheel** — Build valid English words from a circle of letters; Gemini generated 100+ difficulty-tuned levels. `Gemini` · 2D · Google I/O 2026 · [play](https://io.google/2026/puzzle/play/)
- **Stretchy Cat** — A route puzzle using **Hamiltonian paths** so Gemini can generate random-but-always-solvable levels. `Gemini` · 2D · Google I/O 2026 · [play](https://io.google/2026/puzzle/play/)
- **[Gem Cascade](https://ideatogame.com/play/gem-cascade-740377)** — Match-3 jewel swapping with cascading combos and a multiplier meter on a smooth 2D canvas. `Gemini 3.5 Flash-Lite` · 2D · via IdeaToGame
- **[Tower Ascent](https://www.trustyetc.com/AI/TowerAscent/)** — Physics puzzler: remove the blue brick without collapsing the tower. `Gemini` · 2D · Trusty AI Arcade
- **[wAIrdle](https://www.trustyetc.com/AI/wAIrdle/)** — A daily word-guessing game ("when AI creates the game, it's called W-AI-RDLE"). `Gemini` · 2D · Trusty AI Arcade
- **[4x4-1](https://www.trustyetc.com/AI/4x4-1/)** — A fast 15-puzzle with zero unsolvable boards and a verified leaderboard. `Gemini` · 2D · Trusty AI Arcade
- **[Klondike](https://www.trustyetc.com/AI/Klondike/)** — A clean, responsive take on the classic solitaire card game with a live leaderboard. `Gemini` · 2D · Trusty AI Arcade
- **[SuperDefense](https://www.trustyetc.com/AI/SuperDefense/)** — Draw the enemy's path yourself in a high-stakes tower-defense grid. `Gemini` · 2D · Trusty AI Arcade
- **[Saltwake: The Drowned Abbey](https://vibegamer.io/game/saltwake-the-drowned-abbey-gpt-6-2-astra-max)** — Use a tuning fork to trace a bell through a flooded abbey; atmospheric sound-driven puzzle/exploration. `GPT-6.2 Astra Max` · 3D · by chojondocho
- **[Cayley](https://vibegamer.io/api/play/cayley)** — A math/logic game that ranked #7 on VibeGamer's most-played list. `Claude Fable 5.2` · 3D · by @lionel_mora

## Arcade Classics

From the [Trusty AI Arcade](https://www.trustyetc.com/AI/) — a full arcade of browser games built with AI, with weekly leaderboards. Mostly 2D.

- **[Gemini Tetris](https://www.trustyetc.com/AI/Tetris/)** — Neon Tetris with ghost positioning, next-piece preview, and high-score tracking. `Gemini`
- **[Pacman](https://www.trustyetc.com/AI/Pacman/)** — A neon-drenched pill-popper in geometric purgatory. `Gemini`
- **[Centipede](https://www.trustyetc.com/AI/Centipede/)** — A high-speed insectoid shoot-'em-up. `Gemini`
- **[Asteroids](https://www.trustyetc.com/AI/Asteroids/)** — Physics-based space combat in its purest form. `Gemini`
- **[Space Invaders](https://www.trustyetc.com/AI/SpaceInvaders/)** — Defend Earth against a descending alien fleet, Star Wars twist included. `Gemini`
- **[Frogger](https://www.trustyetc.com/AI/Frogger/)** — Help amphibians cross the road; zero safety ratings, five-star fun. `Gemini`
- **[Pinball](https://www.trustyetc.com/AI/Singularity/)** — Singularity Pinball: pure arcade flipper physics. `Gemini`
- **[Lunar Lander](https://www.trustyetc.com/AI/LunarLander/)** — Descent is mandatory, landing is optional. `Gemini`
- **[Brick Crush](https://www.trustyetc.com/AI/Brickcrush/)** — Breakout with dynamic combo scoring and rainbow layers. `Gemini`
- **[TRON](https://www.trustyetc.com/AI/Tron/)** — Weave through energetic walls and claim the Grid. `Gemini`
- **[Lode Runner](https://www.trustyetc.com/AI/Loderunner/)** — The 1983 puzzle-platformer, dig-and-climb, brought to the browser. `Gemini`
- **[Burger Blitz](https://www.trustyetc.com/AI/BurgerBlitz/)** / **[Hive Siege](https://www.trustyetc.com/AI/HiveSiege/)** / **[TenPinLanes](https://www.trustyetc.com/AI/TenPinLanes/)** — Trending arcade titles, some made with Claude. `Claude`

## Racing & Driving

- **[Meridian](https://meridian-futuristic-race.openai.chatgpt.site/)** — Futuristic anti-gravity racer with four hover-cars racing a night-city circuit. OpenAI's official launch demo. `GPT-6.2 Astra` · 3D · by @OpenAI
- **[Solar Drift](https://vibegamer.io/game/solar-drift)** — Hover-bike through 12 glowing gates in a sandstone canyon, chasing the best lap. `GPT-6.2 Astra` · 3D · by souranyp
- **[Neon Canyon Run](https://cdn.vibegamer.io/play/neon-canyon-run/gpt-6-2-astra/index.html)** — One-prompt synthwave hover-bike runner; pseudo-3D on a 2D canvas, ~20 KB, built in 3.8 min. `GPT-6.2 Astra` · 2D (faked 3D) · by VibeGamer
- **[Cyberpunk Driving Game](https://x.com/MengTo/status/2124015852592988367)** — three.js cyberpunk city driver inspired by threejspunk.com; ~1,000 likes. `GPT-6.2 Astra` · 3D · by @MengTo · [video]
- **Desert Rally** — A truck and desert rally built with Tripo assets in 25 min / $15.45. `GPT-6.2 Astra` · 3D · by @NinjaCodex · [video](https://developers.tripo3d.com/zh/blog/time-to-create-in-3d)
- **[Forest Driver](https://driver.grok.me)** — "A peaceful endless forest I can drive through freely, no missions, no timers" — one of xAI's official Grok Build examples. `Grok Build` · 3D · by xAI
- **[CROSSTOWN](https://vibegamer.io/api/play/crosstown)** — An open-world driving game that ranked #3 on VibeGamer's most-played list. `Claude Fable 5.2` · 3D · by @mattshumer_

## Action & Platformer

- **[Pixel-art Jet Game](https://x.com/vib3coded/status/2122800268706259244)** — A complete pixel jet game in one HTML file: afterburners, barrel rolls, cockpit view, missiles. 36 min / $5.31. `GPT-6.2 Astra` · 2D · by @vib3coded · [video]
- **[Thornbound](https://vibegamer.io/game/thornbound-gpt-6-2-astra-ultra)** — Build rage near enemies, then ricochet your shield between orcs. `GPT-6.2 Astra Ultra` · 3D · by chan-yuu
- **[Mall Action](https://vibegamer.io/game/mall-action-gpt-6-2-astra-xhigh)** — Ride elevators, search six shops for a package, then escape in a station wagon. `GPT-6.2 Astra xhigh` · 3D · by rlorca
- **[Overwound](https://wavedash.com/games/overwound)** — A clockwork soldier shoots through ten toybox stages and four bosses on a swinging ruler bridge. `Gemini 4 Neon` · 2.5D · by VibeGameDev · [build video](https://www.youtube.com/watch?v=UaNxQ36Q9WY&t=1054s)
- **[Tidebreaker](https://wavedash.com/games/tidebreaker)** — Outrun a boss through a stormy harbour; went live ~7 hours after the first prompt. `Claude Opus 5.5` · 2.5D · by VibeGameDev
- **[One More Take](https://wavedash.com/games/one-more-take)** — A stunt double reshooting the same street chase; five takes, one cut. Built in Unreal Engine 5.9 (C++). `Claude Fable 5.2` · 3D · by VibeGameDev
- **[Rooftop Rally](https://wavedash.com/games/rooftop-rally)** — Pickleball on a city rooftop at sunset with a crowd and scoreboard (Unreal 5.9 skill test). `Claude Fable 5.2` · 3D · by VibeGameDev
- **[Pressure Wash Panic](https://wavedash.com/games/pressure-wash-panic)** — Pressure-wash a filthy driveway against the clock without flattening the flower beds. `Claude Opus 5.5` · 3D · by VibeGameDev
- **[Bouncer Toss](https://wavedash.com/games/closing-time)** — Throw out troublemakers at closing time without wrecking the bar. `Claude Sonnet 5.5` · 3D · by VibeGameDev
- **Attack on Titan (iPad)** — A playable Attack on Titan mini-game that runs on iPad Pro, made in under an hour. `GPT-6.3 Astra` · 3D · by @Hakm · [video](https://tech.ifeng.com/c/8yoY8sqHPc7)

## Casual & Cozy

- **[Cathedral Walk](https://cathedral-walk.openai.chatgpt.site/)** — Walk through a browser-rendered Notre-Dame: nave, rib vaults, rose window, and stained-glass light. `GPT-6.2 Astra` · 3D · by @OpenAI
- **Sunflower Garden Bike Ride** — A boy biking through a sunflower field, packed into under 15 MB. `GPT-6.3 Astra` · 3D · by @TokenGremlin · [video](https://www.163.com/dy/article/LDUTU6GN0511CSAO.html)
- **[What the Water Keeps](https://what-the-water-keeps.vercel.app/)** — A slow, combat-free boating journey with no timer. `Claude Fable 5.2` · 3D · by @kevin_t_ngo
- **[Oil Paint](https://patch.gg/blendi/oil-paint)** — An oil-paint-style forest walk, mostly about the scenery. `Claude Fable 5.2` · 3D · by @BlendiByl
- **[Starry Night Rider](https://starrynightrider.com/)** — Cycle through a town styled after Van Gogh's *Starry Night*; a healing adventure. `Claude Fable 5.2` · 3D · by @ebbyamir
- **[Cloverbrook Garden](https://www.youtube.com/watch?v=6Elt8eqP0ts)** — Tend a farm and visit the village as a hand-drawn gardener in a 3D world. `GPT-6.1 Sol` · 3D · by VibeGameDev · [video]
- **[Haiku Harbour](https://wavedash.com/games/haiku-harbour)** — Wander a harbour town with other players; proof a small, cheap model can build an online game. `Claude Haiku 5.5` · 3D · by VibeGameDev
- **[Tiny City](https://tiny-city.grok.me)** — An isometric city simulation: zone districts, lay roads, and grow a town with a live economy. `Grok Build` · 2.5D · by xAI
- **[Physics Playground](https://x.ai/news/grok-build-for-everyone)** — Spawn spheres, boxes, and cylinders, stack towers, and knock them over with gravity/bounce/friction sliders. `Grok Build` · 3D · by xAI
- **[Malamaxxing](https://vibegamer.io/api/play/malamaxxing)** — A hotpot-weighting budget mini-game; ranked #2 (436 visitors/30d) on VibeGamer. `AI (undisclosed)` · 2D · by jenny (@jenvy.mp4)

## Sandbox & World Building

- **Minecraft Clone** — A one-shot Minecraft-style voxel clone. `GPT-6.3 Astra` · 3D · by @Angel · [video](https://tech.ifeng.com/c/8yoY8sqHPc7)
- **Dark Fantasy RPG** — Three.js dungeon RPG with Blender-generated assets: a knight with 56 bones and a 35-bone dynamic cape, packed into 9.3 MB. `GPT-6.3 Astra` · 3D · by @TokenGremlin
- **[Ocean Storm Survival](https://x.com/TokenGremlin/status/2123973599488798865)** — Survival in a stormy sea, delivered as a single HTML file; ~155 likes. `GPT-6.2 Astra` · 3D · by @TokenGremlin · [video]
- **Train Model Simulator** — Three prompts produced a train model with a garage backdrop. `GPT-6.3 Astra` · 3D · by Matthew Berman
- **Town-Building Game** — A "Town to Star"-style builder made by calling Tripo P2.0 and Blender from Astra. `GPT-6.x Astra` · 3D · by @白头乌鸦
- **[Ship Quest](https://vibecodegames.com/games/ship-quest/)** — A 3D point-and-click comedy about a vibe coder with no power, no Wi-Fi, and a bossy pigeon; fully voiced, published on iOS/Android. `Gemini 4 Carbon` · 3D · by VibeGameDev
- **[Retro del Sol](https://wavedash.com/games/retro-del-sol)** — Deliver parcels by trike and boat across sunny islands in a shared world built from Retro Diffusion 3D models. `Claude Opus 5.5` + `GPT-6 Astra` · 3D · by VibeGameDev

## Multiplayer & Social

- **[Bramblekeep](https://wavedash.com/games/bramblekeep)** — Pick a class and raid a castle with other players online: smash the gate, then fight the boss as a team. `GPT-6.1 Terra` · 3D · by VibeGameDev
- **[Backyard Rascals](https://wavedash.com/games/backyard-rascals)** — Capture the flag against real players online, with bots filling the lobby. `Gemini 4 Argon` · 3D · by VibeGameDev
- **[NEON SCRAMBLE](https://neon-scramble.ai.studio/)** — 3D arcade runner where Pegman sprints through a night-time Shibuya generated from real OpenStreetMap data; Gemini 4 Neon's launch demo. `Gemini 4 Neon` · 3D · by @Google

## Audio & Novelty

- **[Beat Machine](https://x.ai/news/grok-build-for-everyone)** — A 16-step drum sequencer with classic/808/techno/lo-fi kits, tempo and swing controls; beatbox into the mic and turn it into a pattern. `Grok Build` · 2D · by xAI
- **Supersonic Bot** — Speak or make noise into the microphone; volume controls how high the Android mascot flies. `Gemini` · 2D · Google I/O 2026 · [play](https://io.google/2026/puzzle/play/)
- **Dino Pal** — A hidden easter egg unlocked after all five I/O games; Gemini gives your virtual dinosaur a unique personality based on how you played. `Gemini` · 2D · Google I/O 2026

## One Prompt, Many Models

The same prompt run across models makes for a fair comparison. [OneShotLM](https://oneshotlm.com/) hosts side-by-side interactive builds with runtime and cost:

| Game | Prompt | Models compared | Link |
|---|---|---|---|
| 2048 | "Build a playable 2048 game with arrow-key sliding, smooth animations, score, win/lose" | Gemini 3 Flash, Gemini 3.1 Flash-Lite, Claude Sonnet 5.5, Claude Opus 5 | [gallery](https://oneshotlm.com/r/game-2048-google-gemini-3-flash-preview) |
| Snake | "Build a playable Snake game on canvas with arrow keys, growing tail, food, score" | Gemini 3 Flash, Gemini 3.8 Flash | [gallery](https://oneshotlm.com/r/snake-game-google-gemini-3-flash-preview) |

Also see VibeGamer's same-prompt face-offs, e.g. **Cathedral of Ice** — Astra built it in 40 min / $8.20, Claude Fable 5.2 in 1h56m / $81.10 ([source](https://x.com/EnvolDev/status/2122773694783349144)).

## Browse by Model

Want everything from one model? Quick index:

- **OpenAI (Astra / GPT-6.x):** Meridian, Solar Drift, Neon Canyon Run, Cyberpunk Driving, Desert Rally, Pixel-art Jet, Thornbound, Mall Action, Saltwake, Cathedral Walk, Minecraft Clone, Dark Fantasy RPG, Ocean Storm Survival, Train Simulator, Town-Building, AoT iPad, Retro del Sol (with Claude)
- **OpenAI (GPT-6.1 Terra / Sol):** Bramblekeep, Cloverbrook Garden
- **Google (Gemini 3.x):** 2048, Snake, Gem Cascade, I/O puzzle series, wAIrdle, Tower Ascent, 4x4-1, Klondike, full Trusty Arcade
- **Google (Gemini 4 Carbon / Neon / Argon):** Ship Quest, Overwound, Backyard Rascals, NEON SCRAMBLE
- **Anthropic (Claude):** Tidebreaker, One More Take, Rooftop Rally, Pressure Wash Panic, Bouncer Toss, Haiku Harbour, What the Water Keeps, Oil Paint, Starry Night Rider, CROSSTOWN, Cayley, 2048, Retro del Sol (with Astra)
- **xAI (Grok):** Forest Driver, Tiny City, Physics Playground, Beat Machine, Roofline
- **Other / mixed:** Malamaxxing, 10-browser-games experiment

## Tools & Platforms

- **[Google AI Studio](https://aistudio.google.com/)** — Sandbox where the I/O 2026 games were prototyped; source prompts are shared for remixing.
- **[Google Antigravity](https://antigravity.google/)** — The platform used to polish the early game concepts into the final I/O releases.
- **[Grok Build](https://x.ai/news/grok-build-for-everyone)** — xAI's in-chat builder; describe a game, get a live preview, and publish to a `grok.me` link.
- **[VibeGamer](https://vibegamer.io/)** — Catalog of AI-made games with per-game model labels and a real-player popularity ranking.
- **[VibeCode Games](https://vibecodegames.com/games)** — "Which AI made which game" — 12 titles, each tagged with model, engine, and build video.
- **[Trusty AI Arcade](https://www.trustyetc.com/AI/)** — A full arcade of AI-built browser games with weekly leaderboards.
- **[IdeaToGame](https://ideatogame.com/)** — Type one sentence, get a playable HTML5 game in ~30 seconds.
- **[OneShotLM](https://oneshotlm.com/)** — One-prompt game generations with cost, runtime, and full transcripts.
- **[Wavedash](https://wavedash.com/games)** — Publisher/catalog for many of the VibeGameDev titles listed above.
- **[Pillowfort](https://labs.google/)** — Google Labs experiment (with ustwo studios and plai) to create shareable 2D/3D games by chat, sketches, or scribbles, powered by Gemini 4.
- **[Tripo](https://www.tripo3d.com/)** — AI 3D asset generation, often paired with coding models in 3D game workflows.

## Articles & Deep Dives

- [Vibe Coding Game Ranking: the 15 most-played AI-made games (2026)](https://vibegamer.io/zh/blog/best-vibe-coded-games) — real player-data ranking with models and authors *(Chinese)*.
- [GPT-6.2 Astra Games: play online, made with Astra](https://vibegamer.io/model/gpt-6-2-games) — games/demos with cost and build times.
- [Google's 5 Gemini mini-games for I/O 2026](https://www.koc.com.tw/?p=633473) — gameplay breakdown plus the Dino Pal easter egg *(Chinese)*.
- [Google teams up with Monument Valley's studio on Pillowfort](https://36kr.com/p/4097218019361792) — the game-making-as-a-game announcement *(Chinese)*.
- [10 browser games from one-line prompts with Claude](https://kongchang.com/articles/yi-ju-hua-ti-shi-ci-aibang-ni-xie-chu-10kuan-wang-ye-you-xi) — 2048, Gomoku, Tetris, Flappy Bird and more, deployed to GitHub Pages *(Chinese)*.
- [Build a browser game and train an agent to play it](https://agentusecases.ai/use-case/build-a-browser-game-and-train-an-agent-to-play-it) — Grok built Roofline, then trained a PPO agent to score 39,359.
- [AA-3D Explorer: play and compare AI-generated 3D games](https://gigxzine.net/post/aa-3d-explorer-lets-you-play-and-compare-ai-generated-3d-games-frontier-models-excel-local-models-hold-their-own) *(Chinese)*.

## Contributing

Contributions are very welcome — especially games made with models or in dimensions not yet represented here. See [CONTRIBUTING.md](CONTRIBUTING.md) for the submission rules.

In short, a good entry here is:

- A **small, casual, or puzzle** game (not a large open-world project)
- Built primarily by **any AI model** (Astra, Gemini, Claude, Grok, local models, or mixed)
- In **2D, 2.5D, or 3D**
- Playable in a browser, or at least with a public build video/post
- Listed with its **model**, **dimension**, **author**, and a **working link**

## License

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

[MIT](LICENSE) © Awesome AI Mini Games contributors
