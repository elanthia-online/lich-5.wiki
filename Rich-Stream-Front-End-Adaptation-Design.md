# Rich Stream — Front-End Adaptation Design (Lich)

*Design written 2026-10-16 and updated the same day to the state of the open pull requests that implement it.*

> [!IMPORTANT]
> **Update 2026-11-17: these changes have shipped.** lich-5 #1708, #1721, #1722, #1724, #1725 and #1726 were merged on 2026-10-17 and released in **Lich v5.23.0** (2026-10-28). #1858, also in v5.23.0, changed Lich's client string to `/FE:WRAYTH /VERSION:1.0.1.28 /P:SAGA /XML` and made Lich replace Saga's own `/P:SAGA` handshake too. ProfanityFE #258 to #267 are merged to its `main` branch and released in ProfanityFE v1.1.0 (2026-12-04). Where this page says "open PR", "not released" or "would", read it as v5.23.0 and later. Where it says "Lich `main`", that means `main` before those PRs merged, which matches v5.22.x. The study itself was not redone, so line numbers and other details may have drifted.

> **Original status (2026-10-16):** every lich-5 change below was an open PR, and so was the ProfanityFE change. Lich `main` since #1700
> already *sent* the rich stream to several front ends, but did not yet adapt it for them (§2.1). Line numbers are from the branches read on
> 2026-10-16 and will drift.

**Related pages**
- [DragonRealms Rich XML Stream — Front-End Developer & LLM Reference](https://github.com/elanthia-online/lich-5/wiki/DragonRealms-Rich-XML-Stream-Developer-Reference): every rich-vs-legacy difference, with examples and counts.
- [Front-End Client Strings Through Lich (Genie, Frostbite, Lichborne)](https://github.com/elanthia-online/lich-5/wiki/Front-End-Client-String-Handling-Through-Lich): what each front end sends at connect, and how Lich treats that line.

This page covers what happens *downstream* once a session is on the rich stream: which parts a front end cannot take, and
how Lich rewrites them on the way out.

**Evidence labels**
- **[code]**: traced in source.
- **[log]**: counted in real `;logxml` captures.
- **[exec]**: run against the real code.
- **[inf]**: inference, not observed or run.

**Code examined:** lich-5 `main` @ `fc03e4d3` and the PR branches listed in §4; Genie4 `main` @ `2753d25`; Frostbite
`master` @ `549e349` (v1.18.3); Warlock3 `main` @ `4a40ef13`; ProfanityFE `main` @ `376f4e3` plus its open rich-stream
series (#258 to #267); Saga v0.10.4.

---

## 0. Summary

1. **Only five rich-vs-legacy differences need hiding (§1, all [log]):**
   - the inline `<room>` block, which replaces the `roomName`/`roomDesc` main-window lines;
   - no standalone `<compass><dir>` line after a room view;
   - `<a exist>` links in every context;
   - doubled `<pushBold/><pushBold/>` around linked creatures;
   - DragonRealms ignoring `FLAG DESCRIPTION OFF` inside `<room>`, a game bug.

   Several other suspected differences turn out to be the same in both dialects (§1.3).
2. **Every non-Saga front end breaks somewhere on the raw rich stream (§2):**
   - Genie4 and Frostbite lose the main-window room view and the compass. Their creature-from-bold script APIs break
     (`$monstercount`, `ROOM_MONSTERS_BOLD`), and Genie also leaks link text into the main window.
   - ProfanityFE before v1.1.0 shows a jammed room line and a dark compass, and 14 of its 52 template gags miss linked lines.
   - Warlock3 shows a blank compass and its `$monstercount` doubles.
   - Wizard/Avalon need the legacy room shape for Lich's `sf_to_wiz` conversion.
3. **Four mechanical transforms undo all of it**, plus one opt-in filter for the game bug. Together they rebuild the legacy
   line shape byte for byte in the cases checked (§3.5):
   - rewrite `<room>` to the legacy lines (**#1708**);
   - add a compass line built from the exits (**#1721**);
   - strip `<a exist>` links (**#1722**);
   - collapse doubled bold (**#1722**);
   - optionally drop the description while the game says it is off (**#1725**, `;display descflag`).
4. **Where:** at the client fan-out, after `DownstreamHook.run`. The parser, `downstream_xml`, `downstream` and hooks all see
   one rich stream whatever front end is attached (§3.2).
5. **Per client:** each client connection carries its own capability set, from its own `SET_FRONTEND_CAPS` line, a
   `--frontend-caps` launch flag, or the front-end catalog (**#1726**, §3.3). ProfanityFE can declare the full set with
   `--rich-stream` (**ProfanityFE #267**).
6. **Last:** proxied front ends (Genie, Lichborne, Warlock, Wrayth) are moved onto the rich stream by replacing their client
   string, with a kill switch (**#1724**). It is safe only on top of the transforms.

---

## 1. Inventory of rich-vs-legacy differences

### 1.1 Corpora

| Corpus | Lines | Prompts | `<nav>` (moves) |
|---|---:|---:|---:|
| **DR rich**: rich-stream sessions from 8 characters, 2026-10-16 | 3,087,133 | 514,098 | 51,714 |
| **DR legacy, live**: the legacy session (stationary; no moves, no logins) | 214,885 | 65,775 | 8 |
| **DR legacy, fixtures**: lich-5 `spec/fixtures/streams/dr_legacy_*.xml` + `benchmark/fixtures/dr_{sample,inventory_sample}.xml` | 3,376 | 521 | 28 |
| DR rich, fixtures: lich-5 `spec/fixtures/streams/dr_saga_*.xml` | 2,785 | 521 | 43 |
| **GS rich**: 15 GemStone sessions | 414,427 | 41,384 | 11,002 |
| One extra DR rich capture with FLAG DESCRIPTION OFF/ON and a Locate | 227 | | |

- One character switched dialect during the day. Its files before the switch have 0 `<room>` and 0 `<a exist>`; the file
  after it has 10,275 `<a exist>` and rich logins. Only the part before the switch counts as legacy.
- Logger timestamps and Lich's own `<!-- CLIENT -->` lines were removed before counting.
- **Gap:** the legacy side has no real login and no live moves, apart from the 28 moves in the fixtures. Anything only
  visible at login or in rare views is marked "no legacy capture" below.

### 1.2 Real differences (must be hidden for some front ends)

| # | Feature | Rich DR shape | Legacy DR shape | Rich DR | Legacy (live / fixtures) | GS rich |
|---|---|---|---|---:|---:|---:|
| D1 | **Inline `<room>` block** | `<resource picture="0"/><room><name>[A, T] (uid)</name><description>…</description><exists>…</exists>[<crtrStatus/>…]<players>…</players><exits>Obvious paths: <d>n</d>.</exits><extra></extra></room>` on one line | `<resource picture="0"/><style id="roomName" />[A, T] (uid)` / `<style id=""/><preset id='roomDesc'>…</preset>  You also see …` / `[<crtrStatus/>]Also here: …` / `Obvious paths: <d>…</d>.` | 53,663 blocks | 0 / 0 | 0 |
| | ↳ `<style id="roomName">` lines | none | as above | **0** | 0 / 39 | 11,002 |
| | ↳ `<preset id='roomDesc'>` | none | | **0** | 0 / 15 | 0 |
| | ↳ block split across lines | | | **0** of 53,663 | | |
| | ↳ line starts `<resource picture="0"/><room>` | | | 53,663 of 53,663 (0 lines with two blocks) | | |
| D2 | **No standalone compass** after a room view | only the empty `<compass></compass>` inside `<component id='room exits'>` | the empty one **and** a standalone `<compass><dir value="n"/>…</compass>` after the exits line | `<dir>` **0**; empty compass 51,706 | `<dir>` 0 / 102; standalone 0 / 39 | `<dir>` 27,725 (GS keeps it) |
| D3 | **`<a exist="ID" noun="N">text</a>` links** | everywhere | none | **2,047,948** | **0 / 0** | 359,646 |
| | ↳ `room objs` component | | | 539,274 | | 20,668 |
| | ↳ `room players` component | | | 46,573 | | 6,995 |
| | ↳ inside `<room>` parts | | | 34,474 | | – |
| | ↳ worn-items `inv` stream | | | 624,413 | | 103,893 |
| | ↳ stow feed `<inv id='stow'>` | | | 153,328 (1,657 of 1,657 stow lines linked) | 0 (0 of 469 linked) | 69,730 |
| | ↳ combat / atmospherics / death / familiar streams | | | 114,974 / 8,596 / 59 / 383 | | |
| | ↳ assess, nested in `<d cmd='look #ID'>` | `<d cmd=…><pushBold/>a <a …>x</a><popBold/></d>` | `<d cmd=…>a x</d>` | 4,852 | 0 | 48 |
| | ↳ main-window narrative | | | 520,995 | 0 | 119,808 |
| | ↳ exp components (maintainer: possible) | | | **0** observed | | |
| | ↳ lines with unbalanced `<a exist>`/`</a>` | | | **0** | | |
| D4 | **Doubled bold** | `<pushBold/><pushBold/>a <a…>x</a><popBold/><popBold/>` | `<pushBold/>a x<popBold/>` | 345,655 pushes = 345,655 pops; **0 triples**; 0 doubled spans without a link inside | 0 / 0 | 2,293 |
| D5 | **`FLAG DESCRIPTION OFF` ignored in `<room>`** (DR game bug) | after `You will no longer see room descriptions.`, `<description>` is still filled | after the same reply, main sends `<style id=""/>  You also see …` with no `roomDesc` preset; the `room desc` component is still sent | every block keeps its description | fixture `dr_legacy_hunt.xml:1603-1716` (8 room views with no description) | GS follows the setting |

### 1.3 Same in both dialects (no hiding needed)

| Suspected difference | Evidence it is the same |
|---|---|
| `<resource picture="0"/>` | legacy fixtures 39 (on `roomName` lines), rich 53,663; always `picture="0"` in DR |
| streamWindow `main`/`room` subtitles with ` (uid)` | rich 51,714 / 51,718; legacy fixtures 28 / 27 |
| `<nav rm='…'/>` | both (fixture `dr_legacy_hunt.xml:1692`) |
| percWindow text `Name  (N roisaen)` / `(Indefinite)` | same shape in the legacy session and in rich |
| clearStream/pushStream percWindow | rich 18,266 clear / 18,260 push; legacy 3,815 / 3,815 |
| stow feed with no `<container>` mid-session | identical apart from the links (D3) |
| `<closeDialog id='AimTimerDialog'/>`, `<spell exist='spell'>`, `<castTime>`, `<right exist=… noun=…>` | present in the legacy fixtures too |
| `(dead)` / `which appears dead` | both wordings in both dialects (legacy fixtures 24 / 4) |
| `<crtrStatus>` before `Also here:` | legacy fixture `dr_legacy_hunt.xml:1437` |
| exp components wrapped in `<preset id='whisper'>` | both |

### 1.4 Cannot be compared (no legacy capture): risks, not findings

- **Login header:** `<settings client="1.0.1.26">`, 17 streamWindow declarations, 6 injury radios and `compDef`s. No legacy
  DR login was captured.
- **Speech:** rich has `<pushStream id="talk"/><preset id='speech'>You politely say</preset>, "…"` plus a main-window copy.
  The legacy corpus has no speech.
- **Thoughts:** Wizard's `translate_thoughts` expects `[` right after `<pushStream id="thoughts"…>` (`lib/common/markup.rb:208`).
  Rich puts `<preset id='thought'>` there [inf: the Wizard thought rewrite never fires on rich].
- **Locate / remote view:** rich Locate is a bare `<resource picture="0"/><room>…</room>` with no familiar push, no components
  and no subtitle. The legacy shape is unknown.
- **GemStone:** the GS logs show one stream (`roomName` style, `<dir>`, links, `<roommeta>`). Every front end ignores `<roommeta>`.

---

## 2. Front-end impact

### 2.1 Who receives what

| Front end | `$frontend` | Handshake path | Stream on Lich `main` | Lich v5.23.0 and later |
|---|---|---|---|---|
| Saga | `saga` | Lich's (since #1858 Lich replaces Saga's own `/P:SAGA` string too) | rich | rich, unchanged |
| Frostbite (`--frostbite`) | `frostbite` | Lich discards Frostbite's `/FE:STORMFRONT` line and sends its own (`lib/main/main.rb:772-783`) | **rich, no rewrite** | rich, rewritten to the legacy shape |
| Wizard/Avalon | `wizard`/`avalon` (GSL) | Lich sends its own (`lib/main/main.rb:756-766`) | **rich, no rewrite** | rich, rewritten, then `sf_to_wiz` as before |
| Mudlet | from the launch flags (Lich detects Mudlet by its launcher command, not by `$frontend`) | Lich sends its own | **rich, no rewrite** | rich, rewritten unless capabilities are declared |
| ProfanityFE (headless, `--without-frontend`) | `profanity` | Lich's own string (`lib/main/main.rb:703-725`); Profanity sends only `SET_FRONTEND_PID` | **rich, no rewrite** | rich, rewritten; unchanged with `--rich-stream` (ProfanityFE #267, v1.1.0) |
| Genie as a detachable client | `genie` | Lich's own string | **rich, no rewrite** | rich, rewritten |
| Genie via proxy | `genie` | forwards Genie's `FE:WRAYTH /VERSION:1.0.1.22 …` (`lib/main/main.rb:843-847`) | legacy | rich (#1724), rewritten |
| Lichborne (default) | `stormfront` | forwards Genie's string | legacy | rich (#1724), rewritten |
| Warlock3 via proxy | `unknown` (launched as `ruby lich.rbw -g host:port`) | forwards `/FE:WRAYTH /VERSION:1.0.1.28 …` | legacy | rich (#1724), rewritten |
| Wrayth | `stormfront` | forwards its own | legacy | rich (#1724), rewritten |

Details per front end are on [Front-End Client Strings Through Lich](https://github.com/elanthia-online/lich-5/wiki/Front-End-Client-String-Handling-Through-Lich).

### 2.2 Per-feature verdicts on the raw rich stream

Citations are file:line in each front end's repository. T1 to T5 are the transforms in §3.5.

| Feature | Genie4 | Frostbite | ProfanityFE before v1.1.0 | Warlock3 | Wizard/Avalon (`sf_to_wiz`) |
|---|---|---|---|---|---|
| **D1 `<room>` in main** | **Broken.** Unknown elements emit no text (`Core/Game.cs:2659-2686`); title, description, objects and exits are lost, and triggers on the title or `Obvious paths` never fire | **Broken.** Unknown top-level element dropped with its text (`xmlparserthread.cpp:128-142`) | **Broken.** One jammed line (`game_text_processor.rb:248`, `tag_handlers.rb:124-136`); LOOK leaves the room window on the last room; Locate goes to main. Native reader in ProfanityFE #259 (v1.1.0) | Cosmetic: one run-on line with no title highlight (`WraythProtocolHandler.kt:319-337`); `^Obvious` triggers fail [inf] | `translate_room` only knows the legacy shape (`lib/common/markup.rb:245-255`); title and description not highlighted [inf] |
| Room window / variables | OK (components and subtitle, `Core/Game.cs:1410-1442`, `1682-1744`) | OK (components, `xmlparserthread.cpp:335-363`) | OK on moves (`room_assembler.rb:357-405`) | OK | n/a |
| **D2 compass** | **Broken:** icon blank, `$north`…`$out` = 0 (`Core/Game.cs:2340-2507`) | **Broken:** compass and automapper, which hashes `<compass><dir>` (`xmlparserthread.cpp:238-251`, `gamedatacontainer.cpp:182-188`) | **Broken:** dark after every move (`tag_handlers.rb:275-281`). Compass from exits in ProfanityFE #263 (v1.1.0) | **Broken:** the empty compass blanks it every move (`CompassHandler.kt:7`) | OK [inf]: exits come from Lich's parser as GSL codes |
| **D3 links** | **Broken:** `room objs`/`players` link text leaks into main; text inside nested `<preset>`/`<d>` printed twice (`Core/Game.cs:1704-1732`, `1636-1673`) | Cosmetic: `<a href="">`, not clickable, bold lost (`xmlparserthread.cpp:383-384`) | **Broken:** gags match the raw line (`line_filter.rb:68`), 14 of 52 template gags miss. Fixed in ProfanityFE #261 (v1.1.0) | OK: clickable via `_menu #id` (`AHandler.kt:14-29`); unknown whether DR answers `_menu` | OK: every tag stripped |
| **D4 doubled bold** | **Broken:** `$monstercount` = 0, `$monsterlist` empty (regex `<pushBold />([^<]*)<popBold />`, `Core/Game.cs:2562-2618`) | **Broken:** `ROOM_MONSTERS_BOLD` gets a leading `<span class="bold">` (`gamedatacontainer.cpp:210-219`) [exec] | OK (bold stacks) | **Broken:** `$monstercount` counts 2 per creature (`WslMonsterCount.kt:10-18`) [inf] | Doubled GSL bold codes |
| **D5 description off** | shows description | shows | **Broken**; workaround in ProfanityFE #266 (v1.1.0) | shows | shows |
| Handshake identity | `FE:WRAYTH /VERSION:1.0.1.22` (no leading `/`) | `/FE:STORMFRONT /VERSION:1.0.1.26` | none (`SET_FRONTEND_PID`) | `/FE:WRAYTH /VERSION:1.0.1.28` | n/a |

- **Wrayth** is closed source, so there is no evidence. [inf] As Simutronics' reference client it renders GemStone
  `<a exist>` menus, but nothing shows it knows DragonRealms' `<room>`. The catalog gives it no capabilities.
- **Saga** renders all of the above natively.
- **GemStone:** no front end above needs a GS transform. GS links and `<dir>` are what GS front ends already get. Every
  transform is DragonRealms-only.

**Bypass paths that never reach the client fan-out** (they matter for mixed sessions):
- `respond`/`_respond` write to the primary client *and* all detachables (`lib/global_defs.rb:1761-1796`).
- XMLParser writes Wizard's GSL codes straight to the primary client (32 sites, e.g. `lib/common/xmlparser.rb:916`).
- The detachable attach push sends `<compass><dir>` built from `XMLData.room_exits` (`lib/dragonrealms/detachable_client_init.rb:82-85`).

---

## 3. Where Lich adapts output

### 3.1 The downstream pipeline

1. `process_server_string` (`lib/games.rb`): `clean_serverstring` (combat/atmospherics repair, split room-objs buffering).
2. `process_xml_data`: Ox SAX feeds XMLParser; `Script.new_downstream_xml(raw)`; `strip_xml` → `Script.new_downstream(lines)`.
   `strip_simple` already gives scripts the legacy room shape (`lib/common/markup.rb:135-141`).
3. `Inventory.observe`.
4. `process_downstream_hooks`: `DownstreamHook.run`, then the capability-dependent rewrites (§3.5).
5. Finishing steps keyed on `$frontend`: room-number display (`process_room_information`), the Genie/Frostbite subtitle UID
   strip, the prompt-time `process_room_display`, `sf_to_wiz` for GSL, the sentinel.
6. `send_to_client`: to every registry client, or to the primary client when none is attached. While any detachable client is
   attached, the primary gets no game output (pre-existing since #1459; `respond` still reaches it).

Before #1726, steps 4 and 5 key every decision on the global `$frontend` and write the same bytes to every client.

### 3.2 Invariant: scripts see one stream

- **Transforms run only after `DownstreamHook.run`, at the client fan-out.** XMLParser, `downstream_xml`, `downstream` and every
  hook see the rich stream unchanged, whatever is attached. `DRRoom`/`GameObj`, Flags and scripts behave the same for a Genie
  user and a Saga user.
- Hook output is transformed too. A hook that injects `<a href=…>` (dr-scripts `textsubs.lic:27`) must not be stripped, so the
  link transform removes only `<a exist=…>`.
- **Consumers keyed on link-free raw text are fixed in the script, not hidden.** Hiding them only for non-Saga clients would
  make script behaviour depend on the front end.
- **Do not** move the transforms before the hooks.

### 3.3 Capabilities and per-client sets

A transform runs **unless** the client's set has the capability, so `unknown` front ends (Warlock, ad-hoc clients) get the
full legacy treatment by default.

| Capability | Meaning when present | Transform skipped | PR |
|---|---|---|---|
| `room_element` | renders `<room>`, builds its own compass | T1 + T2 | #1708 (T2 added in #1721) |
| `game_links` | renders `<a exist>` | T3 | #1722 |
| `double_bold` | tolerates `<pushBold/><pushBold/>` | T4 | #1722 |

**Catalog defaults:** only Saga has all three. Genie, Frostbite, Wrayth/StormFront (which is how Lichborne identifies),
Profanity, Wizard/Avalon and unknown front ends have none. Mudlet has no catalog entry of its own; it gets whatever its launch
flags select, which has none of the three. Profanity gets none because a released build and a
rich-stream build both resolve to `profanity`.

**Where a client's set comes from (#1726)**, highest priority first:
1. **The client's declaration**, a control line on its own connection, consumed by Lich and never sent to the game:
   ```
   SET_FRONTEND_CAPS room_element game_links double_bold
   ```
   - It sits beside the existing `SET_FRONTEND_PID` intercept in `handle_detachable_client`; the primary client loop accepts it too.
   - The command is case-sensitive; names are not, and may be separated by spaces, tabs or commas. Unknown names are ignored and logged.
   - A bare `SET_FRONTEND_CAPS` declares the empty set: the full legacy shape. (`SET_FRONTEND_CAPS none` does the same, but logs `none` as an unknown name.)
   - A declaration **replaces** the catalog set (it does not add to it), and a later line replaces an earlier one, from the next server line. Since v5.24.0 this works per category: a line replaces the rewrites only when it names a rewrite, and the feeds (`script_list`) only when it names a feed ([Front-End Capability Declaration](https://github.com/elanthia-online/lich-5/wiki/Front-End-Capability-Declaration#feeds)).
   - **Lich sends no reply**, because any reply bytes would change the stream.
   - A Lich without #1726 forwards the line to the game as an unknown command, so clients must gate it.
2. **`--frontend-caps=LIST`** (comma-separated, empty = empty set): for every client that has not declared.
3. **The catalog** entry for `$frontend`. A client that never declares gets exactly today's behaviour.

**Implementation (#1726):**
- Each `SynchronizedSocket` carries `declared_capabilities`, written by the client's reader thread as one frozen Array and read
  once per line by the game thread.
- `process_downstream_hooks` groups the clients from the mutex-guarded registry snapshot by capability set, runs the rewrites
  (`rich_stream_rewrite`, which never mutates its input) once per distinct set, then the `$frontend`-keyed finishing steps
  (`finish_client_line`) once per distinct result. Most lines have no `<room>`, link or doubled bold, so every set yields the
  same string and the line is finished once.
- **Wizard/Avalon sessions ignore declarations**, because `sf_to_wiz` keeps state across lines.
- `respond`, the attach push and the detach rule are unchanged.
- PID-to-process-name detection was rejected: Profanity runs as `ruby`, Saga as Electron, Warlock as Java.

### 3.4 What stays session-wide

- `DownstreamHook.run`.
- Room-number insertion (`process_room_information`/`modify_room_display`), which works on either shape; the legacy rewrite
  keeps the modified `<name>`.
- XMLParser, including `room_exits`, filled from `<d>` in `room exits` for both dialects (`lib/common/xmlparser.rb:1497-1499`).
- The description-flag state (§3.5 T5), which comes from server text.

### 3.5 The transforms

Applied in this order. T5 runs once for every client, before the clients are grouped; T1 to T4 run once per capability set:

| # | Transform | Runs when | PR (all merged; released in v5.23.0) | Evidence it yields legacy |
|---|---|---|---|---|
| T5 | **Description off**: while the game's last reply said descriptions are off, empty `<description>` in blocks for the character's **own** room | user opt-in `;display descflag` (setting `Lich.follow_description_flag`, off by default), DR only | #1725 | legacy fixture `dr_legacy_hunt.xml:1603-1716`; all 48,933 rich blocks sent with the flag off carry a description [log] |
| T1 | **`<room>` → legacy lines** (`RoomBlock.legacy_shape`; markup inside each part is kept) | set lacks `room_element` | #1708 | replay of a rich capture with 34 rooms through `lich.rbw --pipe` gives the legacy layout for Wrayth, Genie, Profanity and Frostbite [exec] |
| T2 | **Compass from exits**: after a rewritten view of the character's own room, emit `<compass><dir value="x"/>…</compass>` from the `<d>` exits (an exitless room gets an empty compass) | set lacks `room_element`, and the front end isn't GSL | #1721 | 36 of 36 legacy exits-line/compass pairs match the short-direction order [exec]; replays of 6 DR logs plus the Locate capture (5,308 room views) |
| T3 | **Strip game links**: remove `<a exist=…>` and its `</a>`, per-string stack, keeping `<a href>`; a stray `</a>` is kept | set lacks `game_links`, DR only | #1722 | `Also here: Universalist <a…>PlayerA</a>.` → `Also here: Universalist PlayerA.` |
| T4 | **Collapse doubled bold**: `<pushBold/><pushBold/>`→`<pushBold/>`, `<popBold/><popBold/>`→`<popBold/>` | set lacks `double_bold`, DR only | #1722 | Genie's creature regex finds 0 of 337,590 bold creatures on raw `room objs` and all 337,590 after T3+T4 [exec] |
| T6 | Existing quirks: subtitle UID strip, prompt-time room display, `sf_to_wiz`, sentinel | unchanged | – | – |

**Why this order:**
- T5 edits the block before it is reshaped.
- T1 needs the raw `<room>`; T2 is emitted with it.
- T3/T4 run after T1, because `legacy_shape` keeps inner markup, and before `sf_to_wiz`, which turns every bold into a GSL code.
- `sf_to_wiz`'s `translate_room` needs T1's `<style id="roomName" />…<style id=""/>`.

**Own room vs remote view (T2, T5).** A Locate sends a bare `<room>` for another room. It gets no compass and keeps its
description. A block counts as the character's room when the room number in its name is `XMLData.room_id`, or, with no number,
when its exits equal `XMLData.room_exits`.

Example output (T1+T2+T3+T4 on a rich line; anonymised) [exec]:
```
<resource picture="0"/><style id="roomName" />[Ice Grottos, Cavern] (1000001)
<style id=""/><preset id='roomDesc'>Shifting beams of light filter down.</preset>  You also see <pushBold/>a jeol moradu<popBold/> (dead), an ice-edged sword and some junk.
<crtrStatus exist="100000001" hostile="1" disengaged="1" dead="1"/>Also here: Mountaineer PlayerA.
Obvious exits: <d>north</d>, <d>west</d>, <d>northwest</d>.
<compass><dir value="n"/><dir value="w"/><dir value="nw"/></compass>
```

Linked creatures in story, combat and assess text carry a **single** bold in the rich stream, where legacy had them plain. A set
without `double_bold` loses that bold too (`Markup.strip_link_bold`, part of #1722), so those lines also match legacy.

**Not hidden on purpose:** `<resource>`, `<nav>`, subtitles, percWindow, stow/`<container>` and `<crtrStatus>` (same in both
dialects, §1.3); talk/thoughts routing (no legacy capture; front ends route unknown streams generically).

### 3.6 Performance

**[exec]** Ruby 3.x, 180,012 rich lines (23.6 MB) from one rich session, user CPU:

| Run | User CPU |
|---|---:|
| no-op `dup` | 0.10 s |
| T3 | 0.44 s |
| T4 | 0.14 s |
| T1+T2 | 0.29 s |
| all | 0.75 s, about 4 µs/line |

A busy rich DR character produces about 44,000 lines an hour, so the rewrites cost well under 1 s of CPU an hour per non-Saga
capability set, and nothing for Saga. Cheap `include?` checks skip most lines. The parser path is untouched.

---

## 4. Phased plan and current state

| Plan step | Scope | PR | State |
|---|---|---|---|
| 1 | `<room>` → legacy layout for front ends without `room_element` | [lich-5 #1708](https://github.com/elanthia-online/lich-5/pull/1708) | merged, released in v5.23.0 |
| 2 | T2 compass synthesis inside the legacy rewrite | [lich-5 #1721](https://github.com/elanthia-online/lich-5/pull/1721) | merged, released in v5.23.0 |
| 3 | T3 + T4 behind `game_links` / `double_bold` | [lich-5 #1722](https://github.com/elanthia-online/lich-5/pull/1722) | merged, released in v5.23.0 |
| 4 + 5 | Per-client capability sets, `SET_FRONTEND_CAPS`, `--frontend-caps` | [lich-5 #1726](https://github.com/elanthia-online/lich-5/pull/1726) | merged, released in v5.23.0 |
| 6 | T5 description-off filter, `;display descflag` | [lich-5 #1725](https://github.com/elanthia-online/lich-5/pull/1725) | merged, released in v5.23.0 |
| 7 | ProfanityFE declares `room_element game_links double_bold` with `--rich-stream` | [ProfanityFE #267](https://github.com/elanthia-online/ProfanityFE/pull/267) | merged to `main`, released in ProfanityFE v1.1.0 |
| 8 | Proxy client-string rewrite, kill switch `--keep-fe-string` / `Lich.keep_fe_string` | [lich-5 #1724](https://github.com/elanthia-online/lich-5/pull/1724) | merged, released in v5.23.0 |

**Stacking and merge order:**
- #1708 sits on the rich-stream parser stack (#1701 to #1707). #1721 is on #1708, #1722 on #1721, and #1724, #1725 and #1726
  each on #1722.
- #1722 should merge with or after #1726. Until #1726 lands, every non-Saga front end, a rich-stream Profanity included, gets
  the legacy shape.
- **#1724 must not land before #1721 and #1722.** Without them it hands Genie a stream that drops its room view and zeroes
  `$monstercount`, and Lichborne an empty compass and phantom creatures.
- ProfanityFE #267 depends on lich-5 #1726 and #1722, and is meant to merge after ProfanityFE #261 to #264, so everything it
  declares is handled. Without a client change, `--frontend-caps=room_element,game_links,double_bold` at Lich launch does the same.

**Payoff once all of this ships:** every DragonRealms session parses one dialect, and the legacy-only parser paths become
removable.

---

## 5. Decisions taken since the design

- **Split `<room>` blocks are not handled.** None was observed (0 of 53,663), so the hold-and-reassemble logic tried during
  review of #1708 was removed. A split block would reach the front end raw.
- **No separate compass capability.** The compass is part of the `room_element` rewrite, since a front end that renders `<room>`
  builds its own. Wizard/Avalon get no compass line: they take exits as GSL codes, and after `sf_to_wiz` the line would only be a
  blank line. Locate views get none (this closes the design's remote-view risk).
- **Capability names:** `game_links` and `double_bold` (studies of individual front ends had proposed `links`, `bold_nesting`
  and `compass_from_exits`).
- **The description filter is a user setting, not a capability.** The design proposed a `description_flag` capability on by
  default for legacy front ends. #1725 made it an opt-in toggle, `;display descflag`, off by default. When on, it applies to
  every front end: Saga gets `<description></description>`, legacy front ends get the legacy description-off line, Wizard gets
  its GSL codes without the description. The `room desc` component is left alone, and scripts still see the description.
  Its starting state is unknown until the game sends one of the two replies.
- **ProfanityFE needs no handshake change.** Profanity runs Lich `--without-frontend`, so it already receives the rich stream;
  it only needs to declare what it reads (#267, `--rich-stream`, off by default; it was written before any released Lich had #1726).
- **Declarations replace the catalog set** rather than adding to it, and **Lich sends no acknowledgement**. A client cannot
  detect whether its Lich honoured the line.
- **The detach rule stays.** The primary client still gets no game output while a detachable is attached; #1726 did not
  change it.
- **The proxy rewrite is not DragonRealms-gated.** GemStone's stream is the same under either identity, so #1724 changes nothing
  there; the stream transforms stay DR-only. The kill switch is `--keep-fe-string` (one launch) or `;e Lich.keep_fe_string = true`
  (every launch), not the `--legacy-stream` name the design proposed.

---

## 6. Risks and unknowns

| # | Risk / unknown | Why it matters | How to close |
|---|---|---|---|
| R1 | No legacy DR login, speech, thoughts, Locate or familiar-view capture (§1.4) | A rich-only shape there would leak through unhidden | One legacy session with login, `say`, ESP, Locate, PERC |
| R2 | Wrayth's handling of `<room>` and doubled bold is unknown (closed source) | Catalog defaults for `stormfront` may be too strict or too loose | Manual test before #1724 moves Wrayth to rich |
| R3 | Does DR answer `_menu #id` under the Saga identity? | Decides whether Warlock could declare `game_links`; until then it gets T3 (safe) | Live test |
| R4 | Bare percWindow refresh / combat with no `pushStream` in one rich session | [inf] not a dialect difference in these logs; possibly a Lich repair step or a hook | Reproduce with `;log --xml streams` |
| R5 | Exp components may carry links or doubled bold (maintainer: possible; 0 observed) | T3/T4 are context-free, so they cover exp anyway | none |
| R6 | T5's starting state is unknown until the game sends a reply | Descriptions show until the first toggle | Accept |
| R7 | Bypass paths (`respond`, XMLParser GSL writes, attach push) still use the global `$frontend` | Lich-originated text in mixed sessions is formatted for one front end (pre-existing) | Out of scope |
| R8 | Scripts that echo captured raw XML send rich tags to clients via `respond` | They bypass the rewrites | Low; documented |
| R9 | A split `<room>` block, if the server ever sends one | It would reach legacy front ends raw (§5) | Add reassembly only if one is observed |
