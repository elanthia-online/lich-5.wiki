# The DragonRealms "rich" XML stream: a guide for front-end developers (and the LLMs helping them)

*Written 2026-10-16. Read it alongside your own captures; the server can change without notice.*

This guide is for developers of Genie, Frostbite, ProfanityFE, Warlock, Mudlet packages and similar clients who know the
legacy Wrayth/StormFront XML. It describes what DragonRealms (DR) sends when the client identifies as **Saga**, which this guide
calls the **rich** stream, how it differs from the **legacy** stream, and how to handle it. GemStone (GS) has sent a closely
related dialect for a long time; §2.17 lists the differences.

**Evidence labels used throughout**
- **Observed (n)**: seen in real captures; n is a count from them.
- **Maintainer**: stated by the lich-5 maintainer (who runs the characters) in answer to a direct question; not visible in the logs.
- **Code**: read in lich-5 or front-end source, not seen in the stream.
- **Unverified**: neither seen nor confirmed. Treat it as a possibility, not a fact.

**Evidence base**
- **DR rich:** 108 `;logxml` captures from 2026-10-16 (3,087,175 lines, 8 characters, hunting, crafting, idling, moving).
- **DR legacy:** 8 captures from the same day (214,898 lines). The character idled in one room, so these show no moves and no
  creatures. For moves, combat and the room layout the guide therefore also uses the anonymised legacy fixtures in lich-5
  (`spec/fixtures/streams/dr_legacy_*.xml`, captured 2026-10-03 to 10-15) and ProfanityFE's `spec/fixtures/room_pipeline/dr_*`.
- **GS:** 15 captures from 2026-10-15 (about 415,000 lines, recorded with Lich sending the Saga client string).
- **One extra DR rich capture** (2026-10-16 14:26): FLAG DESCRIPTION OFF/ON and a Moon Mage Locate.
- **Every example below is anonymised.** Player names, character names, item descriptions, object ids and room numbers are
  placeholders (`PlayerA`, `100000001`, `-200000001`, `[Ice Grottos, Cavern] (1000001)`; area and creature names are real public game text). Tag structure, attribute order,
  quoting and spacing are copied from real lines. Long text is shortened with `…`.
- **The captures pass through Lich**, which logs the server stream before it changes anything, with one exception: Lich's
  inline-experience feature rewrites `exp` component lines in place, and those lines are logged after the rewrite. The guide shows
  no exp text for that reason.

---

## 0. TL;DR

1. The rich stream is chosen by the **client string** sent right after the login key: `/FE:WRAYTH /VERSION:saga-0.10.4 /P:SAGA /XML`.
   Lich's main branch has sent this by default since 2026-10-15 for Wizard/Avalon, Frostbite, Mudlet and `--without-frontend`
   (which includes headless ProfanityFE and Genie as a detachable client). Released Lich v5.22.0 still sends the legacy string.
2. In the main window, a room view becomes **one line**: `<resource picture="0"/><room><name>…</name><description>…</description><exists>…</exists><players>…</players><exits>…</exits><extra></extra></room>`.
   It replaces the legacy `roomName` style line, the `roomDesc` preset line, the players line, the exits line and the `<compass>` line.
3. The room **components** (`room desc/objs/players/exits/extra`) and the `<nav>`/`streamWindow` subtitle lines still come
   before the block on a move, exactly as in legacy.
4. **No compass line.** The rich stream never sends `<compass><dir value=…/></compass>`. The only `<compass>` is an empty
   one inside the `room exits` component. Derive the compass from the `<d>` tags in `<exits>`.
5. Objects, creatures and players are wrapped in `<a exist="id" noun="noun">text</a>` links almost everywhere: room objects
   and players, story text, combat, assess, speech, thoughts and the inventory feeds. `noun` is often **not** the last word
   of the text, and can be a pronoun's referent (`noun="moradu">it</a>`).
6. Creatures in the room-objects listing get **doubled bold** (`<pushBold/><pushBold/>a <a …>jeol moradu</a><popBold/><popBold/>`).
   Everywhere else a linked creature has single bold; in the legacy captures, creatures in ordinary action lines are plain text.
7. `<crtrStatus exist="id" …="1"/>` carries creature state (dead, prone, stunned…). Legacy sends it too; what is new is that its
   `exist` id now matches a link in the objects list, so you can tie a state to a named creature.
8. **Game bug (confirmed):** on the rich stream DR ignores `FLAG DESCRIPTION OFF`. Descriptions keep coming in both the block and the
   `room desc` component. If you want the setting honoured, hide them yourself.
9. **Never assume one dialect per session.** A rich session still sends component-only room refreshes with no `<room>` line,
   some rich sessions go hours without a `<room>`, and a client behind Lich may get either dialect depending on Lich's version and settings.
10. Keep parser state across lines: streams and multi-line pushes span lines. (`<room>` blocks never did in the logs: 0 of 53,663 split.)

---

## 1. Getting the rich stream

### 1.1 The handshake

After the login key line, the client sends one line naming itself. The server picks the XML dialect from it.

| Sender | Client string (line after the key) | Dialect it gets |
|---|---|---|
| Saga, and Lich main since #1700 (`Frontend::CLIENT_STRING`) | `/FE:WRAYTH /VERSION:saga-0.10.4 /P:SAGA /XML` | rich (**Observed**) |
| Lich ≤ v5.22.0 default, and Lich main before #1700 | `/FE:WRAYTH /VERSION:1.0.1.28 /P:WIN_UNKNOWN /XML` | legacy (**Observed**) |
| Genie 4 (hard-coded) | `FE:WRAYTH /VERSION:1.0.1.22 /P:WIN_UNKNOWN /XML` (no leading `/`) | legacy (**Code**) |
| Frostbite (direct) | `<c>/FE:STORMFRONT /VERSION:1.0.1.26 /P:WIN_UNKNOWN /XML` | legacy (**Code**) |

- `/FE:WRAYTH` and `/XML` are the same in both legacy and Saga strings. Only `/VERSION:` and `/P:` differ.
- **Unverified:** whether the server keys on `/P:SAGA`, on the `saga-` version prefix, or on both. Lich's `--fe-version`
  can send `/VERSION:<anything> /P:SAGA`. What the server does with such a mix has not been captured.
- After the client string, Lich also sends two `<c>` ready lines and `_injury 2`, `_flag Display Inventory Boxes 1`,
  `_flag Display Dialog Boxes 0` (**Code**). Nothing shows these are required for the rich stream.

### 1.2 Through Lich: which front end gets what

Lich either sends its own client string or forwards the front end's.

| Front end and launch mode | Lich main (since #1700, 2026-10-15) | Lich v5.22.0 (released 2026-10-08) |
|---|---|---|
| Wizard / Avalon (GSL path) | rich: Lich discards the FE's string and sends its own | legacy |
| Frostbite with `--frostbite` | rich: Lich discards Frostbite's string and sends its own | legacy |
| Mudlet | rich | legacy |
| `--without-frontend` (ProfanityFE headless, Genie as a detachable client, any detachable client) | rich | legacy |
| Genie, Warlock, Wrayth and any other front end connecting through Lich's proxy with its own handshake | legacy: Lich forwards the FE's own string | legacy |

All rows are **Code** (lich-5 `lib/main/main.rb`, `lib/common/frontend.rb`). The ProfanityFE row is also **Observed**: a
Profanity session's logs show the rich stream.

- **Front ends that cannot parse `<room>` lose the room text in the main window.** Lich main passes `<room>` through
  unchanged. Open lich-5 PR #1708 would rewrite it to the legacy layout for front ends that don't declare a `room_element`
  capability. Even then it would not add the `<compass>` line, and links and doubled bold would still pass through. So handle
  both layouts whatever Lich you target.
- Detachable clients all receive the stream that the primary session negotiated (**Code**).

### 1.3 Telling the dialects apart from the stream

There is no in-band "dialect" marker. `<settingsInfo client="…"/>` reports the character's stored client-settings record,
not the handshake: a DR rich login showed `client="1.0.1.26"`, and the GS rich logs show `client="1.0.1.28"`.
`<settingsInfo>` arrives only at login (**Observed**: 3 in all logs, each on line 5 of a login; **Maintainer**: never mid-session).

Detect by content, per feature, and keep looking:

| Signal | Legacy DR | Rich DR | GS |
|---|---|---|---|
| `<a exist=… noun=…>` in `room objs` / `room players` components | never (0 in all legacy captures) | nearly always (24,589 of 24,589 non-empty player lists linked) | yes |
| `<pushBold/><pushBold/>` | never | in every bold room-objects listing | in inline "You also see" text |
| `<room>…</room>` | never | on moves, LOOK, Locate, flag toggles | never |
| `<style id="roomName" />` main-window line | yes | never (0) | yes |
| `<compass><dir value=…/>` | yes, after each room shown in main | never (0) | yes |
| `<container id='stow' …>` at login | Unverified (no legacy login captured) | yes | yes |
| `<roommeta …/>` | no | no | yes |

- **The most reliable DR signal is the first `<a exist>` link in a room component or the worn-inventory stream.** At a real
  rich login it comes within a few lines: line 14 of the burst, in the worn-items stream.
- `<room>` alone is a poor signal. One rich session went about 10 hours without a `<room>`: the character never moved or
  looked, and only "observe" virtual-room refreshes arrived (§2.15).
- Links alone mean "rich" only on DR. GemStone sends links and has no `<room>` (§2.17).

### 1.4 GemStone

GemStone has sent the linked, doubled-bold dialect for a long time and does not switch dialect by handshake (**Maintainer**).
The GS captures were made under the Saga string, so a GS capture under the legacy string has not been examined.
GemStone never sends `<room>`: the block is DR-only.

---

## 2. Reference: every difference

### 2.0 Summary

| # | Area | Legacy DR | Rich DR | Rich frequency (2026-10-16) |
|---|---|---|---|---|
| 2.1 | Main-window room view | 4–5 lines: `roomName` style, `roomDesc` preset + objects, players, exits, `<compass>` | one `<room>` line | 53,663 blocks; 51,714 navs |
| 2.2 | Room components and move order | sent | sent, same order | 51,713 move/refresh sets |
| 2.3 | Object/creature/player links | none | `<a exist noun>` | 2,047,948 links; 37.6% of lines |
| 2.4 | Bold | single, on objects lines and combat results | doubled in objects lists, single on linked creatures elsewhere | 345,655 doubled pairs; 151,529 single-bold links |
| 2.5 | Objects/players text | plain names | linked; player titles outside the link | — |
| 2.6 | `<d>` tags | `<d>` exits, `<d cmd>` assess | same, plus `<d cmd>` wrapping a bold link | 215,631 `<d>`, 8,410 `<d cmd>` |
| 2.7 | Compass | `<compass><dir…/></compass>` line | none; empty `<compass></compass>` inside `room exits` only | 0 `<dir>` |
| 2.8 | Inventory feeds | plain text | linked; `<container id='stow'>` at login; headers can name other containers | 14,675 worn lists; 1,657 stow bursts |
| 2.9 | `<crtrStatus>` | sent; tied to creatures by order only | sent; `exist` matches the link | 346,432 tags |
| 2.10 | Spell window, combat | pushed | pushed; spell push often delayed; one session sent both unpushed | 18,259 refreshes; 128,684 combat pushes |
| 2.11 | Login burst / `streamWindow` | — | full declaration set (listed) | per login |
| 2.12 | Injury radios | Unverified | 6 radios, `_injury N -1` | per login |
| 2.13 | Entities, quoting | same rules | same rules, links add attributes | — |
| 2.14 | Room descriptions | honours FLAG DESCRIPTION | **ignores it (game bug)** | 48,933 blocks with a description while OFF |
| 2.15 | Remote and virtual rooms | Locate as legacy view | Locate as `<room>` with no nav; observe as components only | — |

### 2.1 The `<room>` block

**Legacy main window** (fixture, anonymised):
```
<resource picture="0"/><style id="roomName" />[Ice Grottos, Cavern] (1000001)
<style id=""/><preset id='roomDesc'>Shifting beams of light filter …</preset>  You also see <pushBold/>a jeol moradu<popBold/> (dead), an ice-edged sword and some junk.
<crtrStatus exist="100000001" hostile="1" disengaged="1" dead="1" sleeping="1" prone="1"/>Also here: Mountaineer PlayerA and Chieftain PlayerB.
Obvious exits: <d>north</d>, <d>west</d>, <d>northwest</d>.
<compass><dir value="n"/><dir value="w"/><dir value="nw"/></compass><prompt time="1790000000">&gt;</prompt>
```

**Rich main window** (one physical line, wrapped here for reading):
```
<resource picture="0"/><room><name>[Ice Grottos, Cavern] (1000001)</name><description>Shifting beams of light filter …</description>
<exists>You also see <pushBold/><pushBold/>a <a exist="100000001" noun="moradu">jeol moradu</a><popBold/><popBold/> (dead),
 an <a exist="100000002" noun="sword">ice-edged sword</a> and some junk.</exists>
<crtrStatus exist="100000001" hostile="1" disengaged="1" dead="1" sleeping="1" prone="1"/>
<players>Also here: Mountaineer <a exist="-200000001" noun="PlayerA">PlayerA</a> and Chieftain <a exist="-200000002" noun="PlayerB">PlayerB</a>.</players>
<exits>Obvious exits: <d>north</d>, <d>west</d>, <d>northwest</d>.</exits><extra></extra></room>
```

Shape facts (**Observed**, all 53,663 blocks, 7 characters):
- **One block per physical line, always whole.** Nothing follows `</room>`. The line always starts `<resource picture="0"/><room>`,
  and `<room>` never has attributes.
- **All six children, always in this order:** `name, description, exists, players, exits, extra`. None repeats, none is
  self-closing (an empty one is `<players></players>`), none is nested or mis-nested.
- `<name>` is always `[Area, Title] (digits)`. **Maintainer:** a name without `[…]` can happen in edge cases. Not seen.
- `<description>` was never empty, even with FLAG DESCRIPTION OFF (§2.14), and holds no tags. **Maintainer:** an empty one is
  possible but not normal.
- `<exists>` starts `You also see` or is empty (39,456 empty). It holds `<a>` and doubled `<pushBold/>`/`<popBold/>` only.
- `<players>` starts `Also here:` or is empty (50,948 empty). It holds `<a>` only.
- `<exits>` starts `Obvious paths:` (50,876) or `Obvious exits:` (2,787), and holds `<d>` only. `Obvious paths: none.` and
  `Obvious exits: none.` have no `<d>` at all (913).
- `<extra>` was always empty.
- **Between parts:** 0 to 17 `<crtrStatus …/>` tags sit between `</exists>` and `<players>` (2,616 blocks, 8,452 tags).
  Nothing else ever appears between parts: no text, no stream or style tags.
- No XML entities occur in room lines. Apostrophes are raw (`[Jeol'gelvmoraen, …]`).
- **Split blocks:** none in the logs (0 of 53,663). The maintainer treats the logs as authoritative, so lich-5 does not
  handle split blocks; if one is ever captured, see §3.1.

**When a `<room>` line arrives** (**Observed**):
- after the components on every move (below);
- for a LOOK, with no `<nav>` before it;
- right after `You will now see room descriptions.` / `You will no longer see room descriptions.`, the game re-sends the view;
- for a Moon Mage Locate: the *located* room arrives as a `<room>` with no `<nav>`, no subtitle and no components (§2.15);
- 80 `<room>` lines followed a text line instead of the `room extra` component (e.g. a flying-broom message, or
  `You pause for a moment to ponder your next command.`).

### 2.2 Room components and the move sequence (unchanged, plus the block)

A rich move, line by line (**Observed**; descriptions shortened):
```
You run southeast.
<nav rm='1000002'/>
<streamWindow id='main' title='Story' subtitle=" - [Ice Grottos, Cavern] (1000002)" location='center' target='drop'/>
<streamWindow id='room' title='Room' subtitle=" - [Ice Grottos, Cavern] (1000002)" location='center' target='drop' ifClosed='' resident='true'/>
<component id='room desc'>Lined in an immense layer of ice, …</component>
<component id='room objs'>You also see <pushBold/><pushBold/>a <a exist="100000003" noun="moradu">jeol moradu</a><popBold/><popBold/> and some junk.</component>
<crtrStatus exist="100000003" hostile="1" disengaged="1"/><component id='room players'>Also here: Chieftain <a exist="-200000003" noun="PlayerC">PlayerC</a>.</component>
<component id='room exits'>Obvious exits: <d>north</d>, <d>east</d>.<compass></compass></component>
<component id='room extra'></component>
<resource picture="0"/><room><name>[Ice Grottos, Cavern] (1000002)</name>…</room>
<component id='room players'>Also here: Chieftain <a exist="-200000003" noun="PlayerC">PlayerC</a>.</component>
<prompt time="1790000001">&gt;</prompt>
```
- Up to the `room extra` component this is the legacy sequence. The legacy stream then sends its 4–5 main-window lines where
  the rich stream sends the one `<room>` line.
- After the block, the game re-sends `room players` (as legacy does after its `<compass>` line). In 1,789 cases it re-sends
  `room objs` instead, with the next line carrying `<crtrStatus …/>` tags and `room players`.
- **Lines carrying a room component** (398,648 rich): alone 368,299. `<crtrStatus…/>` batch + `room players` 12,152.
  `<popStream id="combat" />` + `room objs` 16,710, + `room players` 1,356. A double `<popStream id="combat" />` + `room objs` 124.
  Story text + `room objs` on the same line 6 (example: `<pushBold/>A <a …>bone wyvern</a><popBold/> hunches forward … walks southeast, …<component id='room objs'>…</component>`).
- **Components never span lines** (0 of 3.7M lines, every dialect and game). There are never id-less or nested components.
- The rich login also declares `<compDef id='room creatures'/>`, but no `room creatures` component was ever sent.
- The `room exits` component carries the empty `<compass></compass>` in both dialects.

### 2.3 `<a exist="…" noun="…">` links

```
Legacy:  A jeol moradu melts away, its remains soaked up by the ground.
Rich:    <pushBold/>A <a exist="100000004" noun="moradu">jeol moradu</a><popBold/> melts away, its remains soaked up by the ground.
```
- **Attributes:** always exactly `exist` and `noun`, in that order, double-quoted (2,047,948 of 2,047,948 DR links). No
  `href`, no `coord`, no `cmd`. GS adds `coord` on exit links and has 4 `href` links (§2.17).
- **Ids** (**Observed**): player links have negative ids (51,669 of 51,669 in player lists). Creature and object links have
  positive ids. DR accepts `#<id>` in commands, and the stream itself uses this form in `<d cmd='look #100000004'>`.
- **Where links occur in rich DR:** `room objs`/`room players` components and the `<exists>`/`<players>` parts; story text;
  the combat stream (128,477 linked lines); assess (3,248 of 4,694 lines); atmospherics (4,744 of 9,958); thoughts (27 of 673);
  speech and whispers (`<preset id='speech'><a …>PlayerA</a> politely says</preset>, "Hello."`); group and bank lines; the worn
  and stow inventory feeds; `In the … you see` and `You rummage …` container listings (792 of 796 and 242 of 242 lines linked).
- **Where links do not occur:** inside `<name>` and `<description>`, in `room desc`, in exits (DR uses `<d>`), in experience
  components, and in plain combat attack lines (`&lt; You gouge your fingers at a jeol moradu.  …`, `* A jeol moradu feints low at you.`).
- **Not every item in a linked list is linked.** "some junk" (45,807) and "some other stuff" (308) are plain text, and one room
  furnishing ("tiny gold bells near the door", 164) never got a link. A rummage line can mix plain and linked items:
  `You rummage through a … lootsack and see a durian branch and a <a exist="100000005" noun="stack">barghest-bone stack</a>.`
- **`noun` is often not the last word of the text.** Items with a trailing phrase: `noun="brooch">achromatic … brooch graced with a … dragon</a>`
  (tens of thousands). Long creature names: 103 creature snapshots, e.g. a panther whose last word is "eyes". **Maintainer:**
  confirmed this is expected. Always use `noun`, never derive it from the text.
- **Pronoun links:** `<a exist="100000004" noun="moradu">it</a>`, `<a … noun="PlayerA">his</a>`, `Appearing to have lost sight of <pushBold/><a … noun="moradu">its</a><popBold/> target`.
  10,333 `noun="moradu">it</a>` alone.
- **A link can end mid-word:** `bobs, lowering <a exist="-200000004" noun="PlayerD">him</a>self into a smaller target.`
  Never insert a space or a break around a link.
- **`noun` can carry a leading space:** `noun=" moth"` (442 attributes, all one creature type). Trim it. The link *text*
  never starts with a space, but it can contain a double space (`void-black  moth`).
- `<right exist=… noun=…>` / `<left exist=…>` hand tags are **not new**; legacy sends them too.

### 2.4 Bold: doubled and single

| Context | Legacy | Rich DR |
|---|---|---|
| Creature in `room objs` component / `<exists>` part | `<pushBold/>a jeol moradu<popBold/>` | `<pushBold/><pushBold/>a <a …>jeol moradu</a><popBold/><popBold/>` |
| Creature in story/combat text | usually unbolded plain text | `<pushBold/>a <a …>jeol moradu</a><popBold/>` |
| Creature in assess | `<d cmd='look #id'>a jeol moradu</d>` | `<d cmd='look #id'><pushBold/>A <a …>jeol moradu</a><popBold/></d>` |
| Combat result line | `<pushBold/>PlayerA's greatsword lands a heavy strike …<popBold/>` | same shape; no links inside in the samples checked |

- **Doubled bold appears only in room-objects listings.** 345,655 doubled pairs in 54,380 lines, which is exactly the 51,764
  bold `room objs` components plus the 2,616 `<room>` lines with creatures. It was never seen anywhere else, and never single there.
- **The article sits inside the bold, outside the link:** `a ` 336,525, `an ` 611, `the ` 28, none (named NPCs) 39. It is never
  capitalised in the objects list, and no bold text other than the article sits outside a link there.
- Use a **depth counter** for bold, not a toggle: a toggle unbolds the creature after the first `<pushBold/>`.
- **Maintainer, open:** whether the server may stop doubling, and if so whether the article stays inside the bold. Code that
  treats one and two levels alike survives either way.
- Status text follows the creature outside the bold: `(dead)`, `(immobile)` and `that is caught in a cage of swirling darkness` occur in
  both dialects; `which appears dead` was seen in rich objects lists (205, including the run `which appears dead and some junk.`).

### 2.5 Room objects, players and exits text

- **Objects:** `You also see <item>, <item> and <item>.` in both dialects. Rich links each item (§2.3) and double-bolds creatures (§2.4).
- **Players:** legacy `Also here: Mountaineer PlayerA and Chieftain PlayerB.`; rich `Also here: Mountaineer <a …>PlayerA</a> and Chieftain <a …>PlayerB</a>.`
  - Titles (one or more words, can include apostrophes) stay **outside** the link. Status stays after it: `PlayerA who is hiding`,
    `PlayerB who is emanating a benevolent holy aura`, `(…)` forms.
  - 0 unlinked player names in 24,589 rich lists (**Maintainer:** believes an unlinked player can't occur).
  - Split names on the links, not on the text separators. Titles are multi-word (`Death's Messenger`, `True to Life`) and sit between the
    separator and the link; text-based splitting has dropped titles after ` and ` (lich-5 parked item P1).
- **Exits:** identical text in both dialects (`Obvious paths:` / `Obvious exits:`, `<d>` per direction). The rich stream just never
  follows them with `<compass>`.

### 2.6 `<d>` direction and command tags

- `<d>north</d>` in exits and `<d cmd='…'>…</d>` in assess exist in **both** dialects. They are not new. Rich sessions also showed
  `<d cmd>` in help text (`[Use <d cmd='inventory help'>INVENTORY HELP</d> for more options.]`).
- New in rich assess: `<d cmd='look #id'>` wraps bold and a link, `<d cmd='look #id'><pushBold/>A <a exist="id" noun="moradu">jeol moradu</a><popBold/></d>`,
  and player targets are linked inside `<d>`: `<d cmd='look #-200000001'><a exist="-200000001" noun="PlayerA">PlayerA</a></d>`.
  Your `<d>` handler must accept child elements.
- Exit directions seen in `<exits>`: north, northeast, east, southeast, south, southwest, west, northwest, up, down, out.

### 2.7 Compass

- **Legacy:** a `<compass><dir value="n"/>…</compass>` line follows the main-window exits line of every room shown in main
  (39 of 39 in the legacy fixtures, brief and description-off views included). A room sent as components alone (no main-window
  view) has no `<compass>` line.
- **Rich:** 0 `<dir>` tags in 108 files. All 51,706 `<compass>` tags are the empty `<compass></compass>` inside the `room exits` component.
- **Handling:** after a `<room>` (or a `room exits` component, if you light the compass from components), map each `<d>` text to a
  compass value. The legacy values observed: n, ne, e, se, s, sw, w, nw, up, down, out.
  ```
  north→n  northeast→ne  east→e  southeast→se  south→s  southwest→sw  west→w  northwest→nw  up→up  down→down  out→out
  ```
  Clear the compass on `Obvious …: none.` If a `<d>` text isn't in the table, ignore it, don't crash.
  - **Unverified:** whether the legacy compass ever lists a direction the exits line doesn't (hidden exits, `(**)` rooms,
    rooms with the room window disabled). For automappers that hash the direction set, check against a paired capture.

### 2.8 Inventory and stow feeds

**Worn list** (both dialects send the same frame; rich links each item):
```
<clearStream id='inv' ifClosed=''/><pushStream id='inv'/>Your worn items are:
  a <a exist="100000010" noun="cloak">deeply hooded cloak</a>
  <a exist="100000011" noun="gauntlets">some plate gauntlets</a>
<popStream/>
```
- 14,675 rich lists, all linked; 1,252 legacy lists, all plain. A list is never empty and never mixes linked and plain items.
- The worn-list `pushStream` arrives before the stream's first link (line 13 vs line 14 of a login), so a client detecting the
  dialect from links sees the first list before it knows the dialect.

**Stow container feed:**
```
Legacy: <clearContainer id="stow"/><inv id='stow'>In the pack:</inv><inv id='stow'> a soft gem pouch</inv>…
Rich:   <clearContainer id="stow"/><inv id='stow'>In the <a exist="100000020" noun="pack">pack</a>:</inv><inv id='stow'> a <a exist="100000021" noun="pouch">soft gem pouch</a></inv>…
```
- `<inv id='stow'>` and `<clearContainer>` are **not new**. Legacy sends them as plain text.
- **The rich login sends the stow container** (**Observed**, 1 DR rich login; GS does the same):
  `<exposeContainer id='stow'/><container id='stow' title="My Pack" target='#100000020' location='right' save='' resident='true'/><clearContainer id="stow"/><inv id='stow'>In the <a exist="100000020" noun="pack">pack</a>:</inv>…`
  The `target` id equals the header link's id. Whether legacy logins send it is unverified.
- Every burst is exactly one `clearContainer`, then one header with exactly one link, then items (DR 2,126 bursts, GS 3,043).
  Items look like ` a <a>…</a>`, ` an <a>…</a>` or ` <a>…</a>`, with nothing after the link on DR. No burst was empty.
  **Maintainer:** a header always follows `clearContainer`, and two containers never share a burst.
- **The header can name another container.** When another character hands you their pack and something is taken out of it,
  the stow feed lists *that* pack under `In the <a exist="OTHER_ID" noun="pack">pack</a>:` (15 refreshes for 13 different packs
  in one session, 44–191 items each). File each feed under the container its header links, not blindly under the stow container.
- **Unverified:** whether DR re-sends `<container id='stow'>` when the player changes stow container mid-session.
- `<inventoryManager id='…' room='…'><i id='…' loc='worn,player' name="…" long="…" weight='…'/>…` arrives in both dialects.
  Lich's `_inventory manager` command triggers it. It is not a dialect difference.

### 2.9 `<crtrStatus>`

```
<crtrStatus exist="100000001" hostile="1" disengaged="1" dead="1" sleeping="1" prone="1"/>
```
- Sent in **both** DR dialects, at the same places (rich adds the slot inside `<room>`). Legacy creatures carry no id, so legacy can pair a status with a creature
  only by stream order. In rich, `exist` equals the creature's link id.
- **DR flags** (346,432 tags): hostile, disengaged, dead, sleeping, prone, immobile, stunned, webbed, hidden, flying, sitting.
  Every value is `"1"`. An absent flag means "not set": `="0"` never occurs, and prone→cleared happens 1,247 times.
  DR sends no `health`/`maxhealth`.
- Common sets: `exist hostile disengaged` 151,490; `exist hostile` 79,498; `… immobile` 39,969;
  `dead disengaged hostile prone sleeping` 36,802; `dead disengaged hostile sleeping` without prone 2,712 (dead does not always imply prone).
  No creature went from dead back to alive.
- **DR placement:**
  - on the line after a `room objs` component, before the next prompt, one tag per creature (337,179 creatures in 51,764 updates);
  - inside `<room>` between `</exists>` and `<players>`;
  - in the legacy layout, leading the players line (or the exits line when there are no players);
  - about 1.3% arrive as lone batches at a later prompt;
  - a few batches name ids that the preceding objects list never linked;
  - never inside a `pushStream`.
- **Recommended handling:** key creature state by `exist` id, accept the tag before or after the link, and apply the newest tag as
  the whole state. Precedence for display: dead > sleeping > prone (ProfanityFE #265's choice).

### 2.10 Spell window (`percWindow`) and combat

**Spell refresh, pushed** (both dialects):
```
<clearStream id="percWindow"/>
<pushStream id="percWindow"/>Righteous Wrath  (10 roisaen)
Aura Sight  (Fading)
Rite of Forbearance  (Indefinite)
<popStream/><prompt time="1790000002">&gt;</prompt>
```
- Duration forms seen: `N roisaen`, `N roisan` (singular), `Indefinite`, `Fading`, and `NN%`/`OM` (from fixtures).
- **Rich, delayed push:** in 3,311 of 18,259 refreshes the push came 4 or more lines after the clear, with cast messages,
  vitals and a whole combat block between, and in 1,650 of them a prompt between. The push then rides on the combat pop:
  `<popStream id="combat" /><pushStream id="percWindow"/>Sure Footing  (30 roisaen)`. In the legacy captures the push always
  came within 3 lines. Treat the clear as "pending" until the push arrives, not until the next prompt.
- An empty refresh is a clear followed by a prompt, with no push (a handful of cases, a character with no active spells).
- **One captured rich session (2026-10-15) sent refreshes bare:** the clear, then spell lines with no `pushStream`, and combat
  lines with no `pushStream` either. Every 2026-10-16 rich session pushed both, so the cause is unknown. If you route by stream,
  consider a fallback: after a `percWindow` clear, route lines shaped like `Name  (duration)` to the spell window (ProfanityFE #260).
  Note that EXP skill-table rows also match a loose spell-line pattern; exclude `:`.

**Combat** (both dialects push it; rich adds links):
```
<pushStream id="combat" /><a exist="-200000005" noun="PlayerE">PlayerE</a> fakes <pushBold/>a <a exist="100000006" noun="moradu">jeol moradu</a><popBold/> and moves into a better position.
<pushStream id="combat" />&lt; You gouge your fingers at a jeol moradu.  A jeol moradu badly fails to block …  <pushBold/>The fingers lands a hard hit …<popBold/>
<popStream id="combat" /><prompt time="1790000003">&gt;</prompt>
```
- 128,684 combat pushes in rich. A push can stay open over several lines that carry no tag of their own, until
  `<popStream id="combat" />`.
- Your own attack lines start with `&lt;` (`< You …`), and incoming attacks with `* `. Neither is linked.

### 2.11 Login burst and `streamWindow` declarations

The rich login (**Observed**, one capture), in order:
1. `<mode id="GAME"/>`, `<settings client="…" major="1">` with presets and macros, `<playerID id='…'/>`, `<settingsInfo  client="…" major="…" crc='…' instance='DR'/>` (note the double space).
2. `<app char="PlayerName" game="DR" title="[DR: PlayerName] Wrayth"/>`. The title says "Wrayth" even under the Saga identity.
3. `<streamWindow id="main" …/>`, then `<streamWindow id='inv' title='My Inventory' …/>` followed on the same line by the worn list (§2.8).
4. The stow container: `<exposeContainer id='stow'/><container id='stow' …/>` and its first feed (§2.8).
5. More `streamWindow` declarations: `thoughts`, `logons` (Arrivals), `death`, `assess`, `conversation`, `whispers` and `talk` (both
   `ifClosed='conversation'`), `experience` (Field Experience, followed by the exp `compDef`/`component` set), `group`, `atmospherics`,
   `ooc`, `percWindow` (Active Spells), `combat` (`ifClosed='main'`).
6. The injuries dialog (§2.12), the `<indicator>` set, `<spell>`, `<left>`/`<right>`, `<endSetup/>`, the worn list again, vitals.
7. `<streamWindow id='room' …/>`, `<clearStream id='room'/>`, `<pushStream id='room'/>` + room `compDef`s (`room desc`, `room creatures`,
   `room objs`, `room players`, `room exits`, `room extra`) + `<popStream id='room'/>`.
8. `<nav>`, subtitles, components, the last-login banner, then the first `<room>` line.

**Unverified:** a full legacy DR login was not captured, so a per-window comparison is not possible. On every move both dialects send
`<streamWindow id='main' … subtitle=" - [Name] (N)" …/>` and `<streamWindow id='room' …/>` (51,712 `(N)` subtitles, 10 `(**)`).

### 2.12 Injury dialog radios

Rich DR (**Observed**, every rich login):
```
<radio id="injrRadExt" value="1" text="E Wound" cmd="_injury 0 -1" group="injureMode" autosend="" …/>
<radio id="scarRadExt" … text="E Scar" cmd="_injury 1 -1" …/>   <radio id="bothRadExt" … text="E Both" cmd="_injury 2 -1" …/>
<radio id="injrRadInt" … text="I Wound" cmd="_injury 3 -1" …/>  <radio id="scarRadInt" … text="I Scar" cmd="_injury 4 -1" …/>
<radio id="bothRadInt" … text="I Both" cmd="_injury 5 -1" …/>
```
- GS sends three radios: `injrRad`/`scarRad`/`bothRad` with `cmd="_injury 0|1|2"`.
- **Unverified:** the legacy DR radio set, and how the rich `<image>`/scar data changes when the mode is cycled. Don't hard-code
  GS ids for DR.

### 2.13 Entities and quoting

| | Rich DR | Legacy DR | GS |
|---|---|---|---|
| `&gt;` | prompts, help text | prompts | prompts |
| `&lt;` | own-attack combat prefix (25,121), help text | not seen in the legacy captures (no own attacks captured) | — |
| `&quot;` / `&apos;` | only inside `inventoryManager` attribute values | same | — |
| `&amp;` | never | never | never |

- Quotes and apostrophes in **text** are raw: `"Hello."`, `[Jeol'gelvmoraen, …]`.
- **Attribute quoting varies on the same tag type:** `subtitle=" - [Hermit's Shacks] (N)"` sits in an otherwise single-quoted
  `streamWindow`, and login lines use double quotes. GS sends `picture="…"` and `picture='…'`. Accept both quote styles everywhere.
- Gags and highlights written against `< You …` never match the raw line, which is `&lt; You …`. Decode entities before matching (§3.3).

### 2.14 Room descriptions and the FLAG DESCRIPTION game bug

**Confirmed DR game bug** (**Maintainer**; GS honours the setting). On the rich stream DR ignores `FLAG DESCRIPTION OFF`.
- **Observed:** 960 OFF and 747 ON answers in rich sessions. While OFF, all 48,933 `<room>` blocks had a non-empty `<description>`, and
  48,066 `room desc` components were non-empty. Each such component was followed by a `<room>` before the next prompt.
- **Legacy, for comparison:** after OFF the view line is `<style id=""/>  You also see …` (no `roomDesc` preset), or `<style id=""/>  ` alone
  when there are no objects. A description-on view with no objects ends `…</preset>  ` (two trailing spaces).
- **Workaround:** track the two answer lines `You will no longer see room descriptions.` and `You will now see room descriptions.`
  yourself, and drop `<description>` (and `room desc`) while OFF. The game follows each answer (after a prompt) with a re-sent `<room>`.
- **Remote views:** in the extra capture, a Moon Mage Locate cast with descriptions OFF returned the located room's
  `<room>` **with** its description. Decide for yourself whether your workaround should hide it (it is not the player's room).

### 2.15 Remote and virtual rooms

- **Locate (rich):** a `<room>` line naming another room, with no `<nav>`, no subtitle and no components. A remote view therefore
  looks like a LOOK. Only the name differs from the current room. Legacy Locate (ProfanityFE fixture `dr_locate.xml`) sends the legacy view
  (`roomName` style + `roomDesc` preset + players + exits + `<compass>`), also with no `<nav>`.
- **Observe ("[The Heavens]"), both dialects:** `<nav/>` (no `rm`), subtitles ` - [The Heavens] (**)`, five **empty** components, then
  `<nav rm='…'/>`, the real room's subtitles and components again. There is no `<room>` and no main-window view. A rich client
  that only updates on `<room>` misses nothing here, but one that clears state on `<nav/>` must restore it from the components that follow.
- Familiar views, rooms with no UID inside a `<room>` (`(**)` in `<name>`), and rooms with the room window disabled: **Unverified** on the rich stream.

### 2.16 Things that are *not* new (legacy already sends them)

`<d>` and `<d cmd>`; `<crtrStatus>`; `<right exist>`/`<left exist>`; `<inv id='stow'>` and `clearContainer`; the worn-list `inv` stream;
`pushStream id="combat"`; the pushed `percWindow` refresh; `<resource picture="0"/>` (legacy puts it before the `roomName` style);
the empty `<compass></compass>` inside `room exits`; `<preset id='whisper'>` inside exp components; `inventoryManager`; `Obvious exits:` vs
`Obvious paths:`; the `room objs`/`players`/… components and the `streamWindow` subtitles.

### 2.17 GemStone differences

| | DR rich | GS |
|---|---|---|
| Main-window room view | `<room>` line | legacy layout: `<resource picture="N"/><style id="roomName" />[Name] (N)`, `<style id=""/><style id="roomDesc"/>…<style id=""/>`, objects, players, exits, `<compass>` |
| `<roommeta …/>` | none | every room (11,002): `weather bonfire inside water sanctuary realm climate terrain` |
| Room components | `<component id='room …'>` on main | `<clearStream id='room'/><pushStream id='room'/><compDef id='room desc'>…</compDef>…<compDef id='sprite'></compDef><popStream id='room'/>` |
| Main subtitle | ` - [Area, Title] (N)` | ` - Area, Title - N` (**no brackets**; 11,004 of 11,004) |
| Compass | none | `<compass><dir…/></compass>` after the exits, every room |
| Exits in main | `<d>north</d>` | `<a exist="…" coord="x,y" noun="east">east</a>` (27,959 links with `coord`) |
| Links in descriptions | never | yes (`<a exist="…" noun="doors">bronze double doors</a>`) |
| Bold in room objects | doubled, inside a `component` | the `room objs` component uses `<b> <pushBold/>a <a…>…</a><popBold/></b>`. The inline main-window "You also see" uses doubled `<pushBold/><pushBold/>` |
| `<crtrStatus>` | flags only | always `health` and `maxhealth`, plus flags (hostile, inferior, MiniBoss, flying, sitting, rooted, stunned, immobile, dead, sleeping, prone). Inside `room objs` *before* each creature's bold. About 49% arrive outside room objs as combat updates for creatures already listed |
| Spell list | `percWindow` | `<clearStream id="Spells"/>` + `<stream id="Spells">` (at login). No `percWindow` |
| Creature status text | `which appears dead` | `that appears dead`, `that is lying down`, `that appears stunned` |
| Injury radios | 6, `_injury N -1` | 3, `_injury N` |
| `<resource picture>` | always `"0"` | usually `"0"`. One room sent `4578` in both quote styles |

---

## 3. Parsing pitfalls and recommended handling

### 3.1 Keep state across lines
- Streams: `<pushStream id="combat" />` and `percWindow`/`inv`/`room` pushes span lines until their pop. `<popStream/>` often has
  no id, so keep a stack. The assess stream opens each line with `<popStream/><pushStream id="assess"/>`.
- Bold is a depth, not a flag (§2.4).
- **Split `<room>`:** never seen (0 of 53,663). If you want to be defensive anyway: on `<room>` without `</room>`, keep reading until
  `</room>`, give up at a prompt, and never render the half-block raw. If you build a staged room
  view, clear it at each new `<room>`: a block always carries all six parts, so a stale staged description must not leak into the next room.
- A line can carry several unrelated things: a component plus a `<popStream>`, text plus a component, a `<crtrStatus>` batch plus `room players`.
  Process every element on the line. Never treat "the line" as one event.

### 3.2 Never assume one dialect per session
- Handle **both** room layouts at all times. A rich session sends component-only refreshes (observe), LOOK/Locate `<room>` lines with no `<nav>`,
  and possibly the legacy layout if a proxy rewrites `<room>` (lich-5 #1708).
- Detect features one by one (links seen? `<room>` seen? `<dir>` seen?), never with one session-wide switch. lich-5 #1703 detects
  `links`, `room_element` and `stow_container_tag` separately, and clears them only at `<settingsInfo>`.
- A character can relog under another client mid-day, and a proxy can reconnect. Reset feature detection at `<settingsInfo>`/login.

### 3.3 Gags and triggers vs links
- **Match on decoded, tag-stripped text.** A gag `^A jeol moradu` doesn't match `<pushBold/>A <a exist=… noun="moradu">jeol moradu</a><popBold/>…`,
  and `^< You` doesn't match `&lt; You`. Strip tags and decode entities first, and match against the result.
- **But don't throw away the line's other tags when a text gag fires.** Room components, `dialogData` (vitals, experience bars),
  `<indicator>`, `<prompt>` and `<compass>` often share the line. ProfanityFE #261 found 493 real lines (GS experience bars, DR injury bars,
  the hidden indicator, `room objs`) that a text-only gag emptied. Drop only the matched text and its markup (`pushBold`, `popBold`, `b`, `preset`, `a`, `d`).
- **Gag the `<room>` block part by part,** not as one line. A gag on `^Also here:` should empty `<players>` and leave the name, description and exits alone (ProfanityFE #262).
- With ShowRoomID on (every observed rich block), DR room names end with the room number (`[Area, Title] (N)`), so a name gag anchored with `\]$` never matches.
- Scripts that split listings on `, ` and ` and ` (container contents, `You also see`) must strip links first. Otherwise each item is
  `<a exist=… noun="stack">barghest-bone stack</a>`, and noun extraction fails.
- Name triggers on thoughts, speech or arrivals now see `[Channel][<a …>PlayerA</a>]`, `<a …>PlayerA</a> politely says`. Match the stripped text.

### 3.4 Colour precedence
A link colour on every object would repaint the whole screen. One consistent rule (ProfanityFE #264):
1. Highlights, presets (`speech`, `whisper`, `thought`, `roomName`/`roomDesc`) and bold/`monsterbold` keep their colour under a link.
2. Link colour shows only on text that has no other colour.
3. Room-window and players-indicator code that copies colours must follow the same rule. ProfanityFE's indicator still lets link colour beat a highlight (open there).

Consequences: creatures stay creature-coloured with links on. On GS, a `speech` preset recolours linked speaker names. Item highlights win over links.

### 3.5 Creatures, nouns and ids
- Take the noun from `noun=` (trimmed), never from the last word (§2.3). Pronoun links share the creature's id. Don't count them as extra creatures.
- Counting creatures from the objects list: count the bold **links** (doubled or single), not the bold spans. Frostbite's lazy
  `<span class="bold">(.*?)</span>` returns HTML-polluted names on the doubled form; Genie's monster list is reported empty on it (**Code**).
- Commands can target `#<id>` (`look #100000004`), which also avoids noun collisions between identical creatures.
- Player ids are negative and creature/object ids positive. That is an observation, not a documented contract.

### 3.6 Logging and studying the stream
- Lich `;logxml` without its `streams` option drops every line that starts with a push or pop, which makes refreshes look unpushed and
  streams look missing. Use `streams` when capturing.
- Lich rewrites some lines in place before they reach you or the log: inline experience reformats `exp` components. Compare against the server, not just the log.
- Line wraps in pasted DR output are front-end artifacts. The game sends each line unwrapped.

---

## 4. Machine-readable summary (for LLMs)

```yaml
dialects:
  rich:
    game: DragonRealms
    trigger_client_string: "/FE:WRAYTH /VERSION:saga-0.10.4 /P:SAGA /XML"   # line after the login key
    trigger_token: unverified        # /P:SAGA vs /VERSION:saga-* not isolated
  legacy:
    game: DragonRealms
    client_strings: ["/FE:WRAYTH /VERSION:1.0.1.28 /P:WIN_UNKNOWN /XML", "FE:WRAYTH /VERSION:1.0.1.22 /P:WIN_UNKNOWN /XML", "<c>/FE:STORMFRONT /VERSION:1.0.1.26 /P:WIN_UNKNOWN /XML"]
  gemstone:
    note: "links + doubled bold always; never <room>; maintainer says no dialect switch"
detection:
  in_band_marker: none
  settingsInfo_client_attr: "stored settings record; NOT the handshake"
  per_feature: [links, room_element, stow_container_tag]
  links_signal: "first <a exist=...> in room objs/players or worn inv stream (DR only)"
  reset_on: "<settingsInfo> (login only)"
room_block:                     # DR rich only
  line: '<resource picture="0"/><room>' PARTS '</room>'     # whole on one line; nothing after; never split in the logs
  parts_in_order: [name, description, exists, players, exits, extra]   # all six always; none repeats; never self-closing
  between_exists_and_players: "0..17 <crtrStatus .../>"      # only thing ever between parts
  name: "[Area, Title] (digits)"   # maintainer: may lack [...] in edge cases (unseen)
  description: "plain text, no tags; sent even when FLAG DESCRIPTION OFF (game bug)"
  exists: "'' | 'You also see ' items '.'; tags: <a>, <pushBold/>x2, <popBold/>x2"
  players: "'' | 'Also here: ' (title* <a>Name</a> status?) joined ', '/' and ' '.'; tags: <a>"
  exits: "'Obvious paths: '|'Obvious exits: ' (<d>dir</d> joined ', ' | 'none') '.'; tags: <d>"
  extra: "always empty (observed)"
  sent_when: [after move components, LOOK (no nav), flag description toggle, Locate remote view (no nav, no components)]
  replaces_legacy_lines: [roomName style line, roomDesc preset + objects line, players line, exits line, compass line]
  grammar_ebnf: |
    room_line   = '<resource picture="' DIGITS '"/>' '<room>' name desc exists crtr* players exits extra '</room>' ;
    name        = '<name>' TEXT '</name>' ;
    desc        = '<description>' TEXT '</description>' ;
    exists      = '<exists>' ( 'You also see ' item_list '.' )? '</exists>' ;
    crtr        = '<crtrStatus exist="' ID '"' ( ' ' FLAG '="1"' )* '/>' ;
    players     = '<players>' ( 'Also here: ' player_list '.' )? '</players>' ;
    exits       = '<exits>' ( 'Obvious paths: ' | 'Obvious exits: ' ) ( d_list | 'none' ) '.' '</exits>' ;
    extra       = '<extra>' '</extra>' ;
    item        = creature | object | plain_text ;
    creature    = '<pushBold/><pushBold/>' article? link '<popBold/><popBold/>' status_text? ;
    object      = article? link ;
    link        = '<a exist="' ID '" noun="' NOUN '">' TEXT '</a>' ;   (* NOUN may have a leading space *)
    d_list      = '<d>' DIR '</d>' ( ', ' '<d>' DIR '</d>' )* ;
tags:
  a:            {attrs: [exist, noun], new_in_rich: true, notes: "noun != last word often; pronoun text; may end mid-word; GS adds coord/href"}
  pushBold:     {doubled: "only in room objs component and <exists>", single: "linked creature elsewhere"}
  room:         {new_in_rich: true, dr_only: true}
  compass:      {rich: "only empty, inside room exits component", legacy: "<compass><dir value=.../></compass> after main exits line"}
  dir:          {rich: never, values_legacy: [n, ne, e, se, s, sw, w, nw, up, down, out]}
  d:            {both_dialects: true, rich_assess: "<d cmd='look #ID'> may contain <pushBold/> and <a>"}
  crtrStatus:   {both_dialects: true, dr_flags: [hostile, disengaged, dead, sleeping, prone, immobile, stunned, webbed, hidden, flying, sitting], values: '"1" only; absent = cleared', gs_extra: [health, maxhealth, inferior, MiniBoss, rooted]}
  container:    {rich_login: "<container id='stow' title=... target='#ID' .../>", target_equals_header_link: true}
  inv:          {stow: "<inv id='stow'>In the <a ...>noun</a>:</inv> then (<inv id='stow'> a <a>..</a></inv>)*; header may name a different container"}
  pushStream_percWindow: {rich: "may come many lines (even prompts) after the clear; one session sent none (bare)"}
  pushStream_combat:     {rich: "links inside; own attacks '&lt; You', incoming '* '; one session unpushed"}
  roommeta:     {gs_only: true}
  radio:        {dr_rich_ids: [injrRadExt, scarRadExt, bothRadExt, injrRadInt, scarRadInt, bothRadInt], cmd: "_injury 0..5 -1", gs_ids: [injrRad, scarRad, bothRad]}
entities: {seen: ["&gt;", "&lt;", "&quot; (attrs only)", "&apos; (attrs only)"], never: ["&amp;"], text_quotes: raw}
rules:
  - "Handle both room layouts at all times; detect features independently."
  - "Derive the compass from <exits> <d> text in rich."
  - "Count bold depth; never toggle."
  - "Use noun= (trimmed) and exist= ids; never parse the noun from text."
  - "Match gags/triggers on entity-decoded, tag-stripped text; keep non-text tags of gagged lines."
  - "Gag <room> per part."
  - "Key creature state by crtrStatus exist id; newest tag is the full state; dead > sleeping > prone."
  - "Treat a percWindow clear as pending until its push; fall back to spell-line shape if no push ever comes."
  - "Hide <description>/room desc yourself while FLAG DESCRIPTION is OFF (DR game bug)."
  - "Hold a <room> without </room> until it closes or a prompt arrives."
```

---

## 5. What is not verified

| Item | Status |
|---|---|
| Which handshake token selects the rich stream (`/P:SAGA` vs `/VERSION:saga-…`) | Unverified |
| GS under a legacy client string | Unverified. The maintainer says GS doesn't switch |
| Split `<room>` blocks | 0 observed in 53,663; treated as not occurring (logs authoritative) |
| `<name>` without `[…]`, empty `<description>`, `<name>` with ShowRoomID OFF on the rich stream | Maintainer: possible (first two). Not observed |
| Rooms with no UID (`(**)`) inside `<room>`; familiar views; rooms with the room window disabled; Locate/PEER beyond one Locate | Unverified |
| Legacy DR login (whether it sends `<container id='stow'>`, its window declarations, injury radios) | Not captured |
| Injury-mode cycling and scar images on the rich stream | Unverified |
| `IconSTUNNED`/`IconWEBBED` during a real stun/web on the rich stream | Declared at login; state changes unverified |
| Whether DR re-sends `<container id='stow'>` on a mid-session stow change | Unverified |
| Why one 2026-10-15 session sent unpushed spell refreshes and combat | Unknown. All 2026-10-16 sessions pushed |
| Whether the server stops doubling bold, and where the article goes then | Open |
| Legacy compass vs exits for hidden or non-compass exits (automapper hash parity) | Unverified |
| Mounts, servants/escorts, split `...wait N seconds` room components, ESP channels other than General | Unverified on the rich stream |
| How Saga itself renders or uses `<a exist>` (menus, clicks) | Out of scope / unverified |

---

## Appendix: reference implementations (open PRs as of 2026-10-16)

- **lich-5** (elanthia-online/lich-5):
  - #1700 sets the Saga client string (merged to main).
  - #1701–#1713 parse both dialects. #1707 adds `<room>` parsing (`lib/common/room_block.rb` has the legacy-layout mapping),
    #1708 rewrites `<room>` for front ends without `room_element`, #1709 handles the stow/worn feeds, and #1704 holds the per-game subtitle deltas.
  - `docs/saga-stream-deferred.md` tracks open evidence items (E1–E12) and the parked fixes.
- **ProfanityFE** (elanthia-online/ProfanityFE):
  - #258 rich-stream fixtures;
  - #259 `<room>` block;
  - #260 bare spell refresh;
  - #261 gags on text;
  - #262 per-part room gags;
  - #263 compass from exits;
  - #264 link colour yields;
  - #265 creature state markers;
  - #266 FLAG DESCRIPTION workaround.
