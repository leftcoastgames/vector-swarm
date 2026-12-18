# VECTOR SWARM — Physics & Movement

*Movement is "convincingly physics-like" — achieved through `CharacterBody2D` nodes with custom steering behaviors, not `RigidBody2D` simulation. This gives full authorial control over movement feel while keeping the door open for multiplayer sync. The visual result is indistinguishable from real physics; the engineering reality is deterministic and predictable.*

> **Development Note (see `15 - Development Roadmap`):** The original design used `RigidBody2D` with `apply_central_force()`. This has been pivoted to kinematic + steering for V1. The `RigidBody2D` approach may be revisited for a "Physics Mode" toggle in post-launch if the audience wants it.

---

## The Steering System

Every unit tracks a `velocity: Vector2` and updates it each frame using **Reynolds Steering Behaviors**. Movement is resolved via `move_and_slide()` on `CharacterBody2D`.

| Behavior | Function | Characteristics |
|:---|:---|:---|
| **Seek** | Steers toward a target position | Calculates desired velocity, subtracts current velocity to get steering force. Creates smooth arcing approaches. |
| **Arrive** | Like Seek, but decelerates near target | Reduces speed as distance decreases. Creates "coming to rest" behavior. Used for formation slot positioning. |
| **Flee** | Steers away from a threat | Inverse of Seek. Used for obstacle avoidance and retreat. |
| **Separation** | Repels from nearby neighbors | Prevents stacking. Creates the "swarm" spacing effect. |
| **Wander** | Random gentle steering drift | Adds organic feel to idle units. Small random force added each frame. |

**Implementation:** Each frame, the unit sums weighted steering forces into a `desired_velocity`, then applies `velocity = velocity.move_toward(desired_velocity, max_force * delta)`. Position updates via `move_and_slide()`.

### Simulated Momentum & Drift
Instead of real physics momentum, units track velocity and have a `max_force` that limits how quickly they can change direction. This creates the illusion of momentum:
- **Heavy units** (Boss Frames) have low `max_force` — they turn slowly and drift wide.
- **Fast units** (Divers, Heroes) have high `max_force` — they change direction sharply.
- **The Swoop** works because a diving unit builds high velocity and then the `max_force` limit means it can't instantly reverse — it has to arc out, just like real momentum.

### RCS Dodge (Heroes Only)
Heroes can apply an instantaneous velocity change perpendicular to incoming threats. This is not a steering force — it's a direct `velocity += dodge_vector` that decays over 0.3 seconds. This creates the sharp "snap dodge" that makes Heroes feel different from grunts.

---

## Movement Modes

| Mode | When Used | Behavior |
|:---|:---|:---|
| **STANDARD** | Default gameplay | Simulated friction (`velocity *= friction_coefficient`). Steering toward move target. Responsive, arcade-like feel. |
| **FORMATION** | Unit is in an active formation | High friction. Steering target is the Formation Manager slot position. Unit slides into position smoothly via Arrive behavior. |
| **FAST_TRAVEL** | Player presses Q + click | **Flip & Burn:** High-speed seek toward destination. At the halfway point, the unit decelerates by seeking away from target. Targets a position "short" of the movement target for safety. |

### Flip & Burn (Fast Travel) Logic

```
IF distance_to_target > braking_distance:
    steering_force = seek(target_position)  # accelerate
ELSE:
    steering_force = flee(target_position)  # decelerate (retrograde)
    
IF velocity.length() < stop_threshold AND distance < arrival_threshold:
    Exit FAST_TRAVEL → STANDARD
```

---

## The Steering Stack

Every frame, each unit calculates the sum of all steering forces. Forces are weighted by priority — higher-priority forces can override lower ones.

```
steering_force = Vector2.ZERO

1. OBSTACLE AVOIDANCE (Highest Priority)
   → 3 RayCast sensors (Left, Center, Right) detect asteroids/terrain
   → Flee behavior away from detected obstacles
   → weight: avoidance_weight

2. PROJECTILE DODGE (Heroes only)
   → If incoming threat detected, perpendicular velocity snap
   → Direct velocity addition (not steering force)

3. FLOCKING / FORMATION
   → Separation: repel from nearby neighbors
   → Alignment: match velocity of neighbors
   → Cohesion: arrive at formation slot position
   → weight: formation_weight OR flock_weight

4. NAVIGATION (Lowest Priority)
   → Seek or Arrive at move_target
   → Only active if no higher-priority forces are overriding
   → weight: seek_weight

desired_velocity = velocity + (steering_force * delta)
velocity = velocity.move_toward(desired_velocity, max_force * delta)
velocity = move_and_slide()
```

**Why Priority Works:** If a unit is seeking a target (Force 4) but detects an asteroid (Force 1), the avoidance force overrides the seeking force, causing the unit to smoothly curve around the obstacle.

---

## Collision System

### Collision Layers

Collision is handled via `move_and_slide()` and `kinematic_collision_2d` queries, not the physics simulation. This gives deterministic, reproducible results.

| Object Type | Collision Layer | Collision Mask |
|:---|:---|:---|
| All Ships | `layer_ships` | `layer_ships`, `layer_terrain`, `layer_projectiles` |
| All Projectiles | `layer_projectiles` | `layer_ships`, `layer_terrain` |
| All Terrain (Asteroids) | `layer_terrain` | `layer_ships`, `layer_projectiles` |

**Result:** Everything hits everything. Projectiles hit ships. Ships hit ships. Ships hit asteroids. Projectiles hit asteroids. No escaping the physics.

> **Note:** `move_and_slide()` handles ship-to-terrain and ship-to-ship sliding naturally. Projectile collisions are detected via `Area2D` overlap signals (not kinematic collision) for performance.

### The Bullet-vs-Firer Problem
Bullets spawned inside a ship will immediately hit that ship.

**Solution:** Bullet `PackedScene` has its collision shape **disabled by default**. On instantiation, use `call_deferred` or a 0.05-second timer to enable collision once the bullet has cleared the barrel.

### Collisions

Except when a "ram" is involved, collisions above a certain velocity threshold result in 1 damage to both parties, and any surviving units are deflected in an elastic collision based on the relative weight of the two colliding objects (using their "max hp" as a substitute for mass). This should mean that small ships disintegrate when they collide, small ships hitting large ships explode with the large ship getting scratched, and large ships "bounce" off of one another.

The collision velocity is checked by combining the velocities of both colliding objects. If the difference in their velocities is below a threshold then no damage is done and the two objects slide off in an elastic collision instead. This should mean that "glancing" bumps from two ships moving in the same direction are fine, as are "fender benders" at low speed.

---

## Friction & Arcade Feel

Standard mode applies simulated drag: `velocity *= friction_coefficient` (default 0.95). This creates the snappy "arcade feel" — ships decelerate quickly when not thrusting, preventing floaty controls.

Friction is **not** applied in Fast Travel mode, allowing sustained momentum for long-distance movement.

---

## Turn Mechanics

Units rotate to face their movement direction using `lerp_angle()`:

```
target_angle = (move_target - global_position).angle()
rotation = lerp_angle(rotation, target_angle, turn_speed * delta)
```

Turn speed varies by unit size. Small units rotate at medium speed, Heroes rotate quickly, and large units rotate slowly.