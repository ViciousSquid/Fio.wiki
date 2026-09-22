## Renderer Technical Overview

**OpenGL target:** 3.3 Core Profile  
**Platform baseline:** Snapdragon 8cx Gen 3 / Adreno

Fio uses a forward renderer built around a shared rendering infrastructure and a dense numerical render representation.

The renderer is deliberately split into three layers:

1. **World representation** — editor/game objects remain authoritative Python objects.
2. **Numerical render projection** — renderable state is projected into dense NumPy arrays.
3. **OpenGL backend** — sorted numerical runs and packed instance data are submitted to the GPU.

This allows Fio to retain its flexible object-oriented editor and entity systems without requiring the renderer's per-frame hot paths to repeatedly traverse Python dictionaries and objects.

```text
QtGameView
    │
    │ owns GL context, viewport and frame orchestration
    ▼
Renderer_F
    │
    │ forward rendering strategy
    ▼
Numerical render projection
    │
    ├── RenderTable
    ├── render culling
    ├── render keys
    ├── batch/run generation
    └── instance payloads
    │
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
    │
    ▼
OpenGL 3.3 Core