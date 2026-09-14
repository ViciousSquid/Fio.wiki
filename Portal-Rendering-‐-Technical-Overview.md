Fio implements [world portals](https://github.com/ViciousSquid/Fio/wiki/Portal) as **real-time non-Euclidean connections between two points in a level**. A portal does not render a pre-generated texture or require an offline visibility pass. Instead, the destination side of the portal is rendered directly through a stencil-defined aperture using a transformed virtual camera.

The implementation is based on three primary techniques:

- **Stencil-buffer masking** to define the visible portal aperture
- **Virtual camera transformation** to view the destination portal
- **Oblique near-plane clipping** to prevent geometry from appearing in front of the destination portal plane

This allows portals to connect arbitrary locations and orientations while remaining part of the live world.

---

## Portal Pairing

A portal represents a rectangular aperture with a corresponding destination portal.

The two portals define the transformation required to move the viewpoint from the source side into the destination space. The same relationship is used for both portal traversal and portal rendering.

Conceptually:

```text
Source Portal A
      │
      │ camera transformation
      ▼
Destination Portal B
      │
      ▼
Virtual Camera
```

The destination portal's orientation establishes the coordinate frame for the virtual view.

Portals are therefore not simply teleport points. Their spatial relationship determines what the player sees through the aperture.

---

## Stencil Aperture

Portal visibility begins by defining the portal's screen-space aperture in the stencil buffer.

Fio has dedicated portal mask shaders and geometry for this operation:

```text
portal_mask.vert
portal_mask.frag
```

The mask establishes which pixels belong to the portal opening. Subsequent portal-scene rendering is restricted to this stencil region.

This is important because the destination scene is rendered into the **existing view**, rather than into a separate portal texture that is later mapped onto the portal surface.

Conceptually:

```text
Normal framebuffer
┌──────────────────────────────┐
│                              │
│       ┌────────────┐         │
│       │   PORTAL   │         │
│       │  STENCIL   │         │
│       └────────────┘         │
│                              │
└──────────────────────────────┘
```

Only the pixels covered by the portal aperture are replaced by the destination view.

---

## Virtual Camera Transformation

Once the aperture has been established, Fio renders the destination side from a **virtual camera**.

The camera is transformed through the source/destination portal pair. The transformation preserves the relative position and orientation of the real camera while changing its coordinate frame to that of the destination portal.

Conceptually, if `A` is the source portal and `B` is the destination portal:

```text
destination_camera =
    B · inverse(A) · source_camera
```

The exact transformation is implemented using the portal coordinate frames rather than treating the portal as a simple positional teleport.

This is what allows, for example, a camera looking through a portal from one wall to see the destination world from the corresponding position and orientation at the other portal.

---

## Oblique Near-Plane Clipping

Simply moving the camera to the destination portal is insufficient.

Without additional clipping, geometry behind the destination portal could be rendered across the aperture incorrectly. Fio therefore uses **oblique near-plane clipping** for the virtual portal view.

The destination portal plane becomes the effective near clipping plane for the portal scene.

```text
                 destination world
                       │
                       │
              ─────────┼─────────
              portal clipping plane
                       │
                       │
                  virtual camera
```

The projection used for the portal view is modified so that the portal plane clips the virtual scene.

This keeps the rendered view bounded by the destination portal rather than allowing geometry on the wrong side of the portal plane to leak into the aperture.

---

## Portal Scene Pass

Portal rendering uses a dedicated portal-scene state.

The renderer tracks this through:

```python
_portal_scene_pass
```

Portal-specific rendering behaviour can therefore be enabled while the destination scene is being rendered without changing the normal scene permanently.

This is also used for handling geometry that would otherwise expose surfaces that should not be visible during the virtual portal view.

The portal scene is rendered using the same world data as the surrounding level; it is not a separately constructed copy of the destination environment.

---

## Portal Recursion

Portals can encounter other portals while their destination view is being rendered.

Fio supports bounded recursive portal rendering through:

```python
MAX_PORTAL_RECURSION = 1
```

The default configuration therefore renders one additional portal level.

Conceptually:

```text
Main View
   │
   └── Portal A
         │
         └── Destination View
               │
               └── Portal B
```

Increasing recursion depth produces deeper effects such as portal corridors, but each additional level requires another scene rendering pass.

The recursion limit therefore provides an explicit bound on the potentially multiplicative cost of portal rendering.

---

## Portal Count Limit

Fio also limits the number of portal apertures processed for a frame:

```python
MAX_PORTALS = 4
```

This prevents a level containing large numbers of visible portals from causing unbounded portal rendering work.

The limit applies to the number of portal apertures rendered per frame rather than restricting how many portal entities can exist in a level.

---

## Near-Straddle Handling

A special case occurs when the camera is very close to, or straddles, a portal plane.

At this distance the normal portal geometry can interact badly with the camera's near clipping plane. Fio handles this using:

```python
PORTAL_NEAR_STRADDLE = 24.0
```

Within this distance, the portal aperture mask can be drawn across the screen rather than relying solely on the portal's world-space geometry.

The purpose is to prevent the camera's near plane from clipping the portal mask and exposing the geometry behind the portal.

Setting the value to `0` disables this special handling.

---

## Portal Visibility Distance

Portal rendering also has a distance limit. Beyond the configured portal-view distance, a portal can remain present and functional while its virtual destination view is not rendered.

Instead, the portal displays its normal portal treatment rather than performing the additional destination scene pass.

This separates **portal existence and gameplay behaviour** from the considerably more expensive operation of rendering a virtual destination view.

---

## Portal Shaders

Portal-specific shader resources are defined separately from the normal material shaders.

The relevant shaders include:

```text
portal_mask.vert
portal_mask.frag
```

These are responsible for the stencil-mask portion of portal rendering.

Additional portal geometry resources are maintained for the aperture, outline and portal-facing information used by the portal rendering implementation.

---

## Rendering Sequence

For a visible portal, the implementation can be summarized as:

```text
1. Identify visible portal
        │
        ▼
2. Establish portal aperture
        │
        ▼
3. Write stencil mask
        │
        ▼
4. Transform camera through portal pair
        │
        ▼
5. Construct oblique clipping plane
        │
        ▼
6. Enter portal scene pass
        │
        ▼
7. Render destination scene
        │
        ├── portal recursion if permitted
        │
        ▼
8. Restrict result to stencil aperture
        │
        ▼
9. Return to normal scene rendering
```

The important distinction is that the destination view is **rendered at the time the portal is visible**. There is no pre-baked portal texture, BSP visibility set, VIS/PVS compilation step, or offline portal visibility calculation.

---

## Performance Characteristics

Portal rendering is deliberately bounded because a portal effectively introduces another scene view.

The principal controls are:

| Limit | Value | Purpose |
|---|---:|---|
| `MAX_PORTALS` | `4` | Maximum portal apertures rendered per frame |
| `MAX_PORTAL_RECURSION` | `1` | Maximum additional portal-view recursion |
| `PORTAL_NEAR_STRADDLE` | `24.0` | Special handling distance for cameras close to a portal plane |

The cost therefore depends primarily on the number of visible portals and the recursion depth rather than the total number of portal entities present in the map.

---

## Source Implementation

Portal-specific implementation is primarily located in:

- `editor/things.py` — `Portal` entity definition
- `engine/renderer_core.py` — portal rendering state, limits and portal-specific resources
- `engine/renderer_F.py` — portal view rendering
- `engine/shaders.py` — portal mask shaders
- `editor/io_system.py` — portal-related I/O registration
- `editor/io_handlers.py` — portal activation
- `engine/logic_thread.py` — portal transit handling

The portal system therefore spans **rendering, spatial transformation and gameplay traversal**, while the rendering path itself remains focused on generating the live destination view through the portal aperture.