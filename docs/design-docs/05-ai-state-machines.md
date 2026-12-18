# VECTOR SWARM — AI State Machines

*All units use a Finite State Machine (FSM) pattern. The base architecture consists of `AIStatthe desktop.gd` (handles switching) and `AIState.gd` (base class), with specific state scripts inheriting from the base.*

---

## Grunt FSM (Universal)

All grunts share a common FSM pattern regardless of sub-faction. Sub-faction differences are expressed through **movement style** and **special behaviors**, not different state machines.

```
IDLE → FORMATION → COMBAT → REPOSITIONING → IDLE
```

| State | Entry Condition | Behavior | Exit Condition |
|:---|:---|:---|:---|
| **IDLE** | No orders, no threats | Orbit parent Boss Frame in default formation. Fire at enemies if on formation surface. | Order received or enemy enters range |
| **FORMATION** | Move order with 6+ units | Follow Formation Manager slot. Maintain density. Fire if on surface. | Arrived at destination or enemy engaged |
| **COMBAT** | Attack order or enemy in range | Hold position in formation. Fire on cooldown (pooled with formation). Check `can_fire_safely()` before shooting. | Enemy destroyed or order cancelled |
| **REPOSITIONING** | `can_fire_safely()` returns false | Apply lateral thrust (RCS) to slide left/right until line of sight is clear. | Clear LOS achieved → return to COMBAT |

### Sub-Faction Movement Variations

| Sub-Faction | Grunt | Movement Style |
|:---|:---|:---|
| **The Hive** | Drone | Swooping arcs (Galaga-style) when given move orders |
| **The Hive** | Diver | Peels off for looping dive attacks, returns to formation |
| **The Frontier** | Lancer | Smooth horizontal movement (fast lateral, slow vertical) |
| **The Frontier** | Mutant | Does NOT use formation AI. Independent pursuit behavior. Erratic zigzag. |
| **The Void** | Harvester | Fast, direct movement to asteroids. Slow when towing. |
| **The Void** | Sentinel | Standard formation with escort positioning (between harvesters and threats) |
| **The Brood** | Hatchling | Slight vertical oscillation (flapping). Cheap, simple. |
| **The Brood** | Fledgling | Periodically stops to lay eggs. Otherwise standard formation. |
| **The Veil** | Mantis | Fast, darting. Consumes barriers on contact. |
| **The Veil** | Orb | Does NOT use formation fire. Pulse damage in radius instead. |
| **The Grid** | Spinner | Fast on web lines (orbital paths). Slow off web. |
| **The Grid** | Tanker | Standard movement. Explodes into projectile ring on death. |

### Formation Manager

An invisible node attached to each Boss Frame that manages the formation grid.

1. **Grid Generation:** Generates a list of `Vector2` target positions relative to the Boss Frame, shaped by the Formation Density setting.
2. **Front Orientation:** The "front" of the formation is oriented towards the center of mass of local enemy units. This orientation is used by many units that want to join the formation in specific locations.
3. **Slot Assignment:** Each Grunt finds the nearest unoccupied slot and sets it as `move_target`.

**NOTE:** Grunts can also spontaneously create formations without a Boss Frame present, if they are moved by the player as a group. In this case they create a grid around their center of mass. In addition, Grunts that are Idle and *not* on hold position and *not* in a formation will automatically join nearby formations.

### Flocking
When the player gives a move order to a formation, the formation manager moves its center of mass to the move location, and every unit within the formation moves according to a boid algorithm. Once at the location, the formation "adjusts" itself back into the "standoff grid".
- **Separation:** Repel from nearby neighbors.
- **Alignment:** Match velocity of neighbors.
- **Cohesion:** Move to center of mass.

---

## Hero FSM (Universal)

All heroes share a common Shooter-style AI with active strafing and dodging. They do **not** use Formation states.

```
IDLE → APPROACHING → MAINTAINING_STANDOFF → FIRING → DODGING → EMPTY_MAG → APPROACHING
```

| State | Entry Condition | Behavior | Exit Condition |
|:---|:---|:---|:---|
| **IDLE** | No target | Orbit near Boss Frame or patrol area. | Target assigned |
| **APPROACHING** | Target assigned, distance > engagement range | Thrust toward target. Do not fire. | Distance ≤ engagement range slider value |
| **MAINTAINING_STANDOFF** | At engagement range | Match target's velocity. Track target. Attempt to maintain slider distance. | Ready to fire → FIRING. Incoming projectile → DODGING. Target lost → IDLE |
| **FIRING** | `can_fire_safely()` = true, bullets active < cap | Fire projectile toward target. Apply recoil impulse to parent body. | Bullets active = cap → EMPTY_MAG |
| **DODGING** | Incoming projectile detected | Calculate perpendicular dodge vector or path to nearby shield, then move rapidly with RCS. | Safe → return to MAINTAINING_STANDOFF |
| **EMPTY_MAG** | Bullet cap reached | Switch priority to **Aggressive Dodging**. Cannot fire. Maintain slight distance increase (safety protocol) or get behind nearby cover. | Bullet hits target or exits screen → FIRING |

### Engagement Range Slider Integration

The Hero AI references the player-set slider value to determine standoff distance:
- **100% (Kiter):** Maximum distance. Maximum dodge time. Lowest DPS.
- **50% (Dogfighter):** Mid-range. Balanced.
- **10–20% (Assassin):** Close range. Minimal dodge window. Maximum DPS.

### Hero Special Abilities

Each hero has a special ability that triggers from a sub-state within the FSM:

| Hero | Sub-Faction | Special Ability | Trigger |
|:---|:---|:---|:---|
| **Fighter/Twin Fighter** | The Hive | N/A (pure bullet cap) | — |
| **Vanguard** | The Frontier | Smart Bomb (AoE nuke) | Player activation or Emergency Defense |
| **Corsair** | The Void | Deploy Sinibomb (hero mine) | Player activation or area denial logic |
| **Firebird** | The Brood | Firebird Transformation (invulnerable + contact damage) | Player activation or low-HP desperation |
| **The Blade** | The Veil | Zorlon Cannon (piercing mega-shot) | Charged and ready + high-value target |
| **The Claw** | The Grid | Superzapper (AoE damage pulse) | Multiple enemies in radius + ability charged |

### Strategic AI Roles (Player-Assignable)

| Role | Slider Setting | Behavior |
|:---|:---|:---|
| **Goalie** | 20% | Sits near Boss Frame. Deletes anything that gets close. High DPS bodyguard. |
| **Pest** | 90% | Harasses enemy Boss Frame from max range. Forces defensive spending. Low risk. |
| **Executioner** | 10% (manual) | Player drops slider, orders attack on low-HP target. Swoops in for kill. |

---

## Specialty Unit FSMs

Specialty units have unique FSMs tailored to their mechanics:

### Abductor (The Hive — Capture Unit)
```
IDLE → MINING → CAPTURING → TOWING → RETURNING → IDLE
```
- **CAPTURING:** Launches tractor beam at enemy unit or asteroid.
- **TOWING:** Drags captured target back to Boss Frame. Slow, vulnerable.
- **RETURNING:** If towing a Life (Medal), prioritizes return to nearest Boss Frame.
- Auto-capture priority: Ejected Lives > Enemy Heroes > Enemy Specialty > Asteroids > Enemy Grunts.

### Saboteur (The Void — Mine Layer)
```
IDLE → MOVING_TO_POSITION → PLACING_MINE → IDLE
```
- Maintains up to 5 active mines.
- Mine placement AI targets: chokepoints, approach vectors to Boss Frame, asteroid cluster perimeters.
- Mines are invisible to enemies until a unit enters trigger radius.

### Pod (The Brood — Mobile Factory)
```
IDLE → MOVING → SPAWNING → IDLE
```
- Continuous spawning loop (1 Hatchling every ~8 seconds).
- Follows formations at the rear (protected position).
- Loses spawning ability if no friendly Boss Frame exists.

### Lance (The Grid — Spike Layer)
```
IDLE → MOVING_TO_POSITION → PLACING_SPIKE → IDLE
```
- Spikes can only be placed on or adjacent to web lines.
- Maintains up to 8 active spikes.
- Creates chokepoints and lane control.

---

## Boss Frame FSM (Universal)

All Boss Frames share this FSM. They are primarily player-controlled but have auto-production logic.

```
IDLE → MOVING → PRODUCING → BOSS_TRANSFORMATION → (BOSS)
```

| State | Entry Condition | Behavior | Exit Condition |
|:---|:---|:---|:---|
| **IDLE** | No move order | Stationary. Produce units per Target Ratio. Vacuum debris (Baleen). | Move order received |
| **MOVING** | Move order | Slowly accelerate toward target. Very high inertia. Very slow turn rate. | Arrive at destination → IDLE |
| **PRODUCING** | Queue active | Build units per Target Ratio. Pause if low on Points. Skip Life-requiring units if none available. | Queue complete or order received |
| **BOSS_TRANSFORMATION** | Boss Protocol activated | 30-second stationary phase. Cannot move, produce, or defend. | 30 seconds elapsed → becomes Boss |

### Sub-Faction Boss Frame Special Behaviors

| Boss Frame | Special Behavior During IDLE/PRODUCING |
|:---|:---|
| **Hive Ship** | Standard production. No special idle behavior. |
| **Outpost** | Standard production. No special idle behavior. |
| **Forge** | Standard production. Harvesters auto-deploy to nearest asteroid. |
| **Roost** | Standard production. Fledglings auto-lay eggs near the Roost. |
| **Citadel** | Standard production. The Oracle's barrier begins pre-charging. |
| **Nexus** | **Projects web** during IDLE. Web pauses during MOVING. Web growth is the Nexus's primary passive ability. |

---

## Boss FSM (Universal)

All Bosses share a simplified combat FSM after transformation.

```
IDLE → COMBAT → SPECIAL_ABILITY → COMBAT
```

| State | Entry Condition | Behavior | Exit Condition |
|:---|:---|:---|:---|
| **IDLE** | No threats | Slow drift or stationary (The Eye). Spawn free grunts periodically. | Enemy detected |
| **COMBAT** | Enemy in range | Use primary attack. Spawn units. Advance toward objective. | Special ability ready |
| **SPECIAL_ABILITY** | Cooldown complete | Execute unique Boss ability. | Ability complete → COMBAT |

### Boss Special Abilities

| Boss | Primary Attack | Special Ability | Spawns |
|:---|:---|:---|:---|
| **The Matriarch** | Sweeping beam (wide arc) | Frontal deflection shield | Drones |
| **The Fortress** | Point-defense flak wall | Heavy armor mode (reduced damage) | Lancers |
| **The Devourer** | Homing scream (AoE) | Joust ram (massive collision damage) + consumes debris to heal | — |
| **The Ancient** | Fire storm (AoE) | Dive-bomb (high-speed collision) | Hatchlings |
| **The Oracle** | Homing missiles | Barrier shield (regenerating) + enraged mode when breached | — |
| **The Eye** | Radial fire (all directions) | Energy field pulse along web lines | Spinners |

---

## Safe Firing Algorithm (Universal)

All ranged units run this check before firing. Uses `PhysicsDirectSpaceState2D` with a **Shapecast** (thick rectangle) rather than a thin RayCast to prevent wing-clipping.

```
FUNCTION can_fire_safely(target_global_pos):
    1. Define "Safe Shot" shape (RectangleShape2D, 10×10 px)
    2. Configure PhysicsShapeQueryParameters2D
       - shape = safe shot shape
       - collision_mask = Universal Layer
       - transform = positioned midpoint between self and target
    3. Execute intersect_shape() query
    4. FOR EACH result:
       - If collider is friendly → RETURN FALSE (hold fire)
       - If collider is enemy → RETURN TRUE (clear shot at enemy)
    5. No hits → RETURN TRUE (coast is clear)
```

### The "Jostle" Effect
When `can_fire_safely()` returns false, the unit enters REPOSITIONING:
- Applies lateral thrust (RCS) to slide left or right until LOS is clear.
- Dense formations produce constant jostling as interior units try to find firing angles.
- Loose formations allow easy clear LOS — stable and calm.

---

## Target Priority System

When multiple targets are available, units evaluate:

1. **Threat Level:** Units actively attacking this unit or nearby friendlies get highest priority.
2. **Distance:** Closer targets preferred (shorter bullet travel = higher effective DPS).
3. **Value:** High-value targets (Boss Frames, Heroes, Bosses) prioritized over Grunts when multiple threats are equal.
4. **Player Override:** Directed Attack and Focused Attack orders override all AI priorities.

### Attack Area (Box Select) Logic
- All units in player's "attack box" are added to attack list.
- Unit "attack moves" towards center of mass of attack list units.
- Unit stops moving at engagement range when it is in range of anything on its attack list.
- Unit proceeds and repeats until all units on attack list (including child units such as asteroid debris) are destroyed.