# VECTOR SWARM — Visual Style Guide

---

## Visual Pillars

| Pillar | Description | Primary Reference |
|:---|:---|:---|
| **Pixel** | Friendly, readable pixel art for most units. | Galaga, Space Invaders |
| **Vector** | Clean, geometric, precise vector lines for "hero" units. | Geometry Wars, Tron |
| **Combination** | Boss Frames and Bosses are built on pixel art but contain glowing vector elements. | Galaga, Tron |

---

## Faction Color Palettes

### Player Factions (Gameplay)

Each player selects a faction color at match start. Unit sprites and UI tint to match.

**Warm Colors:**
Red, Orange, Gold, Yellow, Magenta, Pink, Crimson

**Cool Colors:**
Blue, Teal, Cyan, Green, Purple, Silver, White

Units get assigned a random color within the range in order to give their fleet more visual variety. This is strictly a visual effect.

---

## Unit Visual Design

### Pixel Art Units (Grunts, Specialty, Mercenaries)
- **Resolution:** 16×16 to 32×32 pixels. No anti-aliasing.
- **Animation:** 2–4 frame walkabout animations where applicable. Rotation is handled by the engine (pixel-perfect rotation or frame-based rotation).
- **Faction Tinting:** Base sprite is grayscale. Player color is applied via shader or modulate property at runtime.
- **Idle Glow:** Subtle faction-colored pulse on idle units (breathing effect).

### Hero Units
- **Resolution:** Vector Triangles.
- **Visual Distinction:** Bright, glowing, sharp and deadly.
- Each sub-faction's Hero has a silhouette inspired by its source game:
  - **Fighter/Twin Fighter (The Hive):** Galaga-style arrowhead. Twin Fighter has a visible dual-body.
  - **Vanguard (The Frontier):** Defender-style wedge.
  - **Corsair (The Void):** Angular, dark, menacing dart.
  - **Firebird (The Brood):** Avian silhouette with glowing wing tips.
  - **The Blade (The Veil):** Sharp, glitchy, jagged triangle.
  - **The Claw (The Grid):** Claw-like arcs. Green web-trail when moving on the web.

### Boss Frames (Production Hubs)
- **Scale:** Largest unit on screen. Approximately 64×96 pixels.
- **Visual Details:** Production bay glow (faction color), antenna arrays, engine glow.
- Each sub-faction's Boss Frame has a unique silhouette:
  - **Hive Ship:** Insectoid hive structure with spawning pores.
  - **Outpost:** Military platform with antenna arrays.
  - **Forge:** Industrial smelter with glowing crucible.
  - **Roost:** Nest-like structure with egg chambers.
  - **Citadel:** Angular fortress with energy barriers.
  - **Nexus:** Geometric node with pulsing web projector.

### Bosses (Upgraded Super-Units)
- **Transformation:** The Boss Frame visually transforms over 30 seconds — growing larger, gaining weapon emplacements, and glowing with energy.
- Each Boss has a unique visual identity:
  - **The Matriarch:** Massive insectoid fortress with sweeping beam emitter.
  - **The Fortress:** Armored battle platform bristling with flak turrets.
  - **The Devourer:** Terrifying stone-like face that dominates the screen.
  - **The Ancient:** Giant avian form wreathed in fire.
  - **The Oracle:** Barrier-shielded fortress with crackling energy.
  - **The Eye:** Stationary geometric eye that radiates energy along web lines.

---

## Sub-Faction Visual Identity

Each sub-faction has a distinct visual language beyond just color:

| Sub-Faction | Visual Theme | Movement Signature |
|:---|:---|:---|
| **The Hive** | Organic, insectoid | Swooping arcs, Galaga-style |
| **The Frontier** | Military, utilitarian | Fast horizontal sweeps |
| **The Void** | Dark, angular, menacing | Direct, purposeful |
| **The Brood** | Avian, organic, fiery | Erratic flapping, diving |
| **The Veil** | Glitchy, energy-based | Darting, slicing |
| **The Grid** | Geometric, neon green | Web-sliding, orbital |

### The Grid's Web (Unique Visual)
- **Color:** Bright neon green. Semi-transparent.
- **Appearance:** A network of glowing lines radiating from the Nexus, expanding over time.
- **Nodes:** Visible connection points at intersections. Pulse with energy.
- **Destruction:** When web nodes are destroyed, the web visually retracts — lines fade and collapse.
- **Minimap:** Visible as faint green lines on the radar display.

---

## Environment Visuals

### The Background Grid
Invisible until it's not. Represents spacetime being distorted by battle.

- **Color:** Black most of the time, blends into starfield background. Turns white when distorted.
- **Distortion:** Explosions cause the grid to ripple outward from the epicenter. The distortion decays over 1–2 seconds, but additional distortions are additive.
- **Scale:** Grid lines are approximately 50px apart at default zoom.
- **Technical:** Implemented as a ShaderMaterial on a full-screen quad. Distortion is driven by a buffer of recent explosion positions.

### Asteroids
- **Style:** White Vector graphic rocky chunks.
- **Sizes:** Range from Grunt-size to Boss Frame size.
- **Destruction:** Shatter into smaller pixel chunks with particle burst. Stage 3 Dust Clouds are rendered as soft, translucent particle clouds.

### Debris Fields
- Collection of small pixel fragments drifting with physics.
- White vectors, same as asteroids. Density of field increases with point value (at high values they become opaque to the vision system).

---

## Effects

### Screen Shake
- **Magnitude:** `shake_amount = clamp(sum_of_destroyed_hp * 0.5, 0, 20)` pixels.
- **Duration:** 0.1–0.5 seconds (shorter for small units, longer for capitals).
- **Decay:** Exponential decay. Strong initial jolt, rapid fade.
- **Implementation:** Offset the camera's position by a random vector scaled by `shake_amount`, decreasing per frame.

### The Light Trail (Joust / Dive Attacks)
- When a unit performs a high-speed dive or joust attack (e.g., Diver looping dive, Devourer ramming charge), it leaves a solid glowing ribbon of faction-colored light.
- **Width:** Approximately 4px.
- **Fade:** Fades over 10 seconds.
- **Technical:** Line2D node with gradient opacity. Points are added each frame during boost/dive state. Old points fade via alpha reduction.

### Projectile Visuals
- **Grunt fire:** Small pixel dot (2×2). Faction colored. Travels in straight line.
- **Hero fire:** Bright vector line segment. Faction colored with white core. Leaves a brief afterimage.
- **Flak bursts:** Small expanding pixel circle. White flash on impact.
- **Mines (Saboteur/Corsair Sinibombs):** Small pulsing pixel dots (hidden when enemy). Explosion is a bright expanding ring.
- **Zorlon Cannon (The Blade):** Massive vector projectile with trailing energy wake. White core with faction-colored glow.
- **Smart Bomb (Vanguard):** Full-screen white flash expanding from the Vanguard's position.
- **Superzapper (The Claw):** Radial energy burst in all directions from The Claw. Bright faction-colored ring.
- **Homing Scream (The Devourer):** Distortion wave that visibly warps the background grid as it travels.
- **Sweeping Beam (The Matriarch):** Vector line that sweeps across an arc. White-hot core with faction-colored edges.

### Life (Medal)
- A spinning golden Medal sprite (8×8).
- Bright glow effect (faction-colored when owned, white when neutral).
- Pulsing animation to draw attention.
- Visible on both main screen and minimap.

### Self-Destruct Visual Sequence
1. **0–1s:** Unit begins pulsing white/red.
2. **1–2s:** Pulsing accelerates. Engine glow intensifies.
3. **2–3s:** Unit turns solid white. Screen begins shaking.
4. **Detonation:** Screen flash (white, full screen, 0.1s). Shockwave ring expands outward. Background grid ripples from epicenter.
5. **Aftermath:** Debris field spawns. Life ejects (if applicable). Smoke particles linger.

---

## UI Visual Style

- **Font:** Monospace pixel font (e.g., Press Start 2P or similar).
- **Colors:** White text on dark backgrounds.
- **Bars:** Pixel-perfect HP bars (no anti-aliasing). Segmented for multi-HP units (Tankers, Pods, Centipedes). Boss Frames and Bosses get a "large pixel" for every 50 HP and small pixels for the remainder.
- **Buttons:** Arcade-style beveled rectangles.
- **Minimap:** Circular radar display with sweeping line. Also white, but the dots are faction colored or green for resources.

---

## Trailer / Attract Mode

A 60–90 second looping video for the arcade cabinet attract mode and Steam trailer (also shows on the "press start" screen in the PC release).

**Structure:**
1. **0–10s:** Logo fade-in. Background grid only. Silent.
2. **10–20s:** A single Boss Frame drifts into frame. Asteroids visible. Gentle music begins.
3. **20–30s:** Grunts spawn and form up (Galaga-style formation). Music intensifies (Bass layer).
4. **30–45s:** Combat montage. Explosions, swooping attacks, dive attacks with light trails. Music at full intensity.
5. **45–55s:** Boss transformation. Beat Drop. Massive explosion.
6. **55–60s:** Silence. Title card: "VECTOR SWARM." Tagline: "COMMAND THE SWARM."
7. **60–90s:** "INSERT COIN" / "PRESS START" screen with looping gameplay footage in background.