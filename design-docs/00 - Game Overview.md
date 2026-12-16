# VECTOR SWARM — Game Overview

**Genre:** Arcade Real-Time Strategy  
**Platform:** PC (Steam), Arcade Cabinet  
**Engine:** Godot 4.x  
**Visual Style:** Pixel Art (Grunt Units) vs. Vector Graphics (Hero Units) vs. Hybrid (Boss Frames & Bosses)

---

## Elevator Pitch

*Vector Swarm* is an Arcade RTS where you choose your starting sub-faction, build your tech tree through Boss Frame construction, and command a physics-based fleet inspired by classic arcade shooters. Every unit is a love letter to a different golden-age game — from Galaga's capture fighters to Sinistar's terrifying bosses to Tempest's territorial web mechanics. No homework. Just velocity.

**Store Tagline:**  
*"Vector Swarm: Pick your arcade. Build your fleet. Command the swarm."*

---

## Core Pillars

1. **Arcade Soul, Strategic Scale** — Every sub-faction is inspired by a classic arcade game. Galaga's capture fighters, Defender's smart bombs, Sinistar's creeping terror, Phoenix's firebird transformation, Yars' Revenge's charged cannons, Tempest's territorial webs. The game *feels* like a coin-op even when you're commanding hundreds of units.

2. **Physics-Driven Combat** — No stat sheets, no dice rolls. Mass, velocity, and positioning decide battles. Collisions are resolved by relative speed. Bullets obey universal physics. Momentum is the most valuable resource.

3. **Lives Are Everything** — Grunts are cheap (cost Points). Heroes are expensive (cost Points + a Life). Boss Frames require a Life to construct. Lives are finite, physical objects that eject from destroyed ships. Steal them from the enemy. Protect them with your life. Lose them all and you lose the war.

4. **Conservation of Mass** — Nothing disappears. Destroyed ships become salvage. Asteroids shatter into debris. Dust clouds merge and can be reconstituted. The battlefield is a closed economy that degrades over the course of a match.

5. **Formation Fire** — Individual grunts fire pitifully slowly. But a formation's fire rate is the sum of all its members. A 20-unit formation fires like a machine gun. A lone grunt is nearly harmless. Strength in numbers.

6. **Tech Tree via Boss Frames** — Instead of research or tech trees, players construct Boss Frames — each one a production hub that unlocks a sub-faction's unique units. Build any frame at any time. Your starting frame defines your early game; your frame choices define your mid and late game.

---

## The Sub-Faction System

Players choose a **starting Boss Frame** at the beginning of each match (multiplayer) or are assigned one (campaign). Each Boss Frame provides access to:

- **1–2 Grunts** — Cheap, formation-capable units with the sub-faction's movement identity.
- **1 Specialty Unit** — A unique unit with a signature mechanic (capture, mines, spawning, barriers, etc.).
- **1 Hero Unit** — An elite, high-micro unit costing 1+ Lives. Uses the Bullet Cap system.

Additional Boss Frames can be constructed during the match for **1000 Points + 1 Life** each, unlocking that sub-faction's units. This is the game's "tech tree" — each frame you build expands your strategic options.

Any Boss Frame can be permanently upgraded to a **Boss** for 1000 Points, transforming it into a powerful super-unit at the cost of losing its production capability.

**Mercenary Units** are always available regardless of which frames you control. They deploy instantly via wormhole near any Boss Frame, but at a premium cost.

### The Six Sub-Factions (Full Vision)

| Sub-Faction | Inspired By | Identity | Signature Mechanic | Phase |
|:---|:---|:---|:---|:---|
| **The Hive** | Galaga (1981) | Aggressive swarm, capture | Abductor tractor beam, Twin Fighter fusion | Prototype + Demo |
| **The Void** | Sinistar (1982) | Economy + area denial | Saboteur mines, The Devourer boss | EA Launch |
| **The Grid** | Tempest (1981) | Territorial web control | Web projection, lane-based speed bonus | EA Launch |
| **The Frontier** | Defender/Stargate (1981) | Fast strike, rescue, anti-turtle | Vanguard Smart Bomb, Enforcer punisher | Post-EA |
| **The Brood** | Phoenix (1980) | Exponential swarm growth | Fledgling eggs, Pod factory, Firebird transformation | Post-EA |
| **The Veil** | Yars' Revenge (1982) | Barrier destruction + shields | Mantis barrier-eater, Zorlon Cannon | Post-EA |

**See `15 - Development Roadmap` for the full phasing plan.** EA launches with 3 sub-factions (Hive, Void, Grid). The remaining 3 (Frontier, Brood, Veil) are added as free post-launch updates.

---

## High-Level Game Loop

```
┌─────────────────────────────────────────────────┐
│                  OPENING                         │
│  Select starting Boss Frame                      │
│  Mine asteroids → Build first grunts             │
│  Scout enemy frame choice → First skirmishes     │
├─────────────────────────────────────────────────┤
│                  EARLY GAME                      │
│  Establish economy with grunts + Baleen          │
│  Deploy first specialty unit                     │
│  Contest asteroid fields                         │
├─────────────────────────────────┬───────────────┤
│                  MID GAME                        │
│  Construct second Boss Frame (tech expansion)    │
│  Deploy Hero units (spend Lives)                 │
│  Fleet clashes → Capture enemy units/Lives       │
│  Mix units from multiple sub-factions            │
├─────────────────────────────────────────────────┤
│                  LATE GAME                       │
│  Boss upgrade → Super-units enter the field      │
│  Third/Fourth Boss Frames → Full roster access   │
│  Doomsday gambits → Salvage scrambles            │
│  Destroy all enemy Boss Frames to win            │
└─────────────────────────────────────────────────┘
```

---

## Win Condition

A player is eliminated when all of their Boss Frames and Bosses are destroyed. A player with no remaining Boss Frames cannot produce units and has lost the game.

**Strategic Implication:** Protecting your Boss Frames is paramount. Upgrading your last Boss Frame to a Boss means you can no longer produce units — a risky gamble.

---

## Development Phasing

Vector Swarm is developed in four phases. **See `15 - Development Roadmap` for the full plan.**

| Phase | Scope | Sub-Factions |
|:---|:---|:---|
| **Prototype** | Internal validation. Movement, formations, economy. | The Hive |
| **Demo** | Steam Next Fest vertical slice. AI skirmish + Mission 1. | The Hive |
| **EA Launch** | Sellable game. 9-mission campaign, skirmish, basic multiplayer. | Hive + Void + Grid |
| **1.0** | Full vision. All sub-factions, expanded campaign, arcade cabinet. | All 6 |

---

## Logo Concept

- **"VECTOR"** — Thin, angular, wireframe font (no fill, just lines). Glowing neon cyan. Lines appear drawn in real-time with moving light trails.
- **"SWARM"** — Thick, pixelated font (8-bit style). Bright arcade green or pixelated white. Letters composed of tiny dots, suggesting a swarm of bugs.
- **Composition** — The blocky, pixelated word "SWARM" sits below the sharp, glowing word "VECTOR," which cuts horizontally through it — visually demonstrating how the Heroes interact with the Grunts.

---

## Aspect Ratio

Native **16:9 (Widescreen)** for gameplay balance. A **Retro Mode** toggle adds:
- 4:3 black bars (CRT framing)
- Scanline overlay
- Subtle screen curvature
- Phosphor bloom on bright pixels

---

## Document Cross-Reference

| Document | Topic |
|:---|:---|
| `01 - Narrative Bible` | Story, factions, lore |
| `02 - Unit Compendium` | All unit stats, mechanics, and sub-factions |
| `03 - Combat & Formations` | Formations, orders, surface area |
| `04 - Economy & Resources` | Points, Lives, matter transformation, Boss Frame production |
| `05 - AI State Machines` | Grunt, Hero, Boss AI logic |
| `06 - Physics & Movement` | Engines, collisions, movement modes |
| `07 - Controls & Interface` | PC and Arcade control schemes |
| `08 - Campaign Design` | Missions, scenarios, boss battles |
| `09 - Arcade Cabinet Spec` | Hardware, attract mode, link system |
| `10 - Audio Design` | SFX, music, adaptive audio system |
| `11 - Visual Style Guide` | Art direction, VFX, juice |
| `12 - AI System Design` | Commander AI, difficulty, personalities |
| `13 - Technical Architecture` | Godot 4 implementation, code patterns |
| `14 - Marketing & Launch Plan` | Positioning, GIFs, store presence |
| `15 - Development Roadmap` | Phased plan, scope triage, exit criteria |
