<p align="center">
  <a href="https://stanisic.dev">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
      <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.png">
      <img alt="Stanišić — product engineer · AI, trading and media systems" src="assets/banner-dark.png" width="100%">
    </picture>
  </a>
</p>

<h3 align="center">Stanišić — Product Engineer · AI, trading &amp; media systems</h3>

<p align="center">
  TypeScript · Python · Rust · Solidity · C# · Next.js · Node.js<br>
  AI &amp; LLM agents · RAG · REST &amp; WebSocket APIs · real-time data · quant research<br>
  📍 Belgrade, Serbia
</p>

<p align="center">
  <a href="https://stanisic.dev"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-stanisic.dev-ff5a1f?style=for-the-badge&logo=googlechrome&logoColor=white"></a>
  <a href="mailto:stanisic.dev@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-stanisic.dev%40gmail.com-ea4335?style=for-the-badge&logo=gmail&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/stanisic-dev"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Stani%C5%A1i%C4%87-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white"></a>
  <a href="https://vendreel.com"><img alt="vendreel.com" src="https://img.shields.io/badge/vendreel.com-AI%20media%20studio-0ea5e9?style=for-the-badge&logo=googlechrome&logoColor=white"></a>
</p>

I build products end to end: the idea, the architecture, the code, the servers it runs on and the numbers that say whether it works.

**How I work:** I build with AI coding agents. I set the architecture, write the specs and tests, review every change and run it in production. The repos below are standalone, tested projects published in December 2026; many are extracted from systems that run inside my products.

- 🌐 **Three products in production.** [Vendreel](https://vendreel.com) is an AI media studio with 31 creation studios and voiceover in 29 languages. [BetGenius](https://betgenius.live) runs sports analytics on 150+ backend services and odds from about 60 sources, across 9 sports. OMNIX is my private voice-driven app builder and ops brain.
- 📈 **Trading and market data.** I keep live order books for Binance, Bybit and Hyperliquid correct while their sockets drop, and draw them at 10 columns a second. I've integrated Bybit, Binance, Hyperliquid and cTrader over REST and WebSocket, and every bot runs inside hard risk limits.
- 🤖 **AI agents.** I build agents that plan, write files, run checks and can be stopped at any moment. Behind them are multi-provider routing with budgets and circuit breakers, tool use with a server-side policy for anything that touches money, and realtime voice.
- 🛠️ **Infrastructure that heals itself.** I run 3 Linux servers behind nginx, systemd and Cloudflare, with automatic failover to a warm standby. An operator detects a fault, fixes it, verifies the fix and writes the postmortem.
- 🔬 **Honest research.** I choose only on past data, lock the plan before the holdout and count every variant tried. In [quant-lab](https://github.com/stanisic-dev/quant-lab), an SMA rule picked on 2024 with Sharpe 2.82 scores −0.34 on 2025, and the report says so.

## 🛠️ Toolbox

<p align="center">
  <img alt="Languages" src="https://skillicons.dev/icons?i=ts,js,python,rust,solidity,cs,dotnet,git&perline=8"><br>
  <img alt="Frameworks" src="https://skillicons.dev/icons?i=react,nextjs,nodejs,vite,tailwind,threejs,fastapi&perline=8"><br>
  <img alt="Data and infrastructure" src="https://skillicons.dev/icons?i=postgres,sqlite,redis,docker,linux,nginx,cloudflare,githubactions&perline=8">
</p>

<p align="center"><sub><b>Also:</b> LLM agents &amp; tool use · RAG &amp; embeddings · prompt evals · REST · GraphQL · WebSockets · Foundry · Prisma · MediaPipe · PyO3 · Playwright</sub></p>

## ⭐ Featured work

<table>
<tr>
<td width="46%"><a href="https://github.com/stanisic-dev/market-terminal"><img alt="market-terminal" src="https://raw.githubusercontent.com/stanisic-dev/market-terminal/main/docs/media/terminal-dark-1440.png"></a></td>
<td>

### [market-terminal](https://github.com/stanisic-dev/market-terminal)

A browser-only market microstructure terminal on live public data. It keeps three order books (Binance, Bybit, Hyperliquid) in a Web Worker and paints a Bookmap-style heatmap one column every 100 ms. Footprint, CVD, DOM and liquidations sit alongside. It has 112 unit tests at about 98 % line coverage, plus 13 Playwright e2e tests.

`TypeScript` `Web Workers` `WebSocket` `Canvas` `Vite` `Playwright`

**[▶ Live demo](https://stanisic-dev.github.io/market-terminal/)**

</td>
</tr>
<tr>
<td width="46%"><a href="https://github.com/stanisic-dev/app-forge"><img alt="app-forge" src="https://raw.githubusercontent.com/stanisic-dev/app-forge/main/docs/media/workspace-dark.png"></a></td>
<td>

### [app-forge](https://github.com/stanisic-dev/app-forge)

Describe an app by voice or text and an agent plans it, writes the files, runs checks and shows a sandboxed live preview. You can press Stop at any step and give it a new instruction. The demo replays a real session, or you can run it with your own key. It has 88 unit tests at about 98 % line coverage, plus 8 e2e tests.

`TypeScript` `LLM agents` `CodeMirror 6` `Vite` `Playwright`

**[▶ Live demo](https://stanisic-dev.github.io/app-forge/)**

</td>
</tr>
<tr>
<td width="46%"><a href="https://github.com/stanisic-dev/self-healing-lab"><img alt="self-healing-lab" src="https://raw.githubusercontent.com/stanisic-dev/self-healing-lab/main/docs/media/replay.png"></a></td>
<td>

### [self-healing-lab](https://github.com/stanisic-dev/self-healing-lab)

A runnable SRE lab. A chaos service breaks a small shop (API, worker, Postgres, Redis) on purpose. An operator notices, fixes it, checks that the fix held and writes the postmortem. The replay shows eight faults healed with nobody touching it. 94 unit tests run behind an 85 % coverage gate.

`Python` `FastAPI` `Docker` `Prometheus` `Grafana`

**[▶ Live demo](https://stanisic-dev.github.io/self-healing-lab/)**

</td>
</tr>
<tr>
<td width="46%"><a href="https://github.com/stanisic-dev/hookdrill"><img alt="hookdrill" src="https://raw.githubusercontent.com/stanisic-dev/hookdrill/main/docs/img/live.png"></a></td>
<td>

### [hookdrill](https://github.com/stanisic-dev/hookdrill)

A self-hosted webhook gateway, and a tester for your receiver. It stores every webhook in Postgres before it answers, then forwards it until it gets through. A load test sent 1,091,705 webhooks at about 454 per second on a busy shared machine: none was lost, compared id by id. Eleven failure drills kill workers, stop Redis and slow down the database on purpose. It has 316 tests, a Helm chart and an MCP server. One command starts it; the Helm chart is tested on a local Kubernetes cluster.

**[Live demo](https://hookdrill.vendreel.com)**: break something and watch it recover.

`Python` `FastAPI` `Postgres` `Redis` `Kafka protocol` `Kubernetes` `React`

</td>
</tr>
<tr>
<td width="46%"><a href="https://github.com/stanisic-dev/quant-lab"><img alt="quant-lab" src="https://raw.githubusercontent.com/stanisic-dev/quant-lab/main/docs/media/overfit-dark.png"></a></td>
<td>

### [quant-lab](https://github.com/stanisic-dev/quant-lab)

A backtesting lab built to show when a result is **not** real. The Rust event engine runs about 10.5 M events/s, 35× the pure-Python reference. Around it are walk-forward selection, a SHA-256 pre-registration lock, Benjamini–Hochberg and the deflated Sharpe ratio. Golden tests require Rust and Python to produce identical fills.

`Rust` `Python` `PyO3` `pytest` `hypothesis`

**[▶ Live demo](https://stanisic-dev.github.io/quant-lab/)**

</td>
</tr>
<tr>
<td width="46%"><a href="https://github.com/stanisic-dev/chain-indexer"><img alt="chain-indexer" src="https://raw.githubusercontent.com/stanisic-dev/chain-indexer/main/docs/media/token-dark.png"></a></td>
<td>

### [chain-indexer](https://github.com/stanisic-dev/chain-indexer)

A reorg-safe EVM indexer with a REST + GraphQL API and a token dashboard on real Base data. Reorg rollback is proven by property tests against SQLite, Postgres and a real `anvil` node. It ships with the Solidity suite it was built to watch, at 100 % line and branch coverage.

`Solidity` `Foundry` `TypeScript` `GraphQL` `Postgres`

**[▶ Live demo](https://stanisic-dev.github.io/chain-indexer/)**

</td>
</tr>
<tr>
<td width="46%"><a href="https://github.com/stanisic-dev/creative-forge"><img alt="creative-forge" src="https://raw.githubusercontent.com/stanisic-dev/creative-forge/main/docs/media/workspace-dark.png"></a></td>
<td>

### [creative-forge](https://github.com/stanisic-dev/creative-forge)

A brand-kit creative generator from the Vendreel side of my work, co-built with [Stefan Ristić](https://github.com/esardev). Data-driven templates render Instagram carousels, IAB banners, thumbnails and short animated clips from one deterministic renderer that gives the same pixels in the browser and on the server. A CSV turns into dozens of on-brand creatives, and an AI media pipeline handles background removal and upscaling with provider fallback and per-user cost caps.

`TypeScript` `Canvas` `Vite` `Node.js` `ffmpeg` `fal.ai`

**[▶ Live demo](https://stanisic-dev.github.io/creative-forge/)**

</td>
</tr>
<tr>
<td width="46%"><a href="https://github.com/stanisic-dev/space-planner"><img alt="space-planner" src="https://raw.githubusercontent.com/stanisic-dev/space-planner/main/docs/media/screenshot-3d.png"></a></td>
<td>

### [space-planner](https://github.com/stanisic-dev/space-planner)

A to-scale 3D room planner from the Vendreel side of my work. You draw a floor plan in real metres with snapping and typed lengths, add doors and windows, drag in parametric furniture that warns about overlaps and blocked door swings, then orbit or walk through it in Three.js under day, evening or night light. Plans travel as a share link packed into the URL, and a turntable video renders in the browser.

`TypeScript` `Three.js` `WebGL` `Vite` `Playwright`

**[▶ Live demo](https://stanisic-dev.github.io/space-planner/)**

</td>
</tr>
<tr>
<td width="46%"><a href="https://github.com/stanisic-dev/ritmo"><img alt="ritmo" src="https://raw.githubusercontent.com/stanisic-dev/ritmo/main/docs/media/screenshot.png"></a></td>
<td>

### [ritmo](https://github.com/stanisic-dev/ritmo)

A music discovery app from the Vendreel side of my work, co-built with [Stefan Ristić](https://github.com/esardev). It reads only official public APIs (Deezer and iTunes): charts by genre, new releases, search, artist and album pages and 30-second previews, with favourites kept in the browser. It ships as an installable PWA in six languages and five themes, and a CI check fails the build if any downloading or private-API code ever appears.

`JavaScript` `PWA` `Deezer API` `Vitest`

**[▶ Live demo](https://stanisic-dev.github.io/ritmo/)**

</td>
</tr>
<tr>
<td width="46%"><a href="https://github.com/stanisic-dev/anatomy-3d"><img alt="anatomy-3d" src="https://raw.githubusercontent.com/stanisic-dev/anatomy-3d/main/docs/media/screenshot.png"></a></td>
<td>

### [anatomy-3d](https://github.com/stanisic-dev/anatomy-3d)

An interactive 3D atlas of the whole human body from the Vendreel side of my work. 4,711 structures from the Z-Anatomy models, each named in Latin (Terminologia Anatomica), English and Serbian, with CT/MR-style slices that name the vertebra level, joints, muscle compartments with origin and insertion, measuring and a quiz. It is a static site with an offline Blender pipeline that rebuilds the models and the data.

`JavaScript` `Three.js` `WebGL` `Blender` `Vitest`

**[▶ Live demo](https://stanisic-dev.github.io/anatomy-3d/)**

</td>
</tr>
</table>

## 📦 Open-source libraries

Small, tested libraries. All but one run as a live demo in the browser.

| Project | What it is | Stack | Demo |
|---|---|---|---|
| [orderflow-footprint](https://github.com/stanisic-dev/orderflow-footprint) | Footprint candles, imbalances, CVD, volume profile and a DOM ladder from raw trades | `TypeScript` `Canvas` | [▶ demo](https://stanisic-dev.github.io/orderflow-footprint/) |
| [hyperliquid-read](https://github.com/stanisic-dev/hyperliquid-read) | Read-only Hyperliquid client: markets, books, fills, WebSockets with reconnect | `TypeScript` `WebSocket` | [▶ demo](https://stanisic-dev.github.io/hyperliquid-read/) |
| [segment-map](https://github.com/stanisic-dev/segment-map) | Judge a signal by its segments: cluster bootstrap, BH, min-n gates, walk-forward | `Python` | [▶ demo](https://stanisic-dev.github.io/segment-map/) |
| [fair-odds](https://github.com/stanisic-dev/fair-odds) | Remove the bookmaker margin (Shin, power), find value, size stakes with Kelly | `TypeScript` | [▶ demo](https://stanisic-dev.github.io/fair-odds/) |
| [market-calibration](https://github.com/stanisic-dev/market-calibration) | Can a football model beat the closing market? Walk-forward on four seasons | `Python` `SciPy` | [results](https://github.com/stanisic-dev/market-calibration#results) |
| [form-engine](https://github.com/stanisic-dev/form-engine) | League tables, a form score and a self-learning segment filter, walk-forward | `Python` | [▶ demo](https://stanisic-dev.github.io/form-engine/) |
| [bet-settler](https://github.com/stanisic-dev/bet-settler) | Settle every football market from the final score, quarter lines included (334 tests) | `TypeScript` | [▶ demo](https://stanisic-dev.github.io/bet-settler/) |
| [llm-router](https://github.com/stanisic-dev/llm-router) | Route LLM calls by cost, quality and health: breakers, budgets, retries | `TypeScript` | [▶ demo](https://stanisic-dev.github.io/llm-router/) |
| [karaoke-captions](https://github.com/stanisic-dev/karaoke-captions) | Word-by-word captions from ElevenLabs or Whisper timings: SRT, VTT, ASS, canvas | `TypeScript` | [▶ demo](https://stanisic-dev.github.io/karaoke-captions/) |
| [scroll-scrub-hero](https://github.com/stanisic-dev/scroll-scrub-hero) | Scroll-scrubbed canvas hero with coarse-to-fine preloading, zero dependencies | `JavaScript` | [▶ demo](https://stanisic-dev.github.io/scroll-scrub-hero/) |
| [hand-gestures](https://github.com/stanisic-dev/hand-gestures) | Pinch, pinch-zoom, snap and clap from MediaPipe hand landmarks | `TypeScript` `MediaPipe` | [▶ demo](https://stanisic-dev.github.io/hand-gestures/) |
| [service-sentinel](https://github.com/stanisic-dev/service-sentinel) | A service watchdog: checks, state machine, smart alerts, guarded restarts | `Python` `systemd` | [▶ demo](https://stanisic-dev.github.io/service-sentinel/) |

## 🖥️ Desktop apps

| App | What it is | Stack | Download |
|---|---|---|---|
| [trade-journal-desktop](https://github.com/stanisic-dev/trade-journal-desktop) | A Windows trade journal. It reads Binance, Bybit or OKX history and splits results by symbol, hour, tag and side, all in one local SQLite file. | `C#` `.NET 9` `WPF` | [.exe / installer](https://github.com/stanisic-dev/trade-journal-desktop/releases/latest) |
| [market-terminal-desktop](https://github.com/stanisic-dev/market-terminal-desktop) | market-terminal in its own window, with a tray icon, auto-reconnect and an always-on-top price ticker | `Rust` `Tauri 2` | [.exe · .msi · AppImage · .dmg](https://github.com/stanisic-dev/market-terminal-desktop/releases/latest) |
| [media-batch](https://github.com/stanisic-dev/media-batch) | A folder of photos and clips in, ready-to-post files out: resized, converted, watermarked, with metadata stripped | `Python` `PySide6` `FFmpeg` | [.exe](https://github.com/stanisic-dev/media-batch/releases/latest) |

## 🌐 Products in production (live)

The product code is private. These are the live products.

| Product | What it is |
|---|---|
| [**vendreel.com**](https://vendreel.com) | An AI media studio: video ads, voiceover in 29 languages, 3D models, websites and interactive lessons |
| [**betgenius.live**](https://betgenius.live) | Sports analytics: self-learning pick algorithms, with every pick measured against the closing line |

---

<p align="center">
  <img alt="" src="assets/mark.svg" width="36" height="36"><br>
  <b>How I work:</b> small steps, tests before claims, measure on data the model never saw, and ship with a rollback.<br>
  <sub>Stanišić · Belgrade · <a href="mailto:stanisic.dev@gmail.com">stanisic.dev@gmail.com</a> · <a href="https://stanisic.dev">stanisic.dev</a></sub>
</p>
