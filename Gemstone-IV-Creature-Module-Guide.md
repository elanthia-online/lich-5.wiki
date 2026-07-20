<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Using the Creature Module in Lich Scripts (GemStone IV)</h1>
<p>A beginner-friendly guide to <code>Lich::Gemstone::Creature</code>: what it is, why it
exists, and how to use it instead of <code>GameObj.npcs</code> and <code>GameObj.targets</code>.</p>
<p><strong>Applies to:</strong> GemStone IV only. Requires <strong>Lich 5.19.0 or newer</strong> (released
2026-07-17), which added the room-aware <code>Creature.targets</code> / <code>Creature.in_room</code>
methods, the creature template library, and structured status flags.</p>
<p>This guide assumes you have never used <code>GameObj</code> or the <code>Creature</code> module before.
Every term is explained the first time it appears.</p>
<hr>
<h2>Table of contents</h2>
<ol>
<li><a href="https://claude.ai/chat/b4d94c36-3ca4-4d44-9c3a-7016edac1d40#1-what-problem-does-this-solve">What problem does this solve?</a></li>
<li><a href="https://claude.ai/chat/b4d94c36-3ca4-4d44-9c3a-7016edac1d40#2-quick-start">Quick start</a></li>
<li><a href="https://claude.ai/chat/b4d94c36-3ca4-4d44-9c3a-7016edac1d40#3-how-to-reference-the-module-in-your-script">How to reference the module in your script</a></li>
<li><a href="https://claude.ai/chat/b4d94c36-3ca4-4d44-9c3a-7016edac1d40#4-the-two-methods-you-will-use-most">The two methods you will use most</a></li>
<li><a href="https://claude.ai/chat/b4d94c36-3ca4-4d44-9c3a-7016edac1d40#5-what-each-result-is-the-creatureinstance-object">What each result is: the CreatureInstance object</a></li>
<li><a href="https://claude.ai/chat/b4d94c36-3ca4-4d44-9c3a-7016edac1d40#6-filters-narrowing-the-list">Filters: narrowing the list</a></li>
<li><a href="https://claude.ai/chat/b4d94c36-3ca4-4d44-9c3a-7016edac1d40#7-statuses-vs-classification-flags">Statuses vs classification flags</a></li>
<li><a href="https://claude.ai/chat/b4d94c36-3ca4-4d44-9c3a-7016edac1d40#8-hp-tracking">HP tracking</a></li>
<li><a href="https://claude.ai/chat/b4d94c36-3ca4-4d44-9c3a-7016edac1d40#9-bestiary-templates-static-facts-about-a-creature">Bestiary templates: static facts about a creature</a></li>
<li><a href="https://claude.ai/chat/b4d94c36-3ca4-4d44-9c3a-7016edac1d40#10-replacing-gameobj-side-by-side">Replacing GameObj: side-by-side</a></li>
<li><a href="https://claude.ai/chat/b4d94c36-3ca4-4d44-9c3a-7016edac1d40#11-gotchas-and-differences-to-remember">Gotchas and differences to remember</a></li>
<li><a href="https://claude.ai/chat/b4d94c36-3ca4-4d44-9c3a-7016edac1d40#12-full-method-reference">Full method reference</a></li>
<li><a href="https://claude.ai/chat/b4d94c36-3ca4-4d44-9c3a-7016edac1d40#13-a-complete-illustrative-example">A complete (illustrative) example</a></li>
<li><a href="https://claude.ai/chat/b4d94c36-3ca4-4d44-9c3a-7016edac1d40#14-cheat-sheet">Cheat sheet</a></li>
</ol>
<hr>
<h2>1. What problem does this solve?</h2>
<p>When you play GemStone, monsters (the game calls them "creatures" or "NPCs")
appear in the room with you. Almost any combat or hunting script needs to answer
questions like:</p>
<ul>
<li>What creatures are in this room right now?</li>
<li>Which of them can I attack?</li>
<li>Is that one dead yet? Stunned? Webbed?</li>
<li>How hurt is it?</li>
<li>Will it give a skin if I kill it?</li>
</ul>
<p>For years, scripts answered the first questions with the <strong><code>GameObj</code></strong> system.
<code>GameObj</code> is a general-purpose registry of every "thing" the game tells your
client about: creatures, other players, items on the ground, items in your
hands, and so on. It works, but it was not built specifically for combat, so
using it for combat means writing a lot of careful filtering by hand.</p>
<p>The <strong><code>Creature</code></strong> module is a newer, purpose-built system just for the
creatures you fight. It tracks each creature's status, injuries, and hit points,
and it can look up static reference data (a "bestiary") about that creature
type. It gives you clean, combat-focused methods so you write less error-prone
code.</p>
<p>You do not have to register creatures yourself. As you move around and the game
sends room information, Lich automatically keeps the <code>Creature</code> module's list of
"what is in this room" up to date. You just read from it.</p>
<blockquote>
<p><strong>Trust note:</strong> using the <code>Creature</code> module only reads game state and sends
normal game commands, so it does not require <code>;trust</code>. (You only need trust
for file access, network access, or GTK windows.)</p>
</blockquote>
<hr>
<h2>2. Quick start</h2>
<p>Here is the smallest useful thing you can do. Put this in a <code>.lic</code> file and run
it in a GemStone game:</p>
<pre><code class="language-ruby">Creature = Lich::Gemstone::Creature unless defined?(Creature)

# Everything hostile and attackable in the room, right now:
foes = Creature.targets

if foes.empty?
  respond "Nothing to fight here."
else
  respond "There are #{foes.size} things I can attack:"
  foes.each { |c| respond "  - #{c.name} (id #{c.id}), HP #{c.hp_percent}%" }
end
</code></pre>
<p><code>Creature.targets</code> returns a plain Ruby Array. If nothing is attackable it is an
empty Array (never <code>nil</code>), so <code>foes.each</code> is always safe.</p>
<p>The rest of this guide explains each piece.</p>
<hr>
<h2>3. How to reference the module in your script</h2>
<p>The full name of the module is <code>Lich::Gemstone::Creature</code>. That is a lot to
type, so most scripts create a short alias at the top of the file:</p>
<pre><code class="language-ruby">Creature = Lich::Gemstone::Creature unless defined?(Creature)
</code></pre>
<p>The <code>unless defined?(Creature)</code> part is important: it means "only make this
alias if the name <code>Creature</code> is not already available." In a GemStone session
the <code>Lich::Gemstone</code> namespace is often already in scope, so <code>Creature</code> may
already work on its own. The line above is safe either way.</p>
<p><strong>Every code example in this guide assumes you have that alias line at the top of
your script.</strong> If you prefer, you can skip the alias and write the full
<code>Lich::Gemstone::Creature.targets</code> everywhere instead.</p>
<h3>Make sure the feature exists</h3>
<p>These methods only exist on Lich 5.19.0 and newer. It is polite to check and
exit cleanly on older versions rather than crash with a confusing error:</p>
<pre><code class="language-ruby">Creature = Lich::Gemstone::Creature unless defined?(Creature)

unless defined?(Creature) &amp;&amp; Creature.respond_to?(:targets)
  respond "This script needs Lich 5.19.0 or newer."
  exit
end
</code></pre>
<p>You can also check the version number directly if you prefer:</p>
<pre><code class="language-ruby">if Gem::Version.new(LICH_VERSION) &lt; Gem::Version.new("5.19.0")
  respond "This script needs Lich 5.19.0 or newer."
  exit
end
</code></pre>
<hr>
<h2>4. The two methods you will use most</h2>
<p>There are two workhorse methods. Both look at the <strong>current room</strong> and both
return an Array of creature objects.</p>
<h3><code>Creature.in_room</code></h3>
<p>Returns <strong>every creature the game is currently tracking in your room</strong>, whether
it is alive, dead, hostile, or friendly.</p>
<pre><code class="language-ruby">Creature.in_room       # =&gt; [creature, creature, ...] (may be empty)
</code></pre>
<p>Think of this as the replacement for <code>GameObj.npcs</code> ("everything in the room").</p>
<h3><code>Creature.targets</code></h3>
<p>Returns only the creatures that are <strong>hostile to you and are valid to attack</strong>.
"Valid to attack" means the module has already thrown out things you should not
swing at: dead creatures, and decoys such as detached tentacles, claws, or
animated illusions.</p>
<pre><code class="language-ruby">Creature.targets       # =&gt; [creature, creature, ...] (may be empty)
</code></pre>
<p>Think of this as the replacement for <code>GameObj.targets</code> ("things I can fight").</p>
<p>Because <code>Creature.targets</code> has already done the filtering, "find something to
attack" becomes a one-liner:</p>
<pre><code class="language-ruby">foe = Creature.targets.first     # nil if there is nothing to attack
</code></pre>
<h3>Why not just use <code>GameObj.targets</code>?</h3>
<p>This is the single biggest reason the module exists, so it is worth
understanding.</p>
<p><code>GameObj.targets</code> is built from the game client's <strong>currently selected target
list</strong> (the targets your frontend has highlighted). That list is a UI control.
It can become stale: it may still list something after it has died, or after you
have walked into a new room, until the client refreshes it.</p>
<p><code>Creature.targets</code> does not use the selected-target list at all. It uses the
module's own room roster, which Lich rebuilds from the room information the game
sends. It then keeps only creatures flagged hostile and confirmed valid. The
result reflects what is actually in front of you, not what your client last
highlighted.</p>
<hr>
<h2>5. What each result is: the CreatureInstance object</h2>
<p>Every element of the Arrays above is a <strong>CreatureInstance</strong> - one live creature.
You read information off it by calling methods. Here are the everyday ones.</p>
<h3>Identity</h3>
<pre><code class="language-ruby">c = Creature.targets.first

c.id      # =&gt; 12345      the creature's exact game id (a whole number / Integer)
c.noun    # =&gt; "kobold"   the short noun
c.name    # =&gt; "a war-scarred kobold"   the full display name
</code></pre>
<p>To attack a specific creature, the safest command uses its id, because two
creatures can share the same noun:</p>
<pre><code class="language-ruby">fput "attack ##{c.id}"     # sends: attack #12345
</code></pre>
<p>The <code>#</code> in front of the number is GemStone's way of saying "this exact object,"
which avoids the ambiguity of <code>attack kobold</code> when three kobolds are present.</p>
<h3>Is it worth attacking / can it act?</h3>
<pre><code class="language-ruby">c.dead?          # =&gt; true if the creature is at 0 HP
c.valid_target?  # =&gt; true if it is alive and not a decoy/appendage
c.muckled?       # =&gt; true if it currently cannot act
</code></pre>
<p><code>muckled?</code> is true when a creature is webbed, stunned, sleeping, immobilized,
rooted, or dead - the states in which it cannot fight back. Note this describes
the <em>creature's</em> ability to act, not whether <em>you</em> should attack it. In fact you
often want to attack muckled creatures, since they cannot retaliate.</p>
<h3>Its statuses</h3>
<pre><code class="language-ruby">c.has_status?("stunned")   # =&gt; true / false
c.statuses                 # =&gt; ["stunned", "prone"]  (an Array of strings)
</code></pre>
<h3>Its hit points</h3>
<pre><code class="language-ruby">c.hp_percent    # =&gt; 62.5   percent of max HP remaining (a number 0-100)
c.current_hp    # =&gt; 250    estimated current HP
c.max_hp        # =&gt; 400    estimated maximum HP
c.low_hp?       # =&gt; true if at or below 25 percent (you can pass a different threshold)
c.low_hp?(10)   # =&gt; true if at or below 10 percent
</code></pre>
<h3>Its bestiary data</h3>
<pre><code class="language-ruby">c.template               # =&gt; a CreatureTemplate object, or nil if this creature
                         #    type is not catalogued
c.has_template?          # =&gt; true / false
c.template&amp;.max_hp       # =&gt; 400  (use &amp;. so it is safe when template is nil)
c.template&amp;.treasure&amp;.has_skin?   # =&gt; true if this creature type yields a skin
</code></pre>
<p>More on templates in <a href="https://claude.ai/chat/b4d94c36-3ca4-4d44-9c3a-7016edac1d40#9-bestiary-templates-static-facts-about-a-creature">section 9</a>.</p>
<hr>
<h2>6. Filters: narrowing the list</h2>
<p>Both <code>Creature.in_room</code> and <code>Creature.targets</code> accept optional <strong>filters</strong> so you
do not have to filter the Array yourself afterward.</p>
<p>A filter is a status name or classification name, given as a symbol or string.
You can pass more than one; they are combined with AND (a creature must match all
of them to be included).</p>
<pre><code class="language-ruby">Creature.in_room(:dead)               # dead creatures in the room
Creature.in_room(:prone)              # creatures that are prone
Creature.targets(:stunned)            # hostile, attackable, and stunned
Creature.in_room(:mount)              # creatures that are mounts
</code></pre>
<p>Put <code>not_</code> in front of a name to negate it:</p>
<pre><code class="language-ruby">Creature.targets(:not_stunned)              # hostiles that are NOT stunned
Creature.targets(:not_stunned, :not_prone)  # hostiles that are neither stunned nor prone
Creature.in_room(:not_dead)                 # everything in the room that is not dead
</code></pre>
<p>Because <code>Creature.targets</code> already requires hostile and valid, its filters are
applied <em>on top of</em> that. So <code>Creature.targets(:not_webbed)</code> means "hostile,
attackable, and not webbed."</p>
<blockquote>
<p>A positive filter for a name the module does not recognize matches nothing.
When in doubt, use the recognized names listed in the next section.</p>
</blockquote>
<hr>
<h2>7. Statuses vs classification flags</h2>
<p>The module tracks two different kinds of facts about a creature. You do not have
to memorize which bucket a name lives in - <code>has_status?</code>, the <code>flag_active?</code>
check, and filters all work regardless. But it helps to know what exists.</p>
<p><strong>Statuses</strong> are temporary combat conditions. Check one with
<code>c.has_status?("name")</code>, or use the name as a filter.</p>

Status | Meaning
-- | --
stunned | Stunned
immobilized | Cannot move
webbed | Held by a web
sleeping | Asleep
rooted | Rooted in place
disoriented | Disoriented
calm | Calmed
prone | Knocked down (lying)
kneeling | Kneeling
sitting | Sitting
flying | Flying
hovering | Hovering


<hr>
<h2>13. A complete (illustrative) example</h2>
<p>A small script that clears the hostiles in a room, wounded first, then skins any
corpses the bestiary says are skinnable. This is meant to teach the API - it is
not a full hunting script (no movement, no healing, no bounty logic).</p>
<pre><code class="language-ruby">=begin
  author: your-name
  game: gs
  tags: [combat, example]
  required: Lich &gt; 5.19.0
  version: 1.0

  changelog:
    1.0 (2026-07-20):
      Example for the Creature module usage guide.
=end

Creature = Lich::Gemstone::Creature unless defined?(Creature)

# Only run on GemStone, and only on a Lich new enough to have this API.
unless XMLData.game =~ /^GS/ &amp;&amp; defined?(Creature) &amp;&amp; Creature.respond_to?(:targets)
  respond "This example needs GemStone IV on Lich 5.19.0 or newer."
  exit
end

# Phase 1: clear the room, always striking the most wounded hostile first.
# Creature.targets already excludes dead creatures and decoys, and only
# includes hostiles, so the loop naturally ends when the room is clear.
while (foe = Creature.targets.min_by { |c| c.hp_percent || 100 })
  waitrt?                          # respect roundtime before acting
  respond "Attacking #{foe.name} (#{foe.hp_percent}% HP)"
  fput "attack ##{foe.id}"         # exact-id targeting avoids noun ambiguity
  pause 1
end

# Phase 2: skin the corpses the bestiary marks as skinnable.
Creature.in_room(:dead).each do |corpse|
  next unless corpse.template&amp;.treasure&amp;.has_skin?
  waitrt?
  respond "Skinning #{corpse.name}"
  fput "skin ##{corpse.id}"
end

respond "Room clear."
</code></pre>
<hr>
<h2>14. Cheat sheet</h2>
<pre><code class="language-ruby">Creature = Lich::Gemstone::Creature unless defined?(Creature)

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
c.dead?                          # true at 0 HP
c.hp_percent                     # 0-100
c.low_hp?(20)                    # true at or below 20%
c.has_status?("stunned")         # true / false
c.crtr_flag?(:hostile)           # true / false
c.muckled?                       # creature cannot act
c.template&amp;.treasure&amp;.has_skin?  # will it yield a skin?

# --- Attacking ---
fput "attack ##{c.id}"           # target by exact id
</code></pre>
<p><strong>Remember:</strong> ids are Integers here (Strings in <code>GameObj</code>); a creature can hold
several statuses at once (use <code>has_status?</code> / <code>crtr_flag?</code>, not a status string);
<code>in_room</code> is the room while <code>all</code> is everything ever tracked; and this is a
GemStone IV feature that needs Lich 5.19.0 or newer.</p></body></html><!--EndFragment-->
</body>
</html># Using the Creature Module in Lich Scripts (GemStone IV)

A beginner-friendly guide to `Lich::Gemstone::Creature`: what it is, why it
exists, and how to use it instead of `GameObj.npcs` and `GameObj.targets`.

**Applies to:** GemStone IV only. Requires **Lich 5.19.0 or newer** (released
2026-07-17), which added the room-aware `Creature.targets` / `Creature.in_room`
methods, the creature template library, and structured status flags.

This guide assumes you have never used `GameObj` or the `Creature` module before.
Every term is explained the first time it appears.

---

## Table of contents

1. [[What problem does this solve?](https://claude.ai/chat/b4d94c36-3ca4-4d44-9c3a-7016edac1d40#1-what-problem-does-this-solve)](#1-what-problem-does-this-solve)
2. [[Quick start](https://claude.ai/chat/b4d94c36-3ca4-4d44-9c3a-7016edac1d40#2-quick-start)](#2-quick-start)
3. [[How to reference the module in your script](https://claude.ai/chat/b4d94c36-3ca4-4d44-9c3a-7016edac1d40#3-how-to-reference-the-module-in-your-script)](#3-how-to-reference-the-module-in-your-script)
4. [[The two methods you will use most](https://claude.ai/chat/b4d94c36-3ca4-4d44-9c3a-7016edac1d40#4-the-two-methods-you-will-use-most)](#4-the-two-methods-you-will-use-most)
5. [[What each result is: the CreatureInstance object](https://claude.ai/chat/b4d94c36-3ca4-4d44-9c3a-7016edac1d40#5-what-each-result-is-the-creatureinstance-object)](#5-what-each-result-is-the-creatureinstance-object)
6. [[Filters: narrowing the list](https://claude.ai/chat/b4d94c36-3ca4-4d44-9c3a-7016edac1d40#6-filters-narrowing-the-list)](#6-filters-narrowing-the-list)
7. [[Statuses vs classification flags](https://claude.ai/chat/b4d94c36-3ca4-4d44-9c3a-7016edac1d40#7-statuses-vs-classification-flags)](#7-statuses-vs-classification-flags)
8. [[HP tracking](https://claude.ai/chat/b4d94c36-3ca4-4d44-9c3a-7016edac1d40#8-hp-tracking)](#8-hp-tracking)
9. [[Bestiary templates: static facts about a creature](https://claude.ai/chat/b4d94c36-3ca4-4d44-9c3a-7016edac1d40#9-bestiary-templates-static-facts-about-a-creature)](#9-bestiary-templates-static-facts-about-a-creature)
10. [[Replacing GameObj: side-by-side](https://claude.ai/chat/b4d94c36-3ca4-4d44-9c3a-7016edac1d40#10-replacing-gameobj-side-by-side)](#10-replacing-gameobj-side-by-side)
11. [[Gotchas and differences to remember](https://claude.ai/chat/b4d94c36-3ca4-4d44-9c3a-7016edac1d40#11-gotchas-and-differences-to-remember)](#11-gotchas-and-differences-to-remember)
12. [[Full method reference](https://claude.ai/chat/b4d94c36-3ca4-4d44-9c3a-7016edac1d40#12-full-method-reference)](#12-full-method-reference)
13. [[A complete (illustrative) example](https://claude.ai/chat/b4d94c36-3ca4-4d44-9c3a-7016edac1d40#13-a-complete-illustrative-example)](#13-a-complete-illustrative-example)
14. [[Cheat sheet](https://claude.ai/chat/b4d94c36-3ca4-4d44-9c3a-7016edac1d40#14-cheat-sheet)](#14-cheat-sheet)

---

## 1. What problem does this solve?

When you play GemStone, monsters (the game calls them "creatures" or "NPCs")
appear in the room with you. Almost any combat or hunting script needs to answer
questions like:

- What creatures are in this room right now?
- Which of them can I attack?
- Is that one dead yet? Stunned? Webbed?
- How hurt is it?
- Will it give a skin if I kill it?

For years, scripts answered the first questions with the **`GameObj`** system.
`GameObj` is a general-purpose registry of every "thing" the game tells your
client about: creatures, other players, items on the ground, items in your
hands, and so on. It works, but it was not built specifically for combat, so
using it for combat means writing a lot of careful filtering by hand.

The **`Creature`** module is a newer, purpose-built system just for the
creatures you fight. It tracks each creature's status, injuries, and hit points,
and it can look up static reference data (a "bestiary") about that creature
type. It gives you clean, combat-focused methods so you write less error-prone
code.

You do not have to register creatures yourself. As you move around and the game
sends room information, Lich automatically keeps the `Creature` module's list of
"what is in this room" up to date. You just read from it.

> **Trust note:** using the `Creature` module only reads game state and sends
> normal game commands, so it does not require `;trust`. (You only need trust
> for file access, network access, or GTK windows.)

---

## 2. Quick start

Here is the smallest useful thing you can do. Put this in a `.lic` file and run
it in a GemStone game:

```ruby
Creature = Lich::Gemstone::Creature unless defined?(Creature)

# Everything hostile and attackable in the room, right now:
foes = Creature.targets

if foes.empty?
  respond "Nothing to fight here."
else
  respond "There are #{foes.size} things I can attack:"
  foes.each { |c| respond "  - #{c.name} (id #{c.id}), HP #{c.hp_percent}%" }
end
```

`Creature.targets` returns a plain Ruby Array. If nothing is attackable it is an
empty Array (never `nil`), so `foes.each` is always safe.

The rest of this guide explains each piece.

---

## 3. How to reference the module in your script

The full name of the module is `Lich::Gemstone::Creature`. That is a lot to
type, so most scripts create a short alias at the top of the file:

```ruby
Creature = Lich::Gemstone::Creature unless defined?(Creature)
```

The `unless defined?(Creature)` part is important: it means "only make this
alias if the name `Creature` is not already available." In a GemStone session
the `Lich::Gemstone` namespace is often already in scope, so `Creature` may
already work on its own. The line above is safe either way.

**Every code example in this guide assumes you have that alias line at the top of
your script.** If you prefer, you can skip the alias and write the full
`Lich::Gemstone::Creature.targets` everywhere instead.

### Make sure the feature exists

These methods only exist on Lich 5.19.0 and newer. It is polite to check and
exit cleanly on older versions rather than crash with a confusing error:

```ruby
Creature = Lich::Gemstone::Creature unless defined?(Creature)

unless defined?(Creature) && Creature.respond_to?(:targets)
  respond "This script needs Lich 5.19.0 or newer."
  exit
end
```

You can also check the version number directly if you prefer:

```ruby
if Gem::Version.new(LICH_VERSION) < Gem::Version.new("5.19.0")
  respond "This script needs Lich 5.19.0 or newer."
  exit
end
```

---

## 4. The two methods you will use most

There are two workhorse methods. Both look at the **current room** and both
return an Array of creature objects.

### `Creature.in_room`

Returns **every creature the game is currently tracking in your room**, whether
it is alive, dead, hostile, or friendly.

```ruby
Creature.in_room       # => [creature, creature, ...] (may be empty)
```

Think of this as the replacement for `GameObj.npcs` ("everything in the room").

### `Creature.targets`

Returns only the creatures that are **hostile to you and are valid to attack**.
"Valid to attack" means the module has already thrown out things you should not
swing at: dead creatures, and decoys such as detached tentacles, claws, or
animated illusions.

```ruby
Creature.targets       # => [creature, creature, ...] (may be empty)
```

Think of this as the replacement for `GameObj.targets` ("things I can fight").

Because `Creature.targets` has already done the filtering, "find something to
attack" becomes a one-liner:

```ruby
foe = Creature.targets.first     # nil if there is nothing to attack
```

### Why not just use `GameObj.targets`?

This is the single biggest reason the module exists, so it is worth
understanding.

`GameObj.targets` is built from the game client's **currently selected target
list** (the targets your frontend has highlighted). That list is a UI control.
It can become stale: it may still list something after it has died, or after you
have walked into a new room, until the client refreshes it.

`Creature.targets` does not use the selected-target list at all. It uses the
module's own room roster, which Lich rebuilds from the room information the game
sends. It then keeps only creatures flagged hostile and confirmed valid. The
result reflects what is actually in front of you, not what your client last
highlighted.

---

## 5. What each result is: the CreatureInstance object

Every element of the Arrays above is a **CreatureInstance** - one live creature.
You read information off it by calling methods. Here are the everyday ones.

### Identity

```ruby
c = Creature.targets.first

c.id      # => 12345      the creature's exact game id (a whole number / Integer)
c.noun    # => "kobold"   the short noun
c.name    # => "a war-scarred kobold"   the full display name
```

To attack a specific creature, the safest command uses its id, because two
creatures can share the same noun:

```ruby
fput "attack ##{c.id}"     # sends: attack #12345
```

The `#` in front of the number is GemStone's way of saying "this exact object,"
which avoids the ambiguity of `attack kobold` when three kobolds are present.

### Is it worth attacking / can it act?

```ruby
c.dead?          # => true if the creature is at 0 HP
c.valid_target?  # => true if it is alive and not a decoy/appendage
c.muckled?       # => true if it currently cannot act
```

`muckled?` is true when a creature is webbed, stunned, sleeping, immobilized,
rooted, or dead - the states in which it cannot fight back. Note this describes
the *creature's* ability to act, not whether *you* should attack it. In fact you
often want to attack muckled creatures, since they cannot retaliate.

### Its statuses

```ruby
c.has_status?("stunned")   # => true / false
c.statuses                 # => ["stunned", "prone"]  (an Array of strings)
```

### Its hit points

```ruby
c.hp_percent    # => 62.5   percent of max HP remaining (a number 0-100)
c.current_hp    # => 250    estimated current HP
c.max_hp        # => 400    estimated maximum HP
c.low_hp?       # => true if at or below 25 percent (you can pass a different threshold)
c.low_hp?(10)   # => true if at or below 10 percent
```

### Its bestiary data

```ruby
c.template               # => a CreatureTemplate object, or nil if this creature
                         #    type is not catalogued
c.has_template?          # => true / false
c.template&.max_hp       # => 400  (use &. so it is safe when template is nil)
c.template&.treasure&.has_skin?   # => true if this creature type yields a skin
```

More on templates in [[section 9](https://claude.ai/chat/b4d94c36-3ca4-4d44-9c3a-7016edac1d40#9-bestiary-templates-static-facts-about-a-creature)](#9-bestiary-templates-static-facts-about-a-creature).

---

## 6. Filters: narrowing the list

Both `Creature.in_room` and `Creature.targets` accept optional **filters** so you
do not have to filter the Array yourself afterward.

A filter is a status name or classification name, given as a symbol or string.
You can pass more than one; they are combined with AND (a creature must match all
of them to be included).

```ruby
Creature.in_room(:dead)               # dead creatures in the room
Creature.in_room(:prone)              # creatures that are prone
Creature.targets(:stunned)            # hostile, attackable, and stunned
Creature.in_room(:mount)              # creatures that are mounts
```

Put `not_` in front of a name to negate it:

```ruby
Creature.targets(:not_stunned)              # hostiles that are NOT stunned
Creature.targets(:not_stunned, :not_prone)  # hostiles that are neither stunned nor prone
Creature.in_room(:not_dead)                 # everything in the room that is not dead
```

Because `Creature.targets` already requires hostile and valid, its filters are
applied *on top of* that. So `Creature.targets(:not_webbed)` means "hostile,
attackable, and not webbed."

> A positive filter for a name the module does not recognize matches nothing.
> When in doubt, use the recognized names listed in the next section.

---

## 7. Statuses vs classification flags

The module tracks two different kinds of facts about a creature. You do not have
to memorize which bucket a name lives in - `has_status?`, the `flag_active?`
check, and filters all work regardless. But it helps to know what exists.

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
| `prone` | Knocked down (lying) |
| `kneeling` | Kneeling |
| `sitting` | Sitting |
| `flying` | Flying |
| `hovering` | Hovering |

(Message-driven statuses such as `bind`, `web`, `entangle`, `hypnotism`,
`sleep`, `blind`, `sunburst`, and `poisoned` may also appear when the game text
reports them.)

**Classification flags** are relationship or type facts, not temporary states.
Check one with `c.crtr_flag?(:key)`, or use the key as a filter.

| Flag | Meaning |
|---|---|
| `hostile` | Hostile to you |
| `disengaged` | Has disengaged from combat |
| `dead` | Dead |
| `sympathetic` | Sympathetic (will not be attacked by some effects) |
| `ascended` | Ascended creature |
| `inferior` | Inferior (weaker) variant |
| `ascension_boss` | Ascension boss |
| `mini_boss` | Mini-boss |
| `challenging` | Challenging variant |
| `rider` | A mounted rider |
| `mount` | A mount |

If you just want a yes/no that covers both buckets, use `flag_active?`:

```ruby
c.flag_active?(:stunned)   # true whether "stunned" is a status or a flag
c.flag_active?(:hostile)   # true if hostile
```

---

## 8. HP tracking

`GameObj` has no idea how hurt a creature is. The `Creature` module estimates it
by tracking the damage a creature has taken and comparing it to a maximum.

```ruby
c.hp_percent    # 0-100, or nil if unknown
c.current_hp    # estimated HP remaining
c.max_hp        # estimated maximum HP
c.damage_taken  # total damage the module has recorded
c.low_hp?       # true at or below 25 percent
c.dead?         # true at 0 percent
```

Where does `max_hp` come from? The module tries the creature's bestiary template
first. If that type is not catalogued, it falls back to a configured value, and
finally to a safe default. Treat these numbers as good estimates, not exact
server truth.

A common use is finishing off wounded creatures first:

```ruby
foe = Creature.targets.min_by { |c| c.hp_percent || 100 }
```

`min_by` picks the creature with the lowest HP percent. The `|| 100` treats an
unknown HP as full, so unknowns are attacked last.

---

## 9. Bestiary templates: static facts about a creature

A **template** is reference data about a creature *type* (all kobolds of a kind
share one template), separate from a specific live creature. You reach it from a
live creature with `c.template`, or look one up by name with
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
| `t.max_hp` | Maximum HP for the type |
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

## 10. Replacing GameObj: side-by-side

This is the practical heart of the guide. Below are the old `GameObj` patterns
and their `Creature` equivalents.

| Goal | Old (`GameObj`) | New (`Creature`) |
|---|---|---|
| Living creatures in room | `GameObj.npcs` (can be `nil`) | `Creature.in_room` (always an Array) |
| Attackable hostiles | `GameObj.targets` (client target list) | `Creature.targets` (room roster, hostile + valid) |
| First thing to attack | `GameObj.npcs.find { \|n\| n.status.nil? }` | `Creature.targets.first` |
| Dead creatures in room | `GameObj.dead` | `Creature.in_room(:dead)` |
| One creature by id | `GameObj.npcs.find { \|n\| n.id == id }` | `Creature[id]` |
| Is it dead? | `npc.status.to_s =~ /dead/` | `c.dead?` |
| Is it stunned? | parse the status string | `c.has_status?("stunned")` |
| Can it act? | (no equivalent) | `c.muckled?` |
| How hurt is it? | (no equivalent) | `c.hp_percent` |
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
# Old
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
# New
while (foe = Creature.targets.min_by { |c| c.hp_percent || 100 })
  waitrt?
  fput "attack ##{foe.id}"
  pause 1
end
```

---

## 11. Gotchas and differences to remember

These are the things that most often trip people up when moving from `GameObj`.

**1. `GameObj.npcs` can be `nil`; `Creature` methods cannot.**
`GameObj.npcs` returns `nil` when the room has no creatures, so
`GameObj.npcs.each { ... }` crashes on an empty room. `Creature.in_room` and
`Creature.targets` always return an Array (empty when there is nothing), so you
can loop safely without a guard.

**2. Creature ids are Integers; GameObj ids are Strings.**
`Creature` gives `c.id => 12345` (a number). `GameObj` gives `npc.id => "12345"`
(text). This matters if you ever compare them:

```ruby
creature.id == gameobj.id      # 12345 == "12345"  => false! never true
creature.id.to_s == gameobj.id # => works if you must bridge the two systems
```

Looking a creature up with `Creature[id]` is forgiving - it accepts either a
number or text and converts for you - but direct `==` comparisons are not.

**3. Status is not a single string.**
In `GameObj`, `npc.status` is one string (`nil` when alive, `"dead"` /
`"stunned"` otherwise). In `Creature`, a creature can have several statuses at
once, so there is no single status string to match. Use `c.dead?`,
`c.has_status?("stunned")`, `c.crtr_flag?(:hostile)`, or `c.statuses` instead of
matching a string with a regular expression.

**4. `Creature.in_room` is the room; `Creature.all` is everything.**
`Creature.in_room` gives the creatures in your current room. `Creature.all`
gives every creature the module is still tracking, including ones that have
already left the room (it deliberately keeps recent departed creatures around for
after-the-fact wound reports). For "what is in front of me," always use
`in_room` or `targets`, not `all`.

**5. GemStone IV only.**
The module lives in Lich's GemStone code. DragonRealms does not use it. If your
script might run in either game, gate the code:

```ruby
if XMLData.game =~ /^GS/
  foes = Creature.targets
  # ...
end
```

**6. Requires Lich 5.19.0+.**
See [[section 3](https://claude.ai/chat/b4d94c36-3ca4-4d44-9c3a-7016edac1d40#3-how-to-reference-the-module-in-your-script)](#3-how-to-reference-the-module-in-your-script) for a version
guard. On older Lich these methods do not exist.

---

## 12. Full method reference

### Module: `Lich::Gemstone::Creature`

| Method | Returns | Notes |
|---|---|---|
| `Creature.in_room(*filters)` | `Array<CreatureInstance>` | Every tracked creature in the current room. Always an Array. |
| `Creature.targets(*filters)` | `Array<CreatureInstance>` | Hostile + valid (attackable) creatures in the room. Always an Array. |
| `Creature[id]` | `CreatureInstance` or `nil` | Look up one creature by id. Accepts a number or text. |
| `Creature.all` | `Array<CreatureInstance>` | All tracked creatures, including departed ones. Not room-scoped. |
| `Creature.debug_on(level = :changes)` | the debug value | Turns on live echo of status/flag changes. Levels: `false`, `true`, `:changes`, `:all`, `:active`. |
| `Creature.stats` | `Hash` | Registry counts (instances, templates, etc.). |

The module also exposes advanced/engine methods (`register`, `configure`,
`clear`, `clear_room`, `cleanup_old`, `damage_report`, `print_damage_report`).
Normal scripts do not need these - the engine registers creatures for you.

### Object: `CreatureInstance` (each element of the Arrays above)

| Method | Returns | Notes |
|---|---|---|
| `id` | `Integer` | Exact game id. |
| `noun` | `String` | Short noun, e.g. `"kobold"`. |
| `name` | `String` | Full display name. |
| `valid_target?` | `Boolean` | Alive and not a decoy/appendage. |
| `muckled?` | `Boolean` | Cannot act (webbed/stunned/sleeping/immobilized/rooted/dead). |
| `dead?` | `Boolean` | At 0 HP. |
| `has_status?(name)` | `Boolean` | Whether a given status is active. |
| `statuses` | `Array<String>` | All current statuses. |
| `crtr_flag?(key)` | `Boolean` | Whether a classification flag is set. |
| `flag_active?(key)` | `Boolean` | Whether a status OR flag is active. |
| `current_hp` | `Integer` or `nil` | Estimated HP remaining. |
| `max_hp` | `Integer` | Estimated maximum HP (template, then fallback). |
| `hp_percent` | `Float` (0-100) or `nil` | Percent HP remaining. |
| `low_hp?(threshold = 25)` | `Boolean` | At or below the threshold percent. |
| `damage_taken` | `Integer` | Recorded damage. |
| `injured?(location, threshold = 1)` | `Boolean` | Whether a body part is injured. |
| `injured_locations(threshold = 1)` | `Array<Symbol>` | Which body parts are injured. |
| `template` | `CreatureTemplate` or `nil` | Bestiary data for the type. |
| `has_template?` | `Boolean` | Whether bestiary data exists. |

### Object: `CreatureTemplate`

Look up by name with `Lich::Gemstone::CreatureTemplate["<name>"]` (boon
adjectives are stripped automatically), or reach it from a creature with
`c.template`. Key members:

| Member | Returns | Notes |
|---|---|---|
| `name`, `level`, `family`, `type`, `size`, `height`, `speed` | varies | Basic facts (`level` is an Integer). |
| `max_hp` | `Integer` | Maximum HP for the type. |
| `undead` | `Boolean`/`nil` | Undead classification. |
| `areas` | `Array` | Where the creature appears. |
| `has_blood?` / `has_bones?` / `muggable?` | `true`/`false`/`nil` | `nil` means uncatalogued (not the same as `false`). |
| `attack_attributes` | object | `physical_attacks`, `bolt_spells`, `warding_spells`, `offensive_spells`, `maneuvers`, `special_abilities`. |
| `defense_attributes` | object | `asg`, `melee`, `ranged`, `bolt`, `udf`, `immunities`, and TD values. |
| `treasure` | object | `has_coins?`, `has_gems?`, `has_boxes?`, `has_skin?`, `blunt_required?`. |

---

## 13. A complete (illustrative) example

A small script that clears the hostiles in a room, wounded first, then skins any
corpses the bestiary says are skinnable. This is meant to teach the API - it is
not a full hunting script (no movement, no healing, no bounty logic).

```ruby
=begin
  author: your-name
  game: gs
  tags: [combat, example]
  required: Lich > 5.19.0
  version: 1.0

  changelog:
    1.0 (2026-07-20):
      Example for the Creature module usage guide.
=end

Creature = Lich::Gemstone::Creature unless defined?(Creature)

# Only run on GemStone, and only on a Lich new enough to have this API.
unless XMLData.game =~ /^GS/ && defined?(Creature) && Creature.respond_to?(:targets)
  respond "This example needs GemStone IV on Lich 5.19.0 or newer."
  exit
end

# Phase 1: clear the room, always striking the most wounded hostile first.
# Creature.targets already excludes dead creatures and decoys, and only
# includes hostiles, so the loop naturally ends when the room is clear.
while (foe = Creature.targets.min_by { |c| c.hp_percent || 100 })
  waitrt?                          # respect roundtime before acting
  respond "Attacking #{foe.name} (#{foe.hp_percent}% HP)"
  fput "attack ##{foe.id}"         # exact-id targeting avoids noun ambiguity
  pause 1
end

# Phase 2: skin the corpses the bestiary marks as skinnable.
Creature.in_room(:dead).each do |corpse|
  next unless corpse.template&.treasure&.has_skin?
  waitrt?
  respond "Skinning #{corpse.name}"
  fput "skin ##{corpse.id}"
end

respond "Room clear."
```

---

## 14. Cheat sheet

```ruby
Creature = Lich::Gemstone::Creature unless defined?(Creature)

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
c.dead?                          # true at 0 HP
c.hp_percent                     # 0-100
c.low_hp?(20)                    # true at or below 20%
c.has_status?("stunned")         # true / false
c.crtr_flag?(:hostile)           # true / false
c.muckled?                       # creature cannot act
c.template&.treasure&.has_skin?  # will it yield a skin?

# --- Attacking ---
fput "attack ##{c.id}"           # target by exact id
```

**Remember:** ids are Integers here (Strings in `GameObj`); a creature can hold
several statuses at once (use `has_status?` / `crtr_flag?`, not a status string);
`in_room` is the room while `all` is everything ever tracked; and this is a
GemStone IV feature that needs Lich 5.19.0 or newer.