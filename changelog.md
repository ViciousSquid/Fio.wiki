### v2.0.0.0 | MILESTONE 5

* New: Convex polyhedra Brushes and scissor (clip) tool
* New: Per-face surface inspector
* New: `cig` pickup
* Fixed: Portal rendering bug
* All hot code paths optimised to fuck



---------
### v1.3.2.0 | MILESTONE 4

* Dynamic lights cast cubemap shadows
* New: water volume physics
* Improved terrain generation speed via NumPy batching
* Fixed OpenGL crash when loading/generating terrain
* NPCs can hear nearby sounds and will investigate them
* Fixed: Linked Portal yaw/pitch/roll orientation
* Portals now use frustum culling (FPS gains)


---------

### v1.3.1.0

* NEW: [LogicKeyValueStore](https://github.com/ViciousSquid/Fio/wiki/LogicKeyValueStore) - stores data across level changes<br>
_Store up to 25 key/value pairs in any map, load them back in other maps_

**Optimisations:**

* Vectorized brush frustum culling with NumPy instead of a per-brush Python loop
* Cached the collision-brush list instead of rebuilding it every tick 
* Precomputed trigger/pickup/level-changer/monster entity lists instead of rescanning all brushes/things every tick
* Cached mover/door brush lists and normalized direction vectors once instead of every tick
* AI now iterates a precomputed monster list/id-map instead of scanning every entity in the level each tick
* Batched spatial-grid/monster-ray debug draws into one draw call instead of one per edge/ray.
* Memoized monster sprite texture-key strings instead of rebuilding the same string every frame.

---------

### v1.3.0.0

* NEW: [Autocaulk](https://github.com/ViciousSquid/Fio/wiki/Autocaulk) Tool
* Optimised Renderer _(improved batching, less drawcalls)_
* Selecting `<None>` as shader type will now properly revert a brush
* Fixed an issue where the Play button could show wrong state
* Monster AI improved and **runs in separate thread**:
  * Increased size of monster hitboxes
* **Improved** Asset and Model Browsing with `☰` button
* **Improved** Property editor (faster)
* **Improved** [scene hierarchy](https://github.com/ViciousSquid/Fio/wiki/Scene-Hierarchy) with Overview
* **Improved** 2D view with better labels
* **Improved** procedural level generator algorithm
* "Save layout" , "Restore layout", "Reset layout"
* Taskbar and Dock icons for Mac/Windows binaries
* Fixed a bug causing CSG subtractions to fail
* PyGame now handles audio and gamepad
* GLB support


-----------

### v1.2.6.51 | MILESTONE 3

* [`Fiopak`](https://github.com/ViciousSquid/Fio/wiki/.fiopak-archive) import and export now fully working
* **UI and UX improvements**
* New Tools menu
* Improved Asset Browser with `Maps` and `Packages` view
* Improved performance of property editor
* Bug fixes and code cleanup
* OBJ loader improvements

-----------

### v1.2.6.31

* NEW: [Procedural Liminal map generator](https://github.com/ViciousSquid/Fio/wiki/Procedural-level-generator) (Tools Menu)<br>
_Automatically makes playable maps with one click!_

-------------------------

### v1.2.6.30

* NEW: [Split-screen](https://github.com/ViciousSquid/Fio/wiki/Split%E2%80%90Screen) during Play Mode (console command `ss` or press F9)<br>
_Player 2 is controlled with the cursor keys or attached gamepad_

---------------------------

### v1.2.6.2

* Fixed a bug where `.fiopak` files sometimes became corrupted on export
* Partial implementation of split-screen mode (coming soon)

---------------------------

### v1.2.6.1

* Fixed: LogicSpawner was not spawning Monsters
* Added `Spawner_Test` map

---------------------------

### v1.2.6.0 | MILESTONE 2

* BETA: **World [Portal](https://github.com/ViciousSquid/Fio/wiki/Portal)** entity _(Prey 2006 style)_ for Non-Euclidean level design
* `Portal_Test` maps to demonstrate new functionality
* NEW: Fullscreen mode (F12 during Play mode)
* NEW: Levels and assets can be packaged into a [`.fiopak`](https://github.com/ViciousSquid/Fio/wiki/.fiopak-archive) archive for sharing
* NEW: "Play Game Package" for launching `.fiopak` archives
* NEW: `tools/fio_to_map.py` converts Fio .json levels to Quake/Valve 220 map format
* Selected brushes/entities can be nudged with the arrow keys; Hold Shift to nudge **5x**
* 2D view camera now updates during Play mode
* Fixed some flickering on Adreno GPU when using dual monitors
* Fixed mover distances decreasing by 'lip' value each cycle
* Improved monster hit detection
---------------------------


### v1.2.5.5 | MILESTONE 1


* NEW: [Camera](https://github.com/ViciousSquid/Fio/wiki/Camera) and [Spawner](https://github.com/ViciousSquid/Fio/wiki/Spawner) entities
* FIXED: `Preview Movement` button for doors/movers
* Movers can move between [PathNodes](https://github.com/ViciousSquid/Fio/wiki/PathNodes)
* Teleporter brushes are fully working

---------------------------

### v1.2.5.1 to 1.2.5.3

* Removed duplicate `obj_loader.py`
* Fixed: Missing drawing calls for Face Mode overlay
* Fixed: `Monster.get_sprite_path` was doing filesystem stats every render frame
* Fixed [Monster](https://github.com/ViciousSquid/Fio/wiki/Monster) sprite-path resolution caching
* Fixed: Qt Crashes on macOS _(thanks **zc1036**)_
* Working macOS binary!

---------------------------

### v1.2.5.0

* NEW: [`PathNode`](https://github.com/ViciousSquid/Fio/wiki/PathNodes) entity for monster, movers and teleporters
* NEW: [`SpatialGrid`](https://github.com/ViciousSquid/Fio/wiki/Spatial-Grid) (_console command `sg`_)
* NEW: `variant` per monster type
* NEW: Real-time 2D view updates during Play Mode
* NEW: `notarget` console command - player invisible to monsters
* NEW: `engine/monster_ai.py` file
* Connections are visible by default
* Engine Performance optimisations


---------------

### v1.2.4.0

* NEW: Monster improvements and AI
* NEW: monster debugging in console
* NEW: Moving lights (see `maps/dLight_Test.json`)
* NEW: mouse-sculpting mode for Terrain
* FIXED: Broken I/O imports
* FIXED: Glow brushes
* Added second weapon type (shotgun)
* Improved property editor flags, pickup types
* Resized/tidied/replaced some sprites and backported them
* Named brushes can be triggered by I/O (show/hide, change colour, non-solid)<br>
_Hidden brushes have **zero** render calls_

---------------

### v1.2.0.0_stable

* NEW: Monster entity (Very basic, no AI - work in progress)
* NEW: Logic Graph Editor (**CTRL-L**) for visual scripting
* NEW: Logic Wizard (**CTRL-SHIFT-W**) To create quick logic (25 examples)
* FIXED YZ view dragging behaviour (was upside down!)
* FIXED frame pacing race condition (was causing flickering)
* Updated property editor layout
* Improved terrain editor: heightmaps, mouse-sculpting
* Entities now use internal UUIDs — I/O connections survive renames
* Property types preserved in save files (no more stringifying numbers/bools)
* Map format bumped to v3 (fully backwards compatible with v2/v1)
* Performance optimisations in logic_thread and renderer

---------------

### v1.1.0.0

* New [`levelchanger`](https://github.com/ViciousSquid/Fio/wiki/LevelChanger) entity
* Improved error handling
* Added renderer-related console commands
* Refactored level loading system - utilizes signals for safer state transitions
* Partial implementation of Monster entity
* Improvements to I/O system robustness
* FIXED?: [Logic gates](https://github.com/ViciousSquid/Fio/wiki/Logic-Entities) ([3](https://github.com/ViciousSquid/Fio/issues/3))

---------------


### v1.0.17.0

* Implemented explicit mixed-precision shader qualifiers: `highp` for vertex positions and `mediump` for lighting/colour calculations.
* Extended console_commands.py
* Improved console with `help` command

---------------


### v1.0.16

* NEW: [console](https://github.com/ViciousSquid/Fio/wiki/Debug-console) (~ to toggle)
* Stable but needs proper optimisation
* Summarised all files in /editor and /engine folders

---------------

### v1.0.15.0

* Optimised shaders
* Behind the scenes changes to prepare for Deferred Rendering path
* High DPI support

---------------

### v1.0.14.0

* Engine optimisations for ARM CPUs
* `#version 330 core` shaders

---------------

### v1.0.13.0

* Initial (beta) support for Gun pickup
* Half-Life 2 style Entity I/O system & debugger
* Recent File history, Auto-saving
* Logic Entities (timers, gates and switches)
* Textures can now be applied to individual faces

---------------


### v1.0.12.5

* Increased terrain gen limits by 16x
* Improvements to texturing/tinting brushes
* Geometry and terrain looks good even with no textures (lo-fi feel)

  ---------------

### v1.0.12.0  |  Verdant_Meadow

* Improved renderer
* Added terrain generator and UI
* Finalised UI layout

  ---------------


### v1.0.11.0  |  Delicious-Toast

* First non-beta release
* Added Toast notification area to UI

  ---------------

```

I remember waiting for hours to run BSP, VIS and RAD on a map, 
Goal: brute-force it in real time using Snapdragon/Adreno 8CX


```


