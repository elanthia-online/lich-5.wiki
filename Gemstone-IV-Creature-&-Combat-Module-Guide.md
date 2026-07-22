# Using the Creature and Combat Systems in Lich Scripts (GemStone IV)

A beginner-friendly, complete guide to two closely tied Lich systems:

- **`Lich::Gemstone::Creature`** - what creatures are in your room and what the
  game reports about them (replaces `GameObj.npcs` and `GameObj.targets`).
- **`Lich::Gemstone::Combat::Tracker`** - the engine that watches combat text
  and fills in how much damage each creature has taken, its wounds, and its
  UCS state.

They work as a pair: the Creature module gives you the creatures; the Combat
tracker keeps their fight details up to date. This guide explains both from
scratch and shows how to use them together.

**Applies to:** GemStone IV only. Requires **Lich 5.19.0 or newer** (released
2026-07-17). That release wired the Combat tracker into the current Creature
system (room roster, templates, and structured status flags).

This guide assumes you have never used `GameObj`, `Creature`, or the Combat
tracker before. Every term is explained the first time it appears.

---

## Table of contents

1. [What problem do these solve?](#1-what-problem-do-these-solve)
2. [How the two systems fit together](#2-how-the-two-systems-fit-together)
3. [Quick start](#3-quick-start)
4. [Referencing the modules in your script](#4-referencing-the-modules-in-your-script)
5. [Turning on combat tracking](#5-turning-on-combat-tracking)
6. [The two Creature methods you will use most](#6-the-two-creature-methods-you-will-use-most)
7. [What each result is: the CreatureInstance object](#7-what-each-result-is-the-creatureinstance-object)
8. [Filters: narrowing the list](#8-filters-narrowing-the-list)
9. [Statuses vs classification flags](#9-statuses-vs-classification-flags)
10. [HP tracking (needs the Combat tracker)](#10-hp-tracking-needs-the-combat-tracker)
11. [Wounds and injuries (needs the Combat tracker)](#11-wounds-and-injuries-needs-the-combat-tracker)
12. [UCS tracking (needs the Combat tracker)](#12-ucs-tracking-needs-the-combat-tracker)
13. [Bestiary templates: static facts about a creature](#13-bestiary-templates-static-facts-about-a-creature)
14. [Configuring the Combat tracker](#14-configuring-the-combat-tracker)
15. [How the Combat system works inside (optional reading)](#15-how-the-combat-system-works-inside-optional-reading)
16. [Replacing GameObj: side-by-side](#16-replacing-gameobj-side-by-side)
17. [Gotchas and differences to remember](#17-gotchas-and-differences-to-remember)
18. [Full method reference](#18-full-method-reference)
19. [A complete (illustrative) example](#19-a-complete-illustrative-example)
20. [Cheat sheet](#20-cheat-sheet)

---

## 1. What problem do these solve?

When you play GemStone, monsters (the game calls them "creatures" or "NPCs")
appear in the room with you. Almost any combat or hunting script needs to answer
questions like:

- What creatures are in this room right now?
- Which of them can I attack?
- Is that one dead yet? Stunned? Webbed?
- How hurt is it? Where is it wounded?
- Will it give a skin if I kill it?

For years, scripts answered the first questions with the **`GameObj`** system.
`GameObj` is a general-purpose registry of every "thing" the game tells your
client about: creatures, other players, items on the ground, items in your
hands, and so on. It works, but it was not built for combat, so using it for
combat means writing a lot of careful filtering by hand, and it has no idea how
hurt a creature is.

The **`Creature`** module is a newer, purpose-built system just for the
creatures you fight. The **`Combat::Tracker`** is its companion: it reads the
combat messages scrolling past and records damage, wounds, and special-combat
state onto those creatures. Together they let you write short, clear,
combat-aware scripts.

> **Trust note:** using these systems only reads game state and sends normal
> game commands, so they do not require `;trust`. (You only need trust for file
> access, network access, or GTK windows.)

---

## 2. How the two systems fit together

Think of it as two layers.

**Layer 1 - Creature (always on): who is here, and what the game says about them.**

Lich's XML parser feeds this automatically as you move and fight. You do not
turn it on and you do not register creatures yourself. It gives you:

- the room roster: `Creature.in_room` and `Creature.targets`
- identity: `id`, `noun`, `name`
- the game's own status flags from the `<crtrStatus>` data the server sends -
  hostile, dead, stunned, webbed, prone, and so on, read through `crtr_flag?`
  and `has_status?`
- bestiary reference data through `template`

None of Layer 1 needs the Combat tracker.

**Layer 2 - Combat::Tracker (opt-in): how the fight is going.**

The tracker watches the combat text, works out which creature each attack,
wound, and effect belongs to (by its exact game id), and writes that onto the
matching Creature object. This is what fills in:

- damage and HP estimates: `damage_taken`, `current_hp`, `hp_percent`, `low_hp?`
- wounds by body part: `injured?`, `injured_locations`
- fatal-crit detection: `fatal_crit?`
- UCS state (Unarmed Combat System): `ucs_position`, `ucs_tierup`, `smote?`
- message-driven statuses (effects announced in text rather than in the
  `<crtrStatus>` data)

The tracker does **not** build its own creature list. It reuses the exact same
Creature objects that Layer 1 already tracks, looked up by id. So
`Creature.targets` gives you the creatures, and the tracker keeps their combat
details current.

**The practical consequence:** the Combat tracker is **OFF by default**. If you
read `hp_percent` or `injured_locations` without enabling it, everything will
look like full HP with no wounds, because no damage has been recorded. Turn it
on once with `Combat::Tracker.enable!` (the setting persists per character) and
those fields come alive. See [section 5](#5-turning-on-combat-tracking).

Here is the same idea as a table. "Needs tracker?" means: does this value stay
empty/default until you enable combat tracking?

| What you read | Where it comes from | Needs tracker? |
|---|---|---|
| `Creature.in_room`, `Creature.targets` | XML room data | No |
| `id`, `noun`, `name` | XML | No |
| `crtr_flag?(:hostile)`, `crtr_flag?(:dead)` | XML `<crtrStatus>` | No |
| `has_status?("stunned")` from `<crtrStatus>` | XML | No |
| `valid_target?` | XML (uses the dead flag + name/noun) | No |
| `template` and its fields | bestiary files | No |
| `hp_percent`, `current_hp`, `damage_taken`, `low_hp?` | Combat tracker | **Yes** |
| `injured?`, `injured_locations` | Combat tracker | **Yes** |
| `fatal_crit?` | Combat tracker | **Yes** |
| `ucs_position`, `ucs_tierup`, `smote?` | Combat tracker | **Yes** |
| message-driven statuses | Combat tracker | **Yes** |

---

## 3. Quick start

Put this in a `.lic` file and run it in a GemStone game. It turns on tracking,
then reports what is attackable and how hurt each one is.

```ruby
Creature = Lich::Gemstone::Creature unless defined?(Creature)
Combat   = Lich::Gemstone::Combat   unless defined?(Combat)

# Turn on combat tracking so HP and wounds are populated (persists per character).
Combat::Tracker.enable! unless Combat::Tracker.enabled?

foes = Creature.targets     # hostile, attackable creatures in the room

if foes.empty?
  respond "Nothing to fight here."
else
  respond "There are #{foes.size} things I can attack:"
  foes.each do |c|
    respond "  - #{c.name} (id #{c.id}), HP #{c.hp_percent}%, wounds #{c.injured_locations.inspect}"
  end
end
```

`Creature.targets` returns a plain Ruby Array. If nothing is attackable it is an
empty Array (never `nil`), so `foes.each` is always safe. The rest of this guide
explains each piece.

---

## 4. Referencing the modules in your script

The full names are long, so most scripts create short aliases at the top of the
file:

```ruby
Creature = Lich::Gemstone::Creature unless defined?(Creature)
Combat   = Lich::Gemstone::Combat   unless defined?(Combat)
```

`unless defined?(...)` means "only make this alias if the name is not already
available." In a GemStone session the `Lich::Gemstone` namespace is often
already in scope, so `Creature` and `Combat` may already work on their own. The
lines above are safe either way.

**Every code example in this guide assumes those two alias lines at the top of
your script.** With them, you write `Creature.targets` and
`Combat::Tracker.enable!`. Without them, write the full
`Lich::Gemstone::Creature.targets` and `Lich::Gemstone::Combat::Tracker.enable!`.

### Make sure the feature exists

These methods only exist on Lich 5.19.0 and newer. Check and exit cleanly on
older versions rather than crash:

```ruby
Creature = Lich::Gemstone::Creature unless defined?(Creature)

unless defined?(Creature) && Creature.respond_to?(:targets)
  respond "This script needs Lich 5.19.0 or newer."
  exit
end
```

Or check the version number directly:

```ruby
if Gem::Version.new(LICH_VERSION) < Gem::Version.new("5.19.0")
  respond "This script needs Lich 5.19.0 or newer."
  exit
end
```

---

## 5. Turning on combat tracking

Combat tracking is off until you enable it. You do that in code:

```ruby
Combat::Tracker.enable!     # start watching combat text
```

Two important behaviors:

1. **It persists per character.** `enable!` saves the "on" state for the current
   character. The next time that character logs in, tracking turns itself back
   on automatically. So you usually only call `enable!` once - for example from
   a tiny startup script, or the first time your hunting script runs.
2. **It is safe to call repeatedly.** If tracking is already on, `enable!` does
   nothing. A common guard is:

   ```ruby
   Combat::Tracker.enable! unless Combat::Tracker.enabled?
   ```

To stop tracking (and persist the "off" state):

```ruby
Combat::Tracker.disable!
```

To check the current state:

```ruby
Combat::Tracker.enabled?    # => true / false
```

That is all you need to get HP, wounds, and UCS working. Configuration (thread
count, what to track, fallback HP, and so on) is covered in
[section 14](#14-configuring-the-combat-tracker).

---

## 6. The two Creature methods you will use most

There are two workhorse methods. Both look at the **current room** and both
return an Array of creature objects.

### `Creature.in_room`

Returns **every creature the game is currently tracking in your room**, whether
alive, dead, hostile, or friendly.

```ruby
Creature.in_room       # => [creature, creature, ...] (may be empty)
```

This is the replacement for `GameObj.npcs` ("everything in the room").

### `Creature.targets`

Returns only the creatures that are **hostile to you and valid to attack**.
"Valid to attack" means the module has already thrown out things you should not
swing at: dead creatures, and decoys such as detached tentacles, claws, or
animated illusions.

```ruby
Creature.targets       # => [creature, creature, ...] (may be empty)
```

This is the replacement for `GameObj.targets` ("things I can fight"). Because it
has already done the filtering, "find something to attack" is a one-liner:

```ruby
foe = Creature.targets.first     # nil if there is nothing to attack
```

### Why not just use `GameObj.targets`?

`GameObj.targets` is built from the game client's **currently selected target
list** (the targets your frontend has highlighted). That list is a UI control
and can go stale: it may still list something after it has died, or after you
have walked into a new room, until the client refreshes.

`Creature.targets` does not use the selected-target list at all. It uses the
module's own room roster, which Lich rebuilds from the room information the game
sends, then keeps only creatures flagged hostile and confirmed valid. The result
reflects what is actually in front of you.

---

## 7. What each result is: the CreatureInstance object

Every element of the Arrays above is a **CreatureInstance** - one live creature.
You read information off it by calling methods.

### Identity

```ruby
c = Creature.targets.first

c.id      # => 12345      the creature's exact game id (a whole number / Integer)
c.noun    # => "kobold"   the short noun
c.name    # => "a war-scarred kobold"   the full display name
```

To attack a specific creature, target it by id, because two creatures can share
the same noun:

```ruby
fput "attack ##{c.id}"     # sends: attack #12345
```

The `#` in front of the number is GemStone's way of saying "this exact object,"
which avoids the ambiguity of `attack kobold` when three kobolds are present.

### Is it worth attacking / can it act?

```ruby
c.dead?          # => true if the creature is at 0 estimated HP (see note below)
c.valid_target?  # => true if it is alive and not a decoy/appendage
c.muckled?       # => true if it currently cannot act
```

`muckled?` is true when a creature is webbed, stunned, sleeping, immobilized,
rooted, or dead - the states in which it cannot fight back. This describes the
*creature's* ability to act, not whether *you* should attack it. You often want
to attack muckled creatures, since they cannot retaliate.

> **Note on `dead?`:** `dead?` is HP-based (estimated HP reached zero), so it
> depends on the Combat tracker having recorded enough damage. To ask "did the
> game say this is dead?", prefer `c.crtr_flag?(:dead)` or
> `Creature.in_room(:dead)`, which read the server's own dead flag and work even
> with the tracker off. See [section 17](#17-gotchas-and-differences-to-remember).

### Its statuses, HP, wounds, template

These get their own sections below:

- statuses and flags: [section 9](#9-statuses-vs-classification-flags)
- HP: [section 10](#10-hp-tracking-needs-the-combat-tracker)
- wounds: [section 11](#11-wounds-and-injuries-needs-the-combat-tracker)
- UCS: [section 12](#12-ucs-tracking-needs-the-combat-tracker)
- bestiary template: [section 13](#13-bestiary-templates-static-facts-about-a-creature)

---

## 8. Filters: narrowing the list

Both `Creature.in_room` and `Creature.targets` accept optional **filters** so you
do not have to filter the Array yourself.

A filter is a status name or classification name, given as a symbol or string.
You can pass more than one; they are combined with AND (a creature must match all
of them).

```ruby
Creature.in_room(:dead)               # dead creatures in the room
Creature.in_room(:prone)              # creatures that are prone
Creature.targets(:stunned)            # hostile, attackable, and stunned
Creature.in_room(:mount)              # creatures that are mounts
```

Put `not_` in front of a name to negate it:

```ruby
Creature.targets(:not_stunned)              # hostiles that are NOT stunned
Creature.targets(:not_stunned, :not_prone)  # hostiles that are neither
Creature.in_room(:not_dead)                 # everything in the room that is not dead
```

Because `Creature.targets` already requires hostile and valid, its filters apply
on top of that: `Creature.targets(:not_webbed)` means "hostile, attackable, and
not webbed."

> A positive filter for a name the module does not recognize matches nothing.
> Use the recognized names in the next section.

---

## 9. Statuses vs classification flags

The module tracks two kinds of facts. You do not have to memorize which bucket a
name lives in - `has_status?`, `flag_active?`, and filters all work regardless.

**Statuses** are temporary combat conditions. Check one with
`c.has_status?("name")`, or use the name as a filter.

| Status | Meaning |
|---|---|
| `stunned` | Stunned |
| `immobilized` | Cannot move |
| `webbed` | Held by a web |
| `sleeping` | Asleep |
| `rooted` | Rooted in place |
| `disoriented` | Disoriented |
| `calm` | Calmed |
| `prone` | Knocked down |
| `kneeling` | Kneeling |
| `sitting` | Sitting |
| `flying` | Flying |
| `hovering` | Hovering |

The statuses above come through the server's `<crtrStatus>` data and work with
the tracker off. Additional message-driven statuses (such as `bind`, `web`,
`entangle`, `hypnotism`, `sleep`, `blind`, `sunburst`, and `poisoned`) are
recorded by the Combat tracker when it sees the matching game text.

**Classification flags** are relationship or type facts, not temporary states.
Check one with `c.crtr_flag?(:key)`, or use the key as a filter. These come from
the server and work with the tracker off.

| Flag | Meaning |
|---|---|
| `hostile` | Hostile to you |
| `disengaged` | Has disengaged from combat |
| `dead` | Dead |
| `sympathetic` | Sympathetic |
| `ascended` | Ascended creature |
| `inferior` | Inferior (weaker) variant |
| `ascension_boss` | Ascension boss |
| `mini_boss` | Mini-boss |
| `challenging` | Challenging variant |
| `rider` | A mounted rider |
| `mount` | A mount |

If you just want a yes/no across both buckets, use `flag_active?`:

```ruby
c.flag_active?(:stunned)   # true whether "stunned" is a status or a flag
c.flag_active?(:hostile)   # true if hostile
```

---

## 10. HP tracking (needs the Combat tracker)

`GameObj` has no idea how hurt a creature is. With the Combat tracker enabled,
the `Creature` module estimates it by adding up the damage a creature takes and
comparing it to a maximum.

```ruby
c.hp_percent    # 0-100, or nil if unknown
c.current_hp    # estimated HP remaining
c.max_hp        # estimated maximum HP
c.damage_taken  # total damage the tracker has recorded
c.low_hp?       # true at or below 25 percent
c.low_hp?(10)   # true at or below 10 percent
c.dead?         # true at 0 estimated HP
```

Where does `max_hp` come from? The module tries the creature's bestiary template
first (see [section 13](#13-bestiary-templates-static-facts-about-a-creature)).
If the type is not catalogued, it falls back to the tracker's `fallback_max_hp`
setting (default 350), and finally to a built-in default. So the numbers are
good estimates, not exact server truth. You can change the fallback:

```ruby
Combat::Tracker.set_fallback_hp(500)
```

A common use is finishing off wounded creatures first:

```ruby
foe = Creature.targets.min_by { |c| c.hp_percent || 100 }
```

`min_by` picks the lowest HP percent. The `|| 100` treats unknown HP as full, so
unknowns are attacked last.

> **Reminder:** with the tracker off, `damage_taken` stays 0, so `hp_percent`
> reads 100 for everything and `dead?` is always false. Enable the tracker
> ([section 5](#5-turning-on-combat-tracking)) for these to be meaningful.

---

## 11. Wounds and injuries (needs the Combat tracker)

When the tracker sees a critical hit, it records a wound on the matching
creature at the right body part, using Lich's existing critical-rank system to
decide the severity (a "wound rank").

```ruby
c.injured?(:head)         # => true if the head is wounded (rank 1 or higher)
c.injured?(:head, 2)      # => true if the head wound is rank 2 or higher
c.injured_locations       # => [:head, :rightArm]   all wounded parts
c.injured_locations(3)    # => wounded parts at rank 3 or higher
c.injuries                # => { head: 2, rightArm: 1 }   raw wound map
c.fatal_crit?             # => true if the creature was killed by a fatal crit
```

`fatal_crit?` is useful because a creature can die from a fatal critical hit
without its HP bar reaching zero. If you rely only on HP, you can miss that it is
already dead; checking `fatal_crit?` (or the server dead flag,
`crtr_flag?(:dead)`) catches it.

The valid body-part names are:

```
abdomen  back  chest  head  neck  nerves
leftArm  rightArm  leftLeg  rightLeg
leftHand rightHand leftFoot rightFoot  leftEye  rightEye
```

Example - focus attacks on a creature you have already wounded:

```ruby
wounded = Creature.targets.select { |c| c.injured_locations.any? }
foe = wounded.first || Creature.targets.first
fput "attack ##{foe.id}" if foe
```

---

## 12. UCS tracking (needs the Combat tracker)

UCS is the Unarmed Combat System (brawling / martial arts). If you fight
unarmed, the tracker follows three UCS facts per creature.

```ruby
c.ucs_position   # => 1, 2, or 3, or nil    your positioning tier against it
c.ucs_tierup     # => an attack type, or nil the follow-up it is vulnerable to
c.smote?         # => true if crimson mist (smite) is currently on it
```

Position tiers map to the in-game words:

| Tier | Word |
|---|---|
| 1 | decent |
| 2 | good |
| 3 | excellent |

A higher position tier means you are set up for stronger finishing techniques.
UCS facts expire on their own after a short time (position after about two
minutes, smite after about fifteen seconds), so a `nil` result can simply mean
"no recent info."

Example:

```ruby
foe = Creature.targets.first
if foe && foe.ucs_position
  respond "#{foe.noun}: UCS position #{foe.ucs_position}" +
          (foe.ucs_tierup ? ", vulnerable to #{foe.ucs_tierup}" : "")
end
```

---

## 13. Bestiary templates: static facts about a creature

A **template** is reference data about a creature *type* (all kobolds of a kind
share one template), separate from a specific live creature. Reach it from a live
creature with `c.template`, or look one up by name with
`Lich::Gemstone::CreatureTemplate["kobold"]`.

Always guard template access with the safe-call operator `&.`, because a creature
type may not be catalogued (in which case `template` is `nil`):

```ruby
t = c.template
if t
  respond "#{c.noun}: level #{t.level}, family #{t.family}, up to #{t.max_hp} HP"
end
```

Useful template fields:

| Field | Meaning |
|---|---|
| `t.name` | Canonical name |
| `t.level` | Creature level (Integer) |
| `t.family` | Creature family/grouping |
| `t.type` | Type string |
| `t.size` | Size |
| `t.max_hp` | Maximum HP for the type (feeds `Creature#max_hp`) |
| `t.undead` | Whether it is undead |
| `t.areas` | Areas where it appears (Array) |
| `t.attack_attributes` | Its attacks (physical, bolts, spells, maneuvers) |
| `t.defense_attributes` | Its defenses (DS, TD values, immunities) |

Three "does it have" questions return `true`, `false`, or `nil`. Here `nil`
means "not catalogued / unknown," which is different from `false`:

```ruby
t.has_blood?   # true / false / nil
t.has_bones?   # true / false / nil
t.muggable?    # true / false / nil
```

Treasure questions live under `t.treasure`:

```ruby
t.treasure.has_coins?      # carries coins
t.treasure.has_gems?       # carries gems
t.treasure.has_boxes?      # carries a box
t.treasure.has_skin?       # yields a skin
t.treasure.blunt_required? # must be killed with a blunt weapon
```

Example - only skin creatures the bestiary says are skinnable:

```ruby
Creature.in_room(:dead).each do |corpse|
  next unless corpse.template&.treasure&.has_skin?
  fput "skin ##{corpse.id}"
end
```

---

## 14. Configuring the Combat tracker

`Combat::Tracker.configure` merges settings and saves them for the current
character. You rarely need to touch these - the defaults are sensible - but here
is the full list.

```ruby
Combat::Tracker.configure(track_wounds: true, track_ucs: true, max_threads: 2)
```

| Setting | Default | Meaning |
|---|---|---|
| `enabled` | `false` | Master on/off. `enable!` sets this true. |
| `track_damage` | `true` | Record damage, which drives HP estimates. |
| `track_wounds` | `true` | Record critical wounds by body part. |
| `track_statuses` | `true` | Record message-driven status effects. |
| `track_ucs` | `true` | Record UCS position/tierup/smite. |
| `max_threads` | `2` | Worker threads. `1` processes synchronously; `>1` uses a background pool. |
| `debug` | `false` | Verbose `[Combat]` logging. |
| `buffer_size` | `200` | Max game lines buffered between prompts. |
| `fallback_max_hp` | `350` | Max HP assumed when a creature has no template. |
| `cleanup_interval` | `100` | Prune the creature registry every N processed chunks. |
| `cleanup_max_age` | `600` | During cleanup, drop creatures older than N seconds. |

Convenience methods:

```ruby
Combat::Tracker.set_fallback_hp(500)   # same as configure(fallback_max_hp: 500)
Combat::Tracker.fallback_hp            # => 500

Combat::Tracker.enable_debug!          # verbose [Combat] logging on
Combat::Tracker.disable_debug!         # off
Combat::Tracker.debug?                 # => true / false

Combat::Tracker.stats                  # live stats (see below)
```

`Combat::Tracker.stats` returns a Hash describing current activity - whether
tracking is enabled, the buffer size, the settings in effect, and (when running
with threads) how many worker threads are active and what they are processing.
It is handy for debugging performance.

### Two separate debug switches

The two systems each have their own debug output, and they are independent:

```ruby
Creature.debug_on(:changes)     # echo Creature status/flag/registration changes
Combat::Tracker.enable_debug!   # echo Combat parsing/application details
```

`Creature.debug_on` accepts `false`, `true`, `:changes` (changes only), `:all`
(every status snapshot), or `:active` (only active flags).

---

## 15. How the Combat system works inside (optional reading)

You do not need this to use the systems, but it helps when something looks off.

When you call `Combat::Tracker.enable!`, the tracker adds a persistent hook on
the game's downstream text. It buffers lines and, at each game prompt (a natural
break in the flow), processes the buffered chunk - but only if that chunk
actually contains creatures. Processing runs on a small background thread pool
(via the `concurrent` gem) so it does not stall the game, and the tracker prunes
the creature registry periodically to control memory.

The heavy lifting is in a small set of files under `lib/gemstone/combat/`:

| File | Role |
|---|---|
| `tracker.rb` | The public interface you call (`enable!`, `configure`, `stats`, ...). |
| `parser.rb` | Recognizes combat lines and extracts the target creature. |
| `processor.rb` | A state machine (attack -> damage -> look ahead for the crit) that applies results to creatures. |
| `async_processor.rb` | The background thread pool. |
| `defs/attacks.rb`, `defs/damage.rb`, `defs/statuses.rb`, `defs/ucs.rb` | The pattern libraries the parser matches against. |

Two details worth knowing:

- The parser identifies a target from its **bolded XML link** in the game feed
  (the `<a exist="ID" noun="...">name</a>` inside bold tags), so every hit is
  attributed to the exact creature id. That is why the tracker and the Creature
  room roster always line up: they key on the same id.
- Wound severity comes from Lich's existing critical-rank parser (`CritRanks`),
  which is also what other Lich features use to read crits.

The important takeaway for scripting: the tracker never invents a separate list
of creatures. It reads the same objects `Creature.in_room` / `Creature.targets`
return and updates them in place.

---

## 16. Replacing GameObj: side-by-side

The practical heart of the guide. Old `GameObj` patterns and their `Creature` /
Combat equivalents.

| Goal | Old (`GameObj`) | New (`Creature` / Combat) |
|---|---|---|
| Living creatures in room | `GameObj.npcs` (can be `nil`) | `Creature.in_room` (always an Array) |
| Attackable hostiles | `GameObj.targets` (client target list) | `Creature.targets` (room roster, hostile + valid) |
| First thing to attack | `GameObj.npcs.find { \|n\| n.status.nil? }` | `Creature.targets.first` |
| Dead creatures in room | `GameObj.dead` | `Creature.in_room(:dead)` |
| One creature by id | `GameObj.npcs.find { \|n\| n.id == id }` | `Creature[id]` |
| Is it dead? | `npc.status.to_s =~ /dead/` | `c.crtr_flag?(:dead)` |
| Is it stunned? | parse the status string | `c.has_status?("stunned")` |
| Can it act? | (no equivalent) | `c.muckled?` |
| How hurt is it? | (no equivalent) | `c.hp_percent` (needs tracker) |
| Where is it wounded? | (no equivalent) | `c.injured_locations` (needs tracker) |
| UCS position on it | (no equivalent) | `c.ucs_position` (needs tracker) |
| Does it skin? | (no equivalent) | `c.template&.treasure&.has_skin?` |

### Before / after: "find a target"

Old, using `GameObj`. Note the guard needed because `GameObj.npcs` can be `nil`,
and the manual check for a `nil` status (which is how `GameObj` marks "alive"):

```ruby
npcs = GameObj.npcs || []
target = npcs.find { |n| n.status.nil? }
fput "attack ##{target.id}" if target
```

New, using `Creature`. `targets` already excludes dead and decoys and always
returns an Array:

```ruby
target = Creature.targets.first
fput "attack ##{target.id}" if target
```

### Before / after: "attack everything, wounded first"

```ruby
# Old - no HP awareness available
loop do
  npcs = GameObj.npcs || []
  target = npcs.find { |n| n.status.nil? }
  break unless target
  waitrt?
  fput "attack ##{target.id}"
  pause 1
end
```

```ruby
# New - HP-aware (with the Combat tracker enabled)
Combat::Tracker.enable! unless Combat::Tracker.enabled?

while (foe = Creature.targets.min_by { |c| c.hp_percent || 100 })
  waitrt?
  fput "attack ##{foe.id}"
  pause 1
end
```

---

## 17. Gotchas and differences to remember

**1. The Combat tracker is off by default.**
`hp_percent`, `injured_locations`, `fatal_crit?`, and UCS values stay empty until
you call `Combat::Tracker.enable!` once. See [section 5](#5-turning-on-combat-tracking).

**2. `dead?` is HP-based; the server dead flag is authoritative.**
`c.dead?` becomes true only when the tracker has recorded enough damage to reach
0 estimated HP. To ask "did the game report this as dead," use
`c.crtr_flag?(:dead)` or `Creature.in_room(:dead)`, which read the server's own
flag and work even with the tracker off. Creatures can also die from a fatal crit
(`c.fatal_crit?`) without HP hitting zero.

**3. `GameObj.npcs` can be `nil`; `Creature` methods cannot.**
`GameObj.npcs` returns `nil` when the room has no creatures, so
`GameObj.npcs.each { ... }` crashes on an empty room. `Creature.in_room` and
`Creature.targets` always return an Array (empty when nothing is there).

**4. Creature ids are Integers; GameObj ids are Strings.**
`Creature` gives `c.id => 12345` (a number). `GameObj` gives `npc.id => "12345"`
(text). This matters if you compare them:

```ruby
creature.id == gameobj.id      # 12345 == "12345"  => false! never true
creature.id.to_s == gameobj.id # => works if you must bridge the two systems
```

`Creature[id]` is forgiving (it accepts a number or text and converts), but
direct `==` comparisons are not.

**5. Status is not a single string.**
In `GameObj`, `npc.status` is one string (`nil` when alive, `"dead"` /
`"stunned"` otherwise). In `Creature`, a creature can have several statuses at
once, so there is no single status string to match. Use `c.dead?`,
`c.has_status?("stunned")`, `c.crtr_flag?(:hostile)`, or `c.statuses` instead of
matching a string with a regular expression.

**6. `Creature.in_room` is the room; `Creature.all` is everything.**
`Creature.in_room` gives the creatures in your current room. `Creature.all` gives
every creature the module is still tracking, including ones that have already
left the room (kept briefly for after-the-fact wound reports). For "what is in
front of me," always use `in_room` or `targets`.

**7. Settings persist per character.**
Enabling tracking or changing settings saves them for the current character and
reloads next login. If tracking seems already on when you did not expect it, a
past session enabled it.

**8. GemStone IV only, Lich 5.19.0+.**
Both systems live in Lich's GemStone code; DragonRealms does not use them. Gate
code that might run in either game:

```ruby
if XMLData.game =~ /^GS/
  Combat::Tracker.enable! unless Combat::Tracker.enabled?
  foes = Creature.targets
  # ...
end
```

---

## 18. Full method reference

### Module: `Lich::Gemstone::Creature`

| Method | Returns | Notes |
|---|---|---|
| `Creature.in_room(*filters)` | `Array<CreatureInstance>` | Every tracked creature in the current room. Always an Array. |
| `Creature.targets(*filters)` | `Array<CreatureInstance>` | Hostile + valid (attackable) creatures in the room. Always an Array. |
| `Creature[id]` | `CreatureInstance` or `nil` | Look up one creature by id. Accepts a number or text. |
| `Creature.all` | `Array<CreatureInstance>` | All tracked creatures, including departed ones. Not room-scoped. |
| `Creature.debug_on(level = :changes)` | the debug value | Echo status/flag/registration changes. Levels: `false`, `true`, `:changes`, `:all`, `:active`. |
| `Creature.stats` | `Hash` | Registry counts. |

### Object: `CreatureInstance`

| Method | Returns | Needs tracker? | Notes |
|---|---|---|---|
| `id` | `Integer` | No | Exact game id. |
| `noun` | `String` | No | Short noun. |
| `name` | `String` | No | Full display name. |
| `valid_target?` | `Boolean` | No | Alive and not a decoy/appendage. |
| `muckled?` | `Boolean` | Partly | Cannot act (webbed/stunned/sleeping/immobilized/rooted/dead). |
| `dead?` | `Boolean` | Yes | Estimated HP is 0. Prefer `crtr_flag?(:dead)` for the server flag. |
| `has_status?(name)` | `Boolean` | Depends | XML statuses: no. Message-driven statuses: yes. |
| `statuses` | `Array<String>` | Depends | All current statuses. |
| `crtr_flag?(key)` | `Boolean` | No | A classification flag from `<crtrStatus>`. |
| `flag_active?(key)` | `Boolean` | Depends | A status OR classification flag. |
| `current_hp` | `Integer` or `nil` | Yes | Estimated HP remaining. |
| `max_hp` | `Integer` | No | Template value, then tracker fallback, then default. |
| `hp_percent` | `Float` (0-100) or `nil` | Yes | Percent HP remaining. |
| `low_hp?(threshold = 25)` | `Boolean` | Yes | At or below the threshold percent. |
| `damage_taken` | `Integer` | Yes | Recorded damage. |
| `injured?(location, threshold = 1)` | `Boolean` | Yes | Whether a body part is wounded. |
| `injured_locations(threshold = 1)` | `Array<Symbol>` | Yes | Which body parts are wounded. |
| `injuries` | `Hash` | Yes | Body part to wound-rank map. |
| `fatal_crit?` | `Boolean` | Yes | Killed by a fatal critical hit. |
| `ucs_position` | `1`/`2`/`3` or `nil` | Yes | Positioning tier (expires). |
| `ucs_tierup` | attack type or `nil` | Yes | Follow-up vulnerability (expires). |
| `smote?` | `Boolean` | Yes | Crimson mist active (expires ~15s). |
| `template` | `CreatureTemplate` or `nil` | No | Bestiary data for the type. |
| `has_template?` | `Boolean` | No | Whether bestiary data exists. |

### Object: `CreatureTemplate`

Look up by name with `Lich::Gemstone::CreatureTemplate["<name>"]` (boon
adjectives are stripped automatically), or reach it with `c.template`.

| Member | Returns | Notes |
|---|---|---|
| `name`, `level`, `family`, `type`, `size`, `height`, `speed` | varies | Basic facts (`level` is an Integer). |
| `max_hp` | `Integer` | Maximum HP for the type. |
| `undead` | `Boolean`/`nil` | Undead classification. |
| `areas` | `Array` | Where it appears. |
| `has_blood?` / `has_bones?` / `muggable?` | `true`/`false`/`nil` | `nil` means uncatalogued. |
| `attack_attributes` | object | `physical_attacks`, `bolt_spells`, `warding_spells`, `offensive_spells`, `maneuvers`, `special_abilities`. |
| `defense_attributes` | object | `asg`, `melee`, `ranged`, `bolt`, `udf`, `immunities`, and TD values. |
| `treasure` | object | `has_coins?`, `has_gems?`, `has_boxes?`, `has_skin?`, `blunt_required?`. |

### Module: `Lich::Gemstone::Combat::Tracker`

| Method | Returns | Notes |
|---|---|---|
| `Combat::Tracker.enable!` | (none) | Start tracking; persists enabled state per character. |
| `Combat::Tracker.disable!` | (none) | Stop tracking; persists disabled state. |
| `Combat::Tracker.enabled?` | `Boolean` | Whether tracking is active. |
| `Combat::Tracker.configure(hash)` | (none) | Merge settings (see section 14) and persist. |
| `Combat::Tracker.set_fallback_hp(n)` | (none) | Set `fallback_max_hp`. |
| `Combat::Tracker.fallback_hp` | `Integer` | Current fallback max HP. |
| `Combat::Tracker.enable_debug!` / `disable_debug!` | (none) | Toggle verbose `[Combat]` logging. |
| `Combat::Tracker.debug?` | `Boolean` | Whether debug logging is on. |
| `Combat::Tracker.stats` | `Hash` | Live stats: enabled, buffer size, settings, thread activity. |
| `Combat::Tracker.settings` | `Hash` | Current settings. |

(`Combat::Tracker.process` and `combat_relevant?` exist but are internal - the
downstream hook calls them for you.)

---

## 19. A complete (illustrative) example

A small script that enables tracking, clears the hostiles in a room (most
wounded first, now that HP is available), reports wounds, and skins any corpses
the bestiary says are skinnable. This teaches the API - it is not a full hunting
script (no movement, healing, or bounty logic).

```ruby
=begin
  author: your-name
  game: gs
  tags: [combat, example]
  required: Lich > 5.19.0
  version: 2.0

  changelog:
    2.0 (2026-07-21):
      Example for the Creature + Combat systems guide.
=end

Creature = Lich::Gemstone::Creature unless defined?(Creature)
Combat   = Lich::Gemstone::Combat   unless defined?(Combat)

# Only run on GemStone, and only on a Lich new enough to have this API.
unless XMLData.game =~ /^GS/ && defined?(Creature) && Creature.respond_to?(:targets)
  respond "This example needs GemStone IV on Lich 5.19.0 or newer."
  exit
end

# Turn on combat tracking so HP, wounds, and UCS get populated.
# enable! persists per character, so this is a no-op after the first run.
Combat::Tracker.enable! unless Combat::Tracker.enabled?

# Phase 1: clear the room, always striking the most wounded hostile first.
# Creature.targets already excludes dead creatures and decoys and only includes
# hostiles, so the loop naturally ends when the room is clear.
while (foe = Creature.targets.min_by { |c| c.hp_percent || 100 })
  waitrt?                          # respect roundtime before acting
  wounds = foe.injured_locations
  respond "Attacking #{foe.name} - #{foe.hp_percent}% HP" +
          (wounds.any? ? ", wounds: #{wounds.inspect}" : "")
  fput "attack ##{foe.id}"         # exact-id targeting avoids noun ambiguity
  pause 1
end

# Phase 2: skin the corpses the bestiary marks as skinnable.
# crtr_flag?(:dead) is the server's own flag, so this works even mid-fight.
Creature.in_room(:dead).each do |corpse|
  next unless corpse.template&.treasure&.has_skin?
  waitrt?
  respond "Skinning #{corpse.name}"
  fput "skin ##{corpse.id}"
end

respond "Room clear."
```

---

## 20. Cheat sheet

```ruby
Creature = Lich::Gemstone::Creature unless defined?(Creature)
Combat   = Lich::Gemstone::Combat   unless defined?(Combat)

# --- Turn on combat analytics (persists per character) ---
Combat::Tracker.enable! unless Combat::Tracker.enabled?

# --- Lists (always Arrays, never nil) ---
Creature.in_room                 # all creatures in the room
Creature.targets                 # hostile + attackable creatures in the room
Creature.in_room(:dead)          # dead creatures in the room
Creature.targets(:not_stunned)   # hostiles that are not stunned
Creature[12345]                  # one creature by id (or nil)

# --- Reading one creature ---
c = Creature.targets.first
c.id                             # 12345 (Integer)
c.noun                           # "kobold"
c.name                           # "a war-scarred kobold"
c.crtr_flag?(:dead)              # server dead flag (works without tracker)
c.crtr_flag?(:hostile)           # hostile?
c.has_status?("stunned")         # true / false
c.muckled?                       # creature cannot act
c.template&.treasure&.has_skin?  # will it yield a skin?

# --- Reading fight state (needs the tracker) ---
c.hp_percent                     # 0-100
c.low_hp?(20)                    # true at or below 20%
c.injured_locations              # [:head, :rightArm]
c.fatal_crit?                    # killed by a fatal crit
c.ucs_position                   # 1/2/3 or nil (unarmed combat)

# --- Combat tracker controls ---
Combat::Tracker.enabled?         # true / false
Combat::Tracker.disable!         # stop tracking
Combat::Tracker.configure(track_wounds: true, max_threads: 2)
Combat::Tracker.set_fallback_hp(500)
Combat::Tracker.stats            # live stats
Combat::Tracker.enable_debug!    # verbose [Combat] logging

# --- Attacking ---
fput "attack ##{c.id}"           # target by exact id
```

**Remember:** the Combat tracker is off by default - `enable!` it to get HP,
wounds, and UCS. Ids are Integers here (Strings in `GameObj`). A creature can
hold several statuses at once (use `has_status?` / `crtr_flag?`). Prefer
`crtr_flag?(:dead)` over `dead?` for "did the game say it died." And this is a
GemStone IV feature that needs Lich 5.19.0 or newer.
