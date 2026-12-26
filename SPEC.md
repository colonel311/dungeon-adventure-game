# Dungeon Roguelite — Full Design Spec

**Status:** Design locked through systems brainstorm, Dec 26, 2026 (Patrick + Prime).
**Working title:** None yet. "Dungeon Roguelite" is a placeholder name.
**Approach:** Systems and gameplay first. World/lore is a coat of paint added later.
**Inspiration, not IP:** Dungeon Crawler Carl's descent, achievements, class selection, audience, and hostile-system feel; Balatro's earned, borderline-broken combos; Golden Sun / SNES-GBA presentation. No borrowed names, characters, or text.

This document is written to be fed to a coding agent/project. Decisions marked **LOCKED** are settled — do not relitigate them. Items marked **OPEN** are deliberately unchosen; propose options, don't silently decide. Numbers marked *(tuning)* are starting points, not commitments.

---

## 1. Core pitch

Single-player, top-down dungeon-crawler roguelite. Procedurally generated floors and monsters. The deeper you go, the more upgrades, skills, and build combinations open up — and the more the dungeon adapts to how you're trying to break it. An audience watches every run; followers are the meta progression. Spectacular play grows the account, stale repetition shrinks it.

## 2. Design pillars

1. **Buildcraft first** — Multiple viable play styles. Skills combine, not just stack numbers.
2. **Broken is fun, if earned** — Perfect-combo moments are the reward, Balatro-style. No hard cap that quietly deletes the fun.
3. **The dungeon pushes back** — It notices your dominant strategy and adapts, announced as patch notes. Adaptation forces a pivot or a second win condition; it never simply nullifies your build and never makes a run impossible.
4. **Achievements are progression** — A big achievement list that unlocks skills, options, and build pieces, not just trophies.
5. **A party you direct, not puppeteer** — NPC adventurers get roles and doctrine from the player, but choose their own targets and timing within it.
6. **The audience is the meta game** — What persists between runs is fame, not stats.

## 3. Anti-goals

- No borrowed IP — Carl-inspired systems, original world.
- Within-run adaptation is announced; the only secret pressure is the cross-run anti-repeat tax on acquisition, never a secret power nerf.
- No meta-progression so strong early floors become a formality — followers unlock options/control, not steamrolling.
- No optimal-seed rerolling: run length self-balances, and abandoning runs destroys meta progression.
- No execution-skill gate on a good build (ATB decisions, not reflexes).

## 4. Run structure (LOCKED)

- A run can be **won** at a final boss. After the win, harder **loops** escalate (antes/ascension-style).
- **Floor count is random per run within a set range.** Shorter runs cap out with relatively easier final bosses but less time to become powerful; longer runs are the other side of the spectrum. The balance is in where you get to, so there is no optimal seed to reroll for.
  - Range: **OPEN** (prototype suggestion: 5–9 floors *(tuning)*).
  - Whether the exact count is shown at run start: **OPEN**.
- **Rerolling/abandoning a run to fish for a better seed kills meta progression very quickly** (steepest follower loss in the game).
- Death ends the run; achievements, followers, and unlocks persist.
- **Stop playing anywhere** (suspend/resume) for UX. This is not a reloadable checkpoint — it must not dissolve permadeath or the floor timer.

## 5. Floors & exploration (LOCKED)

- **Free movement, visible monsters, touch to battle.** Every fight is a choice — engage, sneak past, or ambush — and spends the floor clock.
- **Longer floors, larger maps, shorter biome list** — depth per biome over biome count.
- **Biomes are the overarching theme; pieces follow an algorithm.** A biome is a system (palette/tileset, hazards, monster families, floor rules, generic-for-the-level skill flavor), not just a backdrop. Art is agent-generated; biome identity must come from consistent palette/silhouette/rules specs an agent can follow, not hand-drawn one-offs.
  - Biome list/flavor: **OPEN** (deliberately unchosen).
- **Many exits, no right way to exit.** Every exit goes to the same next level. The choice is the journey: push toward another exit/area for XP and loot while the clock ticks and backtracking risks timeout, or lock in gains and move on. A large map plus the clock means you cannot clear everything.
- **Optional boss guards a higher-value exit** — the greed decision in its purest form.
- **Mini-bosses appear randomly throughout** for chaos, and give rewards too. Chaos is opportunity, not just tax.
- **Per-floor move/action timer.** When it ends, the run is over. Reaching an exit resets the timer for the next floor. Exploration, grinding, backtracking, fighting, and resting all spend it; efficiency is a build axis. The timer is always visible.

## 6. Safe rooms & non-combat skills (LOCKED)

- Safe rooms are in-world save points and hubs: rest, food/drink, NPC information, achievement loot boxes.
- **The clock does not tick in safe rooms unless you rest.** Loot boxes, information, and planning are unhurried; resting burns the floor clock.
- Rest skills can shorten rest time and increase rest buffs.
- Eating and drinking cost consumable resources and provide buffs.
- NPCs in safe rooms provide information.
- **Non-combat skills are a real skill family** (rest, food/drink, information, exploration efficiency) and **compete in the same milestone pool as combat skills** — because the party supplements the player: NPCs cover gaps a specialization leaves, so recruiting is partly about filling holes your milestone picks created.

## 7. Combat (LOCKED)

- **ATB turn-based.** Player chooses actions when their gauge fills; NPCs act autonomously per doctrine (see §10).
- **Positioning is front row / back row.** Simple and readable; doctrine means different things by row.
- Timed inputs: **OPEN** (not chosen; do not assume).
- **Resolution: hybrid d6 success pools.** Bespoke math underneath, dice on the surface, shown to the player.
  - Dice decide **magnitude**, not binary hit/miss. Baseline effect always lands; the pool decides successes, crits, procs, chains, and how spectacular it gets.
  - Skills manipulate the pool: add dice, lower success threshold, reroll 1s, explode 6s, convert failures into resources/effects.
  - This is where Balatro combos live (e.g., chain effects on exploded 6s, failures building a resource).

## 8. Skills & buildcraft (LOCKED)

- **Skills are combinable parts**, not fixed skills or trees:
  - **Verbs** — what it does (strike, dash, summon, trap, heal…).
  - **Modifiers** — how it changes (splits, chains, leaves fire, costs health instead of mana…).
  - **Triggers** — when it fires (on kill, on dodge, below 30% HP, every 5th hit…).
- Combos come from verb + modifier + trigger interactions across the whole build, including party members.
- **Skill level influences magnitude and cost.** Leveling a part makes it stronger and more expensive; over-leveling one piece is a tradeoff, and a cheap low-level part that fires constantly can beat an expensive nuke.
- Skill part list: **OPEN** (content to author; prototype needs ~12+ parts).

## 9. Class & upgrade acquisition (LOCKED)

- **Start blank.** Survive on what you find.
- **Class emerges at a fixed floor milestone.** The dungeon presents **3 optimal class options** shaped by actual play style, but the player **can pick anything from the full class list**, just like DCC. The game recommends; it doesn't restrict.
  - Picking off-meta is a freshness/audience play.
  - Repeat-picking the same class is hit by the anti-repeat tax and audience staleness (§12–13).
  - Class list: **OPEN**. Milestone floor: **OPEN** (must be reachable in short runs).
- **Layered upgrade acquisition:**
  - **Milestone skill choices, three flavors:** one on-brand for class/build, one random wild card, one generic for the level/floor. Every milestone is steer vs. gamble vs. solid.
  - **Use-based growth:** skills also come from use and combat play style, so deliberate effort steers the build. Progress is **visible on skills known during the run; unknown skills stay hidden** until unlocked.
  - **Loot** drops from monsters and from achievement loot boxes (§11).
  - **Shops** sell items — spend to fill a hole, including one a patch just opened.
- **Economy:** gold (flexible currency: shops, hiring) plus consumable resources — food, drink, parts (spent directly on buffs, rest, drag-back costs).

## 10. Party & other adventurers (LOCKED)

- **Start solo; recruit in the dungeon.** Party members are **other adventurers** — fellow crawlers with personalities and half-formed builds, not hireling fodder.
- **Recruitment is mixed by NPC:** rescue, hire, or talk down.
- **Every adventurer encounter is a recruit-vs-kill decision.** Killing one yields their gear/build pieces immediately, and a chunk of their followers **only if the kill was spectacular**. Boring murder is just loot.
- **Party size 3 by default, systems exist to increase to 5.** Party cap is a build/system reward, not a fixed constant. (Larger parties should carry costs — e.g., food/rest pressure; exact costs **OPEN**.)
- **Player sets three dials per NPC:** role (tank / damage / support / control), doctrine (protect me, focus fire, conserve resources, go loud…), and risk tolerance. No gambit programming.
- **Personality bends execution:** a reckless damage-dealer overextends, a cautious healer heals early. Imperfection is character, not bad AI — and it must be readable, or it feels broken.
- **NPC permadeath for the run;** replacements are recruitable deeper in. One bad fight bends the run instead of ending it.
- **Player death:** if the NPCs finish the fight, they drag you back to a safe room at a cost in resources and time, **scaled by drag distance** from the safe room. It could be a run killer, but **you don't know until you leave the safe room** — the uncertainty is part of the cost. (If NPCs also lose, run ends.)

## 11. Achievements & loot boxes (LOCKED)

- Big achievement list, layered: first-time feats, build-specific feats, depth feats, ridiculous feats.
- Achievements unlock build-relevant options/rewards and produce loot boxes; a failed run still moves the account forward.
- **Loot boxes open in safe rooms only.**
- **Box contents match the achievement's theme** — a fire feat pays out in fire-flavored loot. Achievements steer builds instead of just rewarding them.
- Achievement list and box tiers: **OPEN** (content).

## 12. Adaptive dungeon & patch notes (LOCKED)

- The dungeon tracks what is actually winning fights: damage type, kill method, range, status effects, avoidance, dominant strategy.
- **Adaptation is announced as patch notes** — buffs, nerfs, and "fixed an issue where…" lines in the dungeon's voice. The player reads what changed and prepares a pivot before it bites.
- **Patch cadence:** mid-floor patches don't always happen; the system decides whether an adjustment is worth it, so sometimes the player gets the power fantasy for free. **Mid-floor patches cannot shorten the timer.** Floor-to-floor patches can make the game harder, **never impossible**.
- Counters arrive as visible monster mutations / floor rules, announced before they bite. Counter **one axis at a time**. Over-adapting to one trick should open a weakness elsewhere — beating the adaptation is itself a build puzzle.
- Forcing a patch is proof the player broke something: it is a major Hype event (§13).

## 13. Audience system — the meta game (LOCKED)

Patrick's brief: gain/lose followers based on how you play. God builds get lots of followers. Doing the same thing every run makes you stale, loses followers, and locks you out of perks previously unlocked.

### Two numbers
- **Followers** — persistent stock across runs; unlocks sponsor tiers/perks.
- **Hype** — earned live during a run (ticker popups), converted to followers at floor exits and run end. Conversion is where staleness bites.

### Hype sources
Spectacle measured **relative to expectation**, diminishing returns per event type per floor (no farming one trick):
- **God-build moments:** combo chains, exploded dice pools, overkill far beyond floor expectation, forcing a patch.
- **Risk:** optional boss kills, mini-boss chaos wins, low-HP/clutch wins, exiting with the clock nearly dead, greed pushes that pay off, spectacular adventurer kills.
- **Novelty:** first-time skill/class/combo interactions, new achievements, unusual kill methods, off-meta class picks.
- **Story:** NPC clutch saves, dramatic permadeaths, rescues/betrayals (coat-of-paint dependent).
- **Depth:** floors/bosses/loops cleared — baseline Hype so a solid run always gains something.

### Build fingerprint & staleness
- Each run is fingerprinted: class, core skill parts, damage types, kill methods, party roles, route greed.
- Similarity to the last few runs sets a **Freshness multiplier** on Hype conversion, roughly ×2.0 for a genuinely new build down to ×0.2 for a carbon copy *(tuning)*.
- At high similarity: **churn** — a percentage of existing followers leave ("stale"). Net followers can go negative on a run you win.
- A repeated god build still plays at full power. Tax the acquisition, leave the power fantasy — it just stops growing the account, then shrinks it.

### Losses
- Abandoning/rerolling a run: steepest loss, kills meta progression very quickly.
- Long spectacle-free stretches decay Hype.
- Farming trivial fights earns ~nothing (spectacle vs. expectation).
- Spectacular death converts most Hype; anticlimactic timeout converts little.

### Sponsor perks & lockout
- **Perks are options & control:** milestone rerolls, extra milestone choice, better recruit/loot pools. Fame makes you expressive, not raw-stronger.
- Sponsor tiers sit at follower thresholds. Drop below a threshold and that tier's perks **suspend** (not deleted) until followers recover past it, with a small hysteresis band so perks don't flicker at the line.
- Anti-death-spiral: novelty pays extra when below peak followers ("comeback arc"); lower tiers are easy to hold. Pressure sits at the top — elite sponsors demand fresh content.
- Sponsor names/tiers/thresholds/perk list: **OPEN** (content).

### Formula sketch *(tuning)*
`Followers gained = Hype × Freshness × Reach`, Reach growing sub-linearly with current followers. `Churn = similarity-driven % of current followers.`

## 14. Anti-repeat pressure (LOCKED)

- The game **secretly** makes rebuilding the last few runs' builds harder: repeat skill parts/classes appear less often and/or cost more use/effort to earn.
- **Tax the acquisition, leave the power fantasy.** Power is never secretly nerfed.
- Deliberate contrast: within-run adaptation is announced (patch notes); cross-run anti-repeat is secret. Audience staleness (§13) is the visible half of the same system.

## 15. Presentation & controls (LOCKED direction)

- 16-bit SNES/GBA-inspired graphics, fixed perspective like Golden Sun, fluid animations.
- Readability beats detail: silhouettes, hit flashes, combo callouts parseable at speed. Consistent palette/sprite-size/silhouette rules for agent-generated art.
- **Prototype: touch controls, mobile-friendly, portrait-first.** Tap-to-move or on-screen pad for exploration; big tap targets for combat/choices. No keyboard required.
- Final platform/engine: **OPEN**.

## 16. Prototype slice (first build target)

A genuinely playable vertical slice, start to finish on a phone:
- One biome look; procedurally generated floors; random run length in a small range *(tuning: 5–9)*; final boss; optional harder loop.
- Per-floor timer, multiple exits to same next floor, one optional-boss exit, random mini-bosses, one safe room per floor.
- ATB combat, front/back rows, visible d6 pools, ~12+ combinable skill parts (verbs/modifiers/triggers, level = magnitude + cost).
- Start solo; recruit-or-kill adventurers (party cap 3); role/doctrine/risk dials; NPC permadeath; drag-back on player fall.
- Class milestone with 3 highlighted + full list (a few classes is fine for prototype).
- Milestone choices (on-brand/random/generic, non-combat included), use-based growth, shops, gold + consumables.
- Achievements with popups; themed loot boxes opened in safe rooms.
- Patch-notes adaptation (occasional mid-floor, floor-to-floor).
- Audience meta persisted across runs: followers, Hype, freshness/staleness, sponsor perk suspension, reroll penalty.
- Run-end summary showing follower change and why; restart with meta intact; suspend/resume.

**Acceptance test:** a new player can start a run on a phone, explore, fight, recruit, take a milestone, use a safe room, exit floors, face the boss, see follower gain/loss explained, and start a second run where staleness/anti-repeat visibly apply. If that loop isn't fun, no amount of content fixes it.

## 17. Open placeholders — decisions & detail still needed

> Placeholder register. Each item needs a decision or authored content before it is built beyond prototype stubs. Agents: surface these, propose options with tradeoffs, and record Patrick's pick here. Do not silently decide OPEN items.

### Design decisions OPEN
- [ ] **Title / world / lore coat of paint** — name, setting, dungeon voice, audience/sponsor fiction. (Systems first; deliberately last.)
- [ ] **Floor-count range** and whether exact count is shown at run start / revealed by safe-room NPCs.
- [ ] **Class milestone floor** (must work in shortest runs) and whether a later specialization stage exists.
- [ ] **Timed inputs** in ATB (none / optional bonus dice) — not chosen.
- [ ] **Biome list & flavor** (classic fantasy / weird themed / mix / sponsor-themed) — deliberately unchosen; count and cadence per run/loop.
- [ ] **Party-cap increase systems** (3→5): what grants slots, and party-size costs (food/rest/clock).
- [ ] **Drag-back cost formula**: distance scaling, resource/time split, what exactly is hidden until leaving the safe room.
- [ ] **Adventurer encounter rules**: frequency, how recruit-vs-kill is presented, talk-down mechanics, betrayal/loyalty rules.
- [ ] **Doctrine list** final set and personality trait list; how readable imperfection is communicated.
- [ ] **Patch-note adaptation algorithm**: tracked axes, thresholds, counter catalog, mid-floor trigger odds, "never impossible" guardrails.
- [ ] **Timer tuning**: budget per floor size, action costs (move/fight/rest/backtrack), warnings.
- [ ] **Economy tuning**: gold sources/sinks, shop inventory/pricing, hire costs, consumable effects/stacking.
- [ ] **Audience tuning**: Hype values, freshness curve, churn rates, reach curve, reroll penalty size, comeback-arc strength.
- [ ] **Fingerprint definition**: exact fields/weights, how many past runs count, decay over time.
- [ ] **Anti-repeat tax strength**: rarity/cost curves per repeat piece; interaction with sponsor reroll perks.
- [ ] **Loop escalation**: what harder loops change (patch rate, timer, monster traits, audience expectations).
- [ ] **Difficulty/accessibility options**: ATB speed/pause, timer leniency, colorblind/readability settings.
- [ ] **Platform/engine/monetization** for anything beyond prototype. No server hosting assumed.

### Content to author (placeholders until written)
- [ ] **Class list** — names, identities, on-brand skill pools, optimal-option scoring.
- [ ] **Skill part catalog** — verbs, modifiers, triggers; costs/magnitude by level; combo interactions; non-combat family.
- [ ] **Monster families** per biome, traits/mutations used as patch counters, mini-boss/boss designs.
- [ ] **Adventurer roster archetypes** — personalities, half-formed builds, recruit conditions, dialogue barks.
- [ ] **Achievement list** — layered feats, themes, loot-box contents per theme, unlocks fed back into pools.
- [ ] **Sponsor tiers** — names, follower thresholds, perks (options/control only), suspension messaging.
- [ ] **Item/shop catalog** and consumable (food/drink/parts) effects.
- [ ] **Patch-notes voice** — template lines for buffs/nerfs/"fixed an issue where…", achievement popup copy, audience ticker copy.
- [ ] **Art spec** — palette, sprite sizes, silhouette rules, tilesets per biome, animation list (agent-generated art must follow this).
- [ ] **Audio** — music/SFX direction. (Not discussed yet.)

### Technical placeholders
- [ ] Save format: run suspend/resume, meta persistence (followers, fingerprint history, achievements, sponsor state).
- [ ] Procedural generation algorithm: floor layout, exit/safe-room/boss placement guarantees, seed handling (seeds exist internally; reroll abuse handled by audience penalty, §13).
- [ ] Balance simulation/telemetry: how god builds, staleness, and timer pressure are measured in playtests.

## 18. Build order (suggested slices)

1. **Slice 1 — Core loop:** floor gen + timer + exits + safe room + ATB/d6 combat + milestone choices. Playable run, no meta.
2. **Slice 2 — Party:** adventurer recruit/kill, doctrine dials, permadeath, drag-back.
3. **Slice 3 — Adaptation:** tracking + patch notes + counters.
4. **Slice 4 — Audience meta:** followers/Hype/freshness/churn/sponsor suspension + anti-repeat tax + persistence.
5. **Slice 5 — Content & polish:** classes, skill catalog, achievements/boxes, biomes, art pass, balance.

Each slice ends playable. Do not build content breadth before the loop in §16 is fun.
