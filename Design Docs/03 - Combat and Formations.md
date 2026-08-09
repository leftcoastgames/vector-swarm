# VECTOR SWARM — Combat & Formations

---

## Scalar Control System

The player doesn't manually choose stances or formations. The game decides behavior based on **how many units are in the selection**. This keeps gameplay fluid and arcade-like.

| Selection Size | Movement | Attack | Strategic Role |
|:---|:---|:---|:---|
| **1 Unit** (Single) | Direct Control. Straight line to cursor. | Fires forward. No auto-swooping. | Precision unit. Dodging bullets, sniping specialty units. High skill ceiling. |
| **2–5 Units** (Flight) | Rigid Formation. Tight cluster (small grid). Straight lines. | Bombing Run. Group swoops in, fires salvo/capture beam, exits. | Tactical Squadron. Escort build for delivering specialty units safely. |
| **6+ Units** (Squadron) | Swooping Movement. Dramatic sweeping arc (classic Galaga entrance). | Fly-By & Form-Up. Swoop past target, firing, then auto-assemble into Space Invaders Formation at destination. | "Wall of Death." Mobile fortress. Projects massive firepower via automated dive-bombing. |

---

## The Order System

| Order | Input (PC) | Behavior |
|:---|:---|:---|
| **Standard Move** | Right Click (Ground) | Move to point. Shoot while moving, but don't stop. |
| **Attack Move** | E + Left Click (Ground) | Move to point. Stop to engage enemies within Engagement Range. |
| **Directed Attack** | E + Left Click + Drag (Box) | Units issue a Directed Attack (Swoop/Dive) against enemies inside the box. Used to bypass fodder and target backline Carriers or Artillery. |
| **Focused Attack** | Right Click (Enemy Unit) | Units swoop in, focus fire on specific target. Once it dies, auto-engage nearest threats. Used for sniping high-value targets. |
| **Fast Travel** | Q + Left Click | High-velocity drift physics. Vulnerable during Flip & Burn. Used for crossing the map. |

**Targeting Edges:** When initiating a dive bomb, AI prioritizes the "edges" of an enemy formation. This prevents ships from flying through the central kill zone and naturally produces flanking behavior.

**Center of Gravity:** When engaging enemy formations, they orient around the enemy's **Center of Mass**. This ensures the "Wall of Ships" aligns parallel to the enemy wall, maximizing participation.

---

## IFF Checks

Because every projectile in the game is physical and friendly fire is "on", ships in formations perform a simple IFF check before firing.

- **IFF Check:** When a unit in a formation would shoot at another unit, it first draws a thick line between itself and its target.  If it sees that this line overlaps a friendly, it waits one second, and then tries again with a different target in range.
- **Strategic Implication:** This means that wide formations have more "surface area" and therefore more units shooting.  This also means that loose formations will have a higher likelihood of "internal" units being able to find a valid target.

---

## Formation Density

Controlled via the **Dispersion Knob** (Arcade) or **Ctrl + Mouse Wheel** (PC). A real-time adjustment to how tightly the AI packs the formation grid.

### Dense (Maximum Surface Area)
- **Pro:** Maximizes ships in range of the enemy. Highest DPS.
- **Con:** **Collision Risk.** If the formation turns or is hit by a shockwave, ships may crash into each other. Friendly fire risk increases.
- **Visual:** Ships are almost touching. Formation becomes a solid colored mass.

### Loose (Maximum Safety)
- **Pro:** Zero collision risk. Ships can turn and dodge freely.
- **Con:** Reduced DPS. Fewer ships will be in range of the enemy; many are "wasted" in back ranks.
- **Visual:** Large gaps between ships.

### The Fresh Orders Rule
Units get their dispersion setting individually, when the player changes the slider it applies to all currently-selected units.  If a formation is made of units with their dispersion set to different values, the most recently-adjusted setting is used for the entire formation.

---

## Formation Occlusion ("The Shield Wall")

Individual small ships are transparent to vision. When they snap into a **Formation**, the formation generates an internal "Occlusion Hull."

- **Loose Formation (gaps > ship size):** Vision passes through. "Chain link fence."
- **Dense Formation (gaps < ship size):** Vision is **blocked**. "Brick wall." The formation becomes a solid colored mass on the enemy's screen.

### The "Blind Yourself" Trade-off

Because vision is drawn from life-carrying units, a dense wall in front of your Boss Frames can blind *you* as well as your enemy.  Players will have to use their other life-carrying units, such as Heroes, to ensure that they have adequate vision around any dense walls that they create.

### Strategic Applications

| Application | Method |
|:---|:---|
| **The Mystery Box** | Dense wall hides a Boss transformation from the enemy. They see only Grunts. |
| **The Hidden Numbers** | The enemy can see the units on the near-side of the dense wall, but not the units inside the formation, making it difficult to estimate their opponent's fleet size. |
| **The Artificial Asteroid** | Dense wall in open space creates a Line of Sight break, hiding specialty units mining behind it. |

### Technical Implementation
The Formation Manager calculates a **Convex Hull** connecting outermost units. `Density = (Unit_Area × Unit_Count) / Hull_Area`. If `Density > 0.7`, the Convex Hull activates as a Vision Occluder. Very cheap to compute — update only when the formation shape changes.

---

## Pilot-Centric Vision

Vision is not generated by hulls or cameras — it is generated by **Lives**. Only units carrying a Life (a Pilot) provide vision.  The vision is represented by a UI element - a white line is drawn in the game world at the "edge" of a player's vision, with the "unseen" side in greyscale.

## There is No Stealth in Space

Vision carries infinitely in all directions until it hits an obstacle.

| Source | Vision Radius | Role |
|:---|:---|:---|
| **Boss Frame** (requires 1 Life) | Infinite | Base of Operations. The Anchor. |
| **Hero** (any) | Infinite | Field Commander. Escorts swarms, scouts. |
| **Boss** | Infinite | Flagship. Leads major assaults. |
| **Grunt / Specialty** | **ZERO** | Blind workers. Require supervision. |

### The "Blind & Lost" State

If a unit leaves the vision radius of any Pilot:
- Its sprite vanishes as it crosses the threshold.
- No health bar visible. No surrounding enemy information.
- Player cannot see if it's under attack.
- Dead units are only discovered when the Unit Count in the UI drops.

### Blind Commands

- Players can issue orders to units they can't see, but suspect are in a certain location (such as a dense nebula or behind a group of asteroids).
- **Ghost Selection:** Dragging a box over dark space selects whatever is there whether the player sees it or not.  The player can issue orders and any units that they have selected will carry them out as usual, but the player won't be able to see them until they move a life-bearing unit into a position that can.

---

## The Raid Cycle

Formations of units **automatically micro themselves**, allowing the player to focus their efforts on flying their most important units.

### 1. The Attack

When a formation is sent to attack a unit or another formation, it automatically calcuates swooping attacks for its approach.  This attack lets the formation dump a ton of ammunition on the enemy in a short amount of time.

### 2. The Standoff

After swooping in, the units in a formation automatically form up into a "space invaders"-like grid formation.  From here, the units continue to fire as their cooldowns come off and they find valid targets.  An "active" formation (one that currently has members shooting at an enemy) will automatically strafe, spread out, and surround its opponent, attempting to maximize its surface area and combat effectiveness.

### 3. Raiding

Certain specialty units (Abductors) and Grunts with non-shooting roles (Divers, Enforcers) form up on the edge of a formation and coordinate raids.

When an Abductor's tractor beam is off cooldown, it will automatically form a "flight" with up to 5 other units in the formation and perform a dive bomb attack. This attack ends with the Abductor tractor beaming an enemy unit (it will prioritize Heroes, then Specialty units, then Grunts) and flying to the back of the formation. Once safe and with a captured enemy ship, the Abductor automatically breaks formation and flies to the nearest Boss Frame to convert it to an ally.

When a Diver or Enforcer's dive attack is off cooldown, it will automatically form a "flight" with up to 5 other dive-capable units in the formation and perform a dive bomb attack (it will wait for everyone in the group to be ready). The divers will form a "flying V" and fly towards the nearest enemies, hoping to score multiple ramming or point-blank attacks in succession. Once finished, they will return to their formation to await their cooldown recharge.
