# VECTOR SWARM — Unit Compendium

> **Design Note:** All numerical values (HP, costs, speeds, damage, radii, build times) are **pending balance** and subject to change. They represent design intent, not final tuning.

> **Physics Note:** Mass for collision physics is determined by **Max HP**, not current HP. A damaged ship is just as "heavy" as a full-health one. Mass represents the physical size and structural density of the ship, not its remaining integrity.

---

## Universal Mechanics

These mechanics apply across all units and factions.

### Formation Fire

Most drone-type units have a **pitifully slow individual fire rate** — a lone grunt is nearly harmless. But when drones form up, their fire rates are **pooled**:

- A formation's total fire rate = the sum of all individual drones in that formation.
- Only drones on the **outer edge** of a formation can fire (line-of-sight / IFF check — no shooting through your own formation).
- Drones on the perimeter take turns firing, creating a continuous barrage.
- **Example:** A Drone with a 5-second individual cooldown. Alone, it fires once every 5 seconds. In a formation of 20, the group fires 4 times per second.

**Implications:**
- Large formations are devastating — machine-gun fire rates.
- Small groups and isolated drones are extremely vulnerable.
- Losing drones reduces fire rate proportionally — attrition is real.
- Formation facing matters — fire concentrates in the direction the formation faces.

### Self-Destruct (Universal)

All units can self-destruct. See *Self-Destruct System* at the end of this document.

### Boss Frame Economy

All units contribute to the economy by **destroying asteroids** (grants a portion of points immediately, leaves behind debris clouds). Boss Frames have an omnidirectional **Baleen** intake field that vacuums up debris clouds as they move through them, collecting the remaining points.

**Efficient Harvesting (Capture):** Units with tractor beam / capture capability can **capture asteroids**, collecting the full point value at once — no debris stage, no need for the Boss Frame to follow up. This is especially valuable for distant asteroid fields where the slow-moving Boss Frame can't easily reach.

---

## The Unit Categories

Units in Vector Swarm fall into four categories:

| Category | Description | Build Location |
|:---|:---|:---|
| **Mercenary** | Always available. Premium-priced. Build near any Boss Frame via wormhole. | Any Boss Frame |
| **Boss Frame** | Production hub. Each frame unlocks a sub-faction's units. 1000 pts + 1 Life. | Any existing Boss Frame |
| **Grunt** | Basic units produced by Boss Frames. Cheap, numerous, formation-capable. | Parent Boss Frame |
| **Specialty** | Unique units with special mechanics. Mid-cost. | Parent Boss Frame |
| **Hero** | Elite units costing 1+ Lives. High micro, high impact. Bullet cap system. | Parent Boss Frame |
| **Boss** | A Boss Frame permanently upgraded into a super-unit. 1000 pts. Loses production. | Upgraded from Boss Frame |

---

## Mercenary Units

Mercenaries are always available to any player regardless of which Boss Frames they control. They are purchased with Points and arrive immediately via wormhole near the player's nearest Boss Frame. They are **priced at a premium** to compensate for their universal availability and instant deployment.

### Invader

**Source Inspiration:** Space Invaders (1978)

**Role:** Cheap, disposable mercenary infantry. The lowest-tier combat unit available.

**Stats:** 1 HP. Very slow. Low thrust.

**Mechanics:**
- Moves in discrete **"steps"** — short-range teleport-like jumps. During each step, the Invader is **briefly intangible** (cannot be hit by projectiles or collisions).
- Between steps, the Invader is fully vulnerable and stationary.
- Step timing is predictable — skilled opponents can time shots between steps.
- Fires a single projectile per step cycle.

**Strategic Use:** Emergency body filler. Zerg-rush supplement. Cheap formation bolstering when you need bodies *now*.

**Cost:** ~75 Points. Build time: ~2 seconds.

---

### Mystery Ship

**Source Inspiration:** Space Invaders (1978) — the bonus UFO

**Role:** Support / buff unit. Enhances nearby allies rather than fighting directly.

**Stats:** 2 HP. Moderate speed. No weapons.

**Mechanics:**
- **Speed Aura:** All friendly units within a radius of the Mystery Ship gain increased movement speed and fire rate.
- Aura stacks diminishingly with multiple Mystery Ships.
- Streaks across the battlefield unpredictably — has a wandering patrol AI when idle.
- Does not attack on its own.

**Strategic Use:** Force multiplier for existing formations. Pairs well with large drone formations to amplify their already-pooled fire rate.

**Cost:** ~200 Points. Build time: ~5 seconds.

---

### UFO

**Source Inspiration:** Asteroids (1979)

**Role:** Mid-range combat mercenary. The versatile "gun for hire."

**Stats:** 2 HP. Moderate speed. Moderate fire rate.

**Mechanics:**
- Fires projectiles in semi-random directions toward nearby enemies.
- **Variant Chance:** When purchased, there is a random chance (~20%) to receive a **Small UFO** instead:
  - Small UFO is faster, has a higher fire rate, and deals more damage.
  - Small UFO has 1 HP instead of 2.
- Otherwise a solid, reliable mid-tier unit.

**Strategic Use:** Quick reaction force. Fills gaps in your roster without needing the right Boss Frame.

**Cost:** ~150 Points. Build time: ~3 seconds.

---

### Centipede

**Source Inspiration:** Centipede (1981)

**Role:** Heavy mercenary. A multi-segment unit that drops obstacles and dominates lanes.

**Stats:** 3 HP per segment. Starts with 3 segments (9 HP total). Moderate speed.

**Mechanics:**
- **Segmented Body:** The Centipede is a chain of connected segments. When a segment is destroyed, the chain splits into two independent Centipedes.
- **Square-Wave Movement:** Moves in a distinctive vertical zigzag pattern toward targets — descends in one direction, shifts laterally, descends again.
- **Obstacle Drop:** As it moves, each segment periodically drops a small **shield obstacle** (functions like a mini-Shield unit — 1 HP, stationary, blocks projectiles and movement).
- Segments can be individually targeted and destroyed.

**Strategic Use:** Area denial. Lane control. Creates terrain. Excellent at disrupting enemy formations by filling space with obstacles.

**Cost:** ~300 Points. Build time: ~8 seconds.

---

## Sub-Faction: The Hive
*Inspired by Galaga (1981)*

The Hive is a fast-swarming sub-faction built around overwhelming numbers, dive attacks, and the unique ability to capture enemy units. Hive units are insectoid and aggressive, favoring bold strikes over defensive play.

### Hive Ship (Boss Frame)

**Role:** Production hub for The Hive. Builds all Hive units.

**Stats:** 150 HP. Very slow. High inertia. Moves in a straight line to player commands.

**Production:**
- Builds Drones, Divers, Abductors, Fighters, and Twin Fighters.
- Uses the **Target Ratio System** — set a ratio and the frame produces that loop indefinitely.
- **Baleen Mechanic:** Omnidirectional debris vacuum. Converts dust clouds to Points.

**Vision:** Functions as a vision hub (Life-bearing unit).

**Construction:** 1000 Points + 1 Life. 30-second build time.

---

### Drone (Grunt)

**Role:** The basic swarm unit. Cheap, numerous, and expendable. The Hive's formation filler.

**Stats:** 1 HP. Moderate speed. Formation-capable.

**Mechanics:**
- **Swooping Movement:** When given move orders, Drones arc in smooth Galaga-style swoops rather than moving in straight lines.
- **Formation Fire:** Pitifully slow individual fire rate. Pools with other formation members for devastating continuous fire.
- When idle, automatically forms up near the Hive Ship in classic Galaga-style formation.

**Construction:** ~50 Points. ~5-second build time.

---

### Diver (Grunt)

**Role:** Aggressive formation-breaker. Peels off from formations to make looping dive attacks.

**Stats:** 2 HP. Fast during dive. Moderate otherwise.

**Mechanics:**
- When ordered to attack (or when AI decides to engage), the Diver **peels off** from its formation and executes a looping dive attack toward the target.
- During the dive: increased speed, deals bonus collision damage.
- After the dive: returns to formation if one exists, otherwise orbits near the Hive Ship.
- **Formation Fire:** Pools fire rate like any grunt, but spends most of its time diving rather than in formation.

**Construction:** ~100 Points. ~7-second build time.

---

### Abductor (Specialty)

**Role:** Capture unit. The Hive's signature mechanic — seizes enemy units and asteroids with a tractor beam.

**Stats:** 2 HP. Slow (slower when towing). Moderate thrust.

**Mechanics:**
- **Tractor Beam ("Web"):** Launches a capture tether at enemy units or asteroids.
- **Unit Capture:** Dragging a captured enemy unit back to a Boss Frame converts it to your control.
- **Asteroid Capture:** Towing an asteroid to a Boss Frame collects its full point value immediately — no debris stage, maximum efficiency.
- **Life Recovery:** Can pick up ejected Lives with its tractor beam and tow them back to a Boss Frame.
- **Vulnerability:** Slow and fragile while towing. Prime raid target.

**Construction:** ~200 Points. ~10-second build time.

---

### Fighter / Twin Fighter (Hero)

**Role:** Elite starfighter. The Hive's skill-based micro unit.

**Stats:** 1 HP (Fighter) / 2 HP (Twin Fighter). High speed. High RCS (agile).

**Mechanics:**
- **Bullet Cap System:** No fire cooldown. Hard limit of **2 active projectiles** (Fighter) or **4 active projectiles** (Twin Fighter). Cannot fire again until a bullet connects or expires.
- **Distance = DPS:** Close range = instant bullet impact = immediate re-fire = maximum DPS. Long range = travel time = low DPS.
- **Risk = Reward:** Maximum DPS requires charging into point-blank range.
- **Engagement Range Slider:** Player-controlled standoff distance (10%–100% of max range).

**Twin Fighter Creation:**
- **Method 1:** Build directly from a Hive Ship for 2 Lives + Points.
- **Method 2:** A Fighter that **rescues** another Fighter (picks up a friendly ejected Life) automatically fuses into a Twin Fighter on the spot.
- The Twin Fighter has a visible dual-body sprite and double the bullet cap.

**Vision:** Vision source. Infinite range unless blocked by terrain/formations.

**Construction (Fighter):** ~200 Points + 1 Life. 20-second build time.
**Construction (Twin Fighter):** ~200 Points + 2 Lives. 20-second build time.

---

### The Matriarch (Boss)

**Role:** Super-unit. The Hive Ship permanently upgraded into a devastating flying fortress.

**The Process:**
1. Player activates "Boss Protocol" on a Hive Ship.
2. Production queue locks. Frame enters 30-second transformation phase.
3. Permanently becomes The Matriarch. Cannot produce units.

**Stats:** 150 HP (base). Slow. High inertia.

**Abilities:**
- **Sweeping Beam:** Fires a devastating beam attack that sweeps across a wide arc. High damage, long cooldown.
- **Spawning:** Periodically spawns free Drones that form up around it.
- **Frontal Deflection:** Projectiles hitting the front quadrant (0°–60°) deflect. Side/rear takes full damage.

**Construction:** 1000 Points. Requires an existing Hive Ship.

---

## Sub-Faction: The Frontier
*Inspired by Defender (1981) / Stargate (1981)*

The Frontier is a fast-strike sub-faction built around horizontal aggression, rescue mechanics, and area-denial pressure. Frontier units are sleek, military, and utilitarian — built for rapid response and relentless harassment.

### Outpost (Boss Frame)

**Role:** Production hub for The Frontier. Builds all Frontier units.

**Stats:** 150 HP. Very slow. High inertia. Moves in a straight line to player commands.

**Production:**
- Builds Lancers, Mutants, Enforcers, and Vanguards.
- Target Ratio System. Baleen vacuum.

**Vision:** Vision hub (Life-bearing).

**Construction:** 1000 Points + 1 Life. 30-second build time.

---

### Lancer (Grunt)

**Role:** Formation infantry with rescue capability. The Frontier's backbone unit.

**Stats:** 1 HP. Moderate speed. Formation-capable.

**Mechanics:**
- **Formation Fire:** Pools fire rate with formation.
- **Rescue:** Can pick up ejected Lives (friendly or enemy) by flying over them. Lives are stored and returned to the nearest Boss Frame automatically.
- Smooth horizontal movement — fast lateral, slow vertical.

**Construction:** ~50 Points. ~5-second build time.

---

### Mutant (Grunt)

**Role:** Aggressive hunter-killer. Fast, erratic, relentless.

**Stats:** 1 HP. Very fast. Erratic movement pattern.

**Mechanics:**
- Does **not** use formation AI. Operates independently.
- **Pursuit Behavior:** Locks onto the nearest enemy and pursues relentlessly with an erratic, zigzagging movement pattern.
- Fires while closing distance. Fast individual fire rate (doesn't need formation).
- **Glass Cannon:** Extremely aggressive but dies to a single hit.

**Construction:** ~100 Points. ~7-second build time.

---

### Enforcer (Specialty)

**Role:** Anti-turtle punisher. Pressure unit that forces action.

**Stats:** 2 HP. Extremely fast. Short-range weapons.

**Mechanics:**
- **Speed Demon:** One of the fastest units in the game. Crosses the map rapidly.
- **Punish mechanic:** Gains a speed and damage boost when targeting enemies that are stationary or moving slowly (within proximity of their own Boss Frame).
- Short-range, high fire rate.
- **Purpose:** Punishes players who turtle around their Boss Frame. Forces engagement.

**Construction:** ~200 Points. ~10-second build time.

---

### Vanguard (Hero)

**Role:** Elite fighter with the devastating Smart Bomb ability.

**Stats:** 1 HP. High speed. High RCS.

**Mechanics:**
- **Bullet Cap System:** 2 active projectiles.
- **Smart Bomb (Special):** Destroys or heavily damages ALL enemy units within a large radius around the Vanguard. Single use per life — the ability exhausts and must be "recharged" by docking at a Boss Frame.
- The Smart Bomb is a screen-clearing panic button. Use it wisely.

**Vision:** Vision source. Infinite range.

**Construction:** ~200 Points + 1 Life. 20-second build time.

---

### The Fortress (Boss)

**Role:** Super-unit. The Outpost permanently upgraded into an armored battle platform.

**The Process:** Same as all Bosses — 1000 Points, 30-second transformation, loses production.

**Stats:** 150 HP (base). Slow. High inertia.

**Abilities:**
- **Point-Defense Flak Wall:** Constantly fires flak projectiles in all directions. Creates a "no-fly zone" around itself.
- **Spawn Lancers:** Periodically spawns free Lancers.
- **Heavy Armor:** Reduced damage from all sources. Takes multiple dedicated attacks to bring down.

**Construction:** 1000 Points. Requires an existing Outpost.

---

## Sub-Faction: The Void
*Inspired by Sinistar (1982)*

The Void is an economy-focused sub-faction with powerful area-denial tools and the most terrifying Boss unit in the game. Void units are dark, angular, and menacing — built around mining, mining defense, and the eventual unleashed horror of the Devourer.

### Forge (Boss Frame)

**Role:** Production hub for The Void. Builds all Void units.

**Stats:** 150 HP. Very slow. High inertia.

**Production:**
- Builds Harvesters, Sentinels, Saboteurs, and Corsairs.
- Target Ratio System. Baleen vacuum.

**Vision:** Vision hub (Life-bearing).

**Construction:** 1000 Points + 1 Life. 30-second build time.

---

### Harvester (Grunt)

**Role:** Economy drone. Fast, fragile, efficient at resource collection. Poor in combat.

**Stats:** 1 HP. Fast. Low thrust when towing.

**Mechanics:**
- **Mining Specialist:** Moves quickly to asteroid fields. Tows asteroids back to the Forge at high speed (faster than other economy units).
- **Combat:** Can fire, but with an extremely slow individual rate — virtually useless alone.
- **Formation Fire:** Pools with other Harvesters, but their low individual rate means you need a LOT of them for meaningful fire.

**Construction:** ~50 Points. ~5-second build time.

---

### Sentinel (Grunt)

**Role:** Escort fighter. Protects Harvester operations and mining routes.

**Stats:** 2 HP. Moderate speed. Moderate fire rate.

**Mechanics:**
- **Formation Fire:** Pools with other Sentinels (or mixed formations with Harvesters).
- **Escort AI:** When assigned to guard Harvesters, positions itself between the mining operation and the nearest threat vector.
- Tougher than most grunts — designed to absorb hits meant for Harvesters.

**Construction:** ~100 Points. ~7-second build time.

---

### Saboteur (Specialty)

**Role:** Mine layer. Area denial and defensive perimeter.

**Stats:** 2 HP. Moderate speed. No direct weapons.

**Mechanics:**
- **Sinibomb Deployment:** Plants explosive mines at designated locations. Mines are invisible to the enemy until a unit enters their trigger radius.
- **Mine Stats:** High damage in a moderate radius. Destroys grunts instantly, heavily damages heroes and specialty units.
- **Mine Limit:** Each Saboteur can maintain up to 5 active mines. Planting a 6th causes the oldest to detonate harmlessly.
- Mines can be destroyed by weapons fire if detected (units with vision near a mine reveal it).

**Construction:** ~200 Points. ~10-second build time.

---

### Corsair (Hero)

**Role:** Elite mine-laying fighter. The Saboteur's big brother — combat-capable with powerful hero-level mines.

**Stats:** 1 HP. High speed. High RCS.

**Mechanics:**
- **Bullet Cap System:** 2 active projectiles.
- **Hero Mines:** Can deploy **Sinibombs** as a special ability — these are significantly more powerful than the Saboteur's mines (larger blast radius, higher damage).
- **High-Speed Boost:** Dodge ability is a directional afterburner boost — very fast, but requires cooldown.
- The only hero that can simultaneously fight AND lay traps.

**Vision:** Vision source. Infinite range.

**Construction:** ~200 Points + 1 Life. 20-second build time.

---

### The Devourer (Boss)

**Role:** Super-unit. "BEWARE, I LIVE." The most terrifying Boss on the field.

**The Process:** 1000 Points, 30-second transformation. Loses production.

**Stats:** 150 HP (base). Moderate speed (faster than other Bosses). High inertia.

**Abilities:**
- **Homing Scream:** Fires a devastating area-damage attack that homes in on the nearest enemy cluster. Massive damage, moderate cooldown.
- **Consumption:** Regenerates HP by consuming debris fields and dust clouds it moves through. The battlefield is its food.
- **Joust Mechanic:** If the Devourer rams an enemy at speed, it deals massive collision damage (20+) based on relative velocity and mass.
- **Frontal Deflection:** Projectiles hitting the front quadrant (0°–60°) deflect.

**Construction:** 1000 Points. Requires an existing Forge.

---

## Sub-Faction: The Brood
*Inspired by Phoenix (1980)*

The Brood is a swarm-spawning sub-faction built around exponential growth, egg-laying, and the devastating Firebird transformation. Brood units are avian and organic — nests, eggs, hatchlings, and the mythical firebird itself.

### Roost (Boss Frame)

**Role:** Production hub for The Brood. Builds all Brood units.

**Stats:** 150 HP. Very slow. High inertia.

**Production:**
- Builds Hatchlings, Fledglings, Pods, and Firebirds.
- Target Ratio System. Baleen vacuum.

**Vision:** Vision hub (Life-bearing).

**Construction:** 1000 Points + 1 Life. 30-second build time.

---

### Hatchling (Grunt)

**Role:** Basic swarm unit. Cheap, numerous, erratic movement.

**Stats:** 1 HP. Moderate speed. Formation-capable.

**Mechanics:**
- **Erratic Flapping:** Movement has a slight vertical oscillation (flapping pattern). Visually distinctive.
- **Formation Fire:** Pools fire rate with other Hatchlings.
- Very cheap — designed to be mass-produced.

**Construction:** ~50 Points. ~5-second build time.

---

### Fledgling (Grunt)

**Role:** Egg-layer. Creates spreading threat by producing additional Hatchlings.

**Stats:** 2 HP. Slow. Moderate fire rate.

**Mechanics:**
- **Egg Deployment:** Periodically lays an "egg" at its current position. After a delay (~10 seconds), the egg hatches into a free Hatchling.
- Eggs have 1 HP and can be destroyed before hatching.
- **Spreading Threat:** A cluster of Fledglings behind a formation can continuously reinforce the front line for free.
- **Formation Fire:** Pools fire rate like any grunt.

**Construction:** ~100 Points. ~7-second build time.

---

### Pod (Specialty)

**Role:** Mobile factory. Slow, armored, spawns Hatchlings. Must be protected.

**Stats:** 4 HP. Very slow. No weapons.

**Mechanics:**
- **Spawning:** Continuously spawns Hatchlings at a steady rate (one every ~8 seconds). Free — no Point cost.
- **Defensive:** High HP for a non-hero unit. Designed to absorb fire.
- **Factory Economy:** If protected, a single Pod can fuel an entire formation over time.
- Loses its spawning ability if no friendly Boss Frame exists (needs a "connection" to the production network).

**Construction:** ~200 Points. ~10-second build time.

---

### Firebird (Hero)

**Role:** Elite transformer. The Brood's signature unit — a fighter that can temporarily become invulnerable and deadly.

**Stats:** 1 HP. High speed. High RCS.

**Mechanics:**
- **Bullet Cap System:** 2 active projectiles.
- **Firebird Transformation (Special):** The hero transforms into a blazing firebird for a short duration (~5 seconds):
  - **Invulnerable:** Cannot take damage.
  - **Contact Damage:** Deals continuous damage to any enemy it touches.
  - **After Transformation:** Returns to normal form with a long cooldown before it can transform again.
- In normal form, functions as a standard bullet-cap hero.

**Vision:** Vision source. Infinite range.

**Construction:** ~200 Points + 1 Life. 20-second build time.

---

### The Ancient (Boss)

**Role:** Super-unit. A giant avian terror that constantly reinforces and devastates.

**The Process:** 1000 Points, 30-second transformation. Loses production.

**Stats:** 150 HP (base). Moderate speed.

**Abilities:**
- **Dive-Bomb:** Launches at a target area at high speed, dealing massive collision and area damage on impact.
- **Spawn Hatchlings:** Constantly reinforces the battlefield with free Hatchlings.
- **Fire Storm:** Periodically ignites a large area around itself, dealing continuous damage to all enemies within. Short duration, moderate cooldown.

**Construction:** 1000 Points. Requires an existing Roost.

---

## Sub-Faction: The Veil
*Inspired by Yars' Revenge (1982)*

The Veil is a barrier-focused sub-faction built around eating through defenses, charged devastating attacks, and protective shields. Veil units are angular, glitchy, and alien — beings of energy and razor edges that slice through anything in their path.

### Citadel (Boss Frame)

**Role:** Production hub for The Veil. Builds all Veil units.

**Stats:** 150 HP. Very slow. High inertia.

**Production:**
- Builds Mantises, Orbs, Swirls, and Blades.
- Target Ratio System. Baleen vacuum.

**Vision:** Vision hub (Life-bearing).

**Construction:** 1000 Points + 1 Life. 30-second build time.

---

### Mantis (Grunt)

**Role:** Barrier-eater. Fast, agile unit that chews through shields and obstacles.

**Stats:** 1 HP. Fast. High RCS.

**Mechanics:**
- **Barrier Eating:** Can consume shield obstacles, armor, and barrier-type units on contact, destroying them instantly and gaining a small speed boost.
- **Formation Fire:** Pools fire rate with other Mantises.
- **Anti-Shield Specialist:** Counters defensive formations and obstacle-heavy strategies.

**Construction:** ~50 Points. ~5-second build time.

---

### Orb (Grunt)

**Role:** Energy being. Slow-moving area-of-effect unit.

**Stats:** 2 HP. Slow. No direct fire.

**Mechanics:**
- **Pulse Damage:** Periodically emits an energy pulse that deals damage to all enemy units within a short radius.
- Does not use formation fire — the pulse is its attack.
- **Formation Synergy:** Orbs in formation pulse in sequence, creating a continuous damage aura along the formation perimeter.

**Construction:** ~100 Points. ~7-second build time.

---

### Swirl (Specialty)

**Role:** Charged destroyer. Slow, devastating area-of-effect attack that must be charged up.

**Stats:** 2 HP. Very slow during charge. Moderate otherwise.

**Mechanics:**
- **Charge-Up Attack:** The Swirl requires a charge period (~5 seconds) before unleashing its attack. During charging, it cannot move and glows intensely (telegraphing to the enemy).
- **Destruction Wave:** When released, deals massive damage in a large radius around itself. Destroys barriers, obstacles, and grunts outright. Heavy damage to heroes and specialty units.
- **Vulnerability:** During the charge-up, the Swirl takes double damage. High risk, high reward.

**Construction:** ~200 Points. ~10-second build time.

---

### The Blade (Hero)

**Role:** Elite charger. Fires the devastating Zorlon Cannon — a massive single shot that can obliterate anything in its path.

**Stats:** 1 HP. High speed. High RCS.

**Mechanics:**
- **Bullet Cap System:** 2 active projectiles.
- **Zorlon Cannon (Special):** Charges and fires a massive projectile that deals enormous damage, pierces through multiple units, and destroys barriers on contact. Long cooldown. The blade of The Veil.
- Standard bullet-cap combat between cannon shots.

**Vision:** Vision source. Infinite range.

**Construction:** ~200 Points + 1 Life. 20-second build time.

---

### The Oracle (Boss)

**Role:** Super-unit. A barrier-creating fortress that projects shields and fires homing missiles.

**The Process:** 1000 Points, 30-second transformation. Loses production.

**Stats:** 150 HP (base). Slow. High inertia.

**Abilities:**
- **Barrier Shield:** Projects a regenerating barrier around itself. The barrier absorbs incoming damage and must be destroyed before the Oracle takes direct damage. Mantises can eat through it.
- **Homing Missiles:** Fires tracking missiles at enemies. Moderate damage, persistent threat.
- **Devastating When Breached:** If the barrier is destroyed, the Oracle enters a temporary "enraged" state with increased fire rate and damage.

**Construction:** 1000 Points. Requires an existing Citadel.

---

## Sub-Faction: The Grid
*Inspired by Tempest (1981)*

The Grid is a **territorial** sub-faction built around web projection and lane control. The Grid's Nexus slowly projects an energy web across the battlefield. Grid units inside the web are fast, agile, and deadly. Outside the web, they are slow, vulnerable, and exposed. The Grid player must balance web expansion with combat, choosing between territory and aggression.

### Nexus (Boss Frame)

**Role:** Production hub for The Grid. Builds all Grid units. Projects the Web.

**Stats:** 150 HP. Very slow. Cannot move while projecting web (web projection pauses during movement).

**Production:**
- Builds Spinners, Tankers, Lances, and Claws.
- Target Ratio System. Baleen vacuum.

**The Web:**
- The Nexus projects a **green energy web** outward from itself in all directions over time (similar to creep tumors in StarCraft 2).
- Web grows at a fixed rate. Growth is continuous but slow.
- **Web Speed Bonus:** All Grid units gain a significant speed multiplier when moving along web lines.
- **Web Vulnerability:** Web nodes can be destroyed by enemy weapons fire. Destroying nodes causes the web to retract.
- **Web Expansion:** Building additional Nexuses creates separate web networks that can eventually connect and merge.

**Vision:** Vision hub (Life-bearing). Web provides additional vision along its lines.

**Construction:** 1000 Points + 1 Life. 30-second build time.

---

### Spinner (Grunt)

**Role:** Fast lane unit. Deadly inside the web, sluggish outside it.

**Stats:** 1 HP. Fast (on web) / Slow (off web). Formation-capable.

**Mechanics:**
- **Web Slide:** When on the web, the Spinner moves in tight, fast orbital paths along web lines. It can "flip" onto a web line and slide at high speed.
- **Off-Web Penalty:** When outside the web, the Spinner is slow and its large profile makes it an easy target.
- **Formation Fire:** Pools fire rate with other Spinners. Devastating when a formation slides along the web toward an enemy.

**Construction:** ~50 Points. ~5-second build time.

---

### Tanker (Grunt)

**Role:** Slow detonator. Tough grunt that explodes into projectiles when destroyed.

**Stats:** 3 HP. Slow (on or off web). Formation-capable.

**Mechanics:**
- **Death Burst:** When destroyed, explodes into a ring of projectiles that damage enemies and friendly units alike. Creates a "don't shoot this" dilemma for the opponent.
- **Formation Fire:** Pools fire rate. Slow individual rate, but the death burst compensates.
- **Web Slide:** Gains speed bonus on web like all Grid units.

**Construction:** ~100 Points. ~7-second build time.

---

### Lance (Specialty)

**Role:** Lane control. Deploys indestructible spike-projectiles that control approach vectors.

**Stats:** 2 HP. Moderate speed. No direct weapons.

**Mechanics:**
- **Spike Deployment:** Fires indestructible spike-projectiles that embed themselves in the battlefield. Spikes are stationary, block movement, and persist until the Grid player who placed them is eliminated.
- Spikes can only be placed on or adjacent to web lines.
- **Lane Control:** Spikes create physical barriers that force enemies into chokepoints and predictable approach vectors.
- **Spike Limit:** Each Lance can maintain up to 8 active spikes.

**Construction:** ~200 Points. ~10-second build time.

---

### The Claw (Hero)

**Role:** Elite zapper. The Tempest claw, brought to the fleet battlefield.

**Stats:** 1 HP. High speed (on web). Moderate speed (off web). High RCS.

**Mechanics:**
- **Bullet Cap System:** 2 active projectiles.
- **Superzapper (Special):** Instantly deals heavy damage to ALL enemy units within a large radius around The Claw. Single use per activation — must dock at a Boss Frame to recharge.
- The Claw is most dangerous when deep in its own web, where it can reposition rapidly and maximize the Superzapper's coverage.

**Vision:** Vision source. Infinite range.

**Construction:** ~200 Points + 1 Life. 20-second build time.

---

### The Eye (Boss)

**Role:** Super-unit. A central fortress that fires in all directions and dominates its web territory.

**The Process:** 1000 Points, 30-second transformation. Loses production. Web stops growing but does not retract.

**Stats:** 150 HP (base). Cannot move (stationary).

**Abilities:**
- **Radial Fire:** Fires in all directions continuously. Creates a death zone around itself.
- **Spawn Spinners:** Periodically spawns free Spinners that immediately enter the web.
- **Pulsing Energy Field:** Projects a damaging energy field that extends along web lines, damaging all enemies on or near the web.
- **Stationary Fortress:** The Eye cannot move. It anchors the web and defends it absolutely. Choose its placement carefully.

**Construction:** 1000 Points. Requires an existing Nexus.

---

## Self-Destruct System (Universal)

All units can self-destruct. The explosion scales with the unit's Max HP.

**Formula:**
- `Explosion_Damage = Max_HP × 1.5` (falls off linearly toward the edge)
- `Explosion_Radius = 50px + (Max_HP × 0.5)`

**Conservation of Mass:** Self-destructing units produce Debris and eject Lives normally. Self-destruct does **not** deny salvage — it creates a "Gold Rush" scenario.

**Captured Unit Lockout:** Once a capture unit's tether connects to a unit, self-destruct is immediately cancelled (if in progress) and cannot be initiated. The unit must be destroyed by other means before the tether attaches.

**Execution:**
1. Player presses Delete. UI prompts "Confirm Self-Destruct?"
2. Second press begins a 3-second countdown. Any other button or click cancels.
3. Pressing S (Stop) cancels.
4. During countdown: unit turns solid white/red, engine pitch screams upward.
5. On detonation: screen flash, shockwave ring, background grid ripples.

**Boss Self-Destruct:** A Boss with 150 HP self-destructs in a massive explosion covering ~25% of the screen. Creates a massive debris field and ejects the stored Life. The ultimate "go out with a bang."

---

## Quick Reference: Full Unit Roster

### Mercenaries

| Unit | HP | Cost | Role | Key Mechanic |
|:---|:---|:---|:---|:---|
| **Invader** | 1 | ~75 pts | Cheap infantry | "Steps" with intangibility frames |
| **Mystery Ship** | 2 | ~200 pts | Support buffer | Speed + fire rate aura |
| **UFO** | 2 | ~150 pts | Mid-range fighter | Random Small UFO variant |
| **Centipede** | 3/seg | ~300 pts | Heavy sectional | Drops shields, square-wave movement |

### The Hive (Galaga)

| Unit | HP | Cost | Role | Key Mechanic |
|:---|:---|:---|:---|:---|
| **Hive Ship** | 150 | 1000 + 1 Life | Boss Frame | Production, Baleen vacuum |
| **Drone** | 1 | ~50 pts | Grunt | Swooping movement, formation fire |
| **Diver** | 2 | ~100 pts | Grunt | Looping dive attacks |
| **Abductor** | 2 | ~200 pts | Specialty | Tractor beam capture |
| **Fighter** | 1 | ~200 + 1 Life | Hero | Bullet cap (2) |
| **Twin Fighter** | 2 | ~200 + 2 Lives | Hero (upgraded) | Bullet cap (4), auto-fuse from rescue |
| **The Matriarch** | 150+ | 1000 pts | Boss | Sweeping beam, spawns Drones |

### The Frontier (Defender/Stargate)

| Unit | HP | Cost | Role | Key Mechanic |
|:---|:---|:---|:---|:---|
| **Outpost** | 150 | 1000 + 1 Life | Boss Frame | Production, Baleen vacuum |
| **Lancer** | 1 | ~50 pts | Grunt | Rescue (picks up Lives) |
| **Mutant** | 1 | ~100 pts | Grunt | Pursuit AI, erratic movement |
| **Enforcer** | 2 | ~200 pts | Specialty | Anti-turtle speed boost |
| **Vanguard** | 1 | ~200 + 1 Life | Hero | Smart Bomb (screen-clear) |
| **The Fortress** | 150+ | 1000 pts | Boss | Flak wall, spawns Lancers |

### The Void (Sinistar)

| Unit | HP | Cost | Role | Key Mechanic |
|:---|:---|:---|:---|:---|
| **Forge** | 150 | 1000 + 1 Life | Boss Frame | Production, Baleen vacuum |
| **Harvester** | 1 | ~50 pts | Grunt | Fast mining/towing |
| **Sentinel** | 2 | ~100 pts | Grunt | Escort fighter |
| **Saboteur** | 2 | ~200 pts | Specialty | Mine layer (Sinibombs) |
| **Corsair** | 1 | ~200 + 1 Life | Hero | Hero mines, bullet cap (2) |
| **The Devourer** | 150+ | 1000 pts | Boss | Homing scream, consumes debris, joust |

### The Brood (Phoenix)

| Unit | HP | Cost | Role | Key Mechanic |
|:---|:---|:---|:---|:---|
| **Roost** | 150 | 1000 + 1 Life | Boss Frame | Production, Baleen vacuum |
| **Hatchling** | 1 | ~50 pts | Grunt | Cheap swarm, erratic flapping |
| **Fledgling** | 2 | ~100 pts | Grunt | Lays eggs that hatch into Hatchlings |
| **Pod** | 4 | ~200 pts | Specialty | Mobile factory, spawns free Hatchlings |
| **Firebird** | 1 | ~200 + 1 Life | Hero | Transformation: invulnerable + contact damage |
| **The Ancient** | 150+ | 1000 pts | Boss | Dive-bomb, spawns Hatchlings, fire storm |

### The Veil (Yars' Revenge)

| Unit | HP | Cost | Role | Key Mechanic |
|:---|:---|:---|:---|:---|
| **Citadel** | 150 | 1000 + 1 Life | Boss Frame | Production, Baleen vacuum |
| **Mantis** | 1 | ~50 pts | Grunt | Barrier-eater |
| **Orb** | 2 | ~100 pts | Grunt | Pulse damage aura |
| **Swirl** | 2 | ~200 pts | Specialty | Charged AoE destruction wave |
| **The Blade** | 1 | ~200 + 1 Life | Hero | Zorlon Cannon (piercing mega-shot) |
| **The Oracle** | 150+ | 1000 pts | Boss | Barrier shield, homing missiles |

### The Grid (Tempest)

| Unit | HP | Cost | Role | Key Mechanic |
|:---|:---|:---|:---|:---|
| **Nexus** | 150 | 1000 + 1 Life | Boss Frame | Production, web projection |
| **Spinner** | 1 | ~50 pts | Grunt | Fast on web, slow off web |
| **Tanker** | 3 | ~100 pts | Grunt | Death burst (explodes into projectiles) |
| **Lance** | 2 | ~200 pts | Specialty | Deploys indestructible spike barriers |
| **The Claw** | 1 | ~200 + 1 Life | Hero | Superzapper (AoE nuke), bullet cap (2) |
| **The Eye** | 150+ | 1000 pts | Boss | Stationary fortress, radial fire, web energy field |