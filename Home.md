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
| [Download the latest release (Windows)](https://github.com/elanthia-online/lich-5/wiki/Downloading-the-latest-Lich-release-for-Windows) | Where to get `Ruby4Lich5.exe`, and how to check the download. |
| [Install Lich on Windows](https://github.com/elanthia-online/lich-5/wiki/A-visual-guide-to-installing-Lich-on-Windows) | The Windows installer, step by step with screenshots. |
| [Log in with Lich for the first time](https://github.com/elanthia-online/lich-5/wiki/Logging-into-Dragonrealms-or-Gemstone-with-Lich-for-the-first-time) | Using the Lich launcher to connect. |
| [Capture data from your existing install](https://github.com/elanthia-online/lich-5/wiki/Capturing-some-useful-data-from-your-existing-Lich-install) | Record your Ruby version, Lich version and `LICH_DIR` before upgrading. |
| [Uninstall Lich on Windows](https://github.com/elanthia-online/lich-5/wiki/How-to-Uninstall-Lich-on-Windows) | Removing Ruby4Lich5 if you no longer want it. Upgrading doesn't need an uninstall. |
| [Reconcile settings between installs](https://github.com/elanthia-online/lich-5/wiki/Reconcile-settings-between-new-and-old-Lich-installations) | Moving saved logins, settings, aliases, custom scripts and DR profiles from an old Lich folder into a new one. |

### Using Lich

| Page | What it covers |
|---|---|
| [Room number and exit display toggles](https://github.com/elanthia-online/lich-5/wiki/Room%E2%80%90Number-&-Exit-Display-Toggles) | The built-in `;display` toggles for map IDs, room IDs and exits (replaces `roomnumbers.lic`). |
| [Gem packages](https://github.com/elanthia-online/lich-5/wiki/Gem-Packages) | Installing and updating multi-file scripts shipped as a `.gem` on GitHub releases (`;lich5-update --add-gem`), and what Lich refuses. |
| [Changing a saved character's front end](https://github.com/elanthia-online/lich-5/wiki/Changing-a-Saved-Characters-Front-End) | Assigning front ends to saved characters in the launcher, and `frontends.yml`. |
| [Runtime I/O and detachable front ends](https://github.com/elanthia-online/lich-5/wiki/Runtime-IO-and-Detachable-Front-Ends) | `--headless` and `--detachable-client`: attaching several front ends to one session, and how to bind the listener safely. |
| Character watchdog: [Windows](https://github.com/elanthia-online/lich-5/wiki/Lich-Character-Watchdog-%E2%80%90-Windows) · [Linux](https://github.com/elanthia-online/lich-5/wiki/Lich-Character-Watchdog-%E2%80%90-Linux) · [macOS](https://github.com/elanthia-online/lich-5/wiki/Lich-Character-Watchdog-%E2%80%90-macOS) | Automatically relaunch a character's Lich session if it stops running, using Task Scheduler, systemd or launchd. |
| [Lich and Mudlet with a screen reader](https://github.com/elanthia-online/lich-5/wiki/Lich-and-Mudlet-for-playing-Gemstone-Dragonrealms-with-a-screen-reader) | An accessible setup for playing with a screen reader. |

### Front ends

Setup guides for using each front end with Lich:

- [Genie](https://github.com/elanthia-online/dr-scripts/wiki/Genie) and [Frostbite](https://github.com/elanthia-online/dr-scripts/wiki/Frostbite) (dr-scripts wiki)
- [Profanity](https://gswiki.play.net/Lich:Profanity) (GemStone IV wiki)
- [Warlock](https://github.com/sproctor/warlock3/wiki/Lich-support) (Warlock wiki)
- [Mudlet with a screen reader](https://github.com/elanthia-online/lich-5/wiki/Lich-and-Mudlet-for-playing-Gemstone-Dragonrealms-with-a-screen-reader)

### For script authors

For individual methods, see the generated [API documentation](https://lich-5-docs.elanthia.online/). These pages cover what it doesn't.

| Page | What it covers |
|---|---|
| [WebUI script author guide](https://github.com/elanthia-online/lich-5/wiki/WebUI-Script-Author-Guide) | Building script windows with WebUI and converting GTK scripts. *Not released yet: not in 5.26.0, 5.27.0 at the earliest. Published early so GTK conversions can start.* |
| [Script events](https://github.com/elanthia-online/lich-5/wiki/Script-Events) | `Events.on` / `Events.emit` / `Events.off`: notifications from one script to another. |
| [Script execution guards](https://github.com/elanthia-online/lich-5/wiki/Script-Execution-Guards) | `Script#with_execution_guard`: command, time and cancellation limits a supervising script can place around helpers. |
| [Map travel time estimates](https://github.com/elanthia-online/lich-5/wiki/Map-Travel-Time-Estimates) | `Map.estimate_time(path)` and its `from:` start room. |
| [Creature Module Developer Reference](https://github.com/elanthia-online/lich-5/wiki/Creature-Module-Developer-Reference) | The runtime creature API and `Combat::Tracker`, noting which parts work in both games and which are GemStone-only or DragonRealms-only. Includes exact server health and combat observation provenance. |

### For front-end developers

| Page | What it covers |
|---|---|
| [DragonRealms Rich XML Stream Reference](https://github.com/elanthia-online/lich-5/wiki/DragonRealms-Rich-XML-Stream-Developer-Reference) | What DragonRealms sends when the client identifies as Saga, and how it differs from the legacy stream. |
| ↳ [Rich Stream Front-End Adaptation Design](https://github.com/elanthia-online/lich-5/wiki/Rich-Stream-Front-End-Adaptation-Design) | How Lich rewrites the rich stream for front ends that can't handle it (released in v5.23.0). |
| ↳ [Front-End Client Strings Through Lich](https://github.com/elanthia-online/lich-5/wiki/Front-End-Client-String-Handling-Through-Lich) | The client string Genie, Frostbite and Lichborne each send, what Lich does with it, and what each front end does with the rich stream. |
| [Front-end capability declaration](https://github.com/elanthia-online/lich-5/wiki/Front-End-Capability-Declaration) | `SET_FRONTEND_CAPS`: telling Lich which rich-stream parts your client renders itself. |
| [Running-script list feed](https://github.com/elanthia-online/lich-5/wiki/Front-End-Script-List-Feed) | The `script_list` feed and `;display scriptwindow`: showing running scripts with pause, unpause and kill controls. |

### Protocol research

Findings from probing Simutronics' servers. These go stale fastest; check the date on each page.

| Page | What it covers |
|---|---|
| [EAccess protocol analysis](https://github.com/elanthia-online/lich-5/wiki/EAccess-Protocol-Analysis) | The `eaccess.play.net:7910` authentication command reference. |
| [EAccess failure diagnostics](https://github.com/elanthia-online/lich-5/wiki/EAccess-Failure-Diagnostics) | Which login stage failed: the stage names in Lich's authentication failure log lines. |
| [Web login protocol analysis](https://github.com/elanthia-online/lich-5/wiki/Web-Login-Protocol-Analysis) | The HTTPS `play.net` fallback login (`WebLogin`). |
| [WebSocket shim probe findings](https://github.com/elanthia-online/lich-5/wiki/WebSocket-Shim-Probe-Findings) | `--game-transport=websocket` and the direct-to-WebSocket fallback. |

### Contributing

| Page | What it covers |
|---|---|
| [Commit and PR titles](https://github.com/elanthia-online/lich-5/blob/main/docs/contributing/commit-and-pr-titles.md) | How to title pull requests (`type(scope): description`), the allowed scopes, and how each type affects the version. *In the lich-5 repo.* |
| [lich-5 `docs/`](https://github.com/elanthia-online/lich-5/tree/main/docs) | Project-operations docs kept with the code: commit and PR titles, YARD style, the dependency-recovery and Ruby4Lich5 version contracts, GTK hardening, and combat definition onboarding. |

## Other resources

- [lich-5 on GitHub](https://github.com/elanthia-online/lich-5): source code, [releases](https://github.com/elanthia-online/lich-5/releases) and [issues](https://github.com/elanthia-online/lich-5/issues)
- [lich-5 API documentation](https://lich-5-docs.elanthia.online/): generated reference for the `Lich::*` API
- [dr-scripts wiki](https://github.com/elanthia-online/dr-scripts/wiki): DragonRealms script setup and configuration
- [GemStone IV wiki: Lich](https://gswiki.play.net/Lich:Software): GemStone-side Lich documentation and scripts, including installation guides for [Windows](https://gswiki.play.net/Lich:Software/Installation/Windows), [macOS](https://gswiki.play.net/Lich:Software/Installation/macOS), [Linux](https://gswiki.play.net/Lich:Software/Installation/Linux) and [upgrading](https://gswiki.play.net/Lich:Software/Installation/Upgrading)
