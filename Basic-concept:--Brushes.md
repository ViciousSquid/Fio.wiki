
A **brush** is Fio's fundamental piece of solid level geometry. It represents a volume of space that can be positioned, resized, textured, clipped, rotated and otherwise manipulated directly in the editor.

Fio uses the classic brush-based approach associated with editors such as Radiant and Hammer, implementing **convex polyhedra** and Axis-aligned brushes:

### Axis-aligned brushes

The simplest brush is an ordinary box defined by:

- `pos` — its world-space centre
- `size` — its dimensions
- per-face texture information
- per-face UV scale information

These brushes are efficient and remain in this simple representation whenever possible.

### Convex brushes

A brush becomes a general convex solid when it is clipped (scissored) or rotated.

Internally, this is represented as a collection of **planes**. Each plane defines one boundary of the solid, and the brush is the intersection of the half-spaces defined by those planes.

Conceptually:

```text
             plane
              /
             /|
            / |
       ____/  |
      |       |
      | brush |
      |       |
      |_______|
```

For each plane, Fio stores an outward normal and plane distance. A point is inside the brush when it lies on the inside half-space of **every** plane.

This makes arbitrary convex polyhedra possible without introducing a separate mesh as the authoritative representation. The plane list is the serialised source of truth; render geometry, collision geometry and bounds are derived from it. 

### Clipping

The **scissor** tool cuts a brush with a plane.

Rather than destructively converting the brush into an arbitrary mesh, Fio adds the clipping plane to its convex representation and rebuilds the derived surface.

This means repeated clipping naturally produces increasingly complex convex brushes while retaining a mathematically well-defined solid.

A clipped brush can therefore have surfaces such as:

- vertical faces
- horizontal faces
- diagonal faces
- arbitrary angled faces

The resulting geometry remains convex.

### Rotation

Brushes can also be rotated around a pivot. Rotation converts the brush from the simple axis-aligned representation into its convex-plane representation when necessary.

The editor state exposes this explicitly as a brush operation, alongside clipping and restoring a brush to box form. 

### Returning to a box

Fio can recognise when a geometry brush is actually just an axis-aligned box.

When that is the case, its convex geometry can be discarded and the brush returned to the simpler `pos`/`size` representation. This keeps ordinary rectangular brushes inexpensive and avoids carrying unnecessary geometric data. 

### Surfaces and textures

Textures belong to the **individual faces** of a brush rather than to the brush as a single material.

For convex brushes, each plane can carry its own:

- texture
- UV scale
- original face tag where applicable

Consequently, clipping a textured brush does not require abandoning its existing surface information. The generated face retains the relevant texture and UV data from its source plane. 

### Geometry is derived

Fio does not treat the rendered triangle mesh as the fundamental definition of a brush.

The geometry pipeline derives the actual surface from the brush's planes:

```text
Brush
  │
  ├── plane definitions
  │
  ▼
Convex geometry
  │
  ├── surface polygons
  ├── vertices
  ├── collision geometry
  └── bounds
```

This is important because it allows the same brush definition to be used by different parts of the engine rather than maintaining separate, potentially divergent representations.

The geometry implementation is deliberately independent of OpenGL and uses NumPy, allowing the convex geometry calculations to be performed headlessly and outside the rendering thread. 

### Brush identity and persistence

Brushes have stable IDs which are persisted with the map. Fio also strips renderer and geometry cache data when saving or creating undo states, ensuring that transient runtime objects are not confused with the actual map representation. 

This means a brush's saved representation describes the level geometry rather than the temporary state of the renderer or collision system.

### Brushes are more than visual geometry

A brush can also participate in other Fio systems. Depending on its properties, a brush may act as:

- static level geometry
- a moving brush
- a door
- a trigger
- part of the lighting/lightmap system
- a collision surface
- an object managed by systems such as BigWorld

For example, brushes marked `lightmap_static` participate in lightmap baking, while moving or interactive brushes can participate in Fio's I/O system. 

The brush therefore remains a fundamental engine object rather than being merely an editor primitive.

### Collision

Collision is derived from the same convex geometry rather than requiring the level designer to create a separate collision mesh.

The convex representation provides the planes needed for geometric queries, while the derived geometry can also be used to construct collision data.

This keeps visual geometry and physical geometry tied to the same underlying brush definition.

### Why convex brushes?

Convex brushes provide a useful middle ground between simple boxes and arbitrary triangle meshes.

They are:

- substantially more expressive than boxes
- naturally suited to CSG-style editing
- mathematically well-defined
- relatively inexpensive to test for intersection and containment
- suitable for collision generation
- easy to serialise as plane definitions

The trade-off is that a single brush cannot represent a concave solid. Concave structures are instead constructed from multiple convex brushes.

This is a deliberate characteristic of the brush model rather than a limitation of the renderer.

### Relationship to CSG

Fio's brush workflow is fundamentally **CSG-oriented**. Brushes describe solid volumes, and operations such as clipping manipulate those volumes rather than directly editing arbitrary triangle meshes.

The result is a workflow where level geometry can be built from relatively simple convex solids while still producing angled and non-rectangular architectural forms.

A typical workflow is therefore:

```text
Create box
   ↓
Position / resize
   ↓
Texture faces
   ↓
Clip or rotate
   ↓
Convex brush
   ↓
Derived render + collision geometry
```

This retains the speed and predictability of traditional brush editing while allowing considerably more geometric freedom than an editor restricted to axis-aligned boxes.