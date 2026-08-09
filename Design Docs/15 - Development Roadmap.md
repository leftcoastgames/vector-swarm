# VECTOR SWARM — Development Roadmap

*This document defines the phased development plan for Vector Swarm. Each phase has a clear scope, a cut list, and a success state. The full design vision lives in the other 14 documents — this document decides **when** each piece gets built.*

---

## Guiding Principles

1. **Start Stupidly Small.** Build the smallest possible version that proves "Arcade RTS" is a real genre.
2. **The Hive First.** The Hive is the most iconic sub-faction. If swooping Drones and capturing with Abductors isn't fun, nothing else matters.
3. **Kinematic, Not Physics.** `CharacterBody2D` + Reynolds Steering Behaviors. "Convincingly physics-like" without the chaos and indeterminism of `RigidBody2D`. This keeps the door open for multiplayer later.
4. **Single-Player First.** AI skirmish + campaign before multiplayer. Every hour spent on netcode before the core loop is fun is a wasted hour.
5. **Abstract Persistence.** Persist resources (Points, Lives, Unlocked Frames) between campaign missions, not individual unit HP and positions.

---

## Phase 1: The Prototype (Internal)

**Goal:** Prove the core loop is fun. No menus, no polish, no AI opponent.

### Scope
| Feature | Details |
|:---|:---|
| **Sub-Faction** | The Hive only |
| **Units** | Drone (grunt), Abductor (specialty), Fighter (hero). No Twin Fighter yet. |
| **Movement** | Kinematic + steering behaviors (seek, arrive, flee, separation) |
| **Formations** | Scalar Control: 1 unit (direct), 2–5 (flight), 6+ (squadron swoop) |
| **Formation Fire** | Fire rate = sum of all formation members. Bullets are physical. |
| **Economy** | Asteroids → Abductor tows → Hive Ship → Points → Build units |
| **Lives** | Spinning Medals on map. Abductor tractor-beams them to Boss Frame. |
| **Vision** | Pilot-Centric: only Hive Ship and Fighter provide vision. |
| **Map** | One open asteroid field. No boundaries. |
| **Enemy** | Static target dummies (non-moving asteroids with HP). No AI. |

### Cut List
- No AI opponent. No enemy faction.
- No build menu UI. Use keyboard shortcuts to spawn units.
- No campaign. No menus. No settings.
- No other sub-factions.
- No VFX, no juice, no screen shake. Grey rectangles are fine.

### Success State
> **Telling a squadron of 20 Drones to swoop-attack an asteroid is viscerally satisfying.** The formation assembles, the arc feels dramatic, the fire pooling feels powerful, and the debris scattering feels physical. If this moment doesn't feel good, the game doesn't work. Fix it here.

### Exit Criteria
- [ ] Swoop attack feels satisfying
- [ ] Formation fire pools correctly
- [ ] Abductor captures a target and tows it
- [ ] Economy loop works (mine → build → fight)
- [ ] Fighter dodges incoming fire and kites enemies
- [ ] Vision system hides units outside Life radius

---

## Phase 2: The Vertical Slice Demo (Steam Next Fest)

**Goal:** A polished, playable demo that generates wishlists. The Hive vs. a basic AI. Two skirmish maps + Mission 1.

### Scope
| Feature | Details |
|:---|:---|
| **Sub-Faction** | The Hive (player) vs. The Hive (AI — blue reskin) |
| **Units** | Drone, Abductor, Diver, Sentinel, Fighter, Twin Fighter |
| **AI Opponent** | Build Order + Timing Attack (see below) |
| **Maps** | 2 skirmish maps (Asteroid Field, Debris Belt) |
| **Campaign** | Mission 1: "First Flight" (the seamless intro) |
| **UI** | Full HUD (resource bar, unit info, minimap, build menu) |
| **VFX** | Screen shake, debris particles, muzzle flash, light trails |
| **Audio** | Core SFX (shooting, explosions, tractor beam) + 2–3 music stems |
| **Visual Style** | Pixel art grunts, vector heroes. Faction coloring (warm vs. cool). |

### V1 AI: Build Order + Timing Attack
The simplest possible competent opponent:
1. **Build Order:** AI follows a fixed script: 4 Drones → 2 Abductors → mine → 4 more Drones → 1 Fighter (if it has a Life) → attack.
2. **Timing Attack:** At minutes 5, 10, and 15, the AI sends whatever it has at the player.
3. **Economy:** AI harvestes the same way the player does. Same costs. Same rules.
4. **No Personality.** No adaptive strategy. No scouting. No counter-picking.

### Cut List
- No other sub-factions (Void, Grid, etc.)
- No campaign persistence. Mission 1 is standalone.
- No multiplayer.
- No Boss units. No Boss upgrade.
- No advanced AI (Commander, Scout Module, Personality Archetypes).
- No Mercenary units.
- No Arcade Mode.

### Success State
> A new player picks up the game, watches the seamless intro, learns to mine and build in Mission 1, then jumps into Skirmish and has a satisfying 10-minute game against the AI. They wishlist the game on Steam.

### Exit Criteria
- [ ] Seamless intro plays and transitions to gameplay
- [ ] Full build menu works (all Hive units)
- [ ] AI opponent builds, harvestes, and attacks on a timer
- [ ] Twin Fighter fusion works
- [ ] Lives eject from destroyed Heroes/Boss Frames
- [ ] Vision system creates meaningful fog of war
- [ ] VFX and audio make combat feel impactful
- [ ] 2 skirmish maps are playable
- [ ] Steam page is live with trailer and screenshots

---

## Phase 3: Early Access Launch

**Goal:** Ship a sellable product. 3 sub-factions, 9-mission campaign, skirmish vs. AI, basic multiplayer lobby.

### Scope
| Feature | Details |
|:---|:---|
| **Sub-Factions** | The Hive, The Void, The Grid |
| **Campaign** | 9 missions with Homeworld-style persistence (see Doc 08) |
| **AI Opponent** | Build Order AI + 2–3 personality presets (Aggressive, Economic, Balanced) |
| **Skirmish** | 4–6 maps vs. AI. Full economy, all 3 sub-factions selectable. |
| **Multiplayer** | Basic lobby (Host/Join via IP or LAN). Godot high-level multiplayer API. |
| **Boss Upgrade** | Matriarch (Hive), Devourer (Void), The Eye (Grid) |
| **Mercenaries** | Invader, Mystery Ship (universal units) |
| **Voice** | SAM-style text-to-speech for mission briefings |
| **Scoring** | Arcade-style letter grades (S/A/B/C/D/F) per mission |

### Multiplayer Approach
- **Godot `SceneMultiplayer`** — not lockstep. Simple position + velocity sync.
- **Host/Join** — no matchmaking, no ranked, no lobbies with filters.
- **LAN Discovery** — cabinets on the same network can find each other automatically.
- **Post-Launch:** If multiplayer gains traction, upgrade to proper netcode. For EA, "plug and play" is enough.

### Campaign: The 9-Mission Arc
| Act | Missions | Sub-Factions | Focus |
|:---|:---|:---|:---|
| **Act 1: The Glitch** | 1–3 | Hive only | Learn mining, capture, Heroes, Lives |
| **Act 2: The Expansion** | 4–5 | Hive + Void → capture Grid | Combined arms, tech expansion |
| **Act 3: The Crash** | 6–9 | Full roster (Hive + Void + Grid) | Maximum difficulty, Boss battles |

### Cut List
- No Frontier, Brood, or Veil sub-factions (post-launch content).
- No OP Hero Units (Solvalou, Dragon's Head, Hyperspace Thief — saved for full campaign expansion).
- No full Commander AI (Strategy Loop, Scout Module — V2 post-launch).
- No arcade cabinet integration (long-term goal).
- No replay system.
- No mod support.

### Success State
> Players buy the EA game, complete the 9-mission campaign, and spend 20+ hours in skirmish mode against AI or in basic multiplayer. Community feedback identifies balance issues and priority features for the 1.0 roadmap.

### Exit Criteria
- [ ] 3 sub-factions fully playable (Hive, Void, Grid)
- [ ] 9 campaign missions complete with persistence
- [ ] Skirmish AI handles all 3 sub-factions
- [ ] Basic multiplayer (Host/Join) works
- [ ] SAM voice for mission briefings
- [ ] Arcade scoring for all missions
- [ ] Steam Early Access page live with positive rating

---

## Phase 4: 1.0 Launch (Post-EA Content)

**Goal:** Complete the full vision. Add remaining sub-factions, expanded campaign, advanced AI, and arcade cabinet support.

### Scope
| Feature | Details |
|:---|:---|
| **Sub-Factions** | Add The Frontier, The Brood, The Veil (6 total) |
| **Campaign** | Potential expansion to 18 missions with gimmick levels and OP Hero Units |
| **AI** | Full Commander AI with Strategy Loop, Scout Module, Personality Archetypes |
| **Multiplayer** | Improved netcode, ranked matchmaking (if audience supports it) |
| **Arcade Cabinet** | Full attract mode, link system, custom control panel |
| **OP Hero Units** | Solvalou, Dragon's Head, Hyperspace Thief |
| **Replay System** | Record inputs, share replays |
| **Mod Support** | Open scene/script directories, Steam Workshop |

### Release Cadence (Post-EA)
| Update | Content | Timeline |
|:---|:---|:---|
| **EA Update 1** | The Frontier sub-faction | ~2 months post-EA |
| **EA Update 2** | The Brood sub-faction | ~4 months post-EA |
| **EA Update 3** | The Veil sub-faction | ~6 months post-EA |
| **EA Update 4** | Full Commander AI, AI personalities | ~8 months post-EA |
| **1.0 Launch** | Expanded campaign, arcade cabinet support, polish | ~12 months post-EA |

---

## Sub-Faction Build Priority

| Priority | Sub-Faction | Phase | Reason |
|:---|:---|:---|:---|
| **1st** | The Hive | Prototype + Demo | Most iconic. Capture mechanic is the USP. "Galaga" fantasy. |
| **2nd** | The Void | EA | Strongest mechanical contrast (mines + economy vs. swarm + capture). "Sinistar" fantasy. |
| **3rd** | The Grid | EA | Territorial control adds strategic depth. "Tempest" fantasy. Completes the EA roster. |
| **4th** | The Frontier | Post-EA | Fast-strike / anti-turtle. "Defender" fantasy. |
| **5th** | The Brood | Post-EA | Exponential swarm. "Phoenix" fantasy. |
| **6th** | The Veil | Post-EA | Barrier destruction. "Yars' Revenge" fantasy. |

---

## The Art Pipeline Reality Check

36 units means 36 sets of sprites, death effects, projectile trails, and sound effects. This is the real bottleneck for a solo dev.

**Mitigation Strategy:**
1. **Modular Sprites.** Grunt bodies are simple geometric shapes (triangles, diamonds, circles) with sub-faction color tinting. A Drone is a Drone regardless of sub-faction — the color and movement style differs.
2. **Shared VFX.** Explosions, debris, and muzzle flashes are shared across all units. One explosion effect, tinted per faction.
3. **Hero Distinction.** Heroes are the only units that need truly unique, detailed art. They're vector graphics, not pixel art — so the art pipeline is different (line art + glow, not frame-by-frame animation).
4. **Audio Multiplexing.** Pitch-shift and layer the same sound effect rather than recording 36 unique sounds.

---

## Risk Register

| Risk | Likelihood | Impact | Mitigation |
|:---|:---|:---|:---|
| Swoop doesn't feel good | Medium | **Critical** | Phase 1 exists entirely to validate this. Pivot or kill if it fails. |
| AI can't handle 3 sub-factions | Medium | High | V1 AI uses fixed build orders. It doesn't need to be smart, just functional. |
| Art pipeline too slow | High | Medium | Modular sprites + shared VFX. Pixel art is fast to produce. |
| EA multiplayer is buggy | Medium | Medium | Multiplayer is bonus content for EA. If it's broken at launch, cut it and add it later. |
| Burnout | High | **Critical** | Phase 1 is intentionally tiny. Ship the demo, take a break, then decide if EA is viable. |
| Scope creep (adding sub-factions too early) | High | High | The roadmap says Hive → Void → Grid. Do not start Void until Hive is polished. |

---

## The Decision Points

Each phase transition is a **go/no-go decision:**

| Decision | Question | If No |
|:---|:---|:---|
| **Prototype → Demo** | Is the swoop viscerally satisfying? | Rework movement. Do not proceed until it feels right. |
| **Demo → EA** | Did Next Fest generate 5,000+ wishlists? | Reassess marketing. Consider if the game has an audience before investing in EA. |
| **EA → 1.0** | Is the EA rating "Mostly Positive" or better? | Fix fundamental issues before adding more content. Content on top of a broken core is waste. |

---

## Document Cross-Reference

| Phase | Primary Docs | Notes |
|:---|:---|:---|
| **Prototype** | Doc 05, 06, 13 | Movement, unit AI, tech architecture |
| **Demo** | Doc 07, 08 (Mission 1), 10, 11 | Controls, campaign, audio, visual style |
| **EA** | Doc 02, 04, 08, 12 | Full units, economy, 9-mission arc, AI |
| **1.0** | All 14 docs | Full vision realization |