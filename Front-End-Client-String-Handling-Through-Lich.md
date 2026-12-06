# Front-End Client Strings Through Lich (Genie, Frostbite, Lichborne)

*Written 2026-10-16 from three studies of individual front ends, updated to the open lich-5 PRs of the same day.*

> [!IMPORTANT]
> **Update 2026-11-17: these changes have shipped.** lich-5 #1708, #1721, #1722, #1724, #1725 and #1726 were merged on 2026-10-17 and released in **Lich v5.23.0** (2026-10-28). #1858, also in v5.23.0, changed Lich's client string to `/FE:WRAYTH /VERSION:1.0.1.28 /P:SAGA /XML`, because DragonRealms now sends the rich stream only for that `/VERSION:`; it also replaces Saga's own `/P:SAGA` handshake. ProfanityFE #267 is merged to its `main` branch and released in ProfanityFE v1.1.0 (2026-12-04). Where this page says "open PR", "not released" or "would", read it as v5.23.0 and later. Where it says "Lich `main`", that means `main` before those PRs merged, which matches v5.22.x. The study itself was not redone, so line numbers and other details may have drifted.

> **Original status (2026-10-16):** lich-5 `main` behaviour was described as it was. Everything marked #1708, #1721, #1722, #1724, #1725 or #1726 was an
> open PR at the time. Line numbers are from the code examined on 2026-10-16 and will drift.

**Related pages**
- [Rich Stream — Front-End Adaptation Design (Lich)](https://github.com/elanthia-online/lich-5/wiki/Rich-Stream-Front-End-Adaptation-Design): how Lich rewrites the rich stream for front ends that cannot take it, and the per-client capability model.
- [DragonRealms Rich XML Stream — Front-End Developer & LLM Reference](https://github.com/elanthia-online/lich-5/wiki/DragonRealms-Rich-XML-Stream-Developer-Reference): the stream itself.

DragonRealms picks the XML dialect from the **client string**, the line a front end sends right after the login key. Lich's
string since v5.23.0 (#1858), `/FE:WRAYTH /VERSION:1.0.1.28 /P:SAGA /XML`, gets the **rich** stream; the older Wrayth/StormFront
strings (`/P:WIN_UNKNOWN`) get the **legacy** stream. Saga's own `/VERSION:saga-0.10.4 /P:SAGA` string got the rich stream when
this page was written; since late October 2026 DragonRealms needs `/VERSION:1.0.1.28` (#1858). This page covers what each front end sends, what Lich does with that line, and what happens when the front
end ends up on the rich stream.

**Evidence labels**
- **[code]**: traced in source.
- **[fixture]** / **[log]**: seen in lich-5's anonymised stream fixtures or counted in real captures.
- **[exec]**: run against the real code.
- **[sim]**: a small port of the front end's code, run on sample lines (the real code was not run).
- **[inf]**: inference, not observed or run.

**Code examined:** Genie4 `main` @ `2753d25`; Frostbite `master` @ `549e349` (v1.18.3); Lichborne v0.20.4 @ `6b4aafb`;
lich-5 `main` (#1700 and later) and the open PR branches. No .NET or Node toolchain was used, so nothing Genie4 or Lichborne
does was executed; it is traced from source (plus [sim] where noted).

---

## 1. Summary

| Front end | Sends after the key | Lich `main` | Stream on `main` | Lich v5.23.0 and later | Capabilities to declare today |
|---|---|---|---|---|---|
| **Genie4** via proxy (Genie starts Lich, or Lich starts Genie) | `FE:WRAYTH /VERSION:1.0.1.22 /P:WIN_UNKNOWN /XML` (no leading `/`, no `<c>`) | forwarded verbatim | legacy | #1724 replaces it with Lich's string → rich, rewritten to the legacy shape | none |
| Genie4 as a detachable client | its handshake lines, but Lich has already handshaken | Lich sent its own string | **raw rich** | rich, rewritten | none |
| **Frostbite** with `--frostbite` (its default) | `<c>/FE:STORMFRONT /VERSION:1.0.1.26 /P:WIN_UNKNOWN /XML` | **discarded**, Lich sends its own (since 2024) | **raw rich** | rich, rewritten | none |
| Frostbite with edited Lich arguments (no `--frostbite`) | same | forwarded verbatim (`$frontend` = `unknown`) | legacy | #1724 replaces it → rich, rewritten | none |
| **Lichborne** default (`--stormfront`) | `FE:WRAYTH /VERSION:1.0.1.22 /P:WIN_UNKNOWN /XML` (Genie's string) | forwarded verbatim | legacy | #1724 replaces it → rich, rewritten | none |
| Lichborne with "Lich Frontend" `--frostbite` | same | discarded, Lich sends its own | **raw rich** | rich, rewritten | none |
| Lichborne Attach (to a `--headless` Lich) | nothing | Lich sent its own string | **raw rich** | rich, rewritten (raw if the headless Lich is `--saga`) | a bare `SET_FRONTEND_CAPS`, gated (§5.4) |

"Rewritten" means the full legacy shape from the design page: `<room>` to legacy lines plus a compass line (#1708, #1721),
links stripped and doubled bold collapsed (#1722).

**Main point:** the raw rich stream breaks all three front ends, and some of their users already get it on Lich `main`
(Frostbite, Lichborne's `--frostbite` and Attach modes, detachable Genie). The fix is the rewrite stack, not the handshake.
#1724 is safe only on top of that stack.

---

## 2. How Lich treats the handshake

### 2.1 On `main`

In the `client_thread` in `lib/main/main.rb`:

| Branch | Lines | What happens to the front end's client string |
|---|---|---|
| `--without-frontend` (headless, detachable clients) | `703-725` | No front-end handshake; Lich sends `Frontend.client_string(--fe-version)` itself |
| Wizard/Avalon (GSL) | `756-766` | Read and thrown away; `Frontend.send_handshake(Frontend::CLIENT_STRING)` |
| Frostbite | `772-783` | `<c>` stripped from the key; client string read and thrown away; `send_handshake(CLIENT_STRING)` |
| Everything else (Genie, Lichborne, Warlock, Wrayth, Frostbite without `--frostbite`, unknown) | `784-847` | Key forwarded, then the client string **forwarded verbatim** (`843-847`) |

- Since #1858 (v5.23.0), `Frontend::CLIENT_STRING` is `/FE:WRAYTH /VERSION:1.0.1.28 /P:SAGA /XML` (`lib/common/frontend.rb:515`).
  #1700 first made it the Saga string `/FE:WRAYTH /VERSION:saga-0.10.4 /P:SAGA /XML`. Before #1700 it was
  `/FE:WRAYTH /VERSION:1.0.1.28 /P:WIN_UNKNOWN /XML`.
- `send_handshake` also sends two `<c>` ready lines, `_injury 2`, `_flag Display Inventory Boxes 1` and
  `_flag Display Dialog Boxes 0`. The generic branch instead installs the `inventory_boxes_off` downstream hook.
- Handshake lines go straight to `Game._puts`, not through `do_client` or `UpstreamHook`, so no script can rewrite them.
- `$frontend` comes from the launch arguments (or `FRONTEND=` launch data), never from the front end's string.

### 2.2 With #1724 (released in v5.23.0)

`Frontend.proxy_handshake(line, version:, keep:, frontend:)` in `lib/common/frontend.rb`, called in the generic branch before
the `$_CLIENTBUFFER_` push and `Game._puts`:

- A handshake is `\A(<c>)?/?FE:\S+ … /XML`, with `/XML` as a whole token. It is replaced by `client_string(version, frontend:)`,
  the same builder `--without-frontend` uses, so `--fe-version` and a catalog `:client_string` apply.
- The front end's `<c>` prefix and line ending (`\n` or `\r\n`) are kept.
- **Forwarded unchanged:** any line that is not a handshake (a key, a ready line, `SET_FRONTEND_PID`, a string without `/XML`);
  Mudlet's lines. Saga's own `/P:SAGA` handshake was also forwarded until #1858; since then it is replaced like any other, because
  DragonRealms needs Lich's `/VERSION:`.
- `$frontend` is untouched, so capability lookups still answer for the real front end and it gets the rewrites.
- The replacement is logged; the key line never is.
- The GSL, Frostbite and detachable paths are unchanged.
- **Kill switch:** `--keep-fe-string` for one launch, or `;e Lich.keep_fe_string = true` for every launch on that Lich install
  (stored in `lich_settings`; `= false` undoes it). Either forwards the front end's own string, so the session gets legacy again.
- Both games: GemStone's stream is the same under either identity, so the rewrite changes nothing there.

Recorded by the PR against a fake game server [exec], with the replacement string updated for #1858:

| Front end (flags) | Before | With #1724 |
|---|---|---|
| Genie (`--genie`) | `FE:WRAYTH /VERSION:1.0.1.22 /P:WIN_UNKNOWN /XML\n` | `/FE:WRAYTH /VERSION:1.0.1.28 /P:SAGA /XML\n` |
| Genie + `--fe-version=genie-4.5` | n/a | `/FE:WRAYTH /VERSION:genie-4.5 /P:SAGA /XML\n` |
| Genie + `--keep-fe-string` | n/a | unchanged |
| Frostbite, no `--frostbite` | `<c>/FE:STORMFRONT /VERSION:1.0.1.26 /P:WIN_UNKNOWN /XML\r\n` | `<c>/FE:WRAYTH /VERSION:1.0.1.28 /P:SAGA /XML\r\n` |
| Warlock3 (no frontend flag) | `/FE:WRAYTH /VERSION:1.0.1.28 /P:WIN_UNKNOWN /XML\n` | `/FE:WRAYTH /VERSION:1.0.1.28 /P:SAGA /XML\n` |
| Saga (`--saga`) | n/a | replaced with Lich's since #1858 (`--keep-fe-string` forwards its own) |

---

## 3. Genie4

### 3.1 What it sends

- `Core/Game.cs:3209-3227` (`GameSocket_EventConnected`) sends one TCP write of two LF-terminated lines: `KEY\n` then
  `FE:WRAYTH /VERSION:1.0.1.22 /P:WIN_UNKNOWN /XML\n` [code].
  - No leading `/` before `FE:`. No `<c>` prefix (removed in 2022).
  - The string has said WRAYTH since 2022, "due to XML feed restrictions in place on other clients".
  - `Lists/Config.cs:68` (`sConnectString = "FE:GENIE …"`) is dead code; nothing reads it.
- No ready lines, `_injury`/`_flag` commands or settings lines during the handshake.
- After it, Genie **drops the first server row without parsing it**, waits 1 s, and sends `"\n\n"` (`Core/Game.cs:1030-1036`).
  On `<settingsInfo>` it sends `<sendSettings/>` and later loads the `<settings>`/`<vars>` reply (`Core/Game.cs:2530-2539`).

### 3.2 Three ways to run Genie with Lich

| Mode | Genie code | Lich path | Who sends the client string | Stream on `main` |
|---|---|---|---|---|
| A. Genie starts Lich (`#lichconnect`), then connects to `localhost:11024` | `Core/Command.cs:424-449`, `Core/Game.cs:1222-1243` | `--genie --dragonrealms`: hosts-file listener branch (`lib/main/main.rb:612-700`), accepts once | Genie (forwarded) | legacy |
| B. Lich starts Genie (`--login X --genie`) | `Forms/FormMain.cs:211-303` → `Game.DirectConnect` | login branch: listener, spawn, accept | Genie (forwarded) | legacy |
| C. Headless Lich, Genie as a detachable client | DirectConnect with no key | `lib/main/main.rb:703-725`; attach via `lib/global_defs.rb:2186` | **Lich** | **raw rich** |

### 3.3 With #1724

- Modes A and B: the line is matched (the pattern allows the missing `/`) and replaced. Genie never reads the server's reply to
  the client string and its update check is a separate HTTP call, so **no Genie version check is affected** [code].
- Genie has no catalog `:client_string`, so it gets `CLIENT_STRING`. `$frontend` stays `genie`, so it gets every rewrite.
- Reconnects: Lich does not re-handshake inside a process. In mode A the listener closes after one accept, so a reconnect starts a
  new Lich, which runs the branch again [code].

### 3.4 What breaks on the raw rich stream

Genie's `ParseGameRow` (`Core/Game.cs:547-838`) buffers each top-level tag, loads it into an `XmlDocument`, and walks it in
`ProcessXMLData` (`2650-2696`). Only elements with a handler emit text (`a`/`preset`/`b` → `InnerText`, and `d` outside a
`component`); text directly inside an unknown element is dropped.

| # | Rich shape | Genie4 effect | Severity | With the rewrites |
|---|---|---|---|---|
| G1 | `<room>` block on one line | No handler for `room` or its parts, so the room **name, description, "You also see", "Also here:" and "Obvious paths:" text are dropped**; only link texts and exit words survive, run together on one line. No roomName/roomDesc colouring; the roomName UID strip never runs [code] | High | Fixed (#1708) |
| G2 | Doubled bold + `<a exist>` in `room objs` | `CountMonsters`/`SetRoomObjects` (`Core/Game.cs:2562-2617`) match `<pushBold />([^<]*)<popBold />`: **zero matches**, so `$monstercount` = 0, `$monsterlist` empty, no creature highlight. `$roomobjs` is still right [code; regex run on real components by #1722: 0 of 337,590 raw] | High: hunting scripts that gate on `$monstercount` silently stop | Fixed (#1722) |
| G3 | Bold + link in story text | The creature highlight is built from `"A "`, not the name; doubled push/pop adds a duplicate highlight. Displayed text unchanged [code] | Medium | Fixed (#1722) |
| G4 | `<inv id='stow'>` with links | No `inv` handler; link texts would leak into main. In practice Lich's `inventory_boxes_off` hook removes these lines [code] | Low | n/a |
| G5 | `Also here: <a …>Name</a>` in `room players` | `InnerText`: fine | none | — |
| G6 | `streamWindow` subtitle, `room desc`/`room exits` components | `$roomname`, `$gameroomid`, `EventTriggerMove`: fine | none | — |
| G7 | `<crtrStatus …/>` | ignored | none | — |
| G8 | Exp components with links / doubled bold (maintainer: possible) | Core Genie skips unknown components; exp tracking lives in external plugins that get raw XML. Impact unknown | unknown | partly (links and bold stripped) |

The compass is also dark on raw rich (`$north`…`$out` = 0, `Core/Game.cs:2340-2507`); #1721 restores it. Room-window link
text also leaks into main and nested text prints twice (design page §2.2).

### 3.5 Recommended capabilities

None. Genie throws away every `<a>` attribute (`Core/Game.cs:1275-1285`), so stripping links loses nothing.

### 3.6 Risks and unverified items

- **Silent `$monstercount` = 0** is the main regression if Genie is moved to rich without #1722.
- **Plugins** parse raw XML; their behaviour on exp component formats is unknown.
- **Server-side settings record:** the Saga identity might load a different stored settings record, changing the `<vars>` Genie loads [unverified].
- **Detachable Genie (mode C):** `handle_detachable_client` consumes no handshake, so Genie's `FE:WRAYTH …` lines appear to reach
  the game as commands [inf, worth a live check]. Pre-existing and separate from #1724.
- Whether the Saga identity changes the server's first row; Genie discards it, so this matters only if something important arrives there [inf, low].

---

## 4. Frostbite

### 4.1 What it sends

All paths go through `gui/tcpclient.cpp`. `writeCommand` adds the prefix and `\r\n` to every line (`:252-257`).

| Path | Code | Target | Sent at connect |
|---|---|---|---|
| Direct game (Lich box off) | `tcpclient.cpp:186-199` | game host:port | `<c>KEY\r\n`, `<c>/FE:STORMFRONT /VERSION:1.0.1.26 /P:WIN_UNKNOWN /XML\r\n` |
| **Via Lich** (Lich box on) | `connectwizard.cpp:348-353` → `tcpclient.cpp:135-171` | `127.0.0.1:<port>`, retried every 500 ms for up to 30 s | the same two lines |
| Script API `connectApi(…, apiLich)` | `scriptapiserver.cpp:194` | as above | the same |
| AnyConnect (raw host:port) | `connectwizard.cpp:337-338` → `tcpclient.cpp:177-184` | host:port | **nothing**; matches a Lich detachable port [inf] |

- Frostbite starts Lich with `ruby <lich> --dragonrealms --frostbite -g $host:$port` (`gui/defaultvalues.h:98`), so Lich runs its
  `-g` listener and Frostbite connects to it.
- After login it sends `_STATE CHATMODE OFF` and `_swclose sooc` on `<settingsInfo>` (`xmlparserthread.cpp:162-164`), and `<db>`
  settings for a character never logged into StormFront.

### 4.2 Lich on `main`: already replaced

- `-g` is tested before `--dragonrealms`; `determine_frontend` returns `frostbite` when `--frostbite` is present
  (`lib/main/argv_options.rb:275`, `393-410`). Catalog capabilities: `xml` only.
- The Frostbite branch (`lib/main/main.rb:772-783`) strips `<c>` from the key, **reads and discards** Frostbite's client string,
  and sends `Frontend::CLIENT_STRING`. This has been the case since 2024 (the `send_handshake` call since #1170).
- **Since #1700 every Frostbite + Lich session on `main` gets the raw rich stream.** #1724 does not touch this branch.
- Every later client line passes through `fb_to_sf` (strip `<c>`, `lib/common/markup.rb:45-56`).
- Downstream, Lich strips ` (uid)` from the `main` streamWindow subtitle for Frostbite (cosmetic; Frostbite cuts at `]` anyway).

**Paths where Frostbite is not replaced on `main`:**
- **Lich arguments without `--frostbite`:** `$frontend` = `unknown`, the generic branch forwards `<c>/FE:STORMFRONT …`, so the
  session gets **legacy**, and `fb_to_sf` is no longer applied upstream. With #1724 this line is replaced (keeping `<c>` and `\r\n`).
- **Direct, no Lich:** Frostbite's own string, legacy.
- **AnyConnect into a detachable port:** no handshake; the client gets whatever the session negotiated.
- **`--fe-version`** is ignored by the Frostbite branch (it uses the constant, not `client_string(version)`). A small inconsistency.

### 4.3 What breaks on the raw rich stream

Frostbite parses line by line (`xmlparserthread.cpp:65-87`), each line as a `QDomDocument` inside `<root>`, and writes text only
if the last node visited left text (`:131-143`).

| # | Rich shape | Frostbite effect | With the rewrites |
|---|---|---|---|
| B1 | `<room>` block; no `roomName` style or `roomDesc` preset | Neither `filterPlainText` nor `filterDataTags` handles `room` or its parts, so nothing is written: **the main window loses the whole room text** on move and LOOK. The room window still works from the components [code] | Fixed (#1708) |
| B2 | No `<compass><dir>`; only an empty compass inside `room exits` | The compass handler fires only for a top-level `compass` (`:238-251`), the only caller of `updateNavigationDisplay` and the map update. **Compass never updates; automapper never locates the room** (node hash = title + description + sorted short dirs, `gamedatacontainer.cpp:182-188`) [code] | Fixed (#1721) |
| B3 | Doubled bold in `room objs` | Push/pop become `<span class="bold">`; `setRoomMonstersBold`'s lazy regex (`gamedatacontainer.cpp:210-219`) returns `<span class="bold">a jeol moradu` instead of `a jeol moradu`. `ROOM_MONSTERS_BOLD` and Frostbite's own `Room::monsters_bold` get HTML-polluted names [exec: the regex, run on both shapes] | Fixed (#1722) |
| B4 | `<a exist>` links | Rendered as `<a href="">` (`:383-385`): not clickable, and linked creature names lose their bold [code; how Qt draws an empty-href anchor is unverified] | Fixed (#1722) |
| B5 | Stow / worn `inv` with links | `text()` flattens them: no break | — |
| B6 | `<crtrStatus>` | in both dialects; ignored | — |
| B7 | `streamWindow` declarations | handled; no break | — |
| B8 | Speech presets with linked names | `element.text()`: no break | — |
| B9 | Exp components in `<preset id='whisper'>` | `e.text()`: no break | — |
| B10 | `<nav rm='…'/>` | emits `{nav}`: no break | — |

### 4.4 Recommended capabilities

None. A one-line regex fix in Frostbite (`gamedatacontainer.cpp:211`) would make B3 dialect-proof, but upstream Frostbite is
outside Lich's control.

### 4.5 Risks and unverified items

- **Map hash parity (B2) [inf]:** a synthesized direction set that differs from what the legacy compass would have sent (non-compass
  exits, hidden exits, special rooms) would stop Frostbite's automapper matching. #1721's 36 of 36 legacy pairs match; a paired
  legacy/rich capture of unusual rooms would settle it.
- **No live Frostbite run.** B1, B2 and B4 come from code and fixtures; only B3's regex was executed.
- Pre-existing: Frostbite's empty `<c>\r\n` ready line becomes `nil` after `fb_to_sf`.

---

## 5. Lichborne

Lichborne is an Electron/TypeScript DragonRealms client (`elanthia-online/Lichborne`).

### 5.1 What it sends

| Path | Code | Socket | Sent at connect | Lich process |
|---|---|---|---|---|
| **Lich** (default) | `ConnectionManager.connectViaLich` → `LichConnection.launch` | `localhost:<lichPort>` (11024 for DR, `lichSettings.ts:34`) | `KEY\n`, then `CLIENT_ID\n` (`LichConnection.ts:333-334`) | spawned: `lich.rbw <mode> <shard args>`, e.g. `--stormfront --dragonrealms` |
| Direct | `ConnectionManager.connectToGameServer` | game host:port | `KEY\n`, `CLIENT_ID\n`, then `\n\n` 500 ms after the first data | none |
| **Attach** (v0.20.0+) | `ConnectionManager.connectAttach` → `AttachConnection` | a `--headless` / `--detachable-client` Lich | **nothing**, then `look` | already running |

- `CLIENT_ID` is Genie4's string byte for byte: `FE:WRAYTH /VERSION:1.0.1.22 /P:WIN_UNKNOWN /XML` (`LichConnection.ts:36`,
  `ConnectionManager.ts:40`).
- `mode` is the "Lich Frontend" setting: `--stormfront` (default), `--wizard`, `--avalon`, `--frostbite`, `--genie`. Shard arguments
  come from a fixed table, so users **cannot add flags** such as `--keep-fe-string` from the UI.
- No `SET_FRONTEND_PID` or `SET_FRONTEND_CAPS`. After login it sends `_flag Display Inventory Boxes 1` through Lich.

### 5.2 Which Lich path handles it

| Lichborne mode | `$frontend` | Handshake branch | Lich `main` | Lich v5.23.0 and later |
|---|---|---|---|---|
| Lich `--stormfront` (default) | `stormfront` (catalog `wrayth.rb`: `xml streams mono room_window`) | generic, forwarded verbatim | **legacy** | rich, rewritten to legacy |
| Lich `--genie` | `genie` | generic | legacy | rich, rewritten |
| Lich `--frostbite` | `frostbite` | Frostbite branch: discarded, Lich sends its own | **raw rich**; Lich also strips `(N)` from the `main` subtitle, so the room id comes only from `<nav rm>` | rich, rewritten |
| Lich `--wizard` / `--avalon` | GSL | GSL branch | GSL conversion, which Lichborne cannot render in either dialect | same |
| Attach | `profanity` for a plain `--headless` session; `saga` with `--saga` | none (Lich sent its own) | **raw rich** (released v5.22.0 sent legacy) | rewritten for a default headless session; **raw rich** if the Lich is `--saga` |

**#1724 on Lichborne's line [exec, run against the PR's `lib/`]:**
- `FE:WRAYTH /VERSION:1.0.1.22 /P:WIN_UNKNOWN /XML\n` → `/FE:WRAYTH /VERSION:1.0.1.28 /P:SAGA /XML\n` (the PR recorded `saga-0.10.4`, the string before #1858); the `\r\n` form keeps `\r\n`.
- With `keep: true` it is forwarded unchanged. With a custom version, `/VERSION:<it> /P:SAGA`.
- Not excluded: since #1858 the only exclusion is Mudlet. `$frontend` stays `stormfront`.
- **Kill switch reach:** `--keep-fe-string` is unreachable from Lichborne's UI. Only `;e Lich.keep_fe_string = true` works, and it
  applies to every front end on that Lich install.

**What the stack sends Lichborne [exec]:** `stormfront` has none of the three capabilities, so the rich stream is rewritten to the
legacy lines plus a compass line, links stripped and bold collapsed, matching the legacy fixture shape (example on the design page,
§3.5). The single bold around a linked creature in story, combat and assess text is removed too, as legacy sends those names
plain. The remaining visible difference from legacy: descriptions come back with `FLAG DESCRIPTION OFF` unless the player turns
on `;display descflag` (#1725).

### 5.3 What breaks on the raw rich stream

Lichborne's `StormFrontParser.parse` tokenises each line (`StormFrontParser.ts:360`); bold is a depth counter (`:542-549`); an
unhandled tag becomes an `unknown` event that is dropped, but its inner text still renders.

| # | Rich shape | Lichborne effect on raw rich | With the rewrites |
|---|---|---|---|
| L1 | `<room>` block | No case for `room` or its parts: the text of every part runs together into **one unstyled main-window line**. No `roomName` style or `roomDesc` preset, so the inline-description capture misses. The Room panel still works from the components [code] | Fixed |
| L2 | Only an empty compass inside `room exits` | `tagEnd 'compass'` emits `exits: []` (`:1057-1076`): **exits cleared on every move and never set**: compass widget, exit buttons, `$exits` and the map's exit-set tiebreaker go empty [code] | Fixed: #1721's line re-sets exits after the component clears them; Locate views correctly get none |
| L3 | Doubled bold + link in `room objs` | The Living Tableau treats each bold segment as a creature (`sceneExtract.ts:75-118`): bold segments `["a ", "jeol moradu"]` give **a phantom creature "a" per creature**, feeding arrive/depart diffs too [sim] | Fixed: one bold segment per creature |
| L4 | `<crtrStatus exist>` paired with the objects | v0.20.2 pairs names with `crtrStatus` only when counts match (`:1145-1151`, `283-299`); doubled bold doubles the segment count, so **every creature loses its name** [code] | Pairs as in legacy |
| L5 | `<a exist>` links | `case 'a'` sets a link only for `href`: link text renders as plain text. Harmless [code] | Stripped; identical |
| L6 | Single bold on linked creatures in story/combat/assess | Renders bold | Bold removed, as in legacy |
| L7 | Stow / container tags | Captured and discarded; fine | Same |
| L8 | percWindow delayed push | Spells panel can sit empty for a few lines (cosmetic) [inf] | Unchanged |
| L9 | Combat pushes with links | Text only; fine | Links stripped |
| L10 | `streamWindow main` subtitle, `<nav rm>` | Fine | Fine (except the `--frostbite` mode subtitle strip) |
| L11 | Rich login burst | Unknown tags dropped; fine [code] | Same |
| L12 | `FLAG DESCRIPTION OFF` ignored by DR | Descriptions always shown | Same, unless `;display descflag` (#1725) |

### 5.4 Recommended capabilities

| Capability | Declare? |
|---|---|
| `room_element` | **No**: there is no `<room>` parser (L1); declaring it gives the run-on line and an empty compass |
| `game_links` | Not needed: harmless either way. Worth declaring once Lichborne reads `exist` ids |
| `double_bold` | **No**, until the Tableau extractor and roster pairing join adjacent bold segments (L3, L4) |

- **Launched path:** the catalog already gives `stormfront`, `genie` and `frostbite` the empty set, so nothing needs sending.
- **Attach:** a bare `SET_FRONTEND_CAPS` sent right after connecting (before `look`) pins the legacy shape for Lichborne's own
  connection, even when the headless Lich is `--saga` or another client declared more. **Gate it**: a Lich without #1726 forwards the
  line to the game as a command, and Lich sends no reply to detect support.

### 5.5 Suggestions for Lichborne (none required for #1724)

1. Attach mode on Lich `main` before v5.23.0 was exposed to raw rich (L1 to L4). Since v5.23.0 a default headless session gets the
   legacy rewrite; a `--saga` headless Lich still sends raw rich, so the parser can learn the rich shapes or send item 4's line.
2. Make the Tableau extractor and roster pairing join adjacent bold segments; that one change makes both robust to doubled bold.
3. Optionally parse `<room>` and build the compass from `<exits>`, then declare `room_element`.
4. In Attach mode, send a gated, empty `SET_FRONTEND_CAPS` after connecting.
5. Mention `;display descflag` for players who use `FLAG DESCRIPTION OFF`.

### 5.6 Risks and unverified items

- **Merge order:** #1724 alone, without #1721 and #1722, would give Lichborne an empty compass, phantom creatures and nameless
  rosters. #1708 alone keeps the room view legible.
- **Ready lines [unverified]:** on the proxied path neither Lichborne nor Lich sends `<c>` ready lines after the handshake (Lich's own
  Saga path sends two). Logins work today under the legacy identity; whether the Saga identity needs them has not been captured.
  Genie mode A has the same exposure.
- **Server-side settings record:** Lichborne ignores `<settingsInfo>`/`<settings>`, so a different stored record likely has no effect [inf].

---

## 6. Front ends covered elsewhere

- **ProfanityFE** runs Lich `--without-frontend` with a detachable client and sends only `SET_FRONTEND_PID`, never a client
  string. Lich sends its own string, so Profanity users on Lich `main` **already get the rich stream** (raw, no rewrite). #1724 does
  not apply. With the stack, Profanity gets the legacy rewrite unless it declares capabilities: ProfanityFE #267 (released in
  ProfanityFE v1.1.0) adds `--rich-stream`, off by default, which sends `SET_FRONTEND_CAPS room_element game_links double_bold` after the PID line. Without a
  client change, Lich's `--frontend-caps=room_element,game_links,double_bold` does the same. See the design page §2 and §4.
- **Wizard / Avalon** (GSL branch) and **Mudlet** get Lich's own string: their client string is read and replaced (Wizard/Avalon), or
  Lich handshakes for them (Mudlet). #1724 forwards Mudlet's lines unchanged. Wizard/Avalon ignore capability declarations.
- **Wrayth** is closed source; its handling of `<room>`, links and doubled bold is **unverified**. Its catalog entry (`stormfront`)
  has none of the capabilities, so with #1724 it would get the full legacy rewrite. Test manually before relying on it.
- **Warlock3** is launched as `ruby lich.rbw -g host:port` with no front-end flag, so `$frontend` is `unknown` and it sends
  `/FE:WRAYTH /VERSION:1.0.1.28 /P:WIN_UNKNOWN /XML` (`WraythClient.kt:296-298`), which `main` forwards (legacy) and #1724 replaces.
  On raw rich its compass blanks every move and `$monstercount` doubles; links are clickable via `_menu #id`, but whether DR answers
  `_menu` under the Saga identity is unverified. Details on the
  [design page](https://github.com/elanthia-online/lich-5/wiki/Rich-Stream-Front-End-Adaptation-Design) §2.2.

---

## 7. Open questions shared by all proxied front ends

- **Settings record per identity:** whether the server keeps a separate stored client-settings record for the Saga identity
  (`<settingsInfo client=…>` reports the stored record, not the handshake) [unverified].
- **Ready lines** after a replaced handshake (§5.6) [unverified].
- **What the server does with a mixed string** such as `/VERSION:genie-4.5 /P:SAGA` from `--fe-version`: Lich's help text (since
  #1858) warns that DragonRealms currently needs `/VERSION:1.0.1.28` for its full XML stream and another value may lose it.
- **Scripts that read the raw stream** (`want_downstream_xml`, downstream hooks) see the rich shapes for these sessions once they move
  to rich, as headless users already do. That is fixed in the scripts, not hidden.
