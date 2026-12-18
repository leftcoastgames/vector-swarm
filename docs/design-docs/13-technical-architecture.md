# VECTOR SWARM — Technical Architecture

> **Development Note (see `15 - Development Roadmap`):** This document has been updated for the V1 development approach: `CharacterBody2D` + steering behaviors instead of `RigidBody2D`, and simplified Godot multiplayer instead of lockstep. The original `RigidBody2D` + Lockstep approach is preserved as a post-launch reference.

---

## Engine & Platform

| Item | Specification |
|:---|:---|
| **Engine** | Godot 4.x |
| **Language** | GDScript (primary), C++ (performance-critical via GDExtension) |
| **Target Platforms** | PC (Steam), Linux, Arcade Cabinet (Linux embedded) |
| **Rendering** | Forward+ renderer. 2D viewport. Pixel-perfect rendering. |
| **Target Resolution** | 1920×1080 (1080p). Integer scaling support for lower resolutions. |
| **Target Framerate** | 60 FPS (locked). Physics ticks at 60 Hz. |

---

## Project Structure

```
vector_swarm/
|-- project.godot
|-- assets/
|   |-- sprites/
|   |   |-- units/
|   |   |   |-- grunts/        (per-sub-faction sprite sheets)
|   |   |   |-- specialty/     (specialty unit sprites)
|   |   |   |-- heroes/        (hero vector graphics)
|   |   |   |-- boss_frames/   (boss frame sprites)
|   |   |   |-- bosses/        (boss sprites)
|   |   |-- projectiles/       (bullet, missile, debris sprites)
|   |   |-- environment/       (asteroids, medals, dust clouds)
|   |   |-- ui/                (HUD elements, buttons, minimap)
|   |-- audio/
|   |   |-- sfx/               (one-shot .wav files)
|   |   |-- music/             (looping stems .wav)
|   |-- shaders/               (.gdshader files)
|-- scenes/
|   |-- units/
|   |   |-- grunts/
|   |   |   |-- drone.tscn
|   |   |   |-- diver.tscn
|   |   |   |-- lancer.tscn
|   |   |   |-- mutant.tscn
|   |   |   |-- harvester.tscn
|   |   |   |-- sentinel.tscn
|   |   |   |-- hatchling.tscn
|   |   |   |-- fledgling.tscn
|   |   |   |-- mantis.tscn
|   |   |   |-- orb.tscn
|   |   |   |-- spinner.tscn
|   |   |   |-- tanker.tscn
|   |   |-- specialty/
|   |   |   |-- abductor.tscn
|   |   |   |-- enforcer.tscn
|   |   |   |-- saboteur.tscn
|   |   |   |-- pod.tscn
|   |   |   |-- swirl.tscn
|   |   |   |-- lance.tscn
|   |   |-- heroes/
|   |   |   |-- fighter.tscn
|   |   |   |-- twin_fighter.tscn
|   |   |   |-- vanguard.tscn
|   |   |   |-- corsair.tscn
|   |   |   |-- firebird.tscn
|   |   |   |-- the_blade.tscn
|   |   |   |-- the_claw.tscn
|   |   |-- boss_frames/
|   |   |   |-- hive_ship.tscn
|   |   |   |-- outpost.tscn
|   |   |   |-- forge.tscn
|   |   |   |-- roost.tscn
|   |   |   |-- citadel.tscn
|   |   |   |-- nexus.tscn
|   |   |-- bosses/
|   |   |   |-- the_matriarch.tscn
|   |   |   |-- the_fortress.tscn
|   |   |   |-- the_devourer.tscn
|   |   |   |-- the_ancient.tscn
|   |   |   |-- the_oracle.tscn
|   |   |   |-- the_eye.tscn
|   |-- projectiles/
|   |   |-- bullet.tscn
|   |   |-- missile.tscn
|   |-- environment/
|   |   |-- asteroid.tscn
|   |   |-- debris_chunk.tscn
|   |   |-- dust_cloud.tscn
|   |   |-- life_medal.tscn
|   |-- ui/
|   |   |-- hud.tscn
|   |   |-- minimap.tscn
|   |   |-- build_menu.tscn
|   |-- levels/
|   |   |-- battle_arena.tscn
|   |   |-- campaign_mission_01.tscn
|-- scripts/
|   |-- autoload/
|   |   |-- game_manager.gd        (global game state, match settings)
|   |   |-- conductor.gd           (music beat clock, intensity)
|   |   |-- commander_ai.gd        (AI opponent overmind)
|   |   |-- input_manager.gd       (input abstraction layer)
|   |   |-- vfx_manager.gd         (screen shake, grid distortion)
|   |-- units/
|   |   |-- base_unit.gd           (shared RigidBody2D logic)
|   |   |-- grunt_base.gd          (shared grunt logic: formation, fire pooling)
|   |   |-- hero_base.gd           (shared hero logic: bullet cap, dodge AI)
|   |   |-- specialty_base.gd      (shared specialty logic)
|   |   |-- boss_frame_base.gd     (shared Boss Frame logic: production, baleen)
|   |   |-- boss_base.gd           (shared Boss logic: transformation, abilities)
|   |   |-- grunts/                (per-unit overrides for movement style)
|   |   |-- specialties/           (per-unit special ability scripts)
|   |   |-- heroes/                (per-hero ability scripts)
|   |-- ai/
|   |   |-- ai_state_machine.gd    (FSM controller)
|   |   |-- ai_state.gd            (base state class)
|   |   |-- states/                (per-unit state scripts)
|   |-- combat/
|   |   |-- bullet.gd
|   |   |-- safe_fire.gd           (can_fire_safely() utility)
|   |   |-- formation_manager.gd   (grid generation, slot assignment)
|   |   |-- self_destruct.gd
|   |-- economy/
|   |   |-- resource_node.gd       (asteroid/debris/dust base class)
|   |   |-- production_queue.gd    (Boss Frame build system)
|   |   |-- conservation.gd        (mass conservation rules)
|   |-- vision/
|   |   |-- vision_system.gd       (pilot-centric vision manager)
|   |   |-- occlusion.gd           (formation occlusion hull)
|-- resources/
|   |-- physics/
|   |   |-- friendly_material.tres
|   |-- audio/
|   |   |-- bus_layout.tres
```

---

## Core Systems

### 1. Base Unit System

All units inherit from `base_unit.gd` which extends `CharacterBody2D`.

```
base_unit.gd (extends CharacterBody2D)
    Properties:
        - unit_class: String          ("grunt", "specialty", "hero", "boss_frame", "boss")
        - sub_faction: String         ("hive", "frontier", "void", "brood", "veil", "grid")
        - unit_type: String           ("drone", "abductor", "vanguard", etc.)
        - hp: int                     (current hit points)
        - max_hp: int
        - velocity: Vector2           (current movement vector)
        - max_speed: float            (maximum velocity magnitude)
        - max_force: float            (maximum steering force — limits turn rate)
        - turn_speed: float
        - friction_coefficient: float
        - faction_color: Color
        - has_life: bool              (carrying a Pilot?)
        - move_target: Vector2        (current navigation target)
        - steering_force: Vector2     (accumulated steering this frame)
        
    Signals:
        - unit_destroyed(unit, position)
        - life_ejected(position)
        
    Functions:
        - seek(target_position) -> Vector2
        - arrive(target_position, slow_radius) -> Vector2
        - flee(threat_position) -> Vector2
        - separate(neighbors) -> Vector2
        - apply_steering(delta)
        - take_damage(amount)
        - destroy()
        - self_destruct()
```

### 2. AI State Machine

```
ai_state_machine.gd
    Properties:
        - current_state: AIState
        - states: Dictionary          (state_name -> AIState)
        
    Functions:
        - transition_to(state_name)
        - _physics_process(delta)      (delegates to current_state)
        
ai_state.gd (base class)
    Functions:
        - enter()                      (called on transition in)
        - exit()                       (called on transition out)
        - update(delta)                (per-frame logic)
        - physics_update(delta)        (per-physics-tick logic)
```

### 3. Formation Manager

Attached to each Boss Frame. Generates formation grid and assigns slots.

```
formation_manager.gd
    Properties:
        - grid_slots: Array[Vector2]   (target positions relative to Boss Frame)
        - assigned_units: Dictionary   (slot_index -> unit)
        - density: float               (0.0 = loose, 1.0 = dense)
        
    Functions:
        - generate_grid()
        - assign_slot(unit) -> int
        - release_slot(unit)
        - get_surface_units() -> Array  (units on formation surface)
        - calculate_occlusion_hull() -> ConvexPolygon2D
        - update_density(value)
```

### 4. Vision System

```
vision_system.gd (Autoload)
    Properties:
        - vision_sources: Array        (units with Lives that provide vision)
        - fog_of_war: Image            (texture for darkness overlay)
        
    Functions:
        - register_source(unit, radius)
        - unregister_source(unit)
        - is_visible(global_position, faction) -> bool
        - update_fog()                  (re-renders fog texture)
        - get_ghost_units(faction) -> Array  (units outside vision)
```

### 5. Conservation of Mass System

```
conservation.gd (Autoload)
    Properties:
        - total_mass: float            (tracked for debug/balance)
        
    Functions:
        - spawn_debris(position, value, stage)
        - transform_stage(current_stage) -> next_stage
        - get_degradation_factor(stage) -> float
```

---

## Physics Configuration

### Collision Layers

| Layer | Name | Used By |
|:---|:---|:---|
| 1 | `layer_ships` | All ships (CharacterBody2D) |
| 2 | `layer_projectiles` | All projectiles (Area2D for performance) |
| 3 | `layer_terrain` | Asteroids, debris, barriers (StaticBody2D / CharacterBody2D) |

Collision is resolved via `move_and_slide()` for ships and `Area2D` overlap signals for projectiles. No `RigidBody2D` nodes in the core unit system.

### Physics Process Timing
- `physics_fps = 60` (locked).
- Steering forces applied in `_physics_process()`.
- Position updates via `move_and_slide()`.

---

## Networking (Multiplayer)

### V1: Godot High-Level Multiplayer (EA Launch)

Basic lobby multiplayer using Godot's built-in `SceneMultiplayer` API. No lockstep, no custom netcode.

| Aspect | Approach |
|:---|:---|
| **Architecture** | Host/Client. One player hosts, others join via IP or LAN discovery. |
| **Sync** | Position + velocity sync at 20 Hz. Interpolation on client side. |
| **Authority** | Host is authoritative. Host resolves combat, economy, and unit production. |
| **Latency** | Acceptable up to ~100ms. Not suitable for competitive play. |
| **Scope** | Skirmish only. No ranked, no matchmaking, no lobby browser. |

### V1 Networking Flow
```
HOST:
    1. Player clicks "Host Game"
    2. Server listens on port 1942
    3. LAN broadcast for discovery
    4. Client connects → send initial game state
    5. Game loop: host simulates, syncs positions to clients

CLIENT:
    1. Player clicks "Join Game" (enter IP or pick from LAN list)
    2. Connect to host
    3. Receive initial state → spawn units
    4. Send input to host → receive position updates
    5. Interpolate between position updates
```

### Why Not Lockstep (For Now)
- Lockstep requires deterministic physics — `CharacterBody2D` with `move_and_slide()` is deterministic *on the same machine*, but floating-point differences across processors will cause desyncs.
- V1 multiplayer is a **bonus feature**, not a core requirement. If it's buggy at EA launch, it can be cut and added later.
- If the game finds a competitive multiplayer audience, upgrade to a proper netcode solution (state sync with rollback, or a dedicated networking plugin).

### Arcade Link (Post-Launch)
- Direct LAN connection between cabinets.
- Same Host/Client model. Zero configuration. Cabinets auto-discover via broadcast.
- Port: 1942 (thematic).

### Full Vision: Lockstep (Post-Launch Reference)

| Aspect | Approach |
|:---|:---|
| **Input** | Each player sends inputs to the other. No central server. |
| **Simulation** | Both clients run the full simulation. Identical initial state + identical inputs = identical result. |
| **Sync** | Checksum comparison every 60 frames (1 second). Desync = rollback and resimulate. |
| **Latency** | Input delay of 2 frames (33ms at 60Hz). Hidden from player via prediction. |

*This approach would require switching back to a fully deterministic simulation, potentially with fixed-point math. It is a major engineering effort reserved for post-launch.*

---

## Performance Targets

| Metric | Target | Measurement |
|:---|:---|:---|
| **Framerate** | Locked 60 FPS | `Performance.get_monitor(TIME_FPS)` |
| **Physics Ticks** | 60 Hz | Godot physics tick rate |
| **Max Units** | 200 simultaneous | Stress test: 100 vs. 100 Grunts |
| **Max Projectiles** | 300 simultaneous | Voice-limited audio; instance-limited bullets |
| **Draw Calls** | < 500 | Use MultiMesh for formation units where possible |
| **Memory** | < 512 MB | Profile with Godot debugger |
| **Load Time** | < 5 seconds | Scene preloading; async resource loading |

### Optimization Strategies
- **MultiMesh:** Use `MultiMeshInstance2D` for rendering large Grunt formations (same sprite, different transforms).
- **Object Pooling:** Bullets, debris, and particles use pools. No runtime instantiation during combat.
- **Spatial Hashing:** `Vector2i` grid-based spatial hash for proximity queries (faster than physics checks for large counts).
- **LOD AI:** Units far from any player camera reduce AI tick rate (every 3rd frame instead of every frame).
- **Fog Culling:** Units in fog-of-war skip animation and reduce render detail to ghost icon.

---

## Save / Load

### Campaign Progress
- Stored in `user://campaign_save.json`.
- Contains: completed missions, grades, unlocked scenarios, settings.

### Match Replays (Stretch Goal)
- Record all player inputs + initial state.
- Replay by resimulating from initial state with recorded inputs.
- File size: ~100 KB per 15-minute match (input-only recording).

---

## Build & Deployment

### PC (Steam)
- Export via Godot 4 export templates.
- Platform: Linux (x86_64), Windows (x86_64).
- Steam integration via GodotSteam plugin.

### Arcade Cabinet
- Export: Linux (x86_64) with custom boot configuration.
- Auto-launch game on boot (systemd service or xinitrc).
- Kiosk mode: no desktop, no window manager. Game is the only application.

### CI/CD
- Git repository with GitHub Actions.
- Automated build on push: Linux + Windows exports.
- Automated test: run unit tests via GDUnit4.
- Artifact upload to Steam workshop on tagged releases.