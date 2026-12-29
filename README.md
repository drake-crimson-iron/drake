# Drake 7.0 — Battle Intelligence & Crimson Dominion

[![Antivirus & Integrity Scan](https://github.com/drake-crimson-iron/drake/actions/workflows/antivirus-scan.yml/badge.svg)](https://github.com/drake-crimson-iron/drake/actions/workflows/antivirus-scan.yml)

**100% Offline Call of Dragons Companion, Battle Intelligence & Digital Twin Simulator, T5 Route Planner, Research Forecaster & Legion Optimizer** for **Windows 10/11** and **Android 8+** — full PC & Mobile parity, 6 languages (English default), zero API keys, zero accounts, zero telemetry.

## Official Introduction Video

[![Watch Drake Official Introduction Video (0:52 · 1080p HD)](screenshots/drake-intro-video-poster.png)](https://github.com/drake-crimson-iron/drake/releases/download/v7.0/Drake-Introduction-1080p.mp4)

> **52-second walkthrough (`1080p HD`, English voiceover & captions):** Legion Builder (`98/100` Synergy · `2,856` compared) · `59/59` Talent Studio & Optimizer · War Pet Builder (`S+ 97%` · `Auto-Build Top 8`) · `5/5` Zero-Overlap Formations (`451` score) · Dual-Queue `Q1/Q2` T5 Route (`542` steps) — **[Watch / Download Full 1080p MP4](https://github.com/drake-crimson-iron/drake/releases/download/v7.0/Drake-Introduction-1080p.mp4)**

---

## Visual Feature Showcase

### Command Center Overview
Instant account power & T4/T5 unit snapshot, active legion lineup (`Velyn + Liliya`), and one-click jumps to Heroes, Artifacts, War Pets, Research, Military Analysis, and T5 Route Planner.

![Drake 7.0 — Command Center](screenshots/home-command-center.png)

### Battle Intelligence & Digital Twin Counterfactual Simulator
Scan battle report recordings or screenshots **100% offline** (Windows OCR / Android ML Kit) or enter reports manually, track weighted **enemy / own Severely Wounded** exchange ratios and injury rate differential, and run the **Digital Twin** simulator to compare every single upgrade swap (Role Swap, Hero, Artifact, War Pet) against your exact formation, collection, and research.

![Battle Intelligence & Digital Twin Simulator](screenshots/battle-intelligence.png)

### T5 Route Planner (`CAV → INF`) & 18-Building DAG Scheduler
Plan your exact path to T5 Cavalry and Infantry across **dual research queues (`Q1 / Q2`)**, **1–2 builders**, all **18 Call of Dragons building dependency tables**, speedup pools (`Research / Build / Universal`), and **Treaties / Sentinel Arrows / Master Blueprints** shortfall tracking — then jump into the live animated T5 tree in one click.

![T5 Route Planner — Dual Research Queues & Building DAG](screenshots/t5-route-planner.png)

### Live Dual-Queue `Q1 / Q2` Research Academy Tree (102 Techs)
Drag-to-pan across both Military and Economy trees (`TreePan`) with zero-rebuild branch switching (`BranchView`), glowing `Q1` / `Q2` paths, rotating astrolabe & curl currents, animated **Fire5** vortices around active research heads, one-click step completion, and **100% Offline Video/Screenshot OCR**.

![Live Dual-Queue T5 Research Academy Tree](screenshots/research-academy.png)

### Legion Builder & Universal Right-Click Action Palette
Instant synergy scoring (`0–100`), troop/artifact/pet pairings with full **Flying unit/hero/pet rules**, **Crimson Foil HLSL shader** highlights, and right-click floating **Crimson Glass Action Palettes** on every Hero, Artifact, War Pet, and Research Tech across the app.

![Legion Builder & Floating Hero Action Palette](screenshots/legion-builder-palette.png)

### Unified Hero Studio — Interactive 4-Branch Talent Tree
Persistent Crimson Glass studio bar (`Skills [1]` · `Talents [2]` · `Builds [3]`) with live badges, unified `Current build / My plan` toggle, smooth pan/zoom, and instant keyboard shortcuts.

![Interactive 4-Branch Hero Talent Tree Studio](screenshots/hero-talent-studio.png)

### Suggested Builds & Exact Dynamic-Programming Talent Optimizer
Compare curated CoD Wiki / GuildMeta builds against an **Exact DP Talent Optimizer** tailored to your real legion, role, troop tier, and level cap — covering **all 73 heroes** on both PC and Android with one-click plan loading.

![Suggested Builds & Exact DP Talent Optimizer](screenshots/builds-optimizer.png)

### 5-Legion Conflict-Free Formation Optimizer
Automatically builds 3 to 5 optimal marches with **zero repeated heroes, artifacts, or war pets**, live troop-reserve tracking, and direct links to open any march in the configurator.

![5-Legion Conflict-Free Formation Optimizer](screenshots/five-legions.png)

### War Pet Combat Builder & 135 Official Offline Skill Icons
Roll-quality evaluation (`S+` to `D`), 8-slot skill simulator (`0★–3★`) with **135 offline official in-game War Pet skill icons** across slots, dropdowns, and combat breakdowns, one-click **Auto-Build Top 8**, live Damage Factor / Healing / Rage modeling, and shareable build strings.

![War Pet Combat Builder & Optimizer](screenshots/war-pet-builder.png)

---

## What's New in Drake 7.0 (PC & Android)
- **Battle Intelligence & Digital Twin (PC & Android):** Offline Video/Screenshot OCR + manual battle report archive, weighted enemy/own Severely Wounded exchange ratios, Survivability vs Attack diagnostics, and one-change-at-a-time **Digital Twin** counterfactual swap simulation (`ATK`, `HP`, `DEF`, `MDEF`, `Survivability`, `DRAKE` rating, and `Combat Index` deltas).
- **Flying Unit, Hero, Artifact & War Pet Restrictions (PC & Android):** Updated `catalog.json` / `pets.json` and optimizer validation enforcing Flying unit compatibility across single-legion, 5-legion, Research Impact, and Digital Twin simulations.
- **Reactive Window Lighting & GPU-Baked Research Effects (PC):** Window-wide spectral hover tracer, Crimson Foil shader glint, hover halo dial, click confirmation ripple, rotating research masthead signet with odometer progress, and pre-baked GPU bitmap curl currents for smooth high-FPS rendering.
- **Full T5 Route Planner, Live Q1/Q2 Tree, 135 Offline Pet Skill Icons & Exact DP Talent Optimizer:** Complete PC & Android parity (`7/7` automated Android JUnit audit suites passing, `0` system/network permissions).

---

## Download (Latest Release v7.0 — Drake 7.0)

- **Windows 10/11 (ReadyToRun + Graphical Setup Wizard):** Download **`Drake-7.0-Setup.zip`** from [**Releases**](https://github.com/drake-crimson-iron/drake/releases/latest), extract it, and double-click **`Install-Drake.cmd`** (no admin rights or .NET install required; portable `App\Drake.exe` mode also included).
- **Android 8+ (Mobile Companion v7.0):** Download **`Drake-7.0.apk`** from [**Releases**](https://github.com/drake-crimson-iron/drake/releases/latest) and install directly on your device (**zero system or network permissions**, clean update over `6.x`).

---

## Security & Antivirus Verification

Every release binary is automatically scanned on clean GitHub Actions runners by **Microsoft Windows Defender** and **ClamAV**, with automated **SHA-256** verification (click the green badge at the top of this page to inspect the public scan logs).

| File | Platform | Size | SHA-256 Checksum |
| --- | --- | --- | --- |
| `Drake-7.0-Setup.zip` | Windows 10/11 (ReadyToRun + Setup Wizard) | 175.6 MB | `f9da7096bd28461cc69df2695d658c6af1cffb95aca4f7afb38f86f69c7765e3` |
| `Drake-7.0.apk` | Android 8+ (Full 7.0 Parity, 0 permissions) | 73.3 MB | `fc4816cd97b99af390e6aab82e9fb687ea11e7c8acd779056d4ca5f6e5138f3f` |
