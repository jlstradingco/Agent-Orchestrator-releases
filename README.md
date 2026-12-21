# Omniscio

**Omniscio is an AI coding agent orchestrator: a desktop app for running and managing multiple AI coding agents in parallel.**

![Omniscio — run many AI coding agents in one desktop app](https://omniscio.com/og-image.png)

Omniscio runs Claude Code, Codex, OpenCode, Devin, Pi and Hermes side by side on your own computer and shows every session in one window. Sessions that need you sort to the top, so you answer them and move on.

**Download:** [latest release](https://github.com/jlstradingco/Agent-Orchestrator-releases/releases/latest) ·
**Website:** [omniscio.com](https://omniscio.com) ·
**Docs:** [docs.omniscio.com](https://docs.omniscio.com) ·
**What Omniscio is, stated plainly:** [omniscio.com/about/facts](https://omniscio.com/about/facts) ·
**Pricing:** [omniscio.com/pricing](https://omniscio.com/pricing)

---

## What Omniscio is

Omniscio spawns, monitors and manages many AI coding agent sessions at once. Each session runs as a managed child process, and the app shows the live state of every one of them in one place. It runs locally on your own machine, over your own files — it is not a hosted cloud IDE.

The agents are ones you set up and pay for. Omniscio drives them and keeps them in order. Agents run on your own AI account (for example Claude or OpenAI Codex), and that usage is billed by your provider.

## Which agents it runs

Omniscio's stated support line is: **any model, any harness — Claude Code, Codex, OpenCode, Devin, Pi and Hermes all supported.** Each harness you want is switched on in Settings.

Beyond those, any coding agent that speaks the **Agent Client Protocol (ACP)** can be added — picked from the official ACP registry or a program already on your computer — and run like a built-in engine.

## Platforms and install

Download the file for your system from the [latest release](https://github.com/jlstradingco/Agent-Orchestrator-releases/releases/latest). Setup installs git and Claude Code for you, and you switch on Codex or any other supported agent in Settings; the first run takes about ten minutes.

| Platform | Download |
| --- | --- |
| **Windows** | [`Omniscio-Setup-0.1.140.exe`](https://github.com/jlstradingco/Agent-Orchestrator-releases/releases/download/v0.1.140/Omniscio-Setup-0.1.140.exe) — installer |
| **macOS (Apple silicon)** | [`Omniscio-0.1.140-arm64.dmg`](https://github.com/jlstradingco/Agent-Orchestrator-releases/releases/download/v0.1.140/Omniscio-0.1.140-arm64.dmg) |
| **macOS (Intel)** | [`Omniscio-0.1.140.dmg`](https://github.com/jlstradingco/Agent-Orchestrator-releases/releases/download/v0.1.140/Omniscio-0.1.140.dmg) |
| **Linux** | [`Omniscio-0.1.140.AppImage`](https://github.com/jlstradingco/Agent-Orchestrator-releases/releases/download/v0.1.140/Omniscio-0.1.140.AppImage) |

**Before you install:**

- **Windows** shows a Microsoft SmartScreen "Windows protected your PC" warning. The build is code-signed as JLS Publishing LLC; choose **More info → Run anyway**.
- **macOS** may need **System Settings → Privacy & Security → Open Anyway** on first launch.
- **Linux** needs FUSE 2 (`sudo apt install libfuse2`, or `sudo dnf install fuse-libs` on Fedora).
- **Agents run on your own AI account** (for example Claude or OpenAI Codex), usually a paid plan or an API key with credit. That usage is billed by your provider, not by Omniscio.

**Package-manager installs (winget, Homebrew, Scoop, Flathub/AUR) are coming soon.** Until then, download from the releases page above.

## Free plan and Pro

- **Free — $0.** The whole app on your own machine, covering 8 projects, 100 tasks, 10 automation recipes switched on and the rest of the free allowances.
- **Pro — $20/month or $192/year.** The same app with the holding limits lifted (unlimited projects, tasks, recipes and so on) and larger monthly allowances.

Neither plan includes AI usage — sessions run on your own account or key. [Full plan details](https://omniscio.com/pricing)

## Features

- **Concurrent sessions.** Run many agent sessions in parallel across your projects, each one managed by the app.
- **Attention-first inbox.** Sessions that need you surface to an inbox, so you respond and move on.
- **Git diff viewer.** Uncommitted changes shown against the original, with an on-demand plain-English summary of what a diff does.
- **Session cost.** Per-session cost, tokens and turns are tracked and shown as you work, with an optional hard cap that stops a session when its cost crosses a limit.

The [features page](https://omniscio.com/features) is the full list.

## Screenshots

<!-- Replace each placeholder below with a real screenshot exported from the app, then delete this comment.
     There are no public screenshots on omniscio.com today, so these slots are intentionally empty rather than wrong. -->

<!-- ![Omniscio showing many agent sessions at once](https://raw.githubusercontent.com/jlstradingco/Agent-Orchestrator-releases/main/docs/screenshots/sessions.png) -->
<!-- ![The attention-first inbox, with sessions that need you sorted first](https://raw.githubusercontent.com/jlstradingco/Agent-Orchestrator-releases/main/docs/screenshots/inbox.png) -->
<!-- ![The git diff viewer with a plain-English summary](https://raw.githubusercontent.com/jlstradingco/Agent-Orchestrator-releases/main/docs/screenshots/diff.png) -->

## How it compares

Omniscio publishes its own comparisons — where each tool installs, how sessions are isolated, what each costs, read from each vendor's own pages: **[alternatives](https://omniscio.com/alternatives)** and **[side-by-side comparisons](https://omniscio.com/compare)**. They are written and published by us, so read them as our view, not a neutral ranking.

## About this repository

This repository is Omniscio's **download and auto-update feed** — release binaries and update metadata only. **Omniscio is not open source**; the application source is private. The only thing published here is what the app needs to install and update itself.

- What Omniscio is, what it runs on, what it costs and what it is not: [omniscio.com/about/facts](https://omniscio.com/about/facts)
- Made by Omniscio LLC, Charlotte, NC. The Windows installer is code-signed as JLS Publishing LLC, which is the name Windows shows.
- Support: [support@omniscio.com](mailto:support@omniscio.com)

---

Written by the Omniscio team.
