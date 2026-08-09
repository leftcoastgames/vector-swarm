# VECTOR SWARM — Controls & Interface

---

## PC Control Scheme

## 1. Camera & Movement
*   **WASD:** Pan Camera.
*   **Mouse Scroll Wheel:** Zoom.
*   **Spacebar:** Snap Camera to Current Selection.
*   **Right Click (Ground):** **Standard Move.** Units move to location; shoot while moving, but don't stop.
*   **Q + Left Click:** **Fast Travel.** High-velocity drift. Vulnerable.

## 2. The "Attack" Key (E) - Context Sensitive
The **E** key is the primary combat command. Its behavior changes based on mouse input.

*   **E + Left Click (Point):** **Attack Move (Area).**
    *   Units move to the point.
    *   They stop to engage any enemies that enter their **Engagement Range**.
    *   *Behavior:* Standard AI movement and targeting (flock movement, closest target).

*   **E + Left Click + Drag (Box):** **Directed Attack (Focus/Saturation).**
    *   Player presses **E**, then clicks and drags a box over a group of enemies.
    *   *Behavior:* Your selected units issue a **Directed Attack** (Swoop/Dive) against the enemies inside that box.

## 3. Unit Behavior
*   **S:** **Stop.** Cancels orders. Returns to Idle AI.
*   **H:** **Hold Position.**
    *   *Grunts:* Anchors them in place.
    *   *Heroes:* Creates a "Leash Radius." The Hero will dodge bullets and use shields, but will not leave this small radius to chase enemies.

## 4. Manual Control (The "Nudge")
*   **Ctrl + WASD:** **Manual Nudge.**
    *   Moves selected units instantly relative to screen.
    *   Used for dodging projectiles or fine-tuning positioning without issuing a full move command.

## 5. Tuning (Context-Sensitive)
*   **Ctrl + Mouse Wheel:**
    *   **If Grunts Selected:** Adjusts **Dispersion** (Loose ↔ Tight).
    *   **If Heroes Selected:** Adjusts **Engagement Range** (Short ↔ Long).
    *   *Visual Feedback:* A UI overlay briefly shows the new setting (e.g., "Formation: Loose" or "Range: 80%").

## 6. Selection & Groups
*   **Left Click:** Select Unit.
*   **Left Click + Drag:** Box Select.
*   **F1:** Select all Grunts (all sub-factions).
*   **F2:** Select all Heroes.
*   **F3:** Select all Specialty Units.
*   **F4:** Select all Boss Frames and Bosses.
*   **Ctrl + 1-0:** Bind Control Group.
*   **1-0:** Select Control Group.
*   **Double Tap 1-0:** Select Group + Snap Camera.

## 7. Economy & Macro
*   **Tab:** Cycle Selection through Boss Frames (Camera stays).
*   **Y:** Set Rally Point at Mouse Cursor.
*   **Z, X, C, V:** Quick Build (mapped per Boss Frame — see below).
*   **B:** Open Boss Frame Selection Menu (build a new Boss Frame).
*   **M:** Open Mercenary Menu (deploy mercenaries via wormhole).
*   **Backspace:** Cancel Last Unit in Build Queue.

### Quick Build Mapping (Per Boss Frame)
Each Boss Frame uses the same hotkeys but produces different units:

| Hotkey | The Hive | The Frontier | The Void | The Brood | The Veil | The Grid |
|:---|:---|:---|:---|:---|:---|:---|
| **Z** | Drone | Lancer | Harvester | Hatchling | Mantis | Spinner |
| **X** | Diver | Mutant | Sentinel | Fledgling | Orb | Tanker |
| **C** | Abductor | Enforcer | Saboteur | Pod | Swirl | Lance |
| **V** | Fighter | Vanguard | Corsair | Firebird | The Blade | The Claw |

When a Boss Frame is selected, the HUD shows its specific unit mappings.

## 8. Self-Destruct
*   **Delete:**
    *   *First Press:* UI Prompt "Confirm Self-Destruct?"
    *   *Second Press:* 3-second countdown begins.
    *   *Cancel:* Press **S (Stop)**.
    *   *Effect:* Explosion dealing radial damage based on unit type.

---

## Arcade Cabinet Control Scheme ("Swarm Commander" Panel)

### A. Control Panel Layout

**Left Hand (The Navigator)**
*   **Trackball:** Camera Pan.
*   **Knob 1 (Dispersion):** Twist Left (Loose) / Right (Tight).
*   **Knob 2 (Range):** Twist Left (Short) / Right (Long).

**Center Console (The Commander)**
*   **Quick-Select Buttons:**
    *   **Yellow Button:** Select All Grunts.
    *   **Blue Button:** Select All Heroes.
    *   **Green Button:** Select All Specialty Units.
    *   **Red Button:** Select All Boss Frames and Bosses.
*   **Command Buttons:**
    *   **Select Button:** Tap for Single Select, Hold for Radial Select (Halo Wars style).
    *   **Move Button:** Standard Move.
    *   **Attack Button:** Attack Move (Engages at range). Hold for Directed Attack (radial selection).
    *   **Fast Move Button:** Dedicated button for Fast Travel (Drift).

**Right Hand (The Pilot)**
*   **Joystick:** Manual Nudge (Equivalent to Ctrl+WASD). Moves selected units relative to screen.
*   **Destruct Button:** Small, guarded button (physical toggle or recessed) to prevent accidental self-destruct. Triggers same 3-second countdown.

**Secondary Screen (Touch Interface for Macro)**
*   **Function:** Production Menu + Mercenary Deployment.
*   **Interaction:** Tap icons to build. Tap "Rally" icon to set destination to current main screen center. Swipe to cycle Boss Frame queues.
*   **Boss Frame Selection:** Tap the frame icon to open the build-new-frame menu. Tap a mercenary icon to deploy via wormhole.

---

## HUD Layout (Arcade-Style)

The HUD is designed to feel like an arcade cabinet screen overlay, not a traditional RTS interface.

### Top Bar
- **Left:** Points counter (score-style, ticks up/down with satisfying animation)
- **Center:** Game timer
- **Right:** Lives counter (spinning Medal icons)

### Bottom Bar (Context-Sensitive)
Changes based on what is selected:

**Nothing Selected (Default):**
- Boss Frame status (HP bar, production queue progress, stored Lives)
- Minimap (radar-style, rotating sweep line)
- Sub-faction icons for owned Boss Frames

**Grunt(s) Selected:**
- Unit count
- Formation Density indicator (small visual slider)
- Sub-faction icon (indicates which frame produced this unit)

**Hero Selected:**
- **Engagement Range Slider** — horizontal bar styled like an 80s arcade cabinet volume slider. Default: 80%. Range: 10%–100%.
- Active bullet indicators (2 dots: filled = bullet active, empty = bullet available)
- Life status (equipped / safe)
- Special ability cooldown (if applicable)

**Specialty Unit Selected:**
- Unit-specific status (mine count for Saboteurs, egg count for Fledglings, spike count for Lances, etc.)
- Sub-faction icon

**Boss Frame Selected:**
- Production queue with Target Ratio display
- Quick Build buttons (Z/X/C/V labeled with unit names)
- **[Build New Frame]** button (opens frame selection)
- **[Boss Protocol]** button (1000 pts, upgrades to Boss — grayed out if this is your last Frame)
- **[Deploy Mercenary]** button (opens mercenary wheel)
- Sub-faction icon and frame name

**Boss Selected:**
- Health bar (large, segmented)
- Ability cooldowns
- Self-Destruct button
- Boss name (e.g., "THE DEVOURER", "THE MATRIARCH")

### The Minimap
- Radar-style circular display.
- Sweeping line reveals unit positions.
- Radar shows contact blips for ALL units, including those outside vision range.
- **Blips are generic dots only** — the minimap does not reveal unit type, health, or facing direction. Detailed information requires Pilot-Centric Vision (see *03 - Combat & Formations*).
- Friendly unit blinks in warm colors
- Enemy unit blinks in cool colors
- Asteroids in greens
- Extra lives in white
- **The Grid's web** is visible as faint green lines on the minimap

---

## Visual UI Elements

### The Dispersion Knob
- Physical knob on arcade cabinet. On PC: Ctrl + Mouse Wheel.
- Visual indicator on the Bottom Bar when formation units are selected.
- Real-time adjustment — formations visibly compress or expand as the knob turns.

### The Engagement Range Slider
- Appears on the Bottom Bar when a Hero is selected.
- Styled like a vintage arcade slider (notched, backlit).
- 10% to 100% range. Default 80%.
- Affects AI standoff distance in real-time.

### Sub-Faction Icons
Each sub-faction has a distinctive icon displayed on its units and in the production UI:
- **The Hive:** Insectoid wing pattern (Galaga-inspired)
- **The Frontier:** Horizontal chevron (Defender-inspired)
- **The Void:** Angular face silhouette (Sinistar-inspired)
- **The Brood:** Flame feather (Phoenix-inspired)
- **The Veil:** Energy blade / glitch pattern (Yars' Revenge-inspired)
- **The Grid:** Concentric circles / web pattern (Tempest-inspired)

### Screen Feedback
- **Screen Shake:** Magnitude scales with `Sum of HP of dying units`. 1 Grunt = micro-shake. Boss Frame = massive shake. See *11 - Visual Style Guide*.
- **Grid Distortion:** Background grid ripples from explosion epicenters (Geometry Wars effect).