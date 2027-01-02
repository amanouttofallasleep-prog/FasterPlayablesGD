# FasterPlayablesGD

<img width="2517" height="1402" alt="image" src="https://github.com/user-attachments/assets/a0d91509-bbcb-4f53-993b-c5f172c4cf17" />


**FasterPlayablesGD** is a custom C++ GDExtension movement framework for **Godot 4**, inspired by Unreal Engine's `CharacterMovementComponent` (CMC).

Built for fast-paced first-person movement shooters, it subclasses `CharacterBody3D` to bring sub-stepped collision resolution, bit-packed input flags, and modular movement states into Godot—designed to be tuned directly by designers without recompiling C++.

## Architecture & CMC Parallels

Unreal Engine's CMC minimizes geometry clipping at high speeds by using iterative, sub-stepped movement sweeps. `FasterPlayablesGD` adapts that same approach alongside a state-driven architecture:

**Implemented Systems**
- **Input Handling:** Decoupled directional input vectors for frame-rate-independent acceleration.
- **Acceleration & Physics Stepping:** Sub-stepped `PhysTick(delta, iterations)` loop for predictable high-speed movement.
- **Bit-Packed Input Flags:** Inputs serialized into compact byte flags (8 boolean actions per byte) to prepare for future rollback/client-side prediction.
- **Packed Charge Serialization:** Separate jump and dash charge values packed into a single byte (upper 4 bits for dash charge, lower 4 bits for jump charge)—a pattern validated in prior Unreal Engine 4/5 prototypes.

**Planned / Roadmap**
- **Networking:** Client-side prediction, server authorization, and state reconciliation.
- **Extensible State Machine:** Integration with [LimboAI](https://github.com/limbonaut/limboai)'s state machine to allow designers to author and swap custom movement states in-editor.

---

## Player Feel & Responsiveness (UX)

To keep fast-paced platforming and combat forgiving under tight timing, `FasterPlayablesGD` includes designer-tunable responsiveness helpers:
- **Input Buffering:** Caches jump and action inputs pressed slightly before landing (or before a state transition completes), executing them immediately on the first valid frame so players don't drop inputs at high speed.
- **Coyote Time:** Preserves a brief grace window after leaving a ledge where jumping remains valid, compensating for late reaction times on uneven geometry or high-velocity exits.

---

## Movement States

### Walking & Sprinting
Follows Unreal Engine's CMC model where sprinting operates as a substate within the ground walking state, allowing smooth speed transitions and unified ground-friction logic.

### Sliding
Triggered via the crouch input flag when exceeding a configurable speed threshold.
- Supports both **slope sliding** and **slope landing** preservation.
- Applies an initial micro-impulse ("bounce") on slide collision within some window to allow for more player movement-expression.
- Increases effective gravity and actively redirects velocity toward the player's intended input vector for responsive mid-slide steering.

### Falling
Implements an air-movement model inspired by Unreal Engine's falling state. Currently functional for core verticality and air control; ongoing iteration is focused on matching UE's exact air-acceleration clamping and braking curves.

### Wall-Running
Attaches the player to adjacent valid surfaces and transitions gravity/momentum into lateral wall traversal. Tuned around rules and game feel similar to Respawn's *Titanfall* series.

---

## Installation

1. Navigate to **GitHub Releases** and download the latest pre-compiled build for your platform.
2. Download the accompanying demo project archive from the same release.
3. Extract both the editor build (if applicable) and the demo project files.
4. Launch Godot, import the demo project, and run the main scene.

---

## Usage

1. Create a new scene with the **`Playables`** node as its root.
2. Add your required **`CollisionShape3D`** and **`Camera3D`** child nodes.
3. Drive the movement loop inside `_physics_process()` (or `_process()`):

<img width="1300" height="372" alt="PhysTick GDScript usage example" src="https://github.com/user-attachments/assets/65ea0481-da4b-44bc-811f-0442817b0533" />

### Core API Notes
- **`PhysTick(delta, iterations)`**: Advances the movement simulation; `delta` is the frame timestep and `iterations` controls sub-stepping resolution.
- **Input Direction**: Call `set_input_direction()` to drive acceleration curves similarly to UE's `AddMovementInput()`.
- **Action Flags**: Crouching, jumping, sprinting, and charge values are read through bit-packed flags designed for lightweight network serialization.
