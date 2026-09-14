# Fio Runtime Architecture

Fio uses a **unified editor and runtime architecture** in which the world being edited is also the world that is executed.

Unlike traditional game engines and level editors, Fio does not have a separate authoring representation that must be compiled, baked, imported, or converted into an optimized runtime scene before it can be played.

This is a deliberate architectural choice intended to provide **instant iteration**, preserve the immediacy of classic CSG editors, and avoid unnecessary processing and memory overhead on low-power hardware.

---

## Overview

The basic Fio execution model is:

```text
                    Fio Process
                         │
          ┌──────────────┴──────────────┐
          │                             │
       Editor                         Runtime
          │                             │
          └──────────────┬──────────────┘
                         │
                  Shared World State
                         │
       ┌─────────────────┼─────────────────┐
       │                 │                 │
    Brushes           Things          World State
       │                 │                 │
       └─────────────────┼─────────────────┘
                         │
              ┌──────────┴──────────┐
              │                     │
          Simulation             Renderer
              │                     │
       ┌──────┼──────┐              │
       │      │      │              │
     Logic  AI    Physics       OpenGL 3.3
```

The editor does not create a second copy of the level for the engine.

Instead, editing operations modify the same world data that the runtime systems consume.

This allows Fio to transition from editing to playing without an intermediate build pipeline.

---

## The Unified Runtime

Fio is designed around the principle that **the editor and engine are two views of the same running world**.

During editing, the world contains its brushes, Things, logic objects, paths, portals and other world data.

When Play is activated, the runtime systems begin operating on that world.

There is no requirement to:

1. Export the level.
2. Convert it into another format.
3. Compile geometry.
4. Build a visibility database.
5. Bake lighting.
6. Generate a separate runtime scene.
7. Deserialize the compiled result.
8. Launch a separate executable.

The same application can therefore move directly from:

```text
Edit → Play
```

rather than:

```text
Edit
  ↓
Export
  ↓
Import
  ↓
Compile
  ↓
Bake
  ↓
Build runtime scene
  ↓
Load
  ↓
Play
```

This is one of the fundamental differences between Fio and engines whose editor produces a separate cooked or compiled representation.

---

## Why There Is No Compile Stage

Traditional level pipelines often perform expensive preprocessing before a level can be played.

Typical examples include:

- BSP construction
- visibility/PVS generation
- lightmap baking
- static geometry conversion
- navmesh baking
- asset importing
- scene serialization
- shader/material preprocessing
- generation of runtime-specific spatial structures

These processes can be useful for large, static worlds, but they introduce a significant separation between **what the designer edits** and **what the game actually runs**.

Fio deliberately avoids making this separation mandatory.

The world remains directly usable by the runtime.

### Immediate execution

A brush created or modified in the editor is already part of the world representation consumed by the engine.

A Thing added to the map does not need to pass through an offline compiler before it can participate in runtime logic.

Likewise, Fio's I/O system, portals, path nodes and other runtime systems operate on the same world being authored.

The result is effectively:

```text
Authoring Data
      │
      ├── Editor
      │
      ├── Runtime Logic
      │
      ├── AI
      │
      └── Renderer
```

rather than maintaining separate editor and compiled-world representations.

---

## Why There Is No Bake Stage

Fio also deliberately avoids requiring an offline baking stage.

This is particularly important for systems such as portals.

Fio's world portals use runtime rendering techniques including stencil-buffer masking and oblique near-plane clipping. They do not depend on BSP construction or offline visibility compilation.

This means portal relationships can remain part of the live world rather than being converted into a precomputed visibility structure.

The same philosophy applies to the broader engine architecture:

> **Fio prefers runtime computation and direct world representation over mandatory offline preprocessing.**

This makes experimentation considerably faster.

A world can be changed and immediately tested without waiting for a build pipeline to regenerate derived data.

---

## Rendering Without Offline Visibility Compilation

Fio's renderer is designed around runtime visibility determination rather than requiring a traditional precomputed visibility database.

Frustum culling removes geometry outside the active camera view.

World portals provide runtime transitions between arbitrary locations and use camera and clipping calculations to render the connected world.

Consequently, Fio does not require a traditional:

```text
Map
 ↓
BSP
 ↓
VIS / PVS
 ↓
Compiled Visibility Data
 ↓
Runtime
```

pipeline.

Instead, rendering decisions are made while the engine is running.

This is particularly important for Fio's support for **non-Euclidean worlds**, where a portal can connect otherwise unrelated locations.

---

## Shared World State

The absence of a compile stage is possible because Fio does not require a destructive conversion from editor data into an unrelated runtime format.

The world remains represented by its native objects.

Conceptually:

```text
                         World
                           │
          ┌────────────────┼────────────────┐
          │                │                │
       Brushes           Things          Systems
          │                │                │
          │                │        ┌───────┼────────┐
          │                │        │       │        │
          │                │      Logic     AI     Other
          │                │
          └────────────────┼────────────────┘
                           │
                        Renderer
```

The editor can therefore inspect and modify objects that are also meaningful to the runtime.

This is particularly useful for an engine intended for experimentation: the boundary between **designing a system** and **observing the system running** is deliberately small.

---

## Runtime Systems

The unified world is consumed by several independent runtime subsystems.

These include:

- **Rendering** — OpenGL 3.3 rendering, visibility/culling, lighting and other visual systems.
- **Logic** — entity I/O, triggers, timers, logic gates and other gameplay behaviour.
- **MonsterAI** — AI behaviour and node-based navigation.
- **Physics / collision** — runtime spatial interaction and movement.
- **Player systems** — player input, movement and camera behaviour.
- **Portal rendering** — runtime non-Euclidean world connections.
- **Plugin systems** — extensions that can participate in the editor and/or runtime.
- **Global state** — persistent key/value data capable of surviving level changes.

These systems operate against the live world rather than waiting for a separately compiled scene.

---

## Multithreaded Runtime

Although Fio uses a unified world representation, this does not mean every operation runs on a single execution path.

Runtime subsystems are separated so that expensive or independent work can be performed without unnecessarily blocking the rendering path.

The architecture therefore combines:

```text
Unified World State
        │
        ├── Render pipeline
        ├── Logic
        ├── MonsterAI
        ├── Physics
        ├── Player/input
        └── Other runtime systems
```

with subsystem-specific execution and update responsibilities.

The important distinction is:

> **Fio shares world state; it does not require every subsystem to share the same execution thread.**

This allows the engine to retain the benefits of a unified runtime while still separating expensive simulation work from rendering.

---

## Why This Architecture Matters

The absence of a mandatory compile/bake pipeline is not simply a convenience feature.

It affects how Fio is designed.

### Faster iteration

Changing a level does not require rebuilding a separate runtime representation before testing it.

```text
Change → Play → Observe → Change → Play
```

is the intended workflow.

### Lower preprocessing overhead

Fio does not need to spend time generating large offline databases simply to make a world executable.

This is especially relevant to Fio's efficiency-first design and its target hardware, including low-power ARM systems.

### Lower duplication

Maintaining separate editor and runtime representations can require converting and synchronising the same information multiple times.

Fio instead keeps the native world representation available to both sides.

### Better experimentation

Fio is intended as an engine for experimentation and rapid world-building.

Removing the compile barrier means systems can be changed, tested and observed immediately.

### Dynamic worlds

A world does not have to be treated as immutable after a build step.

Runtime systems can operate on world data while the engine retains the ability to manipulate that data through its editor and tools.

---

## What Fio Gives Up

The absence of an offline compilation pipeline is an intentional trade-off.

A traditional engine may spend substantial time preprocessing a level so that runtime operations become extremely cheap.

Fio instead performs more work at runtime where appropriate.

This means Fio does not attempt to solve every performance problem by generating increasingly large amounts of precomputed data.

Instead, it relies on:

- efficient runtime algorithms
- frustum culling
- selective simulation
- NumPy-based batch processing where appropriate
- GPU rendering
- subsystem separation
- avoiding unnecessary allocations and conversions
- runtime portal calculations

The architecture is therefore optimized around **fast iteration and efficient runtime computation**, rather than maximum possible preprocessing.

---

## Persistence and Packaging

The lack of a compile stage does not mean Fio cannot create distributable projects.

Fio can package a project into a `.fiopak` archive containing the required level and associated assets.

Packaging is a **distribution step**, not a mandatory compilation step.

Conceptually:

```text
                 Development
                     │
              ┌──────┴──────┐
              │             │
            Edit           Play
              │             │
              └──────┬──────┘
                     │
                 Same World
                     │
                     ▼
                Package
                 (.fiopak)
                     │
                     ▼
               Distribution
```

The package contains the resources required to run the project; it does not represent an intermediate compiled level format that must be generated before every play session.

---

## Design Philosophy

Fio's runtime architecture can be summarised as:

> **The level is already a runtime world.**

There is no fundamental conversion from "editor world" into "game world".

The editor creates and modifies the same kinds of objects that the runtime systems consume.

This is the architectural foundation for Fio's **instant iteration** workflow:

```text
               FIO
                │
        ┌───────┴───────┐
        │               │
      EDIT             PLAY
        │               │
        └───────┬───────┘
                │
          Shared World
                │
       ┌────────┼────────┐
       │        │        │
    Renderer  Logic      AI
       │        │        │
       └────────┼────────┘
                │
             Runtime
```

Fio deliberately chooses to keep this loop short.

**There is no compile step between designing the world and running it because the world being designed is already the world being run.**