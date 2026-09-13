# Tools Menu > Procedural Generator

<img src="https://github.com/user-attachments/assets/41fe367d-34dc-4ae6-89ac-35d794f80385" width="850">

Procedurally generates **fully-playable liminal spaces** with customisable world size, rooms, monsters and health pickups.

Every generation produces a different layout unless a fixed random seed is supplied.

Generated maps are normal Fio maps: after generation, you can immediately **PLAY** them or edit the result like any other map, including adding, removing or modifying brushes and entities.

- Click **PLAY** to play the generated level immediately
- Or edit the generated map as required

---

## How It Works

The generator uses a **grid-based procedural layout algorithm** followed by a geometry-generation pass.

The basic pipeline is:

```text
World parameters
       ↓
64×64 logical grid
       ↓
Room placement
       ↓
A* corridor generation
       ↓
Dead ends / variation
       ↓
Brush generation
       ↓
Gameplay entities
       ↓
Playable Fio map
```

The important distinction is that the generator first decides **where the player can move**, then converts that layout into Fio brush geometry.

---

## Algorithm Overview

### 1. Create the grid

The world is divided into logical cells measuring **64×64 world units**.

The grid initially starts completely solid:

```text
████████████
████████████
████████████
████████████
```

Rooms and corridors are then carved out of this solid space.

This makes the generated layout effectively a **carved-out navigable region** rather than a collection of walls placed into an empty world.

### 2. Place rooms

Rectangular rooms are randomly placed within the grid.

Room dimensions can be configured using the minimum and maximum room-size parameters.

Each room also receives a procedurally selected ceiling height, adding vertical variation to otherwise grid-based layouts.

### 3. Connect the rooms

Rooms are connected using **A\* pathfinding**.

The generator can insert random waypoints between rooms before calculating the path. This prevents every connection from simply taking the most direct route.

The resulting paths are widened by carving the neighbouring cells around the A* path.

This produces proper corridors rather than single-cell-wide paths.

If an A* connection cannot be found, the generator has a direct-line fallback so that rooms do not remain disconnected.

### 4. Add dead ends

After the main rooms have been connected, the generator adds several randomly selected dead-end paths.

These provide:

- More varied navigation
- Exploration branches
- Ambush locations
- Additional spaces for gameplay entities

Dead ends are therefore part of the level design rather than generation failures.

---

## Geometry Generation

Once the logical layout has been established, the generator converts the grid into ordinary Fio brush geometry.

It generates:

- Floors
- Ceilings
- Walls
- Room-specific ceilings
- Corner/pillar geometry

### Floors and ceilings

A large ground brush and global ceiling brush provide the basic enclosure.

Visible surfaces receive the selected floor texture while unnecessary faces use `NODRAW`.

Individual rooms can also receive their own ceiling heights.

### Walls

For every open cell, the generator examines its four neighbours.

If a neighbouring cell is solid, or lies outside the generated area, a wall is created along that boundary.

Only the surface facing the playable area needs to be visible; other faces use `NODRAW`.

### Corner geometry

A separate pass examines the grid vertices where multiple cells meet.

This adds corner/pillar geometry where required to close gaps at:

- Convex corners
- Concave corners
- Diagonal junctions
- Perpendicular wall intersections

This prevents the generated level from having visible gaps between otherwise correctly generated wall sections.

---

## Multi-Floor Generation

The generator also supports vertically layered spaces.

The procedural system includes support for:

- Upper floors
- Mezzanines
- Stairs
- Configurable step rise and tread dimensions
- Upper-floor headroom

This allows generated maps to extend beyond a single flat floor while retaining the same underlying grid-based layout approach.

---

## Gameplay Population

The generator produces a **playable level**, not just procedural architecture.

Generated maps can contain:

- Ambient lights in rooms
- Player start point
- Optional monsters
- Optional health pickups
- Exit/level-change portal

Monsters can be flying or humanoid.

Health pickups are positioned with consideration for monster placement rather than simply being dumped at arbitrary coordinates.

This means the procedural layout directly affects gameplay: rooms, corridors and dead ends become potential combat, exploration and reward spaces.

> **The goal is a playable procedural level, not merely a random maze.**

### Exit Portal

The generator can create an exit portal / level changer.

**Currently broken.**

---

## Randomness and Reproducibility

Normally, generating a map produces a new layout.

However, the generator supports a fixed random seed:

```text
--seed 123
```

Using the same generation parameters and seed allows the same procedural result to be reproduced.

This is useful for:

- Testing
- Bug reproduction
- Sharing specific generated layouts
- Comparing generator changes
- Creating deterministic examples

Therefore, generated maps are **random by default, but reproducible when seeded**.

---

## CLI Generator

The command-line version:

```text
tools/procedural_map_gen.py
```

runs the same core map-generation logic without the editor UI and saves the generated map directly as JSON.

Basic example:

```bash
python tools/procedural_map_gen.py -o my_map.json --size large --room-count 18
```

### Options

```text
usage: procedural_map_gen.py -o OUTPUT [options]

Required:
  -o OUTPUT, --output OUTPUT   Output JSON file

Map size:
  --size {small,medium,large}  Preset (default: medium)
  --width WIDTH                Custom width (ignored if --size used)
  --height HEIGHT              Custom height

Room generation:
  --room-count N               Target rooms (8-24, default: 14)
  --min-room N                 Min room size in units (default: 256)
  --max-room N                 Max room size in units (default: 384)

Textures:
  --wall-tex NAME              Wall texture file (default: default.png)
  --floor-tex NAME             Floor texture file (default: default.png)

Monsters:
  --spawn-monsters             Enable monsters (default: on)
  --no-spawn-monsters          Disable monsters
  --monster-count N            Number of monsters (default: 4)

Health pickups:
  --spawn-health               Enable health (default: on)
  --no-spawn-health            Disable health
  --health-count N             Number of health items (default: 6)

Random seed:
  --seed N                     Fixed seed for reproducible maps
```

### Full Example

```bash
python tools/procedural_map_gen.py -o map_seed123.json \
    --width 4096 --height 4096 \
    --room-count 20 \
    --min-room 320 --max-room 512 \
    --monster-count 8 \
    --health-count 10 \
    --seed 123
```

---

## Design

The generator is deliberately based on relatively simple systems:

- A regular logical grid
- Rectangular rooms
- A* pathfinding
- Random waypoints
- Dead-end carving
- Boundary-based wall generation
- Deterministic brush construction
- Procedural gameplay population

The resulting complexity comes from **combining these systems**, rather than from a complicated procedural-mesh algorithm.

The generator can therefore be thought of as a **procedural level compiler**:

> **Generate a navigable topology, then compile that topology into ordinary Fio geometry and gameplay entities.**

Once generated, the result is no different from a hand-authored Fio map from the editor's point of view. It can be played, inspected and modified normally.

---

Information on the structure of generated map files is available on the [Map Format](https://github.com/ViciousSquid/Fio/wiki/Map-format-(.json)) page.