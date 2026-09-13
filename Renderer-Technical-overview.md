## Renderer Technical Overview

**OpenGL target:** 3.3 Core Profile  
**Platform baseline:** Snapdragon 8cx / Adreno

Fio uses a forward renderer built around a shared rendering infrastructure. The Qt viewport owns the OpenGL context and frame orchestration, `Renderer_F` implements the forward rendering path, and `BaseRenderer` provides the reusable rendering systems used by the renderer.

### 1. Architecture

```text
QtGameView
    │
    │ owns GL context, viewport and frame orchestration
    ▼
Renderer_F
    │
    │ forward rendering pipeline
    ▼
BaseRenderer
    │
    ├── shaders and uniforms
    ├── textures and VAOs
    ├── terrain
    ├── models and sprites
    ├── water / glass / fog
    ├── portals
    ├── lighting and shadows
    └── editor rendering helpers
```

`QtGameView` creates a 3.3 Core Profile `QOpenGLWidget` with a 24-bit depth buffer and 8-bit stencil buffer.

`Renderer_F` is the current production renderer. Its `render_scene()` method controls the forward rendering pass while inheriting the majority of rendering infrastructure from `BaseRenderer`.

`BaseRenderer` is not an abstract Python ABC, but it defines the common renderer interface and shared implementation. Its `render_scene()` deliberately raises `NotImplementedError`, requiring a concrete renderer to provide the frame composition.

The renderer registry provides a runtime extension point:

```python
_RENDERER_CLASSES = {
    'Forward': Renderer_F,
}
```

`register_renderer()` allows plugins to register additional renderer implementations without modifying the renderer selection code. A future deferred renderer can therefore share the existing infrastructure while providing its own frame composition.

---

## 2. BaseRenderer

`engine/renderer_core.py` contains rendering systems that are independent of the forward rendering strategy.

Major responsibilities include:

| System | Function |
|---|---|
| Shader management | Compilation, loading, hot-reload support and uniform management |
| Textures | Loading, caching and level preloading |
| VAOs | Cube, sprites, grid, gizmos and other reusable geometry |
| Terrain | Terrain shader setup, textures and rendering |
| Models | OBJ and GLB loading and drawing |
| Sprites | Billboard and instanced sprite rendering |
| Water | Animated water surfaces |
| Glass | Transparent/refraction material |
| Fog | Volumetric fog volumes |
| Portals | Stencil-based portal rendering |
| Lighting | Per-frame light upload and lighting state |
| Shadows | Point-light depth cube maps and projected shadows |
| Editor helpers | Gizmos, outlines, face highlights, path nodes and portal wireframes |
| Sorting | Transparent/material/object sorting helpers |
| LOD | Distance-based level-of-detail decisions |
| Statistics | Per-frame render statistics |
| Cleanup | Explicit OpenGL resource destruction |

`BaseRenderer.MAX_LIGHTS` is **32**.

---

## 3. Renderer_F

`engine/renderer_F.py` implements Fio's forward renderer.

Its principal brush passes are:

- `draw_lit_brushes_optimized()`
- `draw_textured_brushes_optimized()`
- `draw_glow_brushes()`

The renderer also handles the frame-level ordering of terrain, portals, brushes, models, shadows, transparent materials and editor overlays.

### Brush rendering

Axis-aligned brushes can use the shared cube VAO. Angled or clipped brushes use their generated convex geometry mesh.

The renderer caches:

- brush model matrices
- normal matrices
- textured brush batches
- generated convex brush GPU meshes

Texture batches group compatible faces by texture to reduce texture-binding and draw overhead.

Convex brush geometry is kept compatible with the same model-matrix and shader infrastructure used by ordinary brushes.

---

## 4. Frame Rendering

`QtGameView` assembles the current render state and invokes:

```python
renderer.render_scene(
    projection,
    view,
    camera_pos,
    brushes,
    things,
    selected_object,
    config
)
```

The forward renderer then performs the appropriate rendering passes for the current editor or play-mode configuration.

The broad order is:

```text
Clear framebuffer
      │
      ├── Editor grid
      │
      ├── Object/material classification
      │
      ├── Terrain
      │
      ├── Portals
      │
      ├── Opaque geometry
      │     ├── Textured brushes
      │     └── Lit/solid brushes
      │
      ├── Glow geometry
      │
      ├── Models
      │
      ├── Shadow rendering
      │
      ├── Transparent/special materials
      │     ├── Triggers
      │     ├── Sprites
      │     ├── Water
      │     ├── Glass
      │     └── Fog
      │
      └── Editor overlays
            ├── Path nodes
            ├── Portal wireframes
            ├── Selection outline
            └── Gizmo
```

The exact passes vary according to render mode and whether Fio is running in editor or play mode.

`QtGameView` can then perform additional viewport/debug rendering and finally draws the 2-D Qt HUD and interface using `QPainter`.

---

## 5. Shader System

Fio's shaders are loaded through `ShaderLoader`. Embedded default shader sources are available through `engine.shaders`, while normal shader files live under `assets/shaders`.

The renderer supports separate shader variants where required by the ARM/Adreno path.

`UniformCache` caches uniform locations for each shader program. Known uniforms can be preloaded when the shader is compiled, preventing repeated `glGetUniformLocation()` calls in rendering hot paths.

The renderer also caches per-frame light uploads so the same light data is not repeatedly uploaded when several draw passes use the same shader.

---

## 6. Lighting

Fio uses forward lighting with a maximum of **32 active lights** uploaded to the renderer.

Lighting information is supplied to the active shader through the renderer's shared light-upload system.

Forward rendering is particularly appropriate for Fio's target hardware because it avoids requiring a large deferred G-buffer while retaining dynamic lighting and material effects.

---

## 7. Portals

Fio uses the OpenGL stencil buffer to render linked portals.

The portal system is bounded by:

```text
MAX_PORTALS = 4
MAX_PORTAL_RECURSION = 1
```

A portal rendering pass generally consists of:

1. Creating the portal aperture mask.
2. Preparing depth for the portal region.
3. Rendering the scene from the linked portal's virtual viewpoint.
4. Drawing the portal rim.

The virtual camera is transformed between the two portal locations and orientations.

Portal recursion is deliberately bounded. Increasing the recursion depth requires additional scene rendering and therefore has a direct performance cost.

The renderer also has special handling for cameras close to or straddling a portal plane.

---

## 8. Shadows

Fio currently contains **two distinct shadow techniques**.

### Point-light shadow maps

Dynamic point-light shadows use depth cube maps.

The renderer supports:

```text
MAX_SHADOW_LIGHTS = 8
SHADOW_MAP_SIZE   = 384 by default
```

Each shadow-casting point light receives a cube-map shadow slot. Shadow resources are cached so an unchanged light does not necessarily require its shadow map to be regenerated every frame.

The shadow-map resolution is configurable and clamped to a supported range.

### Projected shadows

Fio also retains a cheaper projected-shadow technique for floor shadows. A projection matrix is used to project geometry onto the floor plane from a light source.

These are separate from the cube-map point-light shadow system.

Projected shadows can be disabled independently and are disabled by default on ARM systems.

---

## 9. Special Materials

### Water

Water brushes use a dedicated shader and animated normal-map data.

Water properties control characteristics such as:

- opacity
- tint
- reflectivity
- wave enablement
- wave height

Water can render only the upper surface where a brush is configured as a water plane.

### Glass

Glass has its own transparent material path with configurable opacity, distortion, refraction, roughness and Fresnel behaviour.

### Volumetric fog

Fog brushes use a dedicated volumetric shader and a 3-D noise texture.

The renderer supports different fog quality levels, with the lower setting using fewer ray-marching steps for better performance.

---

## 10. Terrain

Terrain is rendered through a dedicated terrain shader rather than being converted into ordinary CSG brush geometry.

This keeps terrain as a separate rendering system while allowing it to coexist with ordinary world brushes.

The terrain renderer supports biome-weighted texture blending and its own terrain-specific buffers and textures.

---

## 11. Models and Sprites

The renderer supports both OBJ and GLB models.

Sprites are rendered as camera-facing geometry and can use per-instance texture assignments.

These systems are shared by the forward renderer rather than being implemented as separate renderer backends.

---

## 12. Level of Detail and Culling

`LODManager` uses squared-distance comparisons to classify objects into:

```text
LOD_FULL
LOD_REDUCED
LOD_CULLED
```

The default LOD thresholds are approximately:

```text
Full:    500 units
Cull:   2000 units
```

The renderer can also trust visibility data supplied by the game/editor systems rather than performing a second complete visibility pass.

`Renderer_F` additionally applies camera-distance culling to the main camera rendering path. Shadow and portal rendering have different visibility requirements and are therefore not treated identically to the main camera pass.

---

## 13. ARM / Adreno Support

Fio targets OpenGL 3.3 Core and includes a dedicated ARM rendering path for Snapdragon/Adreno hardware.

The renderer detects ARM platforms and can select simplified shader variants where appropriate.

ARM-specific considerations include:

- simplified `*_arm` shader variants
- reduced fog quality
- explicit texture filtering
- cached uniform locations
- projected shadows disabled by default

The `arm_mode` setting can also be explicitly configured rather than relying solely on platform detection.

The renderer therefore retains a common OpenGL 3.3 architecture while allowing the shader implementation to be adapted to the constraints of mobile-class GPUs.

---

## 14. Split-Screen and QtGameView

`QtGameView` is responsible for viewport-level orchestration rather than being part of the renderer implementation itself.

When split-screen is active, the viewport divides the OpenGL surface and invokes the renderer separately for each camera.

Each pass receives its own:

- projection
- view matrix
- camera position
- player-specific render state

The same world geometry can therefore be rendered from both player viewpoints without duplicating the underlying world data.

`QtGameView` also owns the Qt-side HUD and debug overlays, which are drawn after the OpenGL world rendering.

---

## 15. Renderer Extension

A new renderer backend can be added through the renderer registration interface.

A deferred renderer, for example, would implement its own `render_scene()` while inheriting common infrastructure from `BaseRenderer`.

Conceptually:

```python
class Renderer_D(BaseRenderer):
    def render_scene(...):
        # G-buffer and deferred lighting pipeline
        ...
```

It can then be registered:

```python
register_renderer("Deferred", Renderer_D)
```

This separates the **rendering strategy** from the common systems that are useful regardless of whether Fio uses forward or deferred rendering.

---

## 16. Performance Design

The renderer contains several deliberate optimisations for Fio's low-power hardware target:

- Cached brush model matrices.
- Cached normal matrices.
- Cached uniform locations.
- Texture batching.
- Convex-geometry GPU mesh caching.
- Per-frame light-upload caching.
- Distance-based LOD.
- Camera-distance culling.
- Cached shadow maps for unchanged lights.
- Explicit ARM shader variants.
- Preloaded level textures.
- Reusable VAOs and buffers.
- Avoidance of unnecessary OpenGL state changes.

The design favours keeping expensive work out of the per-frame hot path while retaining Fio's editor-oriented flexibility.

---

## 17. Key Configuration

| Setting / constant | Default | Purpose |
|---|---:|---|
| `MAX_LIGHTS` | 32 | Maximum active lights |
| `MAX_PORTALS` | 4 | Maximum portal apertures processed |
| `MAX_PORTAL_RECURSION` | 1 | Portal recursion depth |
| `MAX_SHADOW_LIGHTS` | 8 | Simultaneous point-light shadow maps |
| `SHADOW_MAP_SIZE` | 384 | Default cube-map face resolution |
| `fog_quality` | `low` | Fog ray-march quality |
| `arm_mode` | Auto | Select ARM shader path |
| `shadows_enabled` | Disabled on ARM by default | Shadow rendering |
| `vsync` | Enabled | OpenGL swap interval |

---

## 18. Source Files

| File | Role |
|---|---|
| `engine/renderer_core.py` | Shared renderer infrastructure |
| `engine/renderer_F.py` | Forward rendering implementation |
| `engine/qt_game_view.py` | Qt/OpenGL viewport and renderer orchestration |
| `engine/shaders.py` | Embedded default shader sources |
| `assets/shaders/` | Runtime shader sources |

Fio's renderer is deliberately structured so that the expensive, hardware-facing OpenGL infrastructure is shared while the actual rendering strategy remains replaceable.