# Limitations

Fio is designed to run without a compile or bake pipeline, but several parts of the engine have deliberate hard limits imposed by renderer and shader architecture.

These are **engine limits**, not recommended scene sizes. A map may contain more objects than some of these values, but only the stated number can participate in a particular rendering pass.

## Rendering

| Limit | Maximum | Notes |
|---|---:|---|
| Dynamic lights | **32** | Maximum lights supported by the main renderer lighting pass |
| Terrain lights | **8** | Terrain selects the nearest eight lights |
| Shadow-casting lights | **8** | Maximum point lights for which the renderer allocates shadow maps |
| Portals per frame | **4** | Maximum portal apertures processed by the renderer in a frame |
| Shadow-map resolution | **384 × 384** | Resolution of each shadow cubemap face |

### Lights

The main renderer defines a maximum of **32 active lights** for a lighting pass.

This does **not** mean a map can only contain 32 light entities. More lights can exist in the world, but the renderer cannot process more than the supported number in a single lighting pass.

Shadow casting has a separate limit. The renderer supports up to **8 point lights casting shadows simultaneously**, with a dedicated cubemap shadow map for each.

Terrain uses a separate shader path with an **8-light limit**. When more lights are available, the nearest relevant lights are selected rather than sending the complete scene light list to the terrain shader.

## Portals

Fio processes a maximum of **4 portal apertures per frame**.

This is a renderer limit rather than a restriction on how many portals can exist in a map.

## Shadow Maps

Each shadow-casting point light uses a cubemap consisting of six depth-map faces.

The current shadow-map resolution is:

```text
384 × 384 pixels per face
```

The renderer reserves texture units for its shadow maps rather than dynamically allocating an unlimited number of shadow resources.

## What Is *Not* Hard-Limited

The following do not currently have an equivalent simple hard-coded maximum identified in the engine:

- Number of brushes in a map
- Number of Things/entities
- Number of terrain cells
- Number of textures
- Number of sounds
- Number of models
- Number of scripts
- Number of logic entities

These are therefore primarily constrained by available memory, CPU/GPU performance, and other subsystem-specific limits rather than a single global engine constant.

## Important Distinction

Fio's limits should not be interpreted as general map-size limits.

For example, a map can contain hundreds of light entities, but only the supported number can be supplied to a particular lighting shader pass. Likewise, a map can contain many portals, while only four are processed during a frame.

This allows Fio to keep large worlds possible without requiring every object in the world to be processed simultaneously.

## Summary

The principal hard renderer limits are:

- **32** dynamic lights per main lighting pass
- **8** terrain lights
- **8** simultaneous shadow-casting point lights
- **4** portals processed per frame
- **384×384** shadow-map faces

Other scene dimensions are predominantly **resource- and performance-limited rather than artificially capped**.