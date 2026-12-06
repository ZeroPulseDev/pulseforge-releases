<div align="center">

<img src="assets/logo.png" alt="PulseForge logo" width="110" />

# PulseForge

**A team of AI agents that builds your Roblox game in Roblox Studio while you direct.**

[![Latest Release](https://img.shields.io/github/v/release/ZeroPulseDev/pulseforge-releases?style=for-the-badge&label=Latest%20Release&color=8B5CF6)](https://github.com/ZeroPulseDev/pulseforge-releases/releases/latest)
[![Total Downloads](https://img.shields.io/github/downloads/ZeroPulseDev/pulseforge-releases/total?style=for-the-badge&label=Downloads&color=EC4899)](https://github.com/ZeroPulseDev/pulseforge-releases/releases)
[![Platforms](https://img.shields.io/badge/Platforms-macOS%20%7C%20Windows-111827?style=for-the-badge&logo=electron&logoColor=white)](#download)
[![Website](https://img.shields.io/badge/Website-pulseforge--ivory.vercel.app-6366F1?style=for-the-badge)](https://pulseforge-ivory.vercel.app)

**[Download Latest](https://github.com/ZeroPulseDev/pulseforge-releases/releases/latest)** &nbsp;·&nbsp;
**[Pricing](https://pulseforge-ivory.vercel.app/#pricing)** &nbsp;·&nbsp;
**[Account](https://pulseforge-ivory.vercel.app/account)** &nbsp;·&nbsp;
**[Report a Bug](https://github.com/ZeroPulseDev/pulseforge-releases/issues/new)**

<br />

<img src="./assets/demo.gif" alt="PulseForge demo: Home, Lead, Team, the Asset Vault and Packs & Sync" width="100%" />

</div>

## What's New in 0.1.6

**[Download PulseForge 0.1.6](https://github.com/ZeroPulseDev/pulseforge-releases/releases/tag/v0.1.6)** · Already installed? PulseForge offers the update by itself.

- **Settings is always visible.** **Settings** now sits in its own row right above **Usage Guard**,
  in both the full sidebar and the slim icon rail. On smaller screens the menu list scrolls, its edges
  fade out gently, and nothing at the top gets cut off.
- **Clear message when Codex is missing.** Home, Settings and the docs now all say the same thing:
  agents set to Codex wait until Codex is installed, and never quietly switch to Claude.
- **Find any effect fast.** **Create → VFX** has a search bar that stays at the top as you scroll.
  It has one row of element filters (Inferno, Glacier, Thunder and more) and a type dropdown, and
  it covers all 408 ready-made effects.
- **Winter Frost on the Lead tab.** The Lead tab's message box now gets the same frosted look and
  falling snow as Home's. A new install turns Winter Frost on by itself every day from Dec 1 to
  Dec 31.

See the [full release notes](https://github.com/ZeroPulseDev/pulseforge-releases/releases/tag/v0.1.6).

## What's New in 0.1.5

**[Download PulseForge 0.1.5](https://github.com/ZeroPulseDev/pulseforge-releases/releases/tag/v0.1.5)** · Already installed? PulseForge offers the update by itself.

- **Snapshots and 1-click rollback.** PulseForge saves a `.rbxl` snapshot of your place before every
  agent run. If you don't like a change, press **Restore Snapshot** on Review to put the place back.
- **Smarter playtests.** Each failed playtest is labeled either a **Game Bug** or a **Harness Flake**,
  using fixed rules, so you know which failures need your attention. A new layout probe checks your UI
  on a landscape `852×393` phone screen for clipped panels and overlapping buttons.
- **Bridge 2.5.0 live write lock.** When you select, click or drag in Roblox Studio, agents pause
  their edits until you're done. They never fight your cursor.
- **Clearer, cheaper, easier to steer.**
  - The UI has higher contrast and meets WCAG contrast guidelines.
  - **Usage Guard** shows how much of each plan you've used. **Save Cloud Usage** mode runs one agent
    at a time and cuts down on retries.
  - On the Team tab, you can switch every agent's engine at once.
  - When a plan is almost used up, one click moves waiting work to another engine.
- **A fresh look.** The frosted-glass sidebar now collapses (`Ctrl+B` / `⌘B`). In December you can
  turn on the **Winter Frost** theme with `❄`. It uses 0% GPU while PulseForge isn't the focused
  window.

See the [full release notes](https://github.com/ZeroPulseDev/pulseforge-releases/releases/tag/v0.1.5).

## What's New in 0.1.4

**[Download PulseForge 0.1.4](https://github.com/ZeroPulseDev/pulseforge-releases/releases/tag/v0.1.4)** · Already installed? PulseForge offers the update by itself.

- **Roblox Studio, found and launched for you.** PulseForge finds Roblox Studio on its own on
  Windows and macOS, opens your game in a Studio lane as soon as an agent needs one, and lanes start
  by themselves when you create a game. No path to paste, no lane to start by hand.
- **Self-healing lanes.** Studio is looked up fresh before every launch, so a Roblox update that
  moves it never breaks your lanes, and the Bridge plugin is installed or updated before every lane
  starts. If an install is broken, Settings → Integrations says what's wrong and offers a one-click
  repair.
- **Native Codex routing.** Switch any agent between Claude and Codex on the Team tab and its
  queued tasks follow. An agent set to Codex runs on Codex (natively on Windows) and never quietly
  falls back to Claude, so it can't use up your Claude plan. If Codex isn't ready, the task says why
  and how to fix it. Codex usage shows on its own meter.
- **Windows title bar fix.** The header no longer runs under the window's minimize, maximize and
  close buttons.
- **1-click Genre Starters.** New Game has Racing, Martial Arts / Fighting and Stealth / Heist
  genres, plus four ready-to-go starters: Street Racing (Midnight Touge), Martial Arts PvP, Stealth
  Heist and Stylized Fantasy. Community gets the genre and pitch; Pro Vault adds the matching
  Visual Set.
- **In-place FBX updates.** Re-uploading an `.fbx` model through Open Cloud updates the existing
  Roblox asset and keeps its asset ID, instead of piling up a new asset for every revision.
  Your Open Cloud key never reaches the agents or the logs.
- **Hard Visual QA gate.** Visual work only reaches Review after it's checked in PC and iPhone 15/16
  screenshots for clipping, silhouette contrast, lighting readability and HUD overlap with the
  thumbstick and jump button. PulseForge makes one automatic fix-and-recheck pass; anything still
  failing is flagged for you in Review.

See the [full release notes](https://github.com/ZeroPulseDev/pulseforge-releases/releases/tag/v0.1.4).

## Download

Get the installer for your computer from the [latest release](https://github.com/ZeroPulseDev/pulseforge-releases/releases/latest).

| Platform | File | |
|---|---|---|
| **macOS (Apple Silicon)** · M1 and newer | `PulseForge-<version>-arm64.dmg` | [Download](https://github.com/ZeroPulseDev/pulseforge-releases/releases/latest) |
| **macOS (Intel)** | `PulseForge-<version>-x64.dmg` | [Download](https://github.com/ZeroPulseDev/pulseforge-releases/releases/latest) |
| **Windows** · 64-bit | `PulseForge-Setup-<version>.exe` | [Download](https://github.com/ZeroPulseDev/pulseforge-releases/releases/latest) |

PulseForge checks for new versions by itself. Windows updates in place; on a Mac, the app tells you
when a new version is out and opens its download.

## What PulseForge Does

- **You direct, the team builds.** Tell the Lead what you want: a feature, a fix or a whole game
  loop. It plans the work and hands it to specialist agents: Builder, Frame, Scenic, Playtest,
  Balance, VFX, Fable and Splash.
- **Works right in Roblox Studio.** Through the Bridge plugin, agents edit, playtest and take
  screenshots of your game, each in its own Studio lane, so their work doesn't collide.
- **You stay in control.** Every change lands in Review with its branch, screenshots and summary.
  Approve it, ask for changes or reject it.
- **A built-in Asset Vault.** 4,000+ Roblox-ready models, rigs, VFX, sounds and UI kits, indexed
  so agents can find and use them. Community includes the free Starter Vault (~200 assets) and
  your own imports; Pro, Founder Pass and Studio unlock the full Pro Vault.
- **Your plan, your machine.** Agents run on your own Claude Code (or Codex) sign-in. Your games
  and data stay on your computer, and everything local keeps working offline.

## Quick Start

1. **Download** the installer for your computer from the table above.
2. **Install it.**
   - **macOS:** open the `.dmg` and drag PulseForge into Applications. The app isn't code-signed
     yet, so the first time, open it, then go to **System Settings → Privacy & Security** and click
     **Open Anyway**.
   - **Windows:** run the installer. If SmartScreen appears, click **More info → Run anyway**.
3. **Open PulseForge.** The setup guide checks your agent CLI, installs the Roblox Studio Bridge
   plugin in one click, and adds your first game: a new one, or a Rojo project you already have.
4. **Ask the Lead** for what you want made, then follow the work on Home and approve it in Review.
5. **Optional:** sign in from **Settings → Account & License** to unlock your plan. Without a
   license PulseForge runs as Community: free, with up to 2 games, 1 Studio lane and the Starter
   Vault (sign in with a free account, then sync it in **Library → Packs & Sync**).

## Requirements

- **macOS 13 Ventura or later** (Apple Silicon or Intel), or **Windows 10 / 11 (64-bit)**
- **[Roblox Studio](https://create.roblox.com/)**
- **[Claude Code](https://docs.claude.com/en/docs/claude-code/setup)** signed in with your own
  plan. The [Codex CLI](https://github.com/openai/codex) is optional: switch any agent to it on the
  Team tab. An agent set to Codex waits for Codex rather than running on Claude.
- **[Git](https://git-scm.com/)**, for the agents' branches and merges
- *Optional:* [Rojo 7](https://rojo.space/) for live sync into Studio lanes,
  [Ollama](https://ollama.com/) for free local asset tagging, and [ffmpeg](https://ffmpeg.org/)
  for promo videos

## About this repository

This repo holds PulseForge's installers and update feeds; there's no source code here. Found a
problem? [Open an issue](https://github.com/ZeroPulseDev/pulseforge-releases/issues/new).

---

<div align="center">

© 2026 PulseForge · Not affiliated with Roblox Corporation.

</div>
