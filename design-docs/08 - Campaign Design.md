# VECTOR SWARM — Campaign Design

*The single-player campaign teaches mechanics through escalating scenarios, each themed around a classic arcade game. Every mission is playable as a standalone arcade scenario after completion.*

> **Development Note (see `15 - Development Roadmap`):** The campaign has two versions:
> - **V1 (EA Launch):** A 9-mission arc with Homeworld-style persistence. Hive → Void → Grid progression. This is the documented MVP below.
> - **Full Vision (1.0):** The original 18-mission campaign with gimmick levels and OP Hero Units. Preserved as an appendix starting at the "Full Vision Campaign" heading.

---

## V1 Campaign: "The Market Crash" (9 Missions — EA Launch)

A tight, progressive tutorial that unlocks sub-factions through capture. The player starts as The Hive and steals their way to a full roster.

### Persistence System (Abstract)

Between missions, the game persists **resources**, not individual units:

| What Persists | How |
|:---|:---|
| **The Bank** | Remaining Points ÷ 100 (simplified bank balance) |
| **The Souls** | Remaining Lives (exact count) |
| **The Unlocks** | Which Boss Frames the player has access to |

At the start of each mission, the game spawns the player's unlocked Boss Frames and gives a lump sum of Points to rebuild their swarm. **No tracking 400 individual Drones.**

**Death Spiral Protection:** A simple script at mission start:
```
if player_bank < minimum_threshold:
    player_bank += padding_amount
```
This ensures the player can always field a basic fleet, even after a brutal loss.

### Act Structure

| Act | Missions | Sub-Factions | Focus |
|:---|:---|:---|:---|
| **Act 1: The Glitch** | 1–3 | Hive only | Learn mining, capture, Heroes, Lives |
| **Act 2: The Expansion** | 4–5 | Hive + Void → capture Grid | Combined arms, tech expansion |
| **Act 3: The Crash** | 6–9 | Full roster (Hive + Void + Grid) | Maximum difficulty, Boss battles |

---

### Act 1: The Glitch (Missions 1–3)

*The Hive only. Learning to crawl before you swoop.*

#### Mission 1: Boot Sequence

**Narrative:** The Glitch has awakened. You've stolen a Hive Ship. Now survive.

**Objective:** Harvest enough Points to build an Abductor, then capture an enemy Harvester.

- **Setup:** The player starts with a Hive Ship and a few Drones. No Lives.
- **Mechanic:** Ram asteroids (Baleen) for emergency Points. Build an Abductor.
- **The Capture:** An automated enemy Harvester patrols the sector. Capture it with the Abductor and tow it back.
- **Tutorial Focus:** Economy loop (mine → build → capture).
- **Completion:** The captured Harvester's Points fund the escape.

#### Mission 2: The Soul Cache

**Narrative:** Distress signals reveal drifting Life tokens — human consciousness, trapped in the void.

**Objective:** Rescue the Lives and build your first Hero.

- **Setup:** Three Lives (spinning Medals) drift in open space, guarded by small enemy patrols.
- **New Unit:** The Fighter (Hero).
- **Tutorial Focus:**
  - Tractor-beaming Lives to the Boss Frame.
  - Spending a Life + Points to build a Fighter.
  - Hero dodge AI and standoff behavior.
  - Pilot-Centric Vision (only Boss Frame and Fighters see).
- **Threat:** Fast enemy Divers attack once the first Life is grabbed.
- **Secret Objective:** Rescue all 3 Lives.

#### Mission 3: The Hijack

**Narrative:** A full-scale Index mining operation is guarded by a Forge (The Void Boss Frame).

**Objective:** Capture the Forge. Hold it against a counter-attack.

- **Setup:** Enemy mining operation with escorts. The Forge is the target.
- **Mechanic:** Destroy escorts, use an Abductor to capture the Forge, hold while it "reboots" to your color.
- **Result:** **The Void Sub-Faction Unlocked.** You now have Saboteurs (mines) and Harvesters.
- **Tutorial Focus:** Combined arms (Drones screen, Abductors capture, Fighters harass).
- **Transition:** Act 2 begins with Hive + Void.

---

### Act 2: The Expansion (Missions 4–5)

*Hive + Void. The mid-game puzzle of combining swoop + area denial.*

#### Mission 4: Chokepoint

**Narrative:** The Index is funneling convoys through a narrow debris field.

**Objective:** Ambush the convoy. Capture what you can.

- **Setup:** Enemy supply convoys with escorts moving through chokepoints.
- **Mechanic:** Use Saboteurs to mine chokepoints. Divers/Abductors ambush from flanks.
- **Tutorial Focus:** Area denial (mines) + aggression (dives) working together.
- **Secret Objective:** Capture an enemy unit for a resource bonus.

#### Mission 5: The Web

**Narrative:** You assault an Index Nexus (The Grid Boss Frame), but it's projecting a defensive web that slows your Drones to a crawl.

**Objective:** Break through the web and capture the Nexus.

- **Setup:** The Grid Nexus is fortified with web lines that slow enemies and supercharge Grid Spinners.
- **Mechanic:** Use Void mines to blow gaps in the web, allowing Hive Divers to swoop in and capture the Nexus.
- **Result:** **The Grid Sub-Faction Unlocked. Full Tech Tree Achieved.**
- **Tutorial Focus:** Fighting against a sub-faction's strengths, then turning them to your advantage.
- **Transition:** Act 3 begins with the full roster.

---

### Act 3: The Crash (Missions 6–9)

*The full roster. Combined arms warfare. Maximum difficulty.*

#### Mission 6: Total Merger

**Narrative:** The Index deploys a massive, combined-arms fleet against you.

**Objective:** Defeat the Index Armada.

- **Setup:** Large-scale battle. First time the player has the full toolset.
- **Mechanic:** Webs to slow, Mines to break formations, Swoops to hunt Heroes.
- **Focus:** Combined arms. All three sub-factions working in concert.
- **AI:** Aggressive timing attacks. Multiple waves.

#### Mission 7: The Data Core

**Narrative:** A heavily fortified Index station holds critical data.

**Objective:** Crack the fortress and retrieve the Data Core.

- **Setup:** Puzzle-assault mission. Overlapping defenses require combined-arms solutions.
- **Mechanic:** Mines to clear perimeter, Web to control reinforcement paths, Swoops to crack the inner shell.
- **Note:** This mission can showcase enemy-only variants of sub-factions the player didn't unlock (The Veil barriers, The Frontier strikes).

#### Mission 8: The Vault

**Narrative:** The Index throws everything it has at you. Hold the line.

**Objective:** Survive 10 minutes against escalating waves.

- **Setup:** Defensive set-piece. The player fortifies and holds.
- **Mechanic:** All tools required — Webs, Mines, Formations, Heroes, Boss upgrade.
- **The Test:** This is the final exam. Everything you've learned, all at once.
- **Secret Objective:** Complete all 10 waves without losing a Boss Frame.

#### Mission 9: BSOD

**Narrative:** You've reached the Index Core. Crash the system. Free them all.

**Objective:** Destroy The Index Core.

- **Phase 1 — The Mirror:** The Index deploys a fleet that mirrors your composition exactly. You must break symmetry through environmental play and Hero micro.
- **Phase 2 — The Tractor Beam Titan:** The Core reveals itself. Massive tractor beam pulls your fleet toward its mouth. Constant evasion required. Sentinels resist the pull. Self-Destruct gambits deal massive damage.
- **The Final Moment:** Core HP hits zero → Beat Drop → Silence → White-out → The biggest explosion in the game.

**The Ending:** Victory causes a market crash that BSODs the Index system. Lives pour out of the destroyed Core by the dozens, drifting into space like lanterns.

**End Screen:** A simplified starfield. The VECTOR SWARM logo.

> *"The market has crashed."*
> *"The assets have been freed."*
> *"The swarm builds something new."*

**Completion:** Unlocks all missions as standalone arcade scenarios. Unlocks Arcade Mode (endless waves, score attack).

---

## Campaign Scoring (Arcade Style)

Each mission is graded on three criteria:

| Grade | Criteria |
|:---|:---|
| **Speed** | Time to completion. Par time displayed. |
| **Efficiency** | Points spent vs. Points earned. Waste is penalized. |
| **Preservation** | % of starting fleet surviving. Lives lost are heavily penalized. |

**Letter Grades:** S (perfect), A, B, C, D, F. S-rank requires completing all secret objectives.

### Standalone Arcade Mode
After completing any mission, it becomes available as a standalone arcade scenario:
- Fixed fleet composition (balanced, not carried over).
- Score attack with online leaderboards.
- Perfect for the arcade cabinet "fast play" mode.

---

# Full Vision Campaign (18 Missions — Post-Launch)

*The following is the full 18-mission campaign with gimmick missions and OP Hero Units. This is the 1.0 target if development and audience demand support expansion beyond the 9-mission V1 arc. Missions 1–3 overlap with the V1 arc (Boot Sequence, Soul Cache, Hijack). Missions 4–9 from V1 are compressed or replaced by the expanded content below.*

---

## Full Vision Act Structure

The campaign follows the three-act narrative outlined in *01 - Narrative Bible*.

| Act | Missions | Theme | Focus |
|:---|:---|:---|:---|
| **Act 1: The Sweatshop** | 1–6 | Escape the Outer Rim. Learn the tools. | Tutorializing The Hive sub-faction, all unit categories, and core systems. |
| **Act 2: The Bubble** | 7–14 | The war escalates. The Index mobilizes. | Gimmick missions introduce arcade crossover scenarios, additional sub-factions, and OP Hero Units. |
| **Act 3: The Crash** | 15–18 | Assault The Vault. Crash the system. | Maximum difficulty. All sub-factions required. Boss gauntlet finale. |

---

## The Seamless Intro

The game's opening cutscene shifts directly into gameplay — no loading screen, no menu. The player is in the action within seconds.

### Phase 1: The Crash & Salvage (Cutscene Engine)
- **Visual:** The Red Fleet Carrier (The Glitch) rams through a patrol of Blue Drones.
- **Effect:** The Blue Drones shatter into a cloud of debris.
- **Action:** The Carrier drifts through the cloud. A visible "vacuum" effect sucks the debris into the front intake (Baleen mechanic preview).
- **UI Overlay:** A large, cinematic "SALVAGE" counter appears.
  - `+50... +50... +50...`
  - `TOTAL: 200 POINTS`

### Phase 2: The Printing (Cinematic → Gameplay)
- **Visual:** The Carrier's bay doors glow red.
- **Audio:** A rapid, mechanical "printing" sound (like a dot-matrix printer sped up).
- **Spawn:**
  1. **Drone 1** launches and snaps to formation position #1.
  2. **Drone 2** launches and snaps to position #2.
  3. **Drone 3** launches and snaps to position #3.
  4. **Drone 4** launches and snaps to position #4.
  5. **Abductor** launches and snaps to position #5 (Rear Guard).
- **Formation:** They automatically lock into the "Space Invaders" grid around the Hive Ship.

### Phase 3: The Handoff (The "Seamless" Moment)
- **Camera:** The cinematic camera smoothly dampens and locks into the standard Top-Down gameplay view.
- **HUD:**
  - Cinematic letterbox bars slide away.
  - Resource UI (Top) and Unit Info (Bottom) slide in from edges.
- **Control:** The game un-pauses. Player gains input authority.

### Phase 4: The First Command
- **Context:** The Hive Ship has stopped drifting. The debris cloud is cleared. The Red Swarm is formed.
- **Objective:** A prompt appears, but the game is already running.
  - *"Move the Hive Ship to the Asteroid Field."*
  - *"Select Grunts [F1]. Attack Asteroids [E]."*
- **The Loop:** The player is immediately doing what they just watched — harvesting — closing the loop between story and mechanic in the first 10 seconds.

---

## OP Hero Units (Single-Player Exclusives)

These units break the core rules to make the player feel like a legend. They appear only in specific campaign missions.

### The "Solvalou" Prototype (The Gunship)
- *Origin:* A reference to *Xevious*.
- **Mechanic:** Does **not** follow the 5-second cooldown rule. Fires a rapid stream of bullets (standard shooter rate of fire).
- **Ability — "Zapper":** Fires a massive beam that destroys an entire enemy formation's front line instantly. 30-second cooldown.
- **Why it's OP:** Can single-handedly hold a choke point against waves of drones.

### The "Dragon's Head" (The Tank)
- *Origin:* A mechanical realization of the "Boss" enemies from *Galaga '88*.
- **Mechanic:** Has **50 HP** instead of 1. It takes hits and keeps going.
- **Formation:** Acts as a mobile anchor. Drones form up *on top of* it, and it shields them from damage (it counts as a Sentinel for AI formation logic, but is the size of a Boss Frame).
- **Ability — "Ramming Speed":** Creates a massive swooping attack that crashes through asteroids and enemy formations, dealing collision damage proportional to its mass.

### The "Hyperspace" Thief (The Caster)
- *Origin:* A modified Galaga with experimental Index tech.
- **Mechanic:** Its tractor beam has **infinite range**. It can snatch a ship from the middle of an enemy formation without needing to dive bomb.
- **Ability — "Black Hole Generator":** Creates a gravity well at a target point that pulls all enemy projectiles into it (saving your fleet) and crushes small enemies that drift too close. 45-second duration, 60-second cooldown.

---

## ACT 1: THE SWEATSHOP (Missions 1–6)

*The player escapes the Outer Rim — low-value sectors where The Index's grip is loosest. Each mission introduces one core unit type or mechanic.*

---

### Mission 1: First Flight *(Regular)*

**Narrative:** The Glitch has awakened. You've stolen a Fleet Carrier. Now survive the response.

**Objective:** Survive the ambush.

- **Setup:** The player starts with a **Hive Ship** (Boss Frame) and a small squad of 10 pre-deployed **Drones**. No mining is available.
- **Enemy:** Three waves of static enemy Drones (Cool Colors) approach from the top in Space Invaders marching formation.
- **Tutorial Focus:**
  - **Scalar Control:** Teaching the player the difference between selecting 1 unit (Direct Move), 2–5 units (Flight/Bombing Run), and 6+ units (Squadron Swoop).
  - **Combat:** Demonstrating the "Swoop and Form Up" mechanic.
- **Secret Objective:** Destroy all enemy units before any wave reaches your Hive Ship.
- **Completion:** The player wipes out the waves. The Hive Ship jumps out with surviving ships.

---

### Mission 2: Fuel Run *(Regular)*

**Narrative:** The Carrier's drive is damaged. You need resources — fast.

**Objective:** Harvest 500 Points to repair the Carrier's drive.

- **Setup:** The player enters an asteroid field. They start with the Hive Ship and surviving Drones from Mission 1.
- **New Unit Unlocked:** **The Abductor**.
- **Tutorial Focus:**
  - **Economy:** Ordering Abductors to tow asteroids back to the Hive Ship.
  - **Production:** Spending Points to build more Drones to replace losses.
  - **Baleen:** The Hive Ship can ram asteroids to vacuum the dust (emergency mining).
- **Enemy:** Small groups of enemy Drones patrol the area. They attack if the player gets too close but don't rush the base immediately.
- **Completion:** Once 500 Points are banked, the mission ends. The player keeps their fleet.

---

### Mission 3: The Pilot *(Regular)*

**Narrative:** Distress signals reveal drifting Life tokens — human consciousness, trapped in the void.

**Objective:** Rescue the drifters and repel the raiders.

- **Setup:** Three **Lives** (spinning Medals) drift in open space, guarded by small enemy patrols.
- **New Unit Unlocked:** **The Fighter (Hero)**.
- **Tutorial Focus:**
  - **Lives:** Teaching the player to send an Abductor to tractor-beam the drifting medals back to the Boss Frame.
  - **Heroes:** Spending a Life + Points to build a Fighter.
  - **Smart AI:** Demonstrating the Hero's ability to dodge slow-moving fire and kite enemies.
  - **Vision:** Showing that only the Hero and Boss Frame provide vision — Drones in the dark are blind.
- **Enemy:** Fast enemy **Divers** attack the rescue site once the first Life is picked up.
- **Secret Objective:** Rescue all 3 Lives without losing any to the raiders.
- **Completion:** All enemies destroyed. Lives recovered become permanent assets.

---

### Mission 4: The Wall *(Regular)*

**Narrative:** The Index has detected your operation. A punitive expedition is incoming.

**Objective:** Defend the mining operation.

- **Setup:** A dense asteroid field rich in resources. The player must mine while fending off a sustained assault.
- **New Unit Unlocked:** **The Sentinel (Shield)**.
- **Tutorial Focus:**
  - **Defense:** Using Sentinels to block enemy firing lines.
  - **Formation Logic:** Showing how Drones automatically hide behind Sentinels (front-row placement).
  - **Tank & Spank:** Heroes actively seek Sentinel cover and rotate around them.
- **Enemy:** Enemies arrive in large, tight formations ("Space Invaders" style), relying on volume of fire. Waves escalate in size.
- **Completion:** Survive for 5 minutes or destroy all enemy spawners.

---

### Mission 5: Cavalry *(Regular)*

**Narrative:** Index supply convoys are moving through the sector. Time to take the fight to them.

**Objective:** Intercept the enemy supply line.

- **Setup:** An offensive mission. Enemy Abductors are towing massive resource crates across the map, escorted by armed Drones.
- **New Unit Unlocked:** **The Diver**.
- **Tutorial Focus:**
  - **Joust Physics:** Teaching the player that speed = damage.
  - **Vulnerability:** Showing the danger of the "turn and return" phase after a dive.
  - **Raids:** How Divers automatically move to the edge of a formation to launch dive-bomb attacks.
- **Enemy:** The enemy escorts are heavily armored Sentinels — slow but tough. Divers are the counter: their dive damage cracks Sentinels that Drone fire bounces off of.
- **Secret Objective:** Capture (don't destroy) at least 2 of the enemy Abductors for a resource bonus.
- **Completion:** Destroy the supply convoy.

---

### Mission 6: The Arena of Speed *(Gimmick — Joust)*

**Narrative:** The Index has cornered you in a debris-choked bottleneck. Weapons are offline — your Carrier took a hit to its munitions bay. Only raw momentum will save you.

**Objective:** Destroy all enemy Lancers using ramming attacks only.

- **The Gimmick:** **All weapon systems are disabled** for both sides. No bullets. No beams. Pure physics.
- **Setup:** A wide-open arena with scattered small asteroids. The player has a Hive Ship, Drones (useless — no guns), and a flock of Divers. The enemy has Divers only.
- **Mechanic:** You cannot just "Attack Move." You have to issue **Move commands behind the enemy**, forcing your Divers to fly *through* them at max speed. If you click directly on the enemy, your Divers will slow down to "shoot" (which they can't do) and get rammed at low speed (which kills them).
- **Tutorial Focus:**
  - Pure **Joust physics mastery** — approach vectors, relative velocity, momentum.
  - Using the **Light Trail** to track Diver paths and predict enemy movement.
- **Strategy:** The player must learn to lead their targets, issue move commands past enemies, and chain ramming kills by retaining 80% velocity on destroy.
- **Completion:** All enemy Divers destroyed.

---

## ACT 2: THE BUBBLE (Missions 7–14)

*The player discovers The Index is planning a "Total Merger" — final assimilation of all matter. The war escalates. Gimmick missions begin introducing arcade crossover scenarios and OP Hero Units. The player must disrupt supply chains, destroy Data Cores, and build a fleet capable of challenging The Index's monopoly on existence.*

---

### Mission 7: Salvage Rights *(Regular)*

**Narrative:** A Index staging ground has been located. This is your first real fleet engagement.

**Objective:** Destroy the enemy Fleet Carrier.

- **Setup:** A standard "Base vs. Base" battle. Both sides have a Boss Frame and starting resources.
- **New Mechanic:** **Debris & Salvage** as a wartime economy.
- **Tutorial Focus:**
  - **Recycling:** Destroyed ships leave behind Debris. Abductors can salvage Debris mid-battle to fund reinforcements.
  - **Conservation of Mass:** Every wreck is a gold mine. Every explosion is an opportunity.
  - **Full Fleet Composition:** The player has access to all unit types for the first time.
- **Enemy:** A balanced enemy fleet with Drones, a Boss Frame, Sentinels, and Divers. AI personality: **The Strategist** (adapts to player behavior).
- **Secret Objective:** Capture an enemy unit with an Abductor and convert it.
- **Completion:** Destroy the enemy Boss Frame.

---

### Mission 8: Contested Zone *(Regular)*

**Narrative:** A neutral station in the dead zone contains cached Lives — human consciousness, stored in cryo-lockers.

**Objective:** Capture and hold the Life Cache.

- **Setup:** A neutral station in the center of the map contains **5 Lives** drifting in containment fields.
- **Tutorial Focus:**
  - **Resource Scarcity:** Asteroids are rare. The player must rely on capturing Lives (to build Heroes) and Salvage (to build Grunts).
  - **Capture Under Fire:** The enemy is trying to tractor-beam the Lives to their base.
  - **Hero Fusion:** Hinting at the Double-Ship mechanic (the player may have enough Lives to attempt this if aggressive).
- **Enemy:** AI personality: **The Raider** (constant aggression, Diver raids).
- **Completion:** Retrieve at least 3 of the 5 Lives and destroy the enemy fleet.
- **Transition:** The recovered Lives fuel the player's elite forces going forward.

---

### Mission 9: Fusion *(Regular)*

**Narrative:** The Index has deployed its own fused unit — a Double-Ship of devastating power. You must match it.

**Objective:** Defeat the Enemy Commander.

- **Setup:** A large-scale battle against an enemy "Ace" fleet led by an enemy Twin Fighter (Double-Ship Hero).
- **New Mechanic:** **The Twin Fighter (Double-Ship Hero)**.
- **Tutorial Focus:**
  - **Fusion:** The game explicitly encourages the player to fuse two Fighters at their Boss Frame.
  - **Power Spike:** Demonstrating the overwhelming power of the Twin Fighter — 4 bullets, infinite vision, 2 HP.
  - **The Piñata Effect:** Showing that a destroyed Twin Fighter ejects 2 Lives — a catastrophic prize for whoever recovers them.
  - **The Combo:** The mission culminates in a set-piece where the player must use Sentinel + Hero + Diver in concert to crack a fortified position (Sentinels absorb fire, Divers smash the perimeter, Heroes snipe the core).
- **Enemy:** AI personality: **The Swarm** (mass Drone production + Twin Fighter ace).
- **Completion:** Destroy the enemy fleet and the enemy Twin Fighter.
- **Transition:** This mission marks the end of "Basic Training." From Mission 10 onward, the gimmick levels begin.

---

### Mission 10: Planetary Defense *(Gimmick — Missile Command)*

**Narrative:** A civilian colony is in the path of an Index "Market Correction." You are all that stands between them and liquidation.

**Objective:** Protect the colony. Survive the bombardment.

- **The Gimmick:** **Classic Missile Command.**
- **Setup:** The player's Boss Frame is stationed at the bottom of the map. Behind it: a row of 6 "city" structures (stationary HP blocks). There are no asteroids to mine.
- **The Classic Mechanic:** Enemy "Missiles" (Mutants on fixed trajectories) spawn at the top and fall straight down in branching lines. If they hit the bottom, they destroy a city block.
- **The RTS Twist:** You cannot stop the missiles with bullets — Mutants explode on death, dealing damage in a radius that can hit your ships. Your Drones have 1 HP and die on impact, but they destroy the missile in the process.
- **Economy:** You gain resources based on how many cities survive each wave, allowing you to spawn more "interceptor" ships.
- **OP Hero Unit — The Solvalou Prototype:** Unlocked for this mission. Its rapid-fire stream and Zapper beam can intercept missiles efficiently, turning the Gunship into a point-defense weapon.
- **Strategy:** The player must manage "Interception Formations" — setting the Boss Frame's rally point to create walls of disposable Drones, and manually sending waves of fighters crashing into the falling missiles in kamikaze swoops.
- **Secret Objective:** All 6 cities survive.
- **Completion:** Survive 5 waves of escalating bombardment with at least 1 city intact.

---

### Mission 11: The Debris Field *(Gimmick — Asteroids)*

**Narrative:** Intelligence suggests an Index data core is hidden inside a massive asteroid. You have to break it open — but the field is a death trap.

**Objective:** Destroy the "Core Asteroid" and recover the Data Core it contains.

- **The Gimmick:** **Classic Asteroids.** The map wraps around the edges (toroidal topology).
- **Setup:** A dense field of large asteroids. The map has no boundaries — ships and asteroids that exit one side appear on the opposite side.
- **The Classic Mechanic:** Large rocks break into medium rocks, which break into small rocks.
- **The RTS Twist:**
  - **Physics:** Formations maintain momentum in this sector — Newtonian drift is amplified. If you fly "North," your formation drifts "North" even after you stop giving orders.
  - **Mining:** You don't tractor-beam the big asteroids — you have to shoot them. Only the *smallest* fragments can be tractored and towed.
  - **Hidden Bases:** Enemy outposts are hidden *inside* the largest asteroids. You have to crack the rock to reveal the nest, then fight in the debris.
- **Threat:** The drifting asteroids are physical objects that will obliterate Drones on contact. Static formations are suicide — the player must keep their fleet in constant motion (Flocking/Boid movement), weaving through the rocks.
- **Secret Objective:** Don't lose any ships to asteroid collisions.
- **Completion:** Destroy the Core Asteroid and recover the Data Core.

---

### Mission 12: Humanitarian Aid *(Gimmick — Defender)*

**Narrative:** A convoy of escaped human consciousness tokens is drifting through a war zone. The Index has sent harvesters.

**Objective:** Protect the Life Convoy. Prevent enemy absorption.

- **The Gimmick:** **Classic Defender.** The map is a long, horizontal strip (side-scrolling). Ships wrap around the screen edges.
- **Setup:** A "radar" strip at the top shows the full map length. 8 Lives drift slowly from left to right across the center of the map.
- **The Classic Mechanic:** Enemy "Landers" try to tractor-beam the Lives upward. If a Lander successfully pulls a Life to the top of the screen, the Life mutates into a high-level enemy swarm.
- **The RTS Twist:**
  - **The Cargo:** Lives are physical objects that drift across the map. The player must physically escort them.
  - **Wrapping:** Ships that exit the left side appear on the right. The player can send a formation off-screen to flank enemies on the opposite side.
  - **Fast Response:** Heroes (Fighters) are essential — they can cross the map quickly to intercept Landers. The Boss Frame must stay mobile and safe.
- **Strategy:** Patrol with Heroes while keeping the Boss Frame moving with the convoy. Use wrapping to create cross-map interception runs.
- **Secret Objective:** All 8 Lives survive.
- **Completion:** Escort the convoy to the extraction point on the right edge.

---

### Mission 13: The Egg Layer *(Gimmick — Phoenix)*

**Narrative:** The Index has deployed a self-replicating drone factory. Every destroyed ship becomes two more.

**Objective:** Destroy the Factory Ship before the drone swarm overwhelms you.

- **The Gimmick:** **Classic Phoenix.**
- **Setup:** A massive enemy Factory Ship sits at the top of the map, continuously producing enemy Drones in waves.
- **The Classic Mechanic:** When you kill an enemy Drone, it leaves an "Egg" — a small glowing pod. If you don't send an Abductor to collect the Egg within 10 seconds, it hatches into **two** smaller, faster Drones.
- **The RTS Twist:**
  - **Regenerating Swarms:** Killing enemies creates more enemies if you don't clean up. The battlefield snowballs out of control rapidly.
  - **Economy of Cleanup:** Abductors are essential — they must follow behind the combat fleet, vacuuming Eggs before they hatch. This creates a "mowing the lawn" rhythm.
  - **Factory Armor:** The Factory Ship has rotating shields that block fire from certain angles. The player must time their attacks or flank.
- **Strategy:** Balance between shooting enemies and immediately sending Abductors to "clean up" the Eggs. Aggressive players who kill without cleanup will drown in reinforcements.
- **Secret Objective:** Destroy the Factory Ship with fewer than 20 total Eggs hatched.
- **Completion:** Destroy the Factory Ship.

---

### Mission 14: The Capture Run *(Gimmick — Capture-Only Economy)*

**Narrative:** You've tracked a Index treasury convoy — a fleet of pristine, fully-crewed warships. No asteroids in this sector. If you want a fleet, you steal one.

**Objective:** Build a fleet large enough to destroy the enemy Flagship.

- **The Gimmick:** **No asteroids. Zero mining.** The only way to get units is to **steal them**.
- **Setup:** The player starts with a Boss Frame, 2 Abductors, and 1 Fighter. The map is open space with no resources.
- **The Twist:** The enemy sends waves of high-value targets (Drones, Divers, Heroes) protected by heavy drone screens.
- **Economy:** The player must capture enemy ships with Abductors and drag them back to the Boss Frame for conversion. A sloppy attack kills the enemy (waste of potential units); a precise attack captures them (profit).
- **Strategy:** It's a resource-stealing puzzle. Use Heroes to disable escorts, send Abductors in Flight formations (2–5 units) for dive-bomb captures, and protect the slow-towing Abductors on their return trip.
- **OP Hero Unit — The Hyperspace Thief:** Unlocked for this mission. Its infinite-range tractor beam can snatch ships from the middle of enemy formations without a dive-bomb run. Its Black Hole Generator can create safe zones by pulling enemy projectiles away.
- **Secret Objective:** Capture the enemy Flagship (a Boss-class unit) instead of destroying it.
- **Completion:** Destroy (or capture) the enemy Flagship.

---

## ACT 3: THE CRASH (Missions 15–18)

*The final assault on The Vault — the central reserve where The Index keeps its "strategic reserve" of humanity. Maximum difficulty. All tools required. Boss gauntlet finale.*

---

### Mission 15: The AI Uprising *(Gimmick — Robotron: 2084)*

**Narrative:** The Index's outer defense perimeter is a killzone — automated turrets, electrified barriers, and endless drone swarms. Breach it or die.

**Objective:** Survive the gauntlet. Reach the inner sanctum.

- **The Gimmick:** **Classic Robotron: 2084.** A small, cramped arena. No mining. The player starts with a fully populated Boss Frame.
- **Setup:** A claustrophobic battlefield — the smallest map in the campaign. Enemies spawn from all edges simultaneously and rush the player immediately. No formations, just chaos.
- **The Classic Mechanic:** Waves of enemies spawn in increasing numbers. The player is in the center and must survive by sheer force.
- **The RTS Twist:**
  - **Survival Mode:** This is pure combat. The Boss Frame is the "Last Family Member" — if it falls, the mission fails.
  - **Electrodes:** Walls of invulnerable lightning barriers drift across the screen. Formations must split and reform to avoid touching them.
  - **Tanks:** Enemy units fire bouncing projectiles that ricochet off map edges. Heroes are essential — their AI auto-dodges bouncing shots while Drones act as a meat shield.
- **OP Hero Unit — The Dragon's Head:** Unlocked for this mission. Its 50 HP makes it a mobile fortress. Drones form up on top of it for protection. "Ramming Speed" can clear entire waves in a single charge.
- **Secret Objective:** Complete all 5 waves without the Boss Frame dropping below 50% HP.
- **Completion:** Survive all 5 waves. The inner sanctum opens.

---

### Mission 16: The Construct *(Gimmick — Sinistar)*

**Narrative:** Deep in The Vault, The Index is building something terrible — a "Market Engine" that will complete the Total Merger. Stop the construction.

**Objective:** Prevent the Market Engine from reaching 100% completion. Dismantle it if it finishes.

- **The Gimmick:** **Classic Sinistar.** An economic race against time.
- **Setup:** A massive, empty void. The player starts with a small mining operation. The enemy has a progress bar: **"Market Engine Completion."**
- **The Classic Mechanic:** Enemy workers are stealing crystals (asteroids) to build a giant boss monster.
- **The RTS Twist:**
  - **The Race:** The enemy AI sends fast drone swarms to steal the player's asteroids and tow them to their construction site. If enough material reaches the site, the Market Engine activates.
  - **The Boss:** Once the Market Engine reaches 100%, it becomes active — a massive, roaming super-unit that eats formations whole. Standard Drones are useless against it.
  - **The Counter:** The player must use Heroes and Abductors to steal the crystals that make up the Engine's armor, dismantling it piece by piece while dodging its attacks.
  - **Prevention:** Aggressive players can raid enemy convoys to steal crystals back, delaying or preventing construction entirely.
- **Secret Objective:** Prevent the Market Engine from ever reaching 100% completion.
- **Completion:** Destroy the Market Engine (whether it activated or was dismantled during construction).

---

### Mission 17: The Great Wall *(Gimmick — Space Invaders)*

**Narrative:** The final defensive line before The Vault's core. The Index has deployed its ultimate formation — a wall of warships stretching across the sector.

**Objective:** Break the Great Wall. Destroy the enemy Fleet Carrier behind it.

- **The Gimmick:** **Classic Space Invaders.**
- **Setup:** The enemy starts with **5 rows of 11 ships** at the top of the map, marching left and right, slowly descending toward the player's Boss Frame at the bottom.
- **The Classic Mechanic:** Enemy speed increases as you kill them — fewer ships = faster movement.
- **The RTS Twist:**
  - **The Shields:** 4 destructible asteroid fortresses sit between the player and the enemy wall. Both sides' fire chips away at these barriers.
  - **The Siege:** The player must set up their own "Space Invaders Formation" opposite the enemy. It becomes a shoot-out — erode their wall before they erode yours.
  - **Mystery Ship:** A high-value Hero unit flies across the top of the map periodically. Capturing it (not destroying it) gives a massive resource bonus.
  - **Escalation:** As enemy numbers thin, the survivors move faster and fire more aggressively. The last few ships are terrifyingly quick.
- **Strategy:** Dense formations for maximum surface area. Use Sentinels to protect the front line. Time Diver raids to punch holes in the enemy wall. Send Abductors on capture runs during the chaos.
- **Secret Objective:** Capture the Mystery Ship.
- **Completion:** Destroy the enemy Boss Frame behind the wall.

---

### Mission 18: The Vault *(Gimmick — Final Boss)*

**Narrative:** You've reached The Vault — the central reserve where The Index stores its "strategic reserve" of humanity. Crash the system. Free them all.

**Objective:** Destroy The Index Core.

*This mission is a two-phase boss fight combining two classic arcade boss archetypes.*

#### Phase 1: The Mirror Fleet

- **The Setup:** The Index deploys a fleet that **mirrors the player's composition exactly** — same number of Drones, same number of Heroes, same number of Divers.
- **The Mechanic:** Every time the player builds a unit, the enemy builds the same unit. Every time the player swoops, the enemy counters with an identical maneuver.
- **The Puzzle:** You cannot win through symmetry. The only way to break the mirror is to:
  - Use the environment (asteroids, debris) to create asymmetric advantages.
  - Use OP Hero Units (which the mirror cannot replicate).
  - Deliberately sacrifice units to bait the mirror into bad positions, then exploit the opening.
- **The Crack:** Once the player deals enough damage to break the mirror's formation, Phase 2 begins.

#### Phase 2: The Tractor Beam Titan

- **The Setup:** The Index Core reveals itself — a massive, screen-filling construct. It does not fire bullets.
- **The Mechanic:** It has a **massive, screen-wide tractor beam** that continuously pulls the player's entire formation toward its center (mouth). Any unit that touches the Core is consumed instantly.
- **The Strategy:**
  - Constantly issue **Move orders in the opposite direction** — the player must use Flocking movement to resist the pull while sending Dive Bombers to attack weak points on the Core's hull.
  - **Shield Walls** are critical — Sentinels can resist the pull longer, buying time.
  - **Self-Destruct gambits** — sending cheap Drones close to the Core and detonating them deals massive damage.
  - **The Dragon's Head** returns for this phase as the player's anchor — its 50 HP and Ramming Speed can resist the pull and deliver crushing blows.
- **The Final Moment:** When the Core's HP hits zero, the **Beat Drop** triggers. Music goes silent. A single held bass note. Then — the Core detonates. Screen white-out. The biggest explosion in the game.

#### The Ending

Victory causes a **market crash** that BSODs the Index system. The Swarm — a mixture of true AI and human consciousness — is left to take over the galaxy and nurse it back to health. Lives pour out of the destroyed Core by the dozens, drifting into space like lanterns.

**End Screen:** A simplified starfield. The VECTOR SWARM logo. Below it:

> *"The market has crashed."*
> *"The assets have been freed."*
> *"The swarm builds something new."*

**Completion:** Unlocks all missions as standalone arcade scenarios. Unlocks **Arcade Mode** (endless waves, score attack). Unlocks **New Game+** (carry over fleet composition between missions).

---

## Campaign Persistence

### Fleet Continuity
- The player's fleet carries forward between missions in Act 1 (Missions 1–5).
- Acts 2 and 3 start with a baseline fleet plus bonus units based on secret objectives completed in prior acts.
- Lives recovered persist as a permanent resource across the campaign.

### Mission Scoring (Arcade Style)
Each mission is graded on three criteria:

| Grade | Criteria |
|:---|:---|
| **Speed** | Time to completion. Par time displayed. |
| **Efficiency** | Points spent vs. Points earned. Waste is penalized. |
| **Preservation** | % of starting fleet surviving. Lives lost are heavily penalized. |

**Letter Grades:** S (perfect), A, B, C, D, F. S-rank requires completing all secret objectives.

### Standalone Arcade Mode
After completing any mission, it becomes available as a standalone arcade scenario:
- Fixed fleet composition (balanced, not carried over).
- Score attack with online leaderboards.
- Perfect for the arcade cabinet "fast play" mode.