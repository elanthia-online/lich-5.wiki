# Lich 5 Wiki

**Lich** is a scripting engine and proxy for Simutronics' games, **GemStone IV** and **DragonRealms**. It sits between the
game server and your front end (Wrayth, Genie, Frostbite, Profanity, Warlock, Mudlet, and others). It adds a Ruby scripting
runtime, a map database, and the shared libraries that community scripts are built on.

This wiki covers installing, upgrading and running Lich 5, plus reference material for script and front-end developers.
Use the sidebar to get to any page.

## New to Lich? Start here

1. Make sure you can log into the game with **Wrayth** (no Lich) first.
2. Follow **[Installing and Upgrading Lich](https://github.com/elanthia-online/lich-5/wiki/Documentation-for-Installing-and-Upgrading-Lich)**. It covers
   Windows step by step and links to the GemStone IV wiki's Linux and macOS guides.
3. **[Log in with Lich for the first time](https://github.com/elanthia-online/lich-5/wiki/Logging-into-Dragonrealms-or-Gemstone-with-Lich-for-the-first-time)**.
4. DragonRealms players: set up **[dr-scripts](https://github.com/elanthia-online/dr-scripts/wiki/Configuring-DR%E2%80%90Scripts-with-a-new-Lich-installation)**.

Already running Lich? Most upgrades are a single in-game command: `;lich5-update --update`. If that doesn't work, see the
[upgrade steps](https://github.com/elanthia-online/lich-5/wiki/Documentation-for-Installing-and-Upgrading-Lich).

## What's in this wiki

### Installing and upgrading

| Page | What it covers |
|---|---|
| [Installing and Upgrading Lich](https://github.com/elanthia-online/lich-5/wiki/Documentation-for-Installing-and-Upgrading-Lich) | **The main installation guide.** Fresh installs, upgrades, game-specific setup and front-end setup, with links to each step. |
| [Download the latest release (Windows)](https://github.com/elanthia-online/lich-5/wiki/Downloading-the-latest-Lich-release-for-Windows) | Where to get `Ruby4Lich5.exe`. |
| [Install Lich on Windows](https://github.com/elanthia-online/lich-5/wiki/A-visual-guide-to-installing-Lich-on-Windows) | The Windows installer, step by step with screenshots. |
| [Log in with Lich for the first time](https://github.com/elanthia-online/lich-5/wiki/Logging-into-Dragonrealms-or-Gemstone-with-Lich-for-the-first-time) | Using the Lich launcher to connect. |
| [Capture data from your existing install](https://github.com/elanthia-online/lich-5/wiki/Capturing-some-useful-data-from-your-existing-Lich-install) | Record your Ruby version, Lich version and `LICH_DIR` before upgrading. |
| [Uninstall Lich on Windows](https://github.com/elanthia-online/lich-5/wiki/How-to-Uninstall-Lich-on-Windows) | Removing old Ruby4Lich5 installs. |
| [Reconcile settings between installs](https://github.com/elanthia-online/lich-5/wiki/Reconcile-settings-between-new-and-old-Lich-installations) | Moving saved logins, settings, aliases, custom scripts and DR profiles from an old Lich folder into a new one. |

### Using Lich

| Page | What it covers |
|---|---|
| [Room number and exit display toggles](https://github.com/elanthia-online/lich-5/wiki/Room%E2%80%90Number-&-Exit-Display-Toggles) | The built-in `;display` toggles for map IDs, room IDs and exits (replaces `roomnumbers.lic`). |
| Character watchdog: [Windows](https://github.com/elanthia-online/lich-5/wiki/Lich-Character-Watchdog-%E2%80%90-Windows) · [Linux](https://github.com/elanthia-online/lich-5/wiki/Lich-Character-Watchdog-%E2%80%90-Linux) · [macOS](https://github.com/elanthia-online/lich-5/wiki/Lich-Character-Watchdog-%E2%80%90-macOS) | Automatically relaunch a character's Lich session if it stops running, using Task Scheduler, systemd or launchd. |
| [Lich and Mudlet with a screen reader](https://github.com/elanthia-online/lich-5/wiki/Lich-and-Mudlet-for-playing-Gemstone-Dragonrealms-with-a-screen-reader) | An accessible setup for playing with a screen reader. |

### Front ends

Setup guides for using each front end with Lich:

- [Genie](https://github.com/elanthia-online/dr-scripts/wiki/Genie) and [Frostbite](https://github.com/elanthia-online/dr-scripts/wiki/Frostbite) (dr-scripts wiki)
- [Profanity](https://gswiki.play.net/Lich:Profanity) (GemStone IV wiki)
- [Warlock](https://github.com/sproctor/warlock3/wiki/Lich-support) (Warlock wiki)
- [Mudlet with a screen reader](https://github.com/elanthia-online/lich-5/wiki/Lich-and-Mudlet-for-playing-Gemstone-Dragonrealms-with-a-screen-reader)

### For developers and contributors

| Page | What it covers |
|---|---|
| [PR and Conventional Commit naming](https://github.com/elanthia-online/lich-5/wiki/PR-Conventional-Commit-Naming-Help) | How to title commits and pull requests (`feat`, `fix`, `chore`, …) and how each type affects the version. |
| [Creature Module Developer Reference](https://github.com/elanthia-online/lich-5/wiki/Creature-Module-Developer-Reference) | The runtime creature API and `Combat::Tracker`, noting which parts work in both games and which are GemStone-only or DragonRealms-only. |
| [DragonRealms Rich XML Stream Reference](https://github.com/elanthia-online/lich-5/wiki/DragonRealms-Rich-XML-Stream-Developer-Reference) | For front-end developers: what DragonRealms sends when the client identifies as Saga, and how it differs from the legacy stream. |
| ↳ [Rich Stream Front-End Adaptation Design](https://github.com/elanthia-online/lich-5/wiki/Rich-Stream-Front-End-Adaptation-Design) | How Lich rewrites the rich stream for front ends that can't handle it. *Describes open PRs, not released behavior.* |
| ↳ [Front-End Client Strings Through Lich](https://github.com/elanthia-online/lich-5/wiki/Front-End-Client-String-Handling-Through-Lich) | The client string Genie, Frostbite and Lichborne each send, what Lich does with it, and what each front end does with the rich stream. *Partly describes open PRs.* |

## Other resources

- [lich-5 on GitHub](https://github.com/elanthia-online/lich-5): source code, [releases](https://github.com/elanthia-online/lich-5/releases) and [issues](https://github.com/elanthia-online/lich-5/issues)
- [lich-5 API documentation](https://lich-5-docs.elanthia.online/): generated reference for the `Lich::*` API
- [dr-scripts wiki](https://github.com/elanthia-online/dr-scripts/wiki): DragonRealms script setup and configuration
- [GemStone IV wiki: Lich](https://gswiki.play.net/Lich:Software): GemStone-side Lich documentation and scripts, including installation guides for [Windows](https://gswiki.play.net/Lich:Software/Installation/Windows), [macOS](https://gswiki.play.net/Lich:Software/Installation/macOS), [Linux](https://gswiki.play.net/Lich:Software/Installation/Linux) and [upgrading](https://gswiki.play.net/Lich:Software/Installation/Upgrading)
