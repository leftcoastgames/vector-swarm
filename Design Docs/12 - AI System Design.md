# VECTOR SWARM — AI System Design

*The AI opponent uses a **budget-based Commander AI** that spends Points on units using the same rules as the player. It does not cheat. It does not get free units. It plays the game.*

> **Development Note (see `15 - Development Roadmap`):** This document describes the **full vision** AI. For V1 (Prototype + Demo + EA), see the **V1 AI** section below. The Commander AI, Scout Module, Personality Archetypes, and Frame Counter-Picking are **post-launch** features.

---

## Design Philosophy

The AI is built on three principles:

1. **No Cheating:** The AI uses identical unit stats, build costs, and movement as the player.
2. **Readable Behavior:** The AI telegraphs its strategy through unit composition and movement patterns. A skilled player can predict and counter.
3. **Difficulty Through Economy, Not Buffs:** Higher difficulty levels give the AI more starting resources and faster decision-making, not stronger units.

---

## V1 AI: Build Order + Timing Attack (Prototype / Demo / EA)

The simplest possible competent opponent. No strategic reasoning. No scouting. No adaptation. It follows a script and attacks on a timer.

### How It Works

1. **Build Order:** The AI follows a fixed script per sub-faction it controls:
   - **The Hive:** 4 Drones → 2 Abductors → mine → 4 more Drones → 1 Fighter (if it has a Life) → build toward Boss upgrade
   - **The Void:** 2 Harvesters → 2 Drones → 1 Saboteur → mine → more Drones → mine → tech expansion
   - **The Grid:** 3 Spinners → 1 Lance → 2 Drones → web territory → reinforce
2. **Timing Attack:** At minutes 5, 10, and 15, the AI sends whatever it has at the player in a single wave.
3. **Economy:** AI harvests the same way the player does. Same costs. Same rules. Same Abductor tow mechanics.
4. **No Personality.** No adaptive strategy. No scouting. No counter-picking. It builds what it builds and sends it.
5. **Defense:** If enemy units are within 500 units of a Boss Frame, all units recall to defend.

### Difficulty Scaling (V1)

| Difficulty | Starting Resources | Attack Frequency | Build Complexity |
|:---|:---|:---|:---|
| **Easy** | Standard | Every 7 min | Simple script, no specialty units |
| **Normal** | Standard | Every 5 min | Full build order |
| **Hard** | +50% starting Points | Every 4 min | Full build order + Boss upgrade attempt |

### Why This Is Enough
StarCraft's original AI famously used fixed build orders and timing attacks for years. For V1, an AI that gathers resources, builds a composition, and sends it at you at regular intervals is all you need. The player is learning the game — they don't need the AI to be clever, they need it to be consistent.

### When to Upgrade
The V1 AI becomes insufficient when:
- Players consistently beat Hard difficulty without challenge.
- The community requests more varied opponents.
- The post-launch content roadmap includes AI Personality Archetypes.

At that point, implement the full **Commander AI** described below.

---

## The Commander AI (Overmind) — Full Vision (Post-Launch)

A singleton Autoload that manages the AI's strategic decisions.

### Architecture

```
COMMANDER_AI (Autoload)
    |-- Strategy Module (chooses overall approach)
    |-- Budget Module (manages Points spending)
    |-- Build Queue (issues build orders to Boss Frames)
    |-- Tactical Module (issues unit orders)
    |-- Scout Module (processes vision information)
    |-- Frame Selection Module (chooses which sub-factions to build)
```

### The Strategy Loop (Every 10 seconds)

```
1. ASSESS
   - Count own units by type and sub-faction
   - Estimate enemy composition (based on visible units only)
   - Evaluate map control (asteroid fields held, Lives on field)
   - Assess which Boss Frames are owned and which are available
   
2. DECIDE
   - Select strategy from priority list (see below)
   - Allocate budget to Build Queue
   - Consider building new Boss Frame (tech expansion)
   
3. EXECUTE
   - Issue build orders to Boss Frames
   - Issue tactical orders to existing units
   - Adjust engagement ranges and formation density
```

---

## Strategy Priority List

The Commander AI evaluates strategies in priority order and executes the first valid one.

| Priority | Strategy | Condition | Build Focus | Tactical Behavior |
|:---|:---|:---|:---|:---|
| 1 | **Emergency Defense** | Enemy within 500 units of Boss Frame | Grunts, defensive specialty units | Turtle around Boss Frame. Interceptors on perimeter. |
| 2 | **Life Recovery** | Friendly Life ejected in reachable space | Abductor/capture unit (recovery) | Rush capture unit to Life. Escort with Grunts. |
| 3 | **Life Capture** | Enemy Life ejected in contested space | Fast units, capture unit | Snatch enemy Life. Retreat immediately. |
| 4 | **Economy Expansion** | Asteroid fields unclaimed, no immediate threats | Harvesters/Abductors, Grunts (escort) | Expand to nearest rich field. Defend mining. |
| 5 | **Harassment** | Enemy economy exposed | Fast/Dive units | Raid enemy economy. Hit and run. |
| 6 | **Military Buildup** | Mid-game, resources stable | Mixed composition per Target Ratio | Form up near center. Prepare for engagement. |
| 7 | **Boss Upgrade** | Late-game, 1000+ Points, multiple Boss Frames | Boss Protocol | Transform a Boss Frame into a Boss. Push with fleet. |
| 8 | **Tech Expansion** | Mid-game, resources stable, need strategic options | New Boss Frame (1000 pts + 1 Life) | Build a new Boss Frame to unlock a sub-faction. |

---

## Frame Selection Module

The AI chooses its starting Boss Frame and additional frames based on strategic needs. Each AI personality has frame preferences (see *Personality Archetypes* below).

### Starting Frame Selection
The AI selects its starting frame based on personality bias:
- **Economy-focused:** The Void (Forge) — Harvesters + Saboteur mines.
- **Aggression-focused:** The Hive (Hive Ship) — Divers + Abductor capture.
- **Defense-focused:** The Grid (Nexus) — Web territory + Lance spikes.
- **Balanced:** The Frontier (Outpost) — Lancers + Vanguard Smart Bomb.

### Tech Expansion Logic
The AI builds additional Boss Frames when:
- It has 1000+ Points and a spare Life.
- It has been running the same composition for > 3 strategy loops.
- It detects a strategic weakness that a different sub-faction could exploit.

### Frame Counter-Picking
| Enemy Sub-Faction Detected | AI Builds | Reason |
|:---|:---|:---|
| The Hive (capture) | The Grid (web defense) | Web slows Abductors, spikes block towing paths. |
| The Frontier (fast strike) | The Veil (barriers) | Mantis barrier-eating counters Enforcer rushes. Swirl charges punish clusters. |
| The Void (mines) | The Brood (swarm) | Overwhelm mines with cheap Hatchlings. Pod factories out-produce Saboteurs. |
| The Brood (swarm) | The Frontier (anti-turtle) | Enforcer punishes Brood turtling around Pods. Smart Bomb clears swarms. |
| The Veil (barriers) | The Hive (capture) | Abductor captures Orbs and Swirls. Mantis eating countered by sheer numbers. |
| The Grid (territorial) | The Void (mines) | Saboteur mines on web lines punish Grid units. Devourer boss consumes web territory. |

---

## The Budget Module

The AI divides its Points into three budget categories:

| Budget | Allocation | Purpose |
|:---|:---|:---|
| **Economy** | 40% | Harvesters/Abductors, Boss Frame Baleen operations |
| **Military** | 40% | Grunts, Specialty units from owned frames |
| **Elite** | 20% | Heroes (requires Lives), Boss upgrades |

**Dynamic Reallocation:** If the AI detects a rush (enemy military units approaching), Economy drops to 10% and Military rises to 70%. If the AI detects an economic opening (enemy harvesters undefended), Military drops to 20% and Harassment spending rises.

---

## Tactical Module

### Unit Order Logic

The Tactical Module issues orders to existing units based on type:

| Unit Type | Default Order | Override Condition |
|:---|:---|:---|
| **Grunt (Formation)** | Maintain formation near Boss Frame. Attack enemies in range. | Directed Attack ordered by Commander. |
| **Abductor (Capture)** | Mine nearest asteroid. Tow to Boss Frame. | Life Recovery or Life Capture overrides mining. |
| **Harvester (Economy)** | Mine nearest asteroid. Tow to Forge. | Same — economy priority. |
| **Saboteur (Mines)** | Place mines at chokepoints near Boss Frame. | Re-mine when mines are triggered. |
| **Pod (Factory)** | Follow formation at rear. Spawn continuously. | Retreat if threatened. |
| **Lance (Spikes)** | Place spikes on web lines at approach vectors. | Re-place when spikes are destroyed. |
| **Hero (any)** | Patrol at 80% engagement range. Harass. | Goalie mode if Emergency Defense active. |
| **Boss** | Lead assault. Maximum aggression. | Retreat if HP critical. |

### Formation Decisions

| Situation | Formation Density | Behavior |
|:---|:---|:---|
| Defending Boss Frame | Dense | Maximum surface area. |
| Advancing on enemy | Medium | Balanced offense and defense. |
| Raiding with dive units | Loose | Avoid friendly collision during dives. |
| Concealing forces | Dense | Block enemy vision. Hide composition. |

---

## Scout Module (Vision Management)

The AI operates under the same **Pilot-Centric Vision** rules as the player (see *03 - Combat & Formations*).

### Vision Priority
1. **Boss Frame Vision:** AI always keeps 1 Life in a Boss Frame for base vision.
2. **Scout Deployment:** If the AI has spare Lives, it builds a Hero and sends it to key map locations (asteroid fields, enemy approach vectors).
3. **Ghost Recovery:** If the AI loses vision of an area, it estimates unit positions based on last known location and velocity. It does not cheat by looking at real positions.

### Information Gaps
The AI can be fooled by:
- **Dense formations hiding unit composition.**
- **Fast units outrunning vision range.**
- **Feints** (sending a small force visible while the main force flanks through dark space).

---

## Difficulty Levels

| Difficulty | Starting Resources | Decision Speed | Strategic Depth |
|:---|:---|:---|:---|
| **Easy** | Standard | Strategy loop every 15s | Uses top 3 strategies only. Poor scouting. |
| **Normal** | Standard | Strategy loop every 10s | Uses all strategies. Average scouting. |
| **Hard** | +50% starting Points | Strategy loop every 7s | Uses all strategies. Active scouting. Dynamic reallocation. Tech expansion. |
| **Insane** | +100% starting Points | Strategy loop every 5s | Full depth. Aggressive expansion. Perfect micro on Heroes. Frame counter-picking. |

**Note:** Insane AI does not cheat on unit stats or vision. It simply starts with more resources and makes decisions faster.

---

## Personality Archetypes

For campaign missions and AI skirmish opponents, the AI can be configured with a personality that biases strategy selection and frame preference:

| Personality | Starting Frame | Bias | Behavior |
|:---|:---|:---|:---|
| **The Turtle** | The Grid | Defense + Territory | Maxes Lances and spikes. Fortifies Nexus with web. Slow to attack. Boss upgrade only when cornered. |
| **The Raider** | The Frontier | Harassment + Speed | Constant Enforcer raids. Mutant harassment. Ignores economy. Feast or famine. |
| **The Swarm** | The Brood | Exponential production | Overwhelms with Hatchlings. Pod factories everywhere. Minimal Heroes. |
| **The Strategist** | The Veil | Balanced + Scouting | Adapts to player behavior. Counter-picks frames. Uses Swirl charges at key moments. |
| **The Boss Rush** | The Hive | Boss upgrade rush | Races to Boss Protocol. Transforms Hive Ship into Matriarch early. Bets everything on the super-unit. |
| **The Engineer** | The Void | Economy + Mines | Maxes Harvesters and Saboteurs. Minefields everywhere. Races to Devourer boss. |

---

## AI and Self-Destruct

The AI uses Self-Destruct in specific tactical situations:

| Condition | Self-Destruct? | Reasoning |
|:---|:---|:---|
| Boss Frame surrounded, no escape, 0 Lives stored | Yes | Deny salvage. Create debris for Harvesters to exploit. |
| Grunt at 0 speed in enemy formation | Yes | One Grunt explosion is worth more than letting it die passively. |
| Hero about to be captured (enemy capture tether connecting) | **No** — once the tether connects, self-destruct is cancelled and cannot be initiated. The unit must be destroyed by other means before the tether attaches. |
| Boss at <10% HP, enemy fleet clustered | Yes (immediate) | Maximum impact. Trade the Boss for enemy fleet. |
| Tanker in the middle of enemy formation | Yes | Death burst into projectile ring maximizes damage. |
| Units at full HP, no threat | No | Waste of resources. |

**Timing:** The AI begins the 3-second countdown when the condition is met. It does not cancel unless the threat is removed.