<img width="413" height="249" alt="SysMon" src="https://github.com/user-attachments/assets/7c23628b-561a-44d6-acc1-feb4114c7dcf" />

A lightweight **System Monitor** overlay for inspecting renderer and runtime performance directly inside the 3D viewport.

SysMon is integrated into `QtGameView` and is available during editor operation. It is designed to have minimal impact on rendering performance through cached statistics, a pre-allocated frame-time buffer, and reusable Qt drawing resources. 

### Display

The compact view shows the current frame timing and FPS:

- `Frame` : Current frame time in milliseconds
- `FPS` : Current frames per second

The expanded view provides additional renderer and runtime statistics, including:

- `Things` : Total number of [entities](https://github.com/ViciousSquid/Fio/wiki/Entities-(Things))
- `Draws` : Renderer draw calls
- `Brushes` : Total global [Brushes](https://github.com/ViciousSquid/Fio/wiki/Basic-concept:--Brushes) and the number currently visible
- `Tris` : Total triangles from world brushes and terrain, with the number currently visible
- `Culled` : Percentage of brushes currently removed by frustum culling
- `VRAM` : GPU video-memory usage when supported by the graphics driver
- `TPS` : Actual ticks per second reported by the [Logic Thread](https://github.com/ViciousSquid/Fio/wiki/Logic-Thread)

Terrain triangles are included in the total and visible triangle counts when a terrain system is present. 

### Frame-Time Graph

The expanded monitor contains a **60-point frame-time graph** showing recent rendering performance.

Frame times are stored in a pre-allocated NumPy ring buffer, allowing new measurements to be recorded in O(1) time without continually allocating or scanning a growing history. The graph automatically scales against the recent maximum frame time. 

### Controls

- **F3** : Toggle SysMon
- **Title bar** : Drag the monitor around the viewport
- **`▶` / `▼`** : Collapse or expand the monitor
- **`[X]`** : Close the monitor

SysMon can be dragged and interacted with during **editor mode**. Its mouse interaction is disabled during play mode so it does not interfere with game input. 

### Always Show

SysMon can be configured to appear automatically when Fio starts through the **Always Show System Monitor (F3)** setting.

When enabled, the monitor is activated and expanded at launch. The corresponding configuration option is `always_show_sysmon`. 

### Performance

SysMon deliberately avoids expensive work in the rendering path:

- Frame times use a pre-allocated 60-sample NumPy ring buffer.
- Maximum frame time is tracked incrementally.
- FPS text is cached and only rebuilt when its displayed value changes.
- Renderer statistics and text are rebuilt once per second rather than every frame.
- Graph `QPoint` objects are pre-allocated and reused.
- QPainter pens and brushes are created once and reused.
- VRAM information is cached rather than queried continuously.

The overlay is drawn directly with `QPainter`; it does not use a separate pixmap cache or raw OpenGL rendering. 

### Source

- `engine/sysmon.py` — SysMon implementation 
- `engine/qt_game_view.py` — viewport integration 
- `editor/SettingsWindow.py` — Always Show configuration 
- `settings.ini` — SysMon and F3 configuration 