# VECTOR SWARM — Audio Design

---

## SFX Target List

Every sound references a specific emotional target. The soundscape is a hybrid of retro arcade bleeps and modern distorted bass synths.

| Sound | Target Reference | Description |
|:---|:---|:---|
| Grunt fire | Galaga pea shooter | Crisp, short, digital blip. Must layer well (50+ firing simultaneously). |
| Hero fire | Tron Legacy disc throw | Sharp, singing vector tone. Cuts through the mix. |
| Dive/Joust boost | F-Zero GX boost | Engine scream pitching up into a roar. Doppler on pass-by. Used by Divers, Enforcers, Devourer charges. |
| Joust pierce | Quick digital slice | Rapid SNICK-SNICK-SNICK. One sound per unit pierced in succession. |
| Bullet deflection | Sword off shield | Metallic ping + spark. Distinct from other combat sounds. |
| Explosion (small) | Classic arcade pop | Tiny burst. Satisfying when 10+ happen simultaneously. |
| Explosion (large) | Geometry Wars death | Bass punch + debris scatter. Pairs with screen shake. |
| Explosion (capital) | Nuclear test footage | Deep bass drop that silences all audio for 0.5s. The breath before the blast. |
| Asteroid shatter | Distant breaking glass | Crystalline crunch. High pitch for small, deep rumble for large. |
| Abductor tractor beam | Electric magnet hum | Sustained tone. Pitch increases as capture target approaches. |
| Life pickup | Classic coin insert | Triumphant ascending arpeggio. The most satisfying sound in the game. |
| Life ejection | Alarm + heartbeat | Two-tone alarm + heartbeat thud. Signals urgency. |
| Boss Frame production | Slot machine payout | Brief jingle. Scales with unit value. Different jingle per sub-faction. |
| Self-Destruct countdown | Ticking clock + pitch rise | Accelerating tick. Engine scream peaks. Silence at zero. Detonation. |
| UI click | Arcade button press | Tactile mechanical click. |
| Formation density change | Servo motor | Smooth mechanical adjustment. |
| Engagement slider change | Arcade cabinet fader | Notched sliding sound. |

---

## The Infinite Jukebox (Music System)

Music is not a single looping track — it is a **generative adaptive system** built on Godot 4's audio engine that produces unique sequences every play session.

### Architecture

```
GAME STATE
    |
CONDUCTOR (Singleton Autoload)
    |-- Beat Clock (Global BPM: 140)
    |-- Measure Tracker (4/4 time)
    |-- Intensity Level (0.0 to 1.0)
    |-- Transition Queue
    |
LAYER MANAGER
    |-- Layer 1: Bass (always active at low intensity, volume scales)
    |-- Layer 2: Drums (active at intensity > 0.2)
    |-- Layer 3: Melody (active at intensity > 0.5)
    |-- Layer 4: Chaos FX (active at intensity > 0.8)
    |-- Layer 5: Beat Drop (triggered, not sustained)
```

### The Conductor

A global Autoload that tracks musical time. All audio events sync to this clock.

- **BPM:** 140 (driving techno/synth).
- **Time Signature:** 4/4.
- **Key Functions:**
  - `get_beat()` — Current beat number (0–3).
  - `get_measure()` — Current measure number.
  - `on_beat(callback)` — Fire callback on next beat.
  - `on_measure(callback)` — Fire callback on next measure.

### Adaptive Layers

The Conductor reads game state to determine `Intensity Level` and activates/deactivates layers in real-time.

| Intensity | Game State | Active Layers |
|:---|:---|:---|
| 0.0–0.2 | Idle, mining, no enemies | Bass only (lays down a simple rhythm) |
| 0.2–0.5 | Enemies detected, skirmishing | Bass + Drums |
| 0.5–0.8 | Fleet engagement, active combat | Drums + Bass + Melody (synth lead) |
| 0.8–1.0 | Massive battle, capital ships | All layers + Chaos FX (distorted noise, rapid arpeggios) |

### The Beat Drop

A special triggered event — music builds tension, then **drops** into maximum intensity for dramatic moments.

**Trigger Conditions:**
- Boss Frame or Boss destruction.
- Massive fleets become "engaged" with each other.

**Sequence:**
1. All layers fade to silence over 1 second.
2. Single held bass note (tension).
3. Full layers slam in at maximum volume on the downbeat.

---

## Mixing Specification

### Priority Channels (Ducking Hierarchy)

| Channel | Priority | Ducking Behavior |
|:---|:---|:---|
| **Music** | Lowest | Ducks when SFX is dense. Never fully muted except during Beat Drop silence. |
| **Ambient** (engine hum, space) | Low | Always present at low volume. Grounds the scene. |
| **Gameplay SFX** (fire, explosions, pickup) | Medium | Core feedback. Never ducked. |
| **Critical SFX** (Life eject, countdown, alarm) | High | Always heard. Ducks all other channels by 50%. |
| **UI SFX** (clicks, confirms) | Highest | Always heard. Short and non-intrusive. |

### Layering Rules for Combat
- When 50+ Grunts fire simultaneously, individual blips layer into a "wall of sound" — classic arcade chorus.
- Use **voice limiting** (max 16 simultaneous voices for Grunt fire). Oldest sounds culled first.
- Hero fire always cuts through (higher priority channel).
- Explosions trigger a brief (0.1s) duck of all other combat SFX.

### Dynamic Range
- **Minimum:** -30 dB (idle mining ambience).
- **Nominal:** -15 dB (standard gameplay).
- **Maximum:** 0 dB (Beat Drop, capital explosion).
- **Compression:** Gentle limiter prevents clipping during massive battles.

---

## Technical Implementation

### Godot 4 Audio Bus Layout

```
Master
|-- Music Bus (sidechain compression from SFX)
|   |-- Drums
|   |-- Bass
|   |-- Melody
|   |-- Chaos FX
|   |-- Beat Drop
|-- Ambient Bus
|-- SFX Bus
|   |-- Combat
|   |-- UI
|   |-- Critical
|-- Ducking Bus (receives signal from Critical SFX to duck Music/Ambient)
```

### Source Format
- All audio: **.wav** (44.1kHz, 16-bit).
- Music stems: **looping .wav** (seamless loop points required).
- SFX: **one-shot .wav** files.