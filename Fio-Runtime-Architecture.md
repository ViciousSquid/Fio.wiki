# Fio Architecture

Fio uses a **unified world and runtime architecture** in which the world being edited is also the world that is executed.

Fio does not treat the editor as a separate authoring application that produces a compiled game scene. The editor, simulation systems and renderer operate on the same live world.

This is a deliberate architectural choice intended to preserve **instant iteration**, retain the immediacy of classic CSG editors, and avoid unnecessary preprocessing and representation changes on low-power hardware.

The result is not simply an editor with a play mode. Fio's editor is the primary interface to an underlying **world simulation engine**.

> **The map is the program. The editor is the engine.**

---

## Overview

The basic Fio architecture is:

```text
                         FIO
                          │
                  ┌───────┴───────┐
                  │   World State  │
                  └───────┬───────┘
                          │
        ┌─────────────────┼─────────────────┐
        │                 │                 │
     Geometry          Entities           State
        │                 │                 │
        └─────────────────┼─────────────────┘
                          │
                    ENGINE CORE
                          │
       ┌──────────────────┼──────────────────┐
       │                  │                  │
    Spatial           Simulation          Gameplay
    Systems             Systems            Systems
       │                  │                  │
       ├──────────────┐   │   ┌──────────────┤
       │              │   │   │              │
    Culling        BigWorld │ LogicState     I/O
       │          Residency │              │
       └──────────────┬─────┴──────────────┘
                      │
               Numerical Core
                  / NumPy
                      │
             ┌────────┴────────┐
             │                 │
          Renderer           Editor
             │                 │
             └────────┬────────┘
                      │
                    Play
```

The important architectural property is that these are not separate representations of a level.

The editor modifies the world.

The simulation operates on the world.

The renderer renders the world.

The spatial systems index the world.

Gameplay systems modify the world.

When Play is activated, Fio does not export the level into another engine. **The world continues running.**

---

# The World Is the Runtime

Fio treats a world as more than geometry.

A Fio world contains, among other things:

* geometry
* entities
* spatial relationships
* physical state
* gameplay state
* LogicState
* I/O connections
* simulation state
* residency information
* rendering information
* paths and navigation data
* portals

The editor operates directly on this world.

When Play is activated, the engine systems begin operating on that same world.

Conceptually:

```text
                         WORLD
                           │
          ┌────────────────┼────────────────┐
          │                │                │
       Geometry         Entities           State
          │                │                │
          └────────────────┼────────────────┘
                           │
                     ENGINE SYSTEMS
                           │
       ┌───────────────────┼───────────────────┐
       │                   │                   │
    Spatial            Simulation           Gameplay
    Systems              Systems             Systems
       │                   │                   │
       └───────────────────┼───────────────────┘
                           │
                    Numerical Processing
                           │
                 ┌─────────┴─────────┐
                 │                   │
              Editor              Renderer
```

There is therefore no fundamental conversion from an **editor world** into a separate **game world**.

---

# The Unified Runtime

Fio is designed around the principle that **the editor and engine are two views of the same running world**.

During editing, the world contains its geometry, entities, logic objects, paths, portals and other world data.

When Play is activated, runtime systems begin operating on that world.

There is no mandatory requirement to:

1. Export the level.
2. Convert it into another scene format.
3. Compile the geometry.
4. Build a visibility database.
5. Bake lighting.
6. Generate a separate runtime scene.
7. Deserialize a compiled scene.
8. Launch a separate game executable.

The intended workflow is therefore:

```text
Edit → Play → Observe → Edit → Play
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

This is one of the fundamental characteristics of Fio.

---

# Why There Is No Mandatory Compile Stage

Traditional game pipelines often perform substantial preprocessing before a level can be played.

Examples include:

* BSP construction
* visibility/PVS generation
* lightmap baking
* static geometry conversion
* navmesh baking
* asset importing
* scene serialization
* runtime-specific spatial structure generation
* other offline optimisation passes

These techniques can be useful, particularly for static content, but they create a distinction between **what the designer edits** and **what the game executes**.

Fio deliberately does not make that distinction fundamental to its world architecture.

The world remains directly usable by the engine.

A brush created or modified in the editor remains part of the world.

An entity added to the map can immediately participate in runtime systems.

A LogicState value can immediately affect gameplay.

An I/O connection can immediately trigger another entity.

A portal remains a portal in the live world.

The result is:

```text
                         World
                           │
          ┌────────────────┼────────────────┐
          │                │                │
        Editor          Simulation       Renderer
          │                │                │
          └────────────────┼────────────────┘
                           │
                      Same World
```

---

# Runtime Computation Instead of Mandatory Baking

Fio deliberately prefers **runtime computation where practical** over making offline preprocessing a prerequisite for execution.

This does not mean that Fio refuses to calculate or cache anything.

Runtime systems still maintain indexes, spatial structures, cached information and other data required for efficient execution.

The distinction is that these structures are part of the **engine's live operation**, rather than a mandatory compiled representation that replaces the authored world.

This is particularly important for dynamic worlds and experimental systems.

A world can change while the engine is running without requiring the entire world to pass through a separate compilation pipeline.

---

# Rendering Without Offline Visibility Compilation

Fio's renderer performs visibility decisions at runtime.

This includes mechanisms such as:

* frustum culling
* distance culling
* spatial queries
* portal rendering
* runtime camera and clipping calculations
* dynamic lighting and shadows

Fio's world portals use runtime rendering techniques including stencil-buffer masking and oblique near-plane clipping.

They do not require BSP construction or offline VIS/PVS compilation.

Consequently, Fio does not require a pipeline such as:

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

Instead:

```text
World
 ↓
Spatial / Visibility Systems
 ↓
Runtime Renderer
```

This is particularly important for **non-Euclidean worlds**, where portals can connect locations that have no conventional spatial relationship.

---

# The Spatial Engine

Spatial processing is a foundational part of Fio's engine core.

The spatial system provides the locality information required by multiple subsystems.

It supports operations such as:

* visibility
* frustum and distance culling
* entity lookup
* spatial queries
* physics locality
* simulation locality
* BigWorld residency
* other distance-aware engine operations

The spatial system is therefore not simply a rendering optimisation.

It provides shared infrastructure for the world simulation.

Conceptually:

```text
                     Spatial System
                           │
          ┌────────────────┼────────────────┐
          │                │                │
       Visibility        Queries          Culling
          │                │                │
          └────────────────┼────────────────┘
                           │
                       BigWorld
                           │
              ┌────────────┼────────────┐
              │            │            │
             NEAR        ACTIVE       DISTANT
              │                         │
              └───────────┬─────────────┘
                          │
                       DORMANT
```

BigWorld builds on this spatial infrastructure to control simulation residency.

---

# BigWorld and Simulation Residency

Fio's large-world architecture does not require every entity to receive identical processing at all times.

BigWorld provides distance-aware simulation management using residency states such as:

* **NEAR**
* **ACTIVE**
* **DISTANT**
* **DORMANT**

These states determine how much processing a world object or region requires based on its relationship to the active simulation.

The purpose is not merely to hide distant geometry.

BigWorld is a **simulation system**.

A distant object may still exist as part of the world while receiving substantially less active processing than an object close to the player.

This allows large worlds to be treated as a **simulation locality problem**, rather than simply a rendering problem.

---

# The Numerical Core

Fio increasingly uses a **data-oriented numerical core** for workloads that benefit from bulk processing.

Large collections of homogeneous numerical data can be represented as dense arrays and transformed together using NumPy.

The principle is:

> **Don't make the CPU repeatedly perform work that can be expressed as a bulk data transformation.**

This is particularly useful for operations involving large collections of spatial or numerical data, including:

* distance calculations
* distance culling
* spatial processing
* transformations
* entity indexing
* physics synchronisation
* bulk world-state operations

For example, instead of repeatedly processing thousands of objects individually:

```text
Python
  │
  ├── object 1
  ├── object 2
  ├── object 3
  ├── ...
  └── object N
```

Fio can represent suitable homogeneous data as arrays:

```text
                 Dense World Data
                       │
             ┌─────────┼─────────┐
             │         │         │
             X         Y         Z
             │         │         │
             └─────────┼─────────┘
                       │
                    NumPy
                       │
                 Bulk Operation
                       │
                  Updated Data
```

This does **not** mean that every Fio object becomes an array.

Scalar Python remains appropriate for:

* small numbers of objects
* irregular workloads
* highly stateful gameplay
* editor operations
* object-specific behaviour
* operations where vectorisation provides no benefit

Fio therefore uses data-oriented processing where the workload actually benefits from it rather than attempting to make the entire engine array-based.

---

# Logic and Gameplay

Gameplay is built from world-native systems rather than requiring a separate scripting virtual machine.

The primary mechanisms include:

* Entity I/O
* LogicState
* logic gates
* relays
* timers
* triggers
* movers
* doors
* physics
* props
* pathfinding
* player systems

Entity I/O provides a composable event and control mechanism between world objects.

LogicState provides persistent, typed state attached to individual world objects.

A simplified gameplay flow is:

```text
Event
  ↓
Entity I/O
  ↓
Target Entity
  ↓
LogicState Operation
  ↓
State Change
  ↓
I/O / Gameplay Consequence
```

This allows gameplay behaviour to emerge from combinations of relatively small world-native systems rather than requiring a central quest or scripting runtime.

---

# LogicState

LogicState is part of the engine's world-state model.

It provides object-local persistent state with typed values including:

* strings
* integers
* floats
* booleans
* null
* UUIDs

Operations include mechanisms such as:

* Set
* Get
* Compare
* Exists
* Missing
* Increment
* Add
* Clamp

LogicState replaced the earlier `LogicKeyValueStore` architecture.

The important distinction is that state belongs naturally to the world object that owns it.

A gameplay system can therefore maintain state without requiring a separate global scripting database.

---

# Entity I/O

Entity I/O acts as a composable gameplay layer.

Entities can send inputs to other entities, allowing world behaviour to be constructed from relationships between objects.

Fio also preserves the **original activator** as an I/O event propagates through the system.

This allows downstream entities to know which object or actor originally caused an event rather than only seeing the immediately preceding relay.

Entities can additionally opt out of I/O participation through the per-entity **I/O enabled** setting.

The resulting model is:

```text
Activator
    │
    ▼
Source Entity
    │
    │ I/O
    ▼
Target Entity
    │
    ├── LogicState
    ├── Behaviour
    └── Further I/O
```

This provides a lightweight gameplay composition mechanism without requiring conventional per-frame map scripting.

---

# Physics, Movers and Other Simulation

Not every runtime subsystem needs to execute at the same frequency.

Fio separates subsystem responsibilities according to their requirements.

For example:

```text
Logic / World Events
        │
       60 Hz
        │
        ▼
   Gameplay State


Physics / Movers
        │
       30 Hz
        │
        ▼
 Physical Simulation
```

The exact execution frequency is a subsystem concern rather than a requirement that the entire engine tick identically.

This allows simulation work to be matched to its actual temporal requirements while keeping higher-frequency systems responsive where necessary.

---

# Shared World State Does Not Mean One Execution Thread

A unified world does not imply that every system executes sequentially on one thread.

Fio separates subsystem execution responsibilities where appropriate.

Conceptually:

```text
                       World State
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
     Renderer          Simulation          Gameplay
        │                  │                  │
        │          ┌───────┼────────┐         │
        │          │       │        │         │
        │        Physics BigWorld  AI         │
        │                                      │
        └──────────────────┬───────────────────┘
                           │
                      Shared World
```

The important distinction is:

> **Fio shares world state; it does not require every subsystem to share the same execution path.**

This allows rendering, simulation, gameplay and other systems to have appropriate update responsibilities without abandoning the unified-world architecture.

---

# Runtime Systems

The unified world is consumed by several engine subsystems.

These include:

### Rendering

OpenGL 3.3 Core rendering, lighting, shadows, fog, portals, frustum culling and distance culling.

### Spatial Systems

Spatial indexing, queries, visibility support, distance calculations and locality information used by other engine systems.

### Simulation

Physics, movers, doors, triggers, timers and other runtime world behaviour.

### Gameplay

Entity I/O, LogicState, logic gates, relays, props and other composable world systems.

### BigWorld

Distance-aware simulation residency and large-world entity management.

### AI and Navigation

AI behaviour and node-based navigation.

### Player Systems

Input, movement, camera behaviour and player/world interaction.

### Portal Rendering

Runtime non-Euclidean connections between arbitrary locations.

### Plugins

Extensions that can participate in the editor, world model and/or runtime.

These systems operate against the live world rather than waiting for a separately compiled scene.

---

# Editor and Engine

The editor is not merely a front-end placed on top of a finished engine.

It is one of the primary interfaces through which the engine's world is created and manipulated.

This produces a deliberately short loop:

```text
                 FIO WORLD
                     │
            ┌────────┴────────┐
            │                 │
          EDIT              PLAY
            │                 │
            └────────┬────────┘
                     │
               Same World
                     │
          ┌──────────┼──────────┐
          │          │          │
       Spatial    Simulation  Gameplay
          │          │          │
          └──────────┼──────────┘
                     │
                  Renderer
```

The editor therefore remains central to Fio's identity even though the architecture underneath it has become a full real-time world engine.

Fio did not move away from an editor-first philosophy.

Instead, the editor architecture was progressively extended until the machinery underneath it became the engine core.

---

# Why This Architecture Matters

The unified architecture affects almost every part of Fio.

## Faster iteration

Changing a world does not require rebuilding a separate runtime representation before testing it.

```text
Change → Play → Observe → Change → Play
```

is the intended workflow.

## Less mandatory preprocessing

Fio does not require large offline databases simply to make a world executable.

This is particularly relevant to Fio's efficiency-first design and its target hardware, including low-power ARM systems.

## Less representation duplication

A conventional pipeline may maintain separate authored, imported, compiled and runtime representations.

Fio instead keeps the native world representation at the centre of the architecture.

Runtime structures may still be created or cached where they improve performance, but they do not replace the world as the authoritative representation.

## Better experimentation

World systems can be changed and immediately observed.

There is no compile barrier between designing a system and testing it.

## Dynamic worlds

The world is not fundamentally treated as immutable after a build step.

Runtime systems can modify world state while the editor and engine continue to operate on that same world.

## Large-world simulation

Spatial locality and BigWorld residency allow Fio to avoid treating every entity in a large world as equally active.

## Efficient numerical processing

Where workloads contain large amounts of homogeneous numerical data, Fio can move the work into bulk NumPy operations rather than repeatedly performing equivalent Python-level operations.

---

# What Fio Gives Up

The absence of a mandatory offline compilation pipeline is an intentional trade-off.

A traditional engine can spend substantial time preprocessing a level so that certain runtime operations become extremely cheap.

Fio instead performs more computation at runtime where appropriate.

Fio therefore does not attempt to solve every performance problem by generating increasingly large amounts of precomputed data.

Instead it relies on a combination of:

* efficient runtime algorithms
* spatial indexing
* frustum culling
* distance culling
* BigWorld simulation residency
* selective simulation
* NumPy-based batch processing where appropriate
* GPU rendering
* subsystem separation
* runtime portal calculations
* avoiding unnecessary allocations and conversions

The architecture is therefore optimised around **fast iteration and efficient runtime computation**, rather than maximum possible offline preprocessing.

---

# Persistence and World Representation

Fio's persistent world representation is separate from the transient numerical structures used to accelerate execution.

World data can be represented and persisted in a human-readable form while runtime systems may maintain additional structures optimised for execution.

Conceptually:

```text
                  Persistent World
                        │
                      JSON
                        │
                        ▼
                   Live World
                        │
          ┌─────────────┼─────────────┐
          │             │             │
       Objects       Spatial       Numerical
                      Indexes        Arrays
          │             │             │
          └─────────────┼─────────────┘
                        │
                    Runtime
```

This distinction is important.

The persistent representation is concerned with **saving and loading the world**.

Runtime structures are concerned with **executing the world efficiently**.

Fio does not need to save its transient numerical arrays as the authoritative world format merely because those arrays may be faster for a particular runtime operation.

---

# Packaging

The lack of a compile stage does not mean Fio cannot create distributable projects.

Fio can package worlds and their associated resources into `.fiopak` archives.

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

The package contains the resources required to run the project.

It is not an intermediate compiled level representation that must be regenerated before every play session.

---

# Design Philosophy

Fio's architecture can be summarised as:

> **The level is already a runtime world.**

The editor does not author a fundamentally different object from the one the engine runs.

Instead, Fio maintains a live world and exposes different systems for creating, inspecting, simulating and rendering it.

The architectural progression can be thought of as:

```text
Radiant-inspired Editor
          │
          ▼
Unified World Editor
          │
          ▼
Live World Runtime
          │
          ▼
Consolidated Engine Core
          │
          ▼
Fio — The World Machine
```

The engine core brings together:

```text
                    WORLD
                      │
       ┌──────────────┼──────────────┐
       │              │              │
    Geometry       Entities         State
       │              │              │
       └──────────────┼──────────────┘
                      │
                 Engine Core
                      │
       ┌──────────────┼──────────────┐
       │              │              │
    Spatial       Simulation      Gameplay
       │              │              │
       └──────────────┼──────────────┘
                      │
                Numerical Core
                      │
             ┌────────┴────────┐
             │                 │
          Editor            Renderer
             │                 │
             └────────┬────────┘
                      │
                    PLAY
```

Fio deliberately keeps this loop short.

**There is no mandatory compile step between designing the world and running it because the world being designed is already the world being run.**
