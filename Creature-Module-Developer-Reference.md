# Creature Module — Developer & LLM Reference

> **Audience:** Lich core developers, script authors writing against the runtime
> creature API, and LLM agents that need a complete, unambiguous model of the
> module. This page documents **everything** in the creature module and is
> explicit about what is **game-agnostic**, what is **DragonRealms-specific**,
> and what is **GemStone-specific**.
>
> **This is the single canonical creature article.** It absorbed the former
> *"Using the Creature and Combat Systems in Lich Scripts (GemStone IV)"* guide,
> which was GemStone-only; that page has been removed and its GemStone-specific
> material — including the whole **`Combat::Tracker`** analytics layer and the
> `GameObj` migration — now lives in [§6 (GemStone-specific layer)](#6-gemstone-specific-layer)
> below. It is written as a reference, not a tutorial; scripters new to the API
> can read §6.5–§6.7 top-to-bottom for a worked GemStone walk-through.

> **Scope note:** This page documents the runtime creature layer introduced by
> the `CreatureBase` extraction (the shared mixin) and the DragonRealms creature
> tracking added on top of it (PR
> [#1485](https://github.com/elanthia-online/lich-5/pull/1485)). GemStone's
> bestiary/UCS/HP layer predates the extraction and was refactored onto the
> shared base at the same time.

---

## Table of contents

1. [Mental model: three layers](#1-mental-model-three-layers)
2. [File map](#2-file-map)
3. [Which game is loaded](#3-which-game-is-loaded)
4. [Game-agnostic layer — `Lich::Common::CreatureBase`](#4-game-agnostic-layer--lichcommoncreaturebase)
   - [4.1 The `included` hook and host-class contract](#41-the-included-hook-and-host-class-contract)
   - [4.2 Constants](#42-constants)
   - [4.3 `ClassMethods` — registry, roster, queries](#43-classmethods--registry-roster-queries)
   - [4.4 `InstanceMethods` — per-creature status tracking](#44-instancemethods--per-creature-status-tracking)
   - [4.5 Filter semantics (deep dive)](#45-filter-semantics-deep-dive)
5. [DragonRealms-specific layer](#5-dragonrealms-specific-layer)
   - [5.1 The three DR feeds](#51-the-three-dr-feeds)
   - [5.2 `CreatureInstance` (DR) attributes](#52-creatureinstance-dr-attributes)
   - [5.3 `CreatureInstance` (DR) methods](#53-creatureinstance-dr-methods)
   - [5.4 `Creature` facade (DR)](#54-creature-facade-dr)
   - [5.5 assess-only conditions vs. crtrStatus flags](#55-assess-only-conditions-vs-crtrstatus-flags)
6. [GemStone-specific layer](#6-gemstone-specific-layer)
   - [6.1 `CreatureInstance` (GS) — HP, injuries, UCS](#61-creatureinstance-gs--hp-injuries-ucs)
   - [6.2 `CreatureTemplate` — the bestiary](#62-creaturetemplate--the-bestiary)
   - [6.3 Bestiary support classes](#63-bestiary-support-classes)
   - [6.4 `Creature` facade (GS)](#64-creature-facade-gs)
   - [6.5 `Combat::Tracker` — the GS combat analytics layer](#65-combattracker--the-gs-combat-analytics-layer)
   - [6.6 Replacing `GameObj` (GS migration)](#66-replacing-gameobj-gs-migration)
   - [6.7 Worked GemStone example](#67-worked-gemstone-example)
   - [6.8 Exact health from `<crtrStatus>`](#68-exact-health-from-crtrstatus)
   - [6.9 Combat observation provenance](#69-combat-observation-provenance)
7. [XML parser integration (the feed plumbing)](#7-xml-parser-integration-the-feed-plumbing)
8. [The debug system (`$creature_debug`)](#8-the-debug-system-creature_debug)
9. [Registry lifecycle & capacity](#9-registry-lifecycle--capacity)
10. [Agnostic vs DR vs GS — comparison matrix](#10-agnostic-vs-dr-vs-gs--comparison-matrix)
11. [Gotchas, edge cases & known issues](#11-gotchas-edge-cases--known-issues)
12. [Cheat sheets & inline `;e` snippets](#12-cheat-sheets--inline-e-snippets)

---

## 1. Mental model: three layers

The creature module is deliberately structured in **three layers**, mirroring
the `MapBase` convention used elsewhere in Lich:

```
┌─────────────────────────────────────────────────────────────────┐
│  FACADE  (game-specific module)                                   │
│  Lich::Gemstone::Creature      Lich::DragonRealms::Creature       │
│  - extend Lich::Common::CreatureFacade; the public API scripts    │
│    call. Shared self.* methods delegate to the CreatureInstance   │
│    class (the facade names it via a private self.instance_class)  │
│  - adds the game's feed entry points (GS: none; DR: sync,         │
│    feed_assess) and game-specific stats                           │
└───────────────────────────────┬───────────────────────────────────┘
                                 │ delegates to
┌───────────────────────────────▼───────────────────────────────────┐
│  INSTANCE CLASS  (game-specific class)                             │
│  Lich::Gemstone::CreatureInstance                                 │
│  Lich::DragonRealms::CreatureInstance                             │
│  - one object per live creature, keyed by server `exist` id       │
│  - includes CreatureBase (gets class + instance methods)          │
│  - defines new(id, noun, name), initialize_status_tracking call,  │
│    valid_target?                                                   │
│  - GS adds: HP/injuries/UCS/templates. DR adds: assess backfill.  │
└───────────────────────────────┬───────────────────────────────────┘
                                 │ include Lich::Common::CreatureBase
┌───────────────────────────────▼───────────────────────────────────┐
│  BASE MIXIN  (GAME-AGNOSTIC)                                       │
│  Lich::Common::CreatureBase                                       │
│  - self.included wires ClassMethods (extend) + InstanceMethods    │
│  - id-keyed registry, current-room roster, targets/in_room query  │
│  - <crtrStatus> flag vocabulary + reconciliation, status timers   │
└─────────────────────────────────────────────────────────────────┘
```

Key architectural facts:

- **`CreatureBase` is a mixin module, not a data holder.** Echoing
  `Lich::Common::CreatureBase` shows you the module/its constants — **never a
  list of creatures.** All roster/registry state lives in *per-class* instance
  variables on the including `CreatureInstance` class.
- **Each game keeps an independent registry.** Because state lives in
  `@instances`, `@current_room_ids`, etc. on the *extending class*, GemStone and
  DragonRealms never share a roster even though they run identical code. In
  practice only one game's classes are ever loaded per session anyway.
- **The `<crtrStatus>` flag vocabulary is identical across both games.** Status
  reconciliation, the registry, the room roster, and target filtering are all
  shared. Only the *feed shape* (how names/ids arrive) and the `valid_target?`
  rule differ per game.

---

## 2. File map

| Path | Layer | Game |
|------|-------|------|
| `lib/common/creature/creature_base.rb` | Base mixin | **Agnostic** |
| `lib/common/creature/creature_facade.rb` | Shared facade methods (`Lich::Common::CreatureFacade`) | **Agnostic** |
| `lib/dragonrealms/creature.rb` | Instance class + facade | **DR** |
| `lib/gemstone/creature.rb` | Instance class + facade + bestiary | **GS** |
| `lib/gemstone/creatures/*.rb` | Bestiary template data files | **GS** |
| `lib/common/xmlparser.rb` | Feed plumbing (drives all of the above) | **Agnostic dispatcher, game-branched** |
| `lib/common/xmlparser/game_delta.rb` | `XMLParserDelta` registry; default `apply_crtr_status` | **Agnostic** |
| `lib/dragonrealms/xml_delta.rb` | DR `apply_crtr_status` (calls `Creature.sync`) | **DR** |
| `lib/gemstone/xml_delta.rb` | GS `apply_crtr_status` (applies to known in-room creatures) | **GS** |
| `lib/dragonrealms/drinfomon/drvariables.rb` | `DR_BALANCE_VALUES` (assess balance parsing) | **DR** |
| `spec/lib/common/creature/creature_base_spec.rb`, `spec/lib/common/creature/creature_facade_spec.rb` | Tests | Agnostic |
| `spec/lib/dragonrealms/creature_spec.rb` | Tests | DR |
| `spec/lib/gemstone/creature_spec.rb`, `spec/lib/gemstone/creature_data_integrity_spec.rb` | Tests | GS |

---

## 3. Which game is loaded

Only one game's creature classes are loaded per Lich session. Throughout the
XML parser the branch is `XMLData.game =~ /^GS/` vs `XMLData.game =~ /^DR/`, and
every call into a game facade is guarded with `defined?(...)`:

```ruby
Lich::Gemstone::Creature.clear_room     if defined?(Lich::Gemstone::Creature)
Lich::DragonRealms::Creature.clear_room if defined?(Lich::DragonRealms::Creature)
```

**Practical consequence for scripts and agents:** write against the facade for
*your* game (`Lich::DragonRealms::Creature` or `Lich::Gemstone::Creature`), and
guard with `defined?` if the script is meant to run cross-game. Do not reference
`Lich::Common::CreatureBase` directly for data — it holds none.

---

## 4. Game-agnostic layer — `Lich::Common::CreatureBase`

File: `lib/common/creature/creature_base.rb`. Everything in this section is
**shared by both games verbatim.**

### 4.1 The `included` hook and host-class contract

```ruby
module Lich::Common::CreatureBase
  def self.included(base)
    base.extend(ClassMethods)     # class-level registry/roster/queries
    base.include(InstanceMethods) # per-instance status tracking
  end
end
```

A host `CreatureInstance` class that `include`s `CreatureBase` **must** honor
this contract, or the shared code raises at runtime:

| Requirement | Why | Used by |
|-------------|-----|---------|
| Constructor `new(id, noun, name)` | Registry instantiates via this exact positional signature | `ClassMethods#register` |
| Call `initialize_status_tracking` from `initialize` | Sets up `@status`, `@status_timestamps`, `@crtr_flags` | all `InstanceMethods` |
| Expose `valid_target?` predicate | The game supplies its own attackability rule | `ClassMethods#targets` |
| Expose `@name` / `@id` ivars | Debug headers only | `InstanceMethods#debug_header` |

Age-based eviction no longer needs a host `created_at`: it uses the base
`last_seen_at` reader, set by `initialize_status_tracking`, `touch_seen` and
every `sync_crtr_status`. Both games still expose `created_at` for scripts.

Both games satisfy this (see §5.2 and §6.1).

### 4.2 Constants

All constants are frozen and live on `Lich::Common::CreatureBase`.

#### `STATUS_DURATIONS` — timed-status lifetimes (seconds)

Maps a canonical status name to an auto-expiry duration. A `nil` value means the
status has a **reliable server-sent removal message** and therefore must *not*
be auto-expired on a timer.

```ruby
STATUS_DURATIONS = {
  'breeze'      => 6,   'bind'      => 10,  'web'       => 8,
  'entangle'    => 10,  'hypnotism' => 12,  'calm'      => 15,
  'mass_calm'   => 15,  'sleep'     => 8,   'roundtime' => 5,
  'dazed'       => 10,
  # nil = has a reliable removal message, no timer:
  'stunned' => nil, 'silenced' => nil, 'slowed' => nil, 'crippled' => nil,
  'limb_favored' => nil, 'amputated' => nil, 'immobilized' => nil,
  'prone' => nil, 'blind' => nil, 'sunburst' => nil, 'webbed' => nil,
  'poisoned' => nil, 'hidden' => nil
}.freeze
```

#### `CRTR_STATUS_FLAGS` — `<crtrStatus>` XML flag → canonical *status* name

Transient combat statuses. Note the vocabulary reconciliation (e.g. XML
`immobile` → canonical `immobilized`) so XML- and message-based detection land
in the same status entry.

```ruby
CRTR_STATUS_FLAGS = {
  'immobile' => 'immobilized', 'webbed' => 'webbed', 'sleeping' => 'sleeping',
  'disoriented' => 'disoriented', 'stunned' => 'stunned', 'rooted' => 'rooted',
  'calmed' => 'calm', 'kneeling' => 'kneeling', 'prone' => 'prone',
  'sitting' => 'sitting', 'flying' => 'flying', 'hovering' => 'hovering',
  'hidden' => 'hidden'
}.freeze
```

#### `CRTR_CLASSIFICATION_FLAGS` — `<crtrStatus>` XML flag → *classification* key (Symbol)

Relationship/classification facts (not transient statuses), stored separately
and read via `crtr_flag?`.

```ruby
CRTR_CLASSIFICATION_FLAGS = {
  'hostile' => :hostile, 'disengaged' => :disengaged, 'dead' => :dead,
  'sympathetic' => :sympathetic, 'ascended' => :ascended, 'inferior' => :inferior,
  'AscensionBoss' => :ascension_boss, 'MiniBoss' => :mini_boss,
  'challenging' => :challenging, 'rider' => :rider, 'mount' => :mount
}.freeze
```

#### `ALL_CRTR_FLAGS`

`CRTR_STATUS_FLAGS.merge(CRTR_CLASSIFICATION_FLAGS)` — used for debug snapshots
*and* (in DR) to exclude crtrStatus flag-words from assess-parsed conditions
(see §5.5).

#### `KNOWN_FLAG_NAMES`

The complete filter vocabulary accepted by `targets`/`in_room`:

```ruby
KNOWN_FLAG_NAMES = (CRTR_STATUS_FLAGS.values +
                    STATUS_DURATIONS.keys +
                    CRTR_CLASSIFICATION_FLAGS.values.map(&:to_s)).uniq.freeze
```

A filter name outside this set is **"unknown" and matches nothing** — even when
negated with a `not_` prefix (see §4.5).

### 4.3 `ClassMethods` — registry, roster, queries

These become **class methods** on the including `CreatureInstance` (and are
re-exposed through the facade). State is held in per-class ivars: `@instances`
(the `id => instance` hash), `@current_room_ids` (the live room roster),
`@max_size`, `@auto_register`, `@cleanup_max_age`, plus `@previous_room_ids`
(the roster of the room you just left).

| Method | Signature | Returns | Notes |
|--------|-----------|---------|-------|
| `register` | `register(name, id, noun = nil)` | instance or `nil` | **Marks the id in-room first (always), then registers.** Room-marking happens on every call — even when auto-register is off — because the triggering feed event *is* proof of presence. Runs `housekeep`, then returns the existing instance (after `touch_seen`) if the id is known. Returns `nil` if auto-register is disabled, or if the registry is full and every entry is in the current room (see below). |
| `mark_in_room` | `mark_in_room(id)` | `Boolean` | `true` if the id was newly added to the roster. |
| `clear_room` | `clear_room` | void | Empties the room roster only (saving it as the previous room). The persistent registry is untouched. |
| `current_room_ids` | `current_room_ids` | `Array<Integer>` | **Defensive copy** (`.dup`) of the roster — callers can mutate it freely. |
| `[]` | `[](id)` | instance or `nil` | Lookup by id (`id.to_i`). |
| `forget` | `forget(id)` | removed instance or `nil` | Drops one instance from the registry. |
| `all` | `all` | `Array<instance>` | Every registered instance (not just in-room). |
| `clear` | `clear` | void | Wipes instances **and** roster (session reset). |
| `cleanup_old` | `cleanup_old(max_age_seconds = cleanup_max_age)` | `Integer` | Removes instances whose `last_seen_at` is older than `max_age_seconds`, except creatures in the current or previous room (`sheltered_ids`). Returns count removed. **Positional arg** (see §6.4 caveat). |
| `housekeep` | `housekeep` | `Integer` | Runs `cleanup_old` at most once every `HOUSEKEEPING_INTERVAL` (60) seconds. Called by `register`. |
| `configure` | `configure(max_size: 1000, auto_register: true, cleanup_max_age: 600)` | void | **Every call resets omitted options to defaults.** Pass all options you mean to keep. |
| `auto_register?` | | `Boolean` | Default `true`. |
| `max_size` | | `Integer` | Default `1000`. |
| `cleanup_max_age` | | `Integer` | Default `600` seconds. |
| `size` | | `Integer` | Current instance count. |
| `full?` | | `Boolean` | `size >= max_size`. |
| `targets` | `targets(*filters)` | `Array<instance>` | In-room creatures where `valid_target?` and one of: `crtr_flag?(:hostile)`; `crtr_flag?(:sympathetic) && ever_hostile?`; or, before any `<crtrStatus>` has been seen for it, its id is in `GameObj.targets`. Then ANDed filters. |
| `in_room` | `in_room(*filters)` | `Array<instance>` | All in-room creatures (no hostility/validity requirement), then ANDed filters. |
| `debug_on` | `debug_on(level = :changes)` | the level | Sets global `$creature_debug`. |

Private helpers: `unreported_target_ids`, `apply_filters`, `known_flag?`,
`instances`, `room_roster`.

**`register` when the registry is full.** When the registry is `full?`,
`register` calls `evict_stalest`: it drops the least-recently-seen instance
that is not in the current room, preferring one that was not in the previous
room either. Only when every registered creature is in the current room does
it give up:

```ruby
if full?
  evict_stalest
  if full?
    warn_full_once   # logs a single Lich.log warning, only the first time
    return nil
  end
end
```

So a creature can **fail to register** only when the whole registry is the
current room. It still gets `mark_in_room`'d (presence tracked), but no
instance is created, so it won't appear in `targets`/`in_room`.

### 4.4 `InstanceMethods` — per-creature status tracking

Mixed into each instance. Drives the transient status (`@status` +
`@status_timestamps`) and classification (`@crtr_flags`) state.

| Method | Signature | Notes |
|--------|-----------|-------|
| `initialize_status_tracking` | | Initializes `@status = []`, `@status_timestamps = {}`, `@crtr_flags = {}`, `@inferred_crtr_flags = {}`, `@ever_hostile = false`, `@health = nil`, `@max_health = nil`, `@last_seen_at = Time.now`. **Host must call this from `initialize`.** |
| `add_status` | `add_status(status, duration = nil)` | Normalizes to a downcased String (symbol or string OK). If already present, only extends the expiry (when an explicit duration would end later). Otherwise the duration falls back to `STATUS_DURATIONS`; if a duration resolves, an expiry timestamp is stored, else the status has no auto-expiry. |
| `remove_status` | `remove_status(status)` | Deletes the status and its timestamp. Removing `stunned` also clears a GS stun estimate. |
| `cleanup_expired_statuses` | | Drops timed statuses past expiry. Called implicitly by the readers below. |
| `has_status?` | `has_status?(status)` | Runs expiry cleanup first, then membership check. |
| `statuses` | | Copy of currently-active statuses (after expiry). |
| `sync_crtr_status` | `sync_crtr_status(attrs)` | **Full-snapshot reconciliation** from a `<crtrStatus>` tag (see below). |
| `crtr_flag?` | `crtr_flag?(key)` | Classification flag, `Symbol`/`String` key. Always boolean (unseen → `false`, never `nil`). Until a real `<crtrStatus>` has been seen, reads the inferred flags instead. |
| `crtr_flags?` | | `true` once any `<crtrStatus>` has been applied. |
| `infer_crtr_flags` | `infer_crtr_flags(flags)` | Stand-in flags used until a real `<crtrStatus>` arrives (GS uses `{ mount: true }` for a ridden mount). |
| `ever_hostile?` | | Sticky: `true` once any snapshot reported `hostile`. Keeps a Sympathy'd creature in `targets`. |
| `flag_active?` | `flag_active?(key)` | `has_status?(key) \|\| crtr_flag?(key)` — unifies both vocabularies for filtering. |
| `health` / `max_health` | | Exact values from the latest `<crtrStatus>` (`Integer` or `nil`; see §6.8). |
| `last_seen_at` / `touch_seen` | | When the feed last reported this creature / stamp it now. Drives registry eviction. |

Private helpers: `strict_crtr_integer`, `debug_level` (`true` → `:changes`),
`debug_header`, `debug_log`, `report_crtr_snapshot`.

**`sync_crtr_status` is a full snapshot, not a delta.** A `<crtrStatus>` tag
reports everything currently active. A **missing** known flag, or a flag set to
`"0"`, means *inactive* — so absent known flags are cleared, not ignored:

```ruby
def sync_crtr_status(attrs)
  touch_seen
  @health = strict_crtr_integer(attrs['health'])         # nil when absent/malformed (§6.8)
  @max_health = strict_crtr_integer(attrs['maxhealth'])
  CRTR_STATUS_FLAGS.each do |xml_name, status|
    if attrs[xml_name] == '1'      then add_status(status)
    elsif @status.include?(status) then remove_status(status)
    end
  end
  CRTR_CLASSIFICATION_FLAGS.each do |xml_name, key|
    @crtr_flags[key] = (attrs[xml_name] == '1')
  end
  @ever_hostile = true if @crtr_flags[:hostile]
  report_crtr_snapshot(attrs) if %i[all active].include?(debug_level)
end
```

Note the asymmetry: **statuses** are timer-eligible (they may auto-expire before
the next snapshot); **classification flags** are always-sent booleans (unseen ⇒
`false`).

### 4.5 Filter semantics (deep dive)

Both `targets(*filters)` and `in_room(*filters)` pass filters through
`apply_filters`. Rules:

- **Filters are ANDed.** `in_room(:hostile, :prone)` returns creatures that are
  both.
- **`not_` prefix negates.** `in_room(:not_dead)` returns non-dead. Implemented
  as `flag_active?(key) != negate`.
- **Unknown filters match nothing — by design.** A filter whose base name (after
  stripping `not_`) isn't in `KNOWN_FLAG_NAMES` collapses the whole result to
  `[]`:

  ```ruby
  return [] unless known_flag?(key)
  ```

  This guard is deliberate. Without it, a *negated* typo (`:not_prnoe`) would
  invert "matches nothing" into "matches everything," silently widening a query.
  Because filters are ANDed, one unknown filter empties the result.
- A filter matches via `flag_active?`, so it can name **either** a status
  (`:prone`, `:stunned`, `:webbed`, `:hidden`, …) **or** a classification key
  (`:hostile`, `:dead`, `:mount`, …). The two vocabularies are intentionally
  disjoint.

**Accepted filter names** = `KNOWN_FLAG_NAMES` =

- canonical statuses: `immobilized`, `webbed`, `sleeping`, `disoriented`,
  `stunned`, `rooted`, `calm`, `kneeling`, `prone`, `sitting`, `flying`,
  `hovering`, `hidden`
- message statuses (`STATUS_DURATIONS` keys), timed: `breeze`, `bind`, `web`,
  `entangle`, `hypnotism`, `mass_calm`, `sleep`, `roundtime`, `dazed`
- message statuses, untimed (cleared by a removal message): `silenced`,
  `slowed`, `crippled`, `limb_favored`, `amputated`, `blind`, `sunburst`,
  `poisoned`
- classification keys (as strings): `hostile`, `disengaged`, `dead`,
  `sympathetic`, `ascended`, `inferior`, `ascension_boss`, `mini_boss`,
  `challenging`, `rider`, `mount`

(All usable with a `not_` prefix.)

---

## 5. DragonRealms-specific layer

File: `lib/dragonrealms/creature.rb`. **Additive:** it does not touch `DRRoom`
or the name-string roster the ~120 existing DR scripts rely on. It introduces
**ID-based** creature tracking that DR previously lacked.

### 5.1 The three DR feeds

Unlike GemStone's single structured room-object tag, DR delivers creature info
across **three** streams:

1. **`<crtrStatus exist="…" hostile="1" immobile="1"/>`** — id-keyed **full
   snapshot** of combat status + classification flags. Emitted automatically
   with room refreshes, but **name-less** and batched after the room-objs
   component closes. → drives `Creature.sync` (creates instances *id-first*).
2. **room-objs bold text.** It comes in two dialects, and the parser handles
   both:
   - **Unlinked** (`<pushBold/>a jeol moradu<popBold/>`) — **names only**, no
     `exist` id. Consumed for the *stream-order* name backfill (zip Nth bold
     name to Nth crtrStatus id, at the next `<prompt>`, only when counts match).
     This capture runs only while no `<a exist=…>` link has been seen in the
     session (`XMLData.stream_feature?(:links)` is false).
   - **Linked** (`<pushBold/>a <a exist="…" noun="moradu">jeol moradu</a><popBold/>`,
     the Saga-identity dialect) — id, name and server noun arrive together.
     The parser calls `Creature.register(name, id, noun)` then
     `apply_room_name(name, noun)`; the name keeps the article bolded before
     the link. No stream-order pairing is needed.
3. **the `assess` combat stream** (`<d cmd='look #NNN'>A jeol moradu</d> (1: …)
   is behind you at melee range`) — ties an `exist` id to a name in either
   dialect, plus assess number, relation, range, target. When the line carries
   an `<a exist noun>` link, the entry also gets the server `:noun`. → drives
   `Creature.feed_assess` (authoritative name backfill + positional data).

So with unlinked room-objs a DR `CreatureInstance` is born id-first (flags, no
name) from `<crtrStatus>` and gets its name/position/range **backfilled** later.
With linked room-objs it is named at registration and assess adds position.

### 5.2 `CreatureInstance` (DR) attributes

`class Lich::DragonRealms::CreatureInstance; include Lich::Common::CreatureBase`.
Constructor `initialize(id, noun, name)` sets all fields to their empty defaults
and calls `initialize_status_tracking`.

| Reader | Type | Source | Meaning |
|--------|------|--------|---------|
| `id` | Integer | crtrStatus | server `exist` id |
| `noun` | String / nil | link or derived | the server's `noun=` from an `<a exist noun>` link when one was given (stripped); otherwise the trailing word of name, e.g. `"a jeol moradu"` → `"moradu"`; drop-in for `attack <noun>` |
| `name` | String / nil | room-objs or assess | display name (accessor: `attr_accessor`) |
| `created_at` | Time | ctor | registration time |
| `assess_number` | Integer / nil | assess | 1-based list number |
| `relation` | String / nil | assess | e.g. `"behind you"`, `"flanking"` |
| `assess_status` | String / nil | assess | raw parenthetical, e.g. `"cursed and solidly balanced"` |
| `range` | Symbol / nil | assess | `:melee`, `:pole`, or `:missile` |
| `target_id` | String / nil | assess | id of who this creature is engaging |
| `target` | String / nil | assess | name of who it's engaging (`"you"`, a player's name, `"a plague spawn"`) |
| `target_number` | Integer / nil | assess | engaged target's assess number |
| `balance` | String / nil | assess | a `DR_BALANCE_VALUES` descriptor (`"solidly"`, `"off"`, …); nil until an assess with a balance phrase |
| `conditions` | Array<String> | assess | assess-only afflictions crtrStatus does NOT carry (`["cursed"]`, `["friendly","cursed"]`); crtrStatus states live in `crtr_flag?`/`has_status?`, not here |
| `enriched_at` | Time / nil | assess | when assess enrichment last landed; nil until first assess |

Internal ivar `@name_from_assess` (bool) marks the assess-derived name as
authoritative so a later unlinked room-objs backfill can't overwrite it.
`@noun_from_server` records whether `noun` came from a link.

### 5.3 `CreatureInstance` (DR) methods

| Method | Notes |
|--------|-------|
| `feed_assess(entry)` | Backfills from a parsed assess entry (`:name`, `:noun`, `:number`, `:status`, `:relation`, `:range`, `:target`, `:target_id`, `:target_number`). Downcases the assess-capitalized name to match room-objs vocabulary, takes `noun` from `:noun` when present (else derives it), sets `@name_from_assess = true`, parses balance/conditions, stamps `enriched_at`. |
| `apply_room_name(name, noun = nil)` | Applies a room-objs name; `noun` is the server's link noun when there is one, else derived from the name. **No-op** if `name` is nil, or if the name came from assess and no server `noun` is given (assess wins over an unlinked name). |
| `matches?(entry)` | Whether a setting entry (a noun or a full/partial name) names this creature. Leading `a`/`an`/`the`/`some` (`NAME_ARTICLE`) and case are ignored. Matches the server noun exactly (only when it came from a link), the whole name, or a multi-word phrase on word boundaries. A single word matches only as the server noun or the entire name. |
| `valid_target?` | DR rule: `!crtr_flag?(:dead)`. DR has no UCS/appendage decoys to exclude. |
| `enriched?` | `!@enriched_at.nil?` — whether any assess enrichment has landed. |
| `off_balance?` | `true` if `balance` is worse than `"solidly"` in `DR_BALANCE_VALUES` order. `false` when balance unknown. |
| `condition?(name)` | `@conditions.include?(name.to_s)`. |
| `cursed?` | `condition?('cursed')`. |
| `friendly?` | `condition?('friendly')` — **temporary empath manipulation**, NOT a permanent classification (see §5.5 / §11). |
| `self.balance_pattern` | Lazily-built regex matching a `DR_BALANCE_VALUES` descriptor + `balanced?`/`imbalanced?`. The union is in `DR_BALANCE_VALUES` order (worst → best). |
| `parse_assess_status(status)` (private) | Splits the parenthetical into `[balance, conditions]`; drops any word present in `ALL_CRTR_FLAGS` (crtrStatus tracks those fresh). |
| `derive_noun(name)` (private) | `name.scan(/[A-Za-z'-]+/).last` — trailing word, robust to trailing whitespace/punctuation. Used only when no server noun is known (`resolve_noun`). |

`DR_BALANCE_VALUES` (from `lib/dragonrealms/drinfomon/drvariables.rb`), worst →
best: `completely`, `hopelessly`, `extremely`, `very badly`, `badly`,
`somewhat off`, `off`, `slightly off`, `solidly`, `nimbly`, `adeptly`,
`incredibly`.

### 5.4 `Creature` facade (DR)

`module Lich::DragonRealms::Creature` — `extend Lich::Common::CreatureFacade`
for the shared methods, plus the two DR feed entry points:

| Method | Delegates / does |
|--------|------------------|
| `sync(id, flags)` | **DR feed entry point.** `CreatureInstance.register(nil, id)` (id-first, name-less) then `sync_crtr_status(flags)`. Returns instance or nil. |
| `feed_assess(entry)` | **DR feed entry point.** Registers by `entry[:id]` (with `entry[:name]`) then calls the instance's `feed_assess`. Returns nil if no id. |
| `[](id)` | Lookup by id. |
| `targets(*filters)` | Hostile attackable in-room. |
| `in_room(*filters)` | All in-room. |
| `clear_room` | Empty roster. |
| `register(name, id, noun = nil)` | Manual registration (also used by the parser for linked room-objs). |
| `configure(**options)` | Registry config. |
| `stats` | `{instances:, max_size:, auto_register:, cleanup_max_age:}` (**no `templates`** — DR has no bestiary). |
| `clear` | Wipe instances + roster. |
| `cleanup_old(max_age_seconds = cleanup_max_age)` | Age eviction (positional; default 600 unless reconfigured). |
| `all` | Every instance. |
| `debug_on(level = :changes)` | Sets `$creature_debug`. |

### 5.5 assess-only conditions vs. crtrStatus flags

DR has two overlapping information sources, and the module keeps them strictly
separated by trust model:

- **`<crtrStatus>` flags** are a **push** source: always sent, always fresh,
  reconciled as a full snapshot. Read via `crtr_flag?(:hostile)` /
  `has_status?('immobilized')`. States like prone/sleeping/stunned/immobile/
  hidden live here.
- **assess fields** (`range`, `balance`, `conditions`, `relation`, `target`) are
  a **pull** snapshot: only current as of the last `assess`, and they go
  **stale**. Poll `assess` before relying on one; check `enriched?` /
  `enriched_at` for freshness.

`parse_assess_status` deliberately **drops** any parenthetical word that also
appears in `ALL_CRTR_FLAGS` (e.g. `immobile`) from `conditions`, because that
state is tracked fresh via the push source; keeping it would duplicate and could
disagree. Only assess-**only** afflictions (`cursed`, `poisoned`, `friendly`, …)
remain in `conditions`.

`friendly?` deserves special care: it is a **temporary, manipulated** state (an
Empath ability makes a creature "consider you friend, not foe"). `crtrStatus`
keeps reporting `hostile="1"` throughout, and it wears off. Do **not** treat it
as a durable friend/foe flag or as equivalent to a summon/pet.

---

## 6. GemStone-specific layer

File: `lib/gemstone/creature.rb`. GemStone predates the DR feed model: its
creatures arrive through a **single structured room-object tag** carrying inline
`exist` id + noun + name, plus an inline (or `@pending_crtr_status`-deferred)
`<crtrStatus>`. GS adds three big concerns on top of the shared base: **HP/
damage/injuries**, **UCS (Unarmed Combat System)** tracking, and the
**bestiary** (`CreatureTemplate`).

> **Critical:** much of the GS HP/injury/UCS state is *populated by the GemStone
> Combat tracker* (`Lich::Gemstone::Combat::Tracker`), which parses combat text.
> The creature module *stores* it; the tracker *fills* it. The tracker is **OFF
> by default** — until you `Combat::Tracker.enable!`, `injured_locations`,
> `fatal_crit?`, UCS values, message-driven statuses and `damage_taken` stay at
> their empty defaults. HP is the exception when the server sends exact
> `health`/`maxhealth` in `<crtrStatus>` ([§6.8](#68-exact-health-from-crtrstatus)):
> `current_hp`, `hp_percent` and `dead?` then work with the tracker off. See
> [§6.5](#65-combattracker--the-gs-combat-analytics-layer) for the full tracker
> reference and the per-field "needs tracker?" matrix.

### 6.1 `CreatureInstance` (GS) — HP, injuries, UCS

> **Populated by the Combat tracker.** The damage, injury, and UCS fields
> below only carry meaningful values once `Combat::Tracker.enable!` has run
> ([§6.5](#65-combattracker--the-gs-combat-analytics-layer)). With the tracker
> off, `damage_taken` is `0`, `injuries` is empty, and UCS readers return `nil`.
> HP readers still use exact server health when the latest `<crtrStatus>`
> carried it (§6.8); without it they read full HP and `dead?` stays false.
> Identity, `crtr_flag?`, XML `has_status?`, `valid_target?`, and `template` do
> **not** need the tracker.

`class Lich::Gemstone::CreatureInstance; include Lich::Common::CreatureBase`.

Accessors: `id, noun, name, status, injuries, health, damage_taken, created_at,
fatal_crit, status_timestamps, ucs_smote, ucs_updated` (`attr_accessor`), plus
`ucs_position`, `ucs_tierup` (`attr_writer`, with custom readers that apply TTL).
`max_health` is the base reader only (§4.4).

Constants:

- `BODY_PARTS` — 16 valid injury locations (`abdomen`, `back`, `chest`, `head`,
  `leftArm`, `leftEye`, … `rightLeg`).
- `UCS_TTL = 120` — UCS data expires after 2 minutes.
- `UCS_SMITE_TTL = 15` — smite (crimson mist) expires after 15 seconds.
- `STUN_ROUND_SECONDS = 5` — seconds per stun round for stun estimates.
- `COUP_INCAP_STATUSES` — `stunned immobilized webbed sleeping bound`.

Templates:

| Method | Notes |
|--------|-------|
| `template` | Memoized `CreatureTemplate[@name]`. |
| `has_template?` | `!template.nil?`. |

UCS (Unarmed Combat System):

| Method | Notes |
|--------|-------|
| `position_to_tier(pos)` | `"decent"/1 → 1`, `"good"/2 → 2`, `"excellent"/3 → 3`, else nil. |
| `set_ucs_position(position)` | Clears `@ucs_tierup` if tier changed; stamps `ucs_updated`. |
| `set_ucs_tierup(attack_type)` | Records tierup vulnerability. |
| `smite!` / `smote?` / `clear_smote` | Crimson-mist tracking; `smote?` self-expires past `UCS_SMITE_TTL`. |
| `ucs_expired?` | `true` if never updated or older than `UCS_TTL`. |
| `ucs_position` / `ucs_tierup` (readers) | Return nil once `ucs_expired?`. |

HP / injuries / damage:

| Method | Notes |
|--------|-------|
| `add_injury(body_part, amount = 1)` | Raises `ArgumentError` for a part not in `BODY_PARTS`. No-op on an amputated part. |
| `injured?(location, threshold = 1)` | |
| `injured_locations(threshold = 1)` | |
| `amputate!(body_part)` / `amputated?(body_part)` / `amputated_parts` | An amputated part is gone, not wounded: it takes no more injuries and stays gone. `amputate!` raises `ArgumentError` for a part not in `BODY_PARTS`. |
| `add_damage(amount)` / `reset_damage` | |
| `mark_fatal_crit!` / `fatal_crit?` | |
| `max_hp` | Exact server `maxhealth` when usable (§6.8) → else template HP → else `Combat::Tracker.fallback_hp` (guarded) → else `400`. |
| `current_hp` | Exact server `health` when usable (§6.8), else `max_hp - damage_taken`. Can be negative (overkill). |
| `hp_percent` | Rounded to 0.1. Can be negative (overkill). `nil` if `max_hp` is not positive. |
| `low_hp?(threshold = 25)` | `false` when `hp_percent` is nil. |
| `dead?` | `current_hp <= 0` (HP-based, distinct from the crtrStatus `:dead` flag). |
| `coup_eligible?(rank)` | Coup de Grace check at a trained rank: `current_hp` at or below `rank * 10`% of `max_hp` when incapacitated (`COUP_INCAP_STATUSES`), `rank * 5`% otherwise, capped at 200 HP. |
| `essential_data` | Hash snapshot of id/noun/name/status/injuries/health/max_health/damage/HP/template/UCS/amputated/stun estimate. |

Stun estimates (advisory, from the critical table; filled by the tracker):

| Method | Notes |
|--------|-------|
| `add_stun_estimate(rounds, at: Time.now)` | Records `rounds * STUN_ROUND_SECONDS` of expected stun from `at`. Extends, never shortens, an existing estimate. |
| `stun_rounds` | Estimated rounds, or `nil` once the estimate lapsed or the creature is no longer `stunned`. |
| `stunned_for` | Estimated seconds of stun left (`Float`, `0.0` when none). Gate on `muckled?` / `has_status?('stunned')`; use this only to size the window. |
| `clear_stun_estimate` | Drops the estimate. `remove_status('stunned')` calls it. |

Predicates that combine base + GS state:

- **`valid_target?`** (GS rule) — excludes crtrStatus-dead **or** HP-dead, plus
  regex decoy/appendage exclusions matching `GameObj.targets`:
  ```ruby
  return false if crtr_flag?(:dead) || dead?
  return false if @name =~ /^animated\b/i && @name !~ /^animated slush/i
  return false if @noun =~ /^(?:arm|appendage|claw|limb|pincer|tentacle)s?$|^(?:palpus|palpi)$/i &&
                  @name !~ /(?:amaranthine|ghostly|grizzled|ancient) kraken tentacle/i
  true
  ```
- **`muckled?`** — creature-side analog of the player's `Status.muckled?`.
  Deliberately narrow: only statuses that *prevent acting* (`webbed`, dead,
  `stunned`, `sleeping`, `immobilized`, `rooted`) — excludes penalty-only
  (`disoriented`), positional (prone/kneeling/sitting/flying/hovering), and
  `calm`.

### 6.2 `CreatureTemplate` — the bestiary

Static, **ID-less** reference data (the GS "bestiary"). Loaded once from
`lib/gemstone/creatures/*.rb`, keyed by normalized name.

Readers: `name, url, picture, level, family, type, undead, boss, boss_type,
otherclass, areas, bcs, max_hp, speed, height, size, attack_attributes,
defense_attributes, treasure, messaging, special_other, abilities, alchemy,
equipment`. `boss_type` is `nil`, `"pack"`, `"miniboss"` or `"boss"`.
Tri-state predicates (`true`/`false`/**`nil` = uncatalogued**): `has_blood?`,
`has_bones?`, `has_limbs?` (Limb Disruption has limbs to target),
`witherable?` (Wither can affect it), `sympathy?` (Sympathy can affect it),
`muggable?`, `sleepable?`.

Where the creature lives (from the template's `areas` uid ranges):

| Method | Notes |
|--------|-------|
| `uids` | Every game room uid it is found at, sorted. |
| `found_at_uid?(uid)` | Whether one uid is in its ranges. |
| `self.at_uid(uid)` | Templates found at a uid. |
| `rooms` | Lich room ids for those uids (needs the mapdb; converted at call time with `Map.ids_from_uid`). |
| `rooms_by_area` | `{area name => [Lich room ids]}`. |
| `boundary_rooms` | Rooms bordering its rooms (`Map.boundary_rooms_for`). |

Class methods:

| Method | Notes |
|--------|-------|
| `load_all(dir = …/creatures)` | Idempotent (`@@loaded` guard). Skips `_creature_template.rb`. Reads each file, evals it (`load_template_data` via `binding.eval`, validated as a Hash), normalizes the name, warns on lookup-key collisions (debug only). Rescues `StandardError, ScriptError` per-file so one bad template can't abort the whole load. |
| `[](name)` | Auto-loads; exact-match, then `fix_template_name` (strip boon adjectives) fallback. |
| `all` | Auto-loads; unique template list. |
| `fix_template_name(name)` | Downcase + strip leading boon adjective (`BOON_REGEX` from `BOON_ADJECTIVES`) + strip. |

Name handling is subtle: the file's own `:name` wins over the filename-derived
fallback, so names with characters a slugified filename can't represent
(hyphens, apostrophes) still round-trip for lookup.

### 6.3 Bestiary support classes

All in `lib/gemstone/creature.rb`, all **GS-only**:

- **`SpecialAbility`** — `name`, `note`.
- **`Treasure`** — booleanized loot facts: `has_coins?`, `has_gems?`,
  `has_boxes?`, `has_skin?`, `has_armaments?`, `has_transmogs?`,
  `blunt_required?`, `to_h`.
- **`Messaging`** — arrival/flee/death/attack/etc. message templates with
  `{placeholder}` support; `display(field, subs)` and `match(field, str)`. Uses
  `PLACEHOLDER_MAP` (Pronoun/pronoun/Reflexive/reflexive/direction/weapon) and
  `PlaceholderTemplate`.
- **`DefenseAttributes`** — ASG + per-attack/per-CS TDs (`melee`, `ranged`,
  `bolt`, `udf`, and the `*_td` warding values), immunities, defensive
  spells/abilities, special defenses. Range strings like `"10..20"` are parsed to `Range`
  **without eval**.
- **`PlaceholderTemplate`** — compiles message templates to display strings
  (`to_display`) or regexes (`to_regex`, cached) and matches (`match`).

### 6.4 `Creature` facade (GS)

`module Lich::Gemstone::Creature` — `extend Lich::Common::CreatureFacade`, so the
same shared surface as DR (`[]`, `targets`, `in_room`, `clear_room`, `register`,
`configure`, `clear`, `cleanup_old`, `all`, `debug_on`), plus GS overrides:

| Method | Notes |
|--------|-------|
| `register(name, id, noun = nil)` | If the id is already registered under a different name (the server recycled the `exist` id), `forget`s the old instance first, then registers. |
| `stats` | `{instances:, templates:, max_size:, auto_register:, cleanup_max_age:}` — **includes `templates`** count (DR's does not). |

`damage_report` / `print_damage_report` were removed (lich-5 #1717): they
delegated to `CreatureInstance` methods that did not exist, so every call
raised `NoMethodError`.

`cleanup_old` is intentionally **positional**
(`max_age_seconds = cleanup_max_age`) to match the base method. Pruning no
longer lives in the tracker: the base `housekeep` runs it from `register` at
most once every 60 seconds (§4.3).

**GS has no feed entry points on the facade** (no `sync`/`feed_assess`) — GS
creatures are registered directly by the XML parser's room-objs text path (see
§7), which calls `Creature.register` + `sync_crtr_status`. A standalone
`<crtrStatus>` outside room objs for a creature already in the room roster is
applied at once by `Lich::Gemstone::XMLDelta.apply_crtr_status`.

### 6.5 `Combat::Tracker` — the GS combat analytics layer

File: `lib/gemstone/combat/tracker.rb` (+ `parser.rb`, `processor.rb`,
`async_processor.rb`, `defs/*.rb`). Module: `Lich::Gemstone::Combat::Tracker`.
**GemStone-only.** Requires Lich **5.19.0+** (that release wired the tracker into
the current Creature system).

The tracker is the companion to the GS Creature module and the source of every
"how the fight is going" field. It does **not** build its own creature list — it
watches downstream combat text, resolves each attack/wound/effect to a creature
by its exact `exist` id, and writes onto the **same** `CreatureInstance` objects
`Creature.in_room`/`.targets` already return.

**It is OFF by default.** With the tracker disabled, `injured_locations`, UCS
and `damage_taken` stay at empty defaults (no wounds). HP readers still use
exact server health when `<crtrStatus>` carries it (§6.8). Enable once — the
state **persists per character** and re-enables on next login:

```ruby
Combat = Lich::Gemstone::Combat unless defined?(Combat)
Combat::Tracker.enable! unless Combat::Tracker.enabled?
```

#### What needs the tracker

| Value | Source | Needs tracker? |
|---|---|---|
| `Creature.in_room` / `.targets` / `[]` / `.all` | XML room data | **No** |
| `id`, `noun`, `name` | XML | **No** |
| `crtr_flag?(:hostile/:dead/…)` | XML `<crtrStatus>` | **No** |
| `has_status?` for a `<crtrStatus>` status | XML | **No** |
| `valid_target?` | XML (dead flag + name/noun) | **No** |
| `template` and its fields | bestiary files | **No** |
| `health`, `max_health` | XML `<crtrStatus>` (§6.8) | **No** |
| `hp_percent`, `current_hp`, `low_hp?`, `dead?` | server health when sent (§6.8), else template/fallback minus tracked damage | **No** when the server sends `health`/`maxhealth`; otherwise **Yes** |
| `damage_taken` | tracker | **Yes** |
| `injured?`, `injured_locations`, `injuries`, `amputated?` | tracker | **Yes** |
| `fatal_crit?` | tracker | **Yes** |
| `ucs_position`, `ucs_tierup`, `smote?` | tracker | **Yes** |
| `stun_rounds`, `stunned_for` | tracker | **Yes** |
| message-driven statuses (`bind`, `web`, `entangle`, `hypnotism`, `sleep`, `blind`, `sunburst`, `poisoned`, …) | tracker | **Yes** |

#### Public API (`class << self`)

| Method | Notes |
|---|---|
| `enable!` | Start tracking; adds the downstream hook; persists `enabled: true`. No-op if already on. |
| `disable!` | Stop tracking; persists `enabled: false`. |
| `enabled?` | `@enabled && settings[:enabled]`. |
| `configure(new_settings = {})` | **Merges** into current settings (unlike the base `Creature.configure`, which resets) and persists. |
| `settings` | The live settings Hash. Read it; change it with `configure`. |
| `set_fallback_hp(n)` / `fallback_hp` | Shortcut for `configure(fallback_max_hp: n)` / read it back. |
| `enable_debug!(level = :verbose)` / `disable_debug!` / `debug?(level = nil)` | `[Combat]` logging at `:summary` or `:verbose`. `enable_debug!` also forces `enabled: true` and `max_threads: 0` (inline processing); `disable_debug!` restores the previous `max_threads`. `debug?` returns the level, or compares it when given one. |
| `on(*types, name: nil, persist: false, &block)` / `off(name_or_block)` | Subscribe to parsed combat events (`combat.<type>` on `Lich::Common::Events`; no types = all). Callbacks may run on the worker thread and must never send game commands. See [Script Events](https://github.com/elanthia-online/lich-5/wiki/Script-Events). |
| `reload_defs!` | Reloads the combat definition files and the player supplements file. Returns the reloaded files. |
| `observation_context` | Current connection/room binding, or nil (§6.9). |
| `stats` | Live Hash: enabled state, buffer size, settings in effect, worker activity. `{ enabled: false }` when off. |
| `process(chunk, source: nil)` / `combat_relevant?(line)` | **Internal** — the downstream hook calls these; scripts don't. |

#### Settings (`DEFAULT_SETTINGS`)

```ruby
Combat::Tracker.configure(track_wounds: true, track_ucs: true, max_threads: 2)
```

| Setting | Default | Meaning |
|---|---|---|
| `enabled` | `false` | Master on/off (`enable!` sets true). |
| `track_damage` | `true` | Record damage → drives HP estimates. |
| `track_wounds` | `true` | Record critical wounds by body part (severity via `CritRanks`). |
| `track_statuses` | `true` | Record message-driven status effects. |
| `track_ucs` | `true` | Record UCS position/tierup/smite. |
| `emit_attacks` | `false` | Emit whole parsed `:attack` events for recorder-class subscribers. Attacks are also emitted while anything subscribes to `combat.attack`, without changing this setting (§6.9). |
| `max_threads` | `2` | `0` = inline (synchronous; debug mode uses this). Any value above `0` = one ordered background worker thread; the number is not a pool size. |
| `debug` | `false` | `false`, `:summary` or `:verbose` (set by `enable_debug!`). |
| `buffer_size` | `200` | Max game lines buffered between prompts. |
| `fallback_max_hp` | `350` | Max HP assumed when a creature has no template (final fallback in `CreatureInstance#max_hp` before the hardcoded 400). |

`cleanup_interval` and `cleanup_max_age` are retired (`RETIRED_SETTINGS`) and
dropped from saved settings on load. Registry pruning moved to `CreatureBase`
housekeeping; size it with `Creature.configure(cleanup_max_age:)` (§4.3).

#### Internals (for debugging)

At `enable!` the tracker installs a persistent downstream-text hook. It buffers
lines and, at each game prompt, processes the buffered chunk only if it
contains a creature link or another combat-relevant line (an attackerless
attack, a running spell's round, a room move, a sequence-closing line, or a
remembered cast). Processing runs on one ordered background worker so it never
stalls the game (or inline when `max_threads` is `0`). File roles: `tracker.rb`
(public interface), `parser.rb` (recognizes combat lines, extracts the target
from its bolded `<a exist noun>` link — same id the room roster keys on, which
is why they always line up), `processor.rb` (attack → damage → crit look-ahead
state machine), `async_processor.rb` (the worker thread), `messages.rb`
(non-combat message families delivered as `combat.<event>` while subscribed),
`recorder.rb` (persists the event stream to SQLite), `defs/*.rb` (pattern
libraries: assaults, attacks, damage, flares, messages, outcomes, pattern_gate,
sequences, spell_losses, spells, statuses, supplements, ucs).

#### Two independent debug switches

```ruby
Creature.debug_on(:changes)     # Creature registration/status/flag changes (see §8)
Combat::Tracker.enable_debug!   # Combat parsing/application details ([Combat] …)
```

### 6.6 Replacing `GameObj` (GS migration)

The GS Creature module supersedes `GameObj.npcs` / `GameObj.targets` for combat.

| Goal | Old (`GameObj`) | New (`Creature` / Combat) |
|---|---|---|
| Living creatures in room | `GameObj.npcs` (can be **`nil`**) | `Creature.in_room` (always an Array) |
| Attackable hostiles | `GameObj.targets` (client target list) | `Creature.targets` (room roster, hostile + valid) |
| First thing to attack | `GameObj.npcs.find { \|n\| n.status.nil? }` | `Creature.targets.first` |
| Dead creatures in room | `GameObj.dead` | `Creature.in_room(:dead)` |
| One creature by id | `GameObj.npcs.find { \|n\| n.id == id }` | `Creature[id]` |
| Is it dead (server flag)? | `npc.status.to_s =~ /dead/` | `c.crtr_flag?(:dead)` |
| Is it stunned? | parse the status string | `c.has_status?("stunned")` |
| Can it act? | (none) | `c.muckled?` |
| How hurt is it? | (none) | `c.hp_percent` (server health, else needs tracker) |
| Where wounded? | (none) | `c.injured_locations` (needs tracker) |
| UCS position | (none) | `c.ucs_position` (needs tracker) |
| Does it skin? | (none) | `c.template&.treasure&.has_skin?` |

Key behavioral differences that bite migrations:

- **`GameObj.npcs` can be `nil`; `Creature.in_room`/`.targets` never are** (empty
  Array on an empty room) — `Creature.in_room.each { }` is always safe.
- **`Creature#id` is an `Integer`; `GameObj#id` is a `String`.** `creature.id ==
  gameobj.id` is *always false* (`12345 == "12345"`). Bridge with
  `creature.id.to_s == gameobj.id`. (`Creature[id]` itself accepts either — it
  does `id.to_i`.)
- **No single status string.** `GameObj#status` is one string (`nil` = alive); a
  `CreatureInstance` can hold several statuses at once — use `dead?`,
  `has_status?`, `crtr_flag?`, or `statuses`, never a regex on one string.
- **`Creature.targets` decides hostility from `<crtrStatus>` flags**, not from
  the client's target list. The target list is consulted only for a creature
  that no `<crtrStatus>` has reported yet. (GS also registers a room creature
  only when it is in the target list, has a pending `<crtrStatus>`, or is a
  ridden mount.)
- **`dead?` (HP-0) needs server health or the tracker; `crtr_flag?(:dead)` is
  the authoritative server flag** and works tracker-off. A creature can also die by fatal crit
  (`fatal_crit?`) without HP reaching 0.

Before / after — "attack everything, wounded first":

```ruby
# Old — no HP awareness
loop do
  target = (GameObj.npcs || []).find { |n| n.status.nil? }
  break unless target
  waitrt?; fput "attack ##{target.id}"; pause 1
end

# New — HP-aware (tracker enabled)
Combat::Tracker.enable! unless Combat::Tracker.enabled?
while (foe = Creature.targets.min_by { |c| c.hp_percent || 100 })
  waitrt?; fput "attack ##{foe.id}"; pause 1   # `|| 100` attacks unknown-HP last
end
```

### 6.7 Worked GemStone example

Enables tracking, clears the room's hostiles most-wounded-first, then skins the
corpses the bestiary marks skinnable. Illustrative (no movement/healing/bounty):

```ruby
Creature = Lich::Gemstone::Creature unless defined?(Creature)
Combat   = Lich::Gemstone::Combat   unless defined?(Combat)

# Guard: GemStone only, and only on a Lich new enough to have this API.
unless XMLData.game =~ /^GS/ && defined?(Creature) && Creature.respond_to?(:targets)
  respond "Needs GemStone IV on Lich 5.19.0+."; exit
end

Combat::Tracker.enable! unless Combat::Tracker.enabled?   # persists per character

# Phase 1: clear the room. targets already excludes dead + decoys and requires
# hostile, so the loop ends naturally when the room is clear.
while (foe = Creature.targets.min_by { |c| c.hp_percent || 100 })
  waitrt?
  wounds = foe.injured_locations
  respond "Attacking #{foe.name} — #{foe.hp_percent}% HP" +
          (wounds.any? ? ", wounds: #{wounds.inspect}" : "")
  fput "attack ##{foe.id}"   # exact-id targeting avoids noun ambiguity
  pause 1
end

# Phase 2: skin skinnable corpses. crtr_flag?(:dead) is the server flag, so this
# works tracker-off too.
Creature.in_room(:dead).each do |corpse|
  next unless corpse.template&.treasure&.has_skin?
  waitrt?; respond "Skinning #{corpse.name}"; fput "skin ##{corpse.id}"
end
respond "Room clear."
```

### 6.8 Exact health from `<crtrStatus>`

*Moved here from lich-5 `docs/gemstone/creature-api.md`. The rows for `max_hp`, `current_hp`, `hp_percent` and `dead?` in §6.1 summarize it.*

GemStone began supplying exact `health` and `maxhealth` attributes in
`<crtrStatus>` snapshots in September 2026. Lich feeds usable values into the
existing creature HP API so scripts do not need a second, parallel set of
methods:

- `creature.health` is the exact current value from the latest snapshot. It is
  an `Integer`, including zero and negative overkill values, or `nil` when the
  latest snapshot did not provide a valid value.
- `creature.max_health` is the exact maximum from the latest snapshot. It is an
  `Integer`, including zero, or `nil` when unavailable.
- `creature.current_hp`, `creature.max_hp`, and `creature.hp_percent` prefer the
  snapshot values when both are valid integers and `max_health` is positive.
  `current_hp` and `hp_percent` preserve negative overkill values rather than
  clamping them to zero.

#### Captured feed examples

These tags are reproduced from raw GemStone server captures. A living
silver-eyed sleek onyx panther reported:

```xml
<crtrStatus exist="357970513" health="260" maxhealth="260" challenging="1"/>
```

A dead scaly burgee preserved damage beyond zero:

```xml
<crtrStatus exist="360586159" health="-16" maxhealth="340" hostile="1" dead="1" prone="1"/>
```

A noncombat black-necked hooded toucan legitimately reported zero for both
values:

```xml
<crtrStatus exist="356889321" health="0" maxhealth="0" inferior="1"/>
```

For the burgee, both `health` and `current_hp` return `-16`, and `hp_percent`
returns approximately `-4.7`. `dead?` treats zero or negative HP as dead. For
the toucan, `health` and `max_health` both retain the exact zero values, but the
positive-maximum gate keeps the existing inferred HP pathway active. A `0/0`
entity is therefore not considered dead or removed from target selection solely
because of those values.

#### Snapshot and parsing behavior

`crtrStatus` is treated as a complete snapshot. Each received tag replaces both
exact health values. An absent or malformed attribute clears its corresponding
value to `nil` rather than retaining data that is no longer the latest exact
server value. Parsing accepts only complete signed or unsigned decimal integers;
values such as `75hp`, `120.0`, `1_20`, or a whitespace-padded number become
`nil` without raising an exception.

If no new `crtrStatus` tag arrives at all, Lich has no event from which to infer
that a prior value should be cleared. The fields therefore represent the latest
received snapshot, not a time-based guarantee of freshness.

#### Fallback behavior

When either exact value is unavailable or `max_health` is zero, `max_hp`,
`current_hp`, and `hp_percent` fall back to the established template/default and
observed-damage model. The damage tracker continues accumulating combat-message
damage while server health is authoritative; it is not stopped, reset, or
rewritten by snapshots. Inferred overkill is also preserved: if observed damage
exceeds the inferred maximum, `current_hp` and `hp_percent` become negative and
`dead?` remains true because it checks for zero or less.

This means a transition to fallback can produce a different number from the
last exact server reading. That is intentional: retaining the last reading
would present stale data as current, while recalibrating `damage_taken` from a
snapshot could double-count a hit because status and combat messages arrive as
separate feed events. If valid attributes return later, the existing HP methods
immediately prefer them again.

#### Observed feed behavior

The snapshot policy was checked against 186 raw server captures totaling about
11 GB and containing 2,352,662 `crtrStatus` tags. Of those, 52,154 supplied
health data. The observations were:

- `health` and `maxhealth` were always supplied together; there were no partial
  health pairs.
- Every supplied value was a valid signed or unsigned decimal integer.
- There were 49,040 consecutive health-bearing updates for the same creature.
- There were 83 absent-to-present transitions during the feature rollout.
- There were no present-to-absent transitions for the same creature.

This supports treating the pair as part of the complete snapshot once enabled.
Clearing on a future omission also gives a safe failure mode if GemStone rolls
back or disables the attributes: scripts use the continuously maintained
inferred pathway instead of a stale value.

### 6.9 Combat observation provenance

*Moved here from lich-5 `docs/gemstone/combat/observation-provenance.md`. This is the contract for supervised controllers and Recorder consumers that need to know which connection, room and moment a combat event came from.*

This additive native contract supports bounded supervised controllers and
Recorder consumers without another combat parser, listener, or persisted
configuration change. It describes source-backed offline tests, not live
gameplay certification.

#### Source and batch

`Combat::Tracker.observation_context` returns a frozen binding-only hash, or nil:

```ruby
{ connection_id: Integer, game: String, character: String, room_epoch: Integer }
```

The connection ID is the public `Game.thread.object_id` of the live parser
thread. Game/character are copied frozen strings; room epoch is
`XMLData.room_count`, not a map room number. Reading this method does not
initialize, enable, configure, or save the tracker. Current context is only for
comparison; it must never be attached to a delayed event by a consumer.

The native downstream hook attaches `event[:source]`:

```ruby
{ connection_id: Integer, game: String, character: String, room_epoch: Integer,
  sequence: Integer, received_at: Float }
```

The hash and strings are frozen. Sequence is a positive increasing ingress
counter; it can have gaps. `received_at` is the monotonic timestamp captured
immediately after the socket read, before socket-read hooks and the parser queue.
It is not wall-clock time, server time, command acknowledgment, or proof that
an attack was caused by a particular command.

`Game.current_ingress_time` exposes that timestamp only on the exact
`Game.thread` during its current queue-item dispatch, and clears it in ensure.
Legacy direct dispatches, other threads, and absent/invalid timestamps return
nil. The tracker never substitutes the later hook or combat-worker clock.

`Game.process_server_string` parses XML before running downstream hooks. The
tracker therefore requires main-stream state and rejects room/stream protocol
transitions and partial tags. Object links, bold wrappers, and prompt tags are
allowed. A prompt-delimited chunk retains its **first** fragment's source;
different bindings, unknown source, or buffer truncation invalidate the whole
chunk. This is deliberately conservative: unrelated preceding text can make
the chunk too old for a consumer's action window.

A standalone, complete `room objs` or `room players` component is omitted
from the combat buffer intentionally. The processor already skips component
lines because roster links can look like combat targets. XML parsing and
other downstream hooks still receive the original fragment; this exclusion
does not suppress roster updates. Keeping it out of the buffer also prevents
roster-only links from satisfying the creature gate or displacing combat text
at the buffer limit. It contributes neither an event nor a source timestamp.
Only the strictly recognized standalone refresh is exempt: mixed combat and
component fragments, nested components, split tags, and transition markup
still invalidate provenance. The next retained fragment must match the
buffer's original connection, character and room binding.

The async worker copies and forwards source; it never rereads current room.
A held cast preserves its initiating source when a same-binding later chunk
supersedes it with a spell result. Missing or changed later binding invalidates
that source instead of assigning a new room/time.
Pre-flares held for the next chunk likewise retain their original source;
an attack that claims them takes the oldest contributing receipt, or nil
when any contributing binding is absent or different. An unclaimed held
flare emitted on its own never acquires the newer chunk's timestamp.

`Processor.process` adds a frozen `event[:observation_batch]` before callbacks:

```ruby
{ id: Integer, index: Integer, size: Integer }
```

ID is positive and increases per nonempty processing invocation; index is
zero-based, size is the complete parsed event count. Existing `_uid`,
`root_uid`, and `parent_uid` retain their in-batch meaning. Consumers must
collect every index before treating the batch as complete; a root callback
can precede a contradictory child. Missing callbacks, interrupted emission,
or truncated consumer queues mean incomplete evidence, not success/failure.
Batch completion proves only this parser emission set, not absence of later
game output or unsupported effects. Batch IDs are process-local, not durable.

`Tracker.process`, `AsyncProcessor.process_async`, `Processor.process`, and
`Processor.parse_events` accept optional `source: nil`. Existing positional
calls remain valid and produce unavailable source. Direct `parse_events`
does not supply an emission batch. Explicit supplied metadata is a trusted
local replay/integration seam, not authenticated input or new authority.
Direct callers of `Processor.process` must serialize complete invocations;
production already does this through the ordered `AsyncProcessor` worker.

#### Transient demand and consumer obligations

Existing attack parsing/emission gates use
`settings[:emit_attacks] || Events.any_for?('combat.attack')`. Demand is snapshotted
once per complete `Processor.process` invocation, so a subscriber cannot join or
leave halfway through a batch. Subscribing requests complete native attack
outcomes beginning with the next processing invocation; unsubscribing restores
the previous setting-driven behavior after the current invocation. This does
**not** turn a
disabled tracker on or write settings. Consumers must require the
tracker to be enabled explicitly and unsubscribe on completion.

Callbacks must remain bounded and command-free: copy relevant data into a
consumer queue, then classify on its owner thread. Require exact run/context,
target ID, initiation ownership, freshness, complete batch and supported
outcome evidence. Unknown, inbound, foreign, targetless, ambiguous, stale, or
incomplete observations do not establish an own-action failure. Creature HP
changes alone cannot establish which actor caused damage.

#### Offline proof

`spec/lib/games_spec.rb` tests original queue time, exact-thread visibility,
legacy nil, and normal/exception cleanup. Combat specs cover production-hook
main-stream capture, protocol/mixed-room/overflow rejection, delayed async
copying, held/superseding provenance, batch completeness metadata, and actual
subscriber removal. Tracker fixtures suppress only automatic initialization;
they do not load saved character settings or send game commands.

---

## 7. XML parser integration (the feed plumbing)

File: `lib/common/xmlparser.rb`. This is where the raw server stream becomes
registry state. The dispatcher is agnostic but **branches by game**.

### Room clearing (both games)

On navigation and on a room-objs refresh, the roster is cleared and rebuilt:

```ruby
Lich::Gemstone::Creature.clear_room     if defined?(Lich::Gemstone::Creature)
Lich::DragonRealms::Creature.clear_room if defined?(Lich::DragonRealms::Creature)
```

DR then rebuilds the roster from the `<crtrStatus>` batch that follows the
refresh.

### `<crtrStatus>` handling — game-branched

The parser hands each tag to the game's delta module
(`Lich::Common::XMLParserDelta`, registered per game in
`lib/dragonrealms/xml_delta.rb` / `lib/gemstone/xml_delta.rb`):

```ruby
crtr_id = attributes['exist']
if crtr_id
  crtr_flags = attributes.reject { |k, _| k == 'exist' }
  case XMLParserDelta.for(XMLData.game).apply_crtr_status(crtr_id, crtr_flags, in_room_objs: @active_ids.include?('room objs'))
  when true then @dr_crtr_ids << crtr_id               # DR: applied, remember arrival order
  when :applied then nil                               # GS: applied to a known in-room creature
  else @pending_crtr_status[crtr_id] = crtr_flags      # defer until the <a> text path
  end
end
```

- **DR:** `Lich::DragonRealms::XMLDelta.apply_crtr_status` calls
  `Creature.sync` (creature created id-first) and returns `true`, so the id is
  queued for stream-order name pairing.
- **GS inside room objs, or for a creature not in the current room roster:**
  flags are **stashed** in `@pending_crtr_status` because GS registration
  + room-marking happens on the bolded `<a>` room-object *text* path. Applying
  here and skipping that path would update flags but leave the creature out of
  the roster after the next `clear_room` (it'd sync but never reappear in
  `targets`/`in_room`).
- **GS standalone tag (outside room objs) for a creature already in the room
  roster:** `Lich::Gemstone::XMLDelta.apply_crtr_status` calls
  `sync_crtr_status` at once and returns `:applied`; nothing is stashed.

### GS room-object text path

For a bold `<a exist noun>` room object whose id is a current target, has
pending flags, or is a ridden mount (the link right after "who is riding"):

```ruby
creature = Lich::Gemstone::Creature.register(text_string, @obj_exist, @obj_noun)
if creature && (pending_flags = @pending_crtr_status.delete(@obj_exist))
  creature.sync_crtr_status(pending_flags)
end
creature&.infer_crtr_flags(@mount_rider ? { mount: true } : {})
```

A ridden mount sends no `<crtrStatus>` until it is first harmed, so it gets an
inferred `mount` flag until a real tag arrives.

### DR room-object paths

**Linked room-objs** (`<a exist noun>` inside the bold run, the Saga-identity
dialect) take the `<a>` text path: the parser builds the name from the bolded
article plus the link text and calls
`Lich::DragonRealms::Creature.register(name, id, noun)` then
`apply_room_name(name, noun)`. The link's `noun=` (stripped) wins over the
name's last word.

**Unlinked room-objs** (legacy dialect) bold NPC names carry no `<a>` tag, so
while `XMLData.stream_feature?(:links)` is false they're captured in stream
order (`@dr_room_npc_names`) and paired to `@dr_crtr_ids` at the prompt —
**all-or-nothing**, only when the counts match exactly:

```ruby
if !@dr_crtr_ids.empty? && @dr_crtr_ids.length == @dr_room_npc_names.length
  @dr_crtr_ids.each_with_index { |id, i| Creature[id]&.apply_room_name(@dr_room_npc_names[i]) }
end
@dr_room_npc_names = []; @dr_crtr_ids = []   # reset every prompt
```

On any mismatch (e.g. a bold room entity that emits no crtrStatus) naming is
**skipped** rather than risk a shifted mis-pair — assess still backfills names
by id later.

### assess stream parsing (DR name/position authority)

`XMLData.parse_assess_line(text, ids, link_nouns = {})` turns one reconstructed
assess line into a structured Hash. `link_nouns` maps an `exist` id to the
`noun=` of an `<a>` link seen in the assess stream. Supporting constants:

- `ASSESS_RANGES = { 'melee' => :melee, 'pole weapon' => :pole, 'missile' => :missile }`
- `ASSESS_RELATION` regex matching `flanking`/`facing`/`behind`/`advancing on`/…
  + target.

The parser: strips the trailing `| F` face-hint; matches
`name (number: status) is|are rest at <range> range`; extracts an optional target
assess number; splits `rest` into `relation` + `target`; normalizes
`"moving to flank"` → `"flanking"`; resolves subject/target ids from the ordered
`<d cmd='look #id'>` ids (self has no subject id; negative ids ⇒ PCs). Returns a
Hash with `:name, :id, :noun, :number, :status, :relation, :target, :target_id,
:target_number, :range, :self, :pc` (`:noun` is the subject's link noun, or nil)
— or nil for the header/unparseable lines.

At `popStream` for the assess stream, DR feeds it in (skipping self and PCs):

```ruby
if XMLData.game =~ /^DR/ && !entry[:self] && !entry[:pc] && defined?(Lich::DragonRealms::Creature)
  Lich::DragonRealms::Creature.feed_assess(entry)
end
```

`XMLData.assess_creatures` returns just the creature entries
(`@assess.reject { |e| e[:self] || e[:pc] }`).

---

## 8. The debug system (`$creature_debug`)

A single global toggles live echo of registration/status/flag changes.
`Creature.debug_on(level)` (or `CreatureInstance.debug_on`) sets it.

| Value | Effect |
|-------|--------|
| `false` (default) | Silent. |
| `true` / `:changes` | Report changes only (registration, +/-status, flag transitions). |
| `:all` | On each `<crtrStatus>`, report **every** known flag and its value. |
| `:active` | On each `<crtrStatus>`, report **only** active (true) flags. |

`report_crtr_snapshot` reads straight from the tag attributes, so a snapshot
reflects exactly what the feed sent, independent of how the mutation logic
applied it. Output goes through `respond` (visible in your client) prefixed
`--- <name> (<id>): …`.

---

## 9. Registry lifecycle & capacity

- **Birth:** `register` (directly in GS via the parser; via `sync`/`feed_assess`
  or the linked room-objs path in DR). Room-marking always happens; instance creation is gated on
  `auto_register?` and capacity.
- **Room presence:** tracked separately in `@current_room_ids`, cleared on nav /
  room refresh and rebuilt from the next feed. `targets`/`in_room` read the
  roster, not the whole registry.
- **Death:** a creature confirmed dead (`crtr_flag?(:dead)`, or GS HP-0) stays
  in the registry and can still show in `in_room` **while the room still reports
  it**. It's excluded from `targets` (via `valid_target?`). Once it drops out of
  the room feed it leaves the roster; the instance lingers in `all` until aged
  out.
- **Eviction:** `housekeep` (from `register`, at most every 60 s) runs
  `cleanup_old`, which drops instances unseen (`last_seen_at`) for
  `cleanup_max_age` seconds (default 600). Creatures in the current or
  previous room are sheltered. When the registry is full, `register` evicts
  the least-recently-seen out-of-room instance (see §4.3).
- **Capacity:** `max_size` default 1000. `register` refuses (returns nil) only
  when every registered creature is in the current room.
- **ID recycling:** the server **reuses `exist` ids.** A stale cached flag/name
  could in principle misapply to an unrelated creature that reuses an id — the
  parser resets its pairing buffers every prompt/refresh to bound this, GS
  `Creature.register` forgets an instance whose id comes back under a different
  name, and reachability logic should not assume an id is unique over time.

---

## 10. Agnostic vs DR vs GS — comparison matrix

| Concern | Agnostic (`CreatureBase`) | DragonRealms | GemStone |
|---|---|---|---|
| Registry / roster / `[]`/`all`/`clear`/`cleanup_old` | ✅ defines | inherits | inherits |
| `targets` / `in_room` / filters | ✅ defines | inherits | inherits |
| `<crtrStatus>` flag vocab + reconciliation | ✅ defines | inherits | inherits |
| Status timers (`STATUS_DURATIONS`) | ✅ defines | inherits | inherits |
| `configure`/`max_size`/`auto_register?` | ✅ defines | inherits | inherits |
| Debug (`$creature_debug`, snapshots) | ✅ defines | inherits + facade `debug_on` | inherits + facade `debug_on` |
| Facade methods (`Lich::Common::CreatureFacade`) | ✅ defines | extends | extends (+ `register`/`stats` overrides) |
| Feed shape | — | **3 streams** (crtrStatus id-first + room-objs names, linked or unlinked + assess) | **1 stream** (room-objs `<a exist noun>` + inline/pending crtrStatus) |
| Facade feed entry points | — | `sync`, `feed_assess` | none (parser calls `register` directly) |
| Name source | — | assess (authoritative) / room-objs (link, or stream-order when unlinked) | inline `<a>` name |
| `valid_target?` rule | host-supplied | `!dead` | `!dead && !HP0 && !animated-decoy && !appendage` |
| Positional/relational data | — | `relation`, `range`, `target`, `balance`, `off_balance?` (assess pull) | — |
| assess-only conditions (`cursed?`, `friendly?`) | — | ✅ | — |
| HP / damage / injuries | — | — | ✅ |
| UCS tracking | — | — | ✅ |
| Bestiary (`CreatureTemplate` + support classes) | — | — | ✅ |
| `stats` keys | — | `{instances,max_size,auto_register,cleanup_max_age}` | `+ templates` |
| External populator | — | XML parser | XML parser **+ `Combat::Tracker`** |

---

## 11. Gotchas, edge cases & known issues

- **`CreatureBase` holds no data.** `;e echo Lich::Common::CreatureBase` shows a
  module, not creatures. Use the game facade's `.in_room` / `.all`.
- **`Creature.damage_report` / `print_damage_report` no longer exist.** They
  delegated to `CreatureInstance` class methods that were never defined, so
  they always raised `NoMethodError`; lich-5 #1717 removed them. A script that
  still calls them gets `NoMethodError` from the facade itself.
- **`configure` resets omitted options.** `configure(max_size: 2000)` silently
  resets `auto_register` back to `true` and `cleanup_max_age` back to `600`. Always pass every option you want to
  keep.
- **Unknown filters return `[]`.** A typo'd filter (`:not_prnoe`, `:hostle`)
  empties the whole result — it does not raise. Stick to `KNOWN_FLAG_NAMES`.
- **`sync_crtr_status` clears absent flags.** It's a full snapshot; don't expect
  a partial tag to be a delta.
- **DR assess fields go stale.** `range`, `balance`, `conditions`, `relation`,
  `target` are pull snapshots. Re-`assess` and check `enriched?`/`enriched_at`
  before relying on them. crtrStatus flags (`crtr_flag?`, `has_status?`) are
  fresh push data.
- **DR `friendly?` is temporary manipulation, not a durable ally flag.**
  crtrStatus can still say `hostile="1"` while `friendly?` is true.
- **DR name pairing is all-or-nothing.** If the bold-name count ≠ crtrStatus id
  count for a refresh, no stream-order names are applied that refresh (assess
  still names by id later). So a freshly-synced DR creature may have `name ==
  nil` briefly.
- **`current_room_ids` is a copy; the roster is not.** Mutate the return value
  freely; never mutate anything the internals hand you elsewhere.
- **GS `dead?` (HP-0) ≠ crtrStatus `:dead`.** `valid_target?` and `muckled?`
  check both; a filter `:dead` checks only the crtrStatus classification flag.
- **`add_injury` raises on bad body parts.** Only `BODY_PARTS` are valid.
- **ID recycling.** Don't assume an `exist` id maps to one creature forever.
- **Registry can refuse registration when full** — only when every registered
  creature is in the current room. Presence is still marked, but the creature
  won't appear in queries.
- **GS only: the Combat tracker is off by default.** `injured_locations`,
  `fatal_crit?`, UCS values and `damage_taken` are empty until
  `Combat::Tracker.enable!` runs once (persists per character). HP readers use
  exact server health when `<crtrStatus>` sends it (§6.8). See §6.5.
- **GS only: `Combat::Tracker.configure` merges; base `Creature.configure`
  resets.** Two different config methods with opposite semantics — don't confuse
  them.
- **GS `CreatureInstance#id` is `Integer`; `GameObj#id` is `String`.** `==`
  between them is always false; bridge with `.to_s` (see §6.6).

---

## 12. Cheat sheets & inline `;e` snippets

> `;e <ruby>` executes Ruby inline; use `respond`/`puts` to print to your client.
> Swap `Lich::DragonRealms::Creature` for `Lich::Gemstone::Creature` on GS.

### DragonRealms

```ruby
# Everything in the room (live or dead) — the full picture
;e Lich::DragonRealms::Creature.in_room.each { |c| respond "#{c.id} name=#{c.name.inspect} noun=#{c.noun.inspect} dead=#{c.crtr_flag?(:dead)} hostile=#{c.crtr_flag?(:hostile)} range=#{c.range.inspect} balance=#{c.balance.inspect} statuses=#{c.statuses}" }

# Just IDs of dead mobs in the room
;e respond Lich::DragonRealms::Creature.in_room(:dead).map(&:id).inspect

# Just IDs of prone mobs in the room
;e respond Lich::DragonRealms::Creature.in_room(:prone).map(&:id).inspect

# Attackable hostiles only
;e Lich::DragonRealms::Creature.targets.each { |c| respond "#{c.id} #{c.noun} off_balance=#{c.off_balance?}" }

# Registry-wide (not just this room) + stats
;e respond Lich::DragonRealms::Creature.stats.inspect; Lich::DragonRealms::Creature.all.each { |c| respond "#{c.id} #{c.name.inspect} enriched=#{c.enriched?}" }

# Watch it populate live
;e Lich::DragonRealms::Creature.debug_on(:changes)   # :all / :active / false
```

### GemStone

> Requires Lich **5.19.0+**. Wounds/UCS need the Combat tracker enabled; HP
> does too unless the server sends `health`/`maxhealth` (§6.8).

```ruby
# Turn on combat analytics (persists per character; no-op if already on)
;e Lich::Gemstone::Combat::Tracker.enable! unless Lich::Gemstone::Combat::Tracker.enabled?

# Everything in the room
;e Lich::Gemstone::Creature.in_room.each { |c| respond "#{c.id} #{c.name} hp=#{c.hp_percent}% dead=#{c.dead?} muckled=#{c.muckled?}" }

# Attackable hostiles, wounded first (needs tracker for hp_percent)
;e Lich::Gemstone::Creature.targets.sort_by { |c| c.hp_percent || 100 }.each { |c| respond "#{c.noun} #{c.hp_percent}% wounds=#{c.injured_locations.inspect}" }

# Server dead flag (works tracker-off) vs HP-0 dead? (needs tracker)
;e Lich::Gemstone::Creature.in_room(:dead).each { |c| respond "#{c.id} #{c.name} fatal_crit=#{c.fatal_crit?}" }

# UCS state (unarmed)
;e c = Lich::Gemstone::Creature.targets.first; respond c ? "pos=#{c.ucs_position.inspect} tierup=#{c.ucs_tierup.inspect} smote=#{c.smote?}" : "no target"

# Bestiary lookup
;e t = Lich::Gemstone::CreatureTemplate['kobold']; respond t ? "#{t.name} lvl #{t.level} hp #{t.max_hp} skin=#{t.treasure.has_skin?}" : "no template"

# Tracker controls
;e Lich::Gemstone::Combat::Tracker.set_fallback_hp(500)
;e respond Lich::Gemstone::Combat::Tracker.stats.inspect
;e Lich::Gemstone::Combat::Tracker.enable_debug!   # verbose [Combat] logging
```

### Filter quick reference (both games)

- Status filters: `:immobilized :webbed :sleeping :disoriented :stunned :rooted
  :calm :kneeling :prone :sitting :flying :hovering :hidden :blind :poisoned :sunburst
  :silenced :slowed :crippled :limb_favored :amputated`
  (plus timer names `:breeze :bind :web :entangle :hypnotism :mass_calm :sleep
  :roundtime :dazed`)
- Classification filters: `:hostile :disengaged :dead :sympathetic :ascended
  :inferior :ascension_boss :mini_boss :challenging :rider :mount`
- Any filter can be negated: `:not_dead`, `:not_prone`, …
- Filters are ANDed; an unknown filter returns `[]`.
