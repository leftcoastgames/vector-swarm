# VECTOR SWARM — Economy & Resources

---

## Resource Types

### Points (Universal Currency)
- The raw capital of the universe. Used to build all units, Boss Frames, and Boss upgrades.
- Harvested from asteroids, debris, and dust clouds.
- Stored globally in the player's treasury (no localized storage at Boss Frames).
- Represented by an arcade-style number on the top left of the screen — POINTS: 2000

### Lives (Finite Pilots)
- Physical objects representing human consciousness (see *01 - Narrative Bible*).
- Appear as spinning Medals when ejected from destroyed ships.
- Required to build Heroes (1+ Lives) and Boss Frames (1 Life).
- **Finite per match.** No way to manufacture new Lives — only capture or recover existing ones.
- Represented by an arcade-style visual on the top right of the display, showing as many medals as the player has lives (they are grey when unused, turn white when in use, and disappear from the UI when their unit is destroyed).

---

## Conservation of Mass

The battlefield is a closed economy. Nothing disappears — it transforms.

### The Three Stages of Matter

| Stage | State | Harvestable By | Harvest Speed |
|:---|:---|:---|:---|
| **Stage 1: Asteroid** | Solid rock | Any unit (destroy) — partial value. Capture units (tow) — full value. | 100% (capture) / ~60% (destroy) |
| **Stage 2: Debris Chunks** | Large fragments (from shattered asteroid) | Any unit (destroy) — further reduced. Boss Frame (Baleen) — full remaining value. | ~40% (destroy) / ~75% (Baleen) |
| **Stage 3: Dust Cloud** | Fine particulate cloud | Boss Frame (Baleen) — full remaining value. | ~50% |

- Each transformation stage degrades the value when destroyed by weapons, **but the total points on the map always remains constant.**
- Asteroids are the fastest to collect (via capture), dust clouds the slowest.

---

## Universal Economy Mechanics

### Destroying Asteroids (All Units)
Every unit in the game can contribute to the economy by firing on asteroids:
- Destroying an asteroid grants a **portion of its Point value immediately** to the player.
- The remainder becomes debris chunks → dust clouds that must be collected by other means.
- This means even combat-focused units contribute to the economy during downtime.

### Boss Frame Baleen Vacuum
All Boss Frames have an omnidirectional **Baleen intake field** that passively collects:
- **Dust Clouds (Stage 3):** Automatically vacuumed when the Boss Frame moves through them. Full remaining point value collected.
- **Debris Chunks (Stage 2):** Collected on contact. Boss Frame takes minor collision damage from large debris.

**Ram & Scoop:** Fly the Boss Frame into a Large Asteroid, shattering it (taking minor damage), then vacuum the resulting debris and dust. An emergency mining technique.

### Capture Harvesting (Efficient)
Units with tractor beam / capture capability (e.g., The Hive's **Abductor**) can tow asteroids directly to a Boss Frame:
- **Full Point Value:** The asteroid is collected at 100% efficiency — no debris stage, no lost value.
- **Long-Range Efficiency:** Especially valuable for distant asteroid fields where the slow-moving Boss Frame can't easily reach.
- **Vulnerability:** Towing units are slow and fragile — prime raid targets.

---

## Asteroid Mechanics

Asteroids function as Resource Nodes that can be harvested slowly (capture) or processed violently (destruction).

**Scene:** `Asteroid.tscn` — `RigidBody2D` on the Universal Collision Layer.

| Property | Description |
|:---|:---|
| `Size` | Large, Medium, Small |
| `ResourceValue` | How many Points it is worth |
| `Durability` | How many hits to destroy |

### Destruction Logic
- On destruction: spawns debris chunks (Stage 2) based on size.
  - Large → 2 Medium shards
  - Medium → 3 Small shards
- Any value "left over" (i.e. not in a debris chunk) is converted into a local dust cloud.
- Visual: explosion particles, screen shake proportional to size.

### Auto-Targeting & Attack Orders

**Single Click (Target Lock):**
- Player clicks a Large Asteroid. Selected units attack.
- When it breaks into Medium Shards, attackers automatically retarget to child shards (inherited "Targeted" status).
- Chain continues until the field is dust.

**Click & Drag (Area Denial / Mass Deletion):**
- Player drags a box over a dense asteroid field.
- Command: `Attack Area(Rect)`.
- Units move towards target center of mass. Same logic as normal multi-targeting, they attack the nearest and advance to the next nearest when it is destroyed.
- Child debris inside the rectangle is immediately targeted.

---

## Boss Frame Production System

### Construction Costs

| Category | Cost | Build Time | Requires Life? |
|:---|:---|:---|:---|
| **Grunt** | ~50–100 pts | 5–7 sec | No |
| **Specialty** | ~200 pts | 10 sec | No |
| **Hero** | ~200 pts + 1–2 Lives | 20 sec | **Yes** |
| **Mercenary** | ~75–300 pts (premium) | 2–8 sec (fast) | No |
| **Boss Frame** | 1000 pts + 1 Life | 30 sec | **Yes** |
| **Boss Upgrade** | 1000 pts | 30 sec | No (requires existing Frame) |

### Frame-Specific Production
Each Boss Frame can only produce units from its own sub-faction roster. See *02 - Unit Compendium* for each frame's unit list.

**Example:** A Hive Ship produces Drones, Divers, Abductors, Fighters, and Twin Fighters. It cannot produce Frontier or Void units. To access those, the player must build an Outpost or Forge.

### Target Ratio System (Fleet Composition Doctrine)
The player sets a ratio (e.g., 3 Drones : 1 Diver) and the Boss Frame produces that loop indefinitely until the ratio is changed, pausing when low on points and skipping options that require lives if none are available. Prevents constant micro-management of build queues.

### Quick Build Hotkeys
Each Boss Frame maps its units to the same hotkey layout:
- **Z** — Grunt 1 (cheapest)
- **X** — Grunt 2 (if available)
- **C** — Specialty Unit
- **V** — Hero Unit
- **B** — Build New Boss Frame (opens frame selection menu)

### Mercenary Deployment
Mercenaries are purchased from a separate tab/wheel available at any time:
- Select the mercenary type.
- Unit arrives via **wormhole** near the player's nearest Boss Frame.
- **Premium pricing** compensates for instant deployment and universal availability.
- No production queue — mercenaries arrive almost immediately.

---

## Boss Frame Selection (Match Start)

### Multiplayer
Each player selects their **starting Boss Frame** during the lobby/match setup phase. This is their only frame at the start of the game. Additional frames can be built in-game for 1000 Points + 1 Life.

### Campaign
The player is assigned a starting Boss Frame by the mission designer. Certain missions may provide multiple starting frames or restrict frame selection.

### Strategic Implications
- Your starting frame determines your early-game economy and military options.
- Building a second frame is a major investment (1000 pts + 1 Life) but opens up new strategic possibilities.
- A player who spends aggressively on frames has more options but fewer units. A player who invests in their starting frame's units has a stronger immediate presence but less flexibility.
- **Mixing sub-factions** is the core of mid-to-late game strategy. A Hive + Void combo gives you Abductors for capture AND Saboteurs for minefields. A Grid + Brood combo gives you territorial web control AND exponential swarm growth.