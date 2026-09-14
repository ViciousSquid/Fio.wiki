<img width="45" height="45" alt="Camera" title="Spawner" src="https://github.com/user-attachments/assets/ba2fec59-e3cb-421e-9632-9fa09e568323" />
LogicSpawner

#### This is an entity that can create other entities (even itself!)<br> It is an I/O-controlled factory that looks up an entity class, constructs a new `Thing`, inserts it into the live world, and then fires an output.

> ### Demonstrated in example map: `maps/Spawner_Test.json`

---------------------

_Target this entity with a trigger or call it via the I/O system_

---------------------

`Spawn Type:` - What entity to create

`Target Node:` (optional) - Where to create it ([PathNode](https://github.com/ViciousSquid/Fio/wiki/PathNodes))

`Max Spawn:` - Maximum number of successful spawn operations (`0` = unlimited)

`Spawn Properties:` - Optional properties passed to the newly created entity

```
If a Target Node is not specified then the position of the Spawner will be used
```

The Spawner does not reference or duplicate an existing entity. Each successful `Spawn` creates a **new independent instance** of the selected entity type.

For example, triggering a Spawner three times with `Spawn Type = Monster` creates three separate Monster entities.

-------------------------

### How spawning works

When the `Spawn` input is received, Fio:

1. Checks whether the Spawner is enabled.
2. Checks the `Max Spawn` limit.
3. Determines the spawn position from the Target Node, or the Spawner itself.
4. Resolves the selected `Spawn Type` through Fio's entity registry.
5. Constructs a new entity instance.
6. Applies any `Spawn Properties`.
7. Adds the new entity to the live world.
8. Fires `OnSpawn`.

Because the Spawner uses Fio's general entity registry, it is not limited to a hard-coded list of entity types. Registered plugin entities can also be spawned.

-------------------------

### Spawn Properties

`Spawn Properties` allows properties to be supplied to the entity when it is created.

For example, a Monster Spawner could provide:

```text
monster_type = flying
health = 50
damage = 20
```

These values become properties of the newly created Monster.

This allows one Spawner to create customised instances without modifying the original entity or requiring separate Spawners.

-------------------------

### Random spawning

The Spawner can also use randomised spawn types and variants where configured.

This allows a single Spawner to produce different entity types or variants rather than always creating the same configuration.

-------------------------

### Max Spawn

`Max Spawn` counts **successful spawn operations**, not the number of spawned entities currently alive.

For example:

```text
Max Spawn = 3

Spawn → Monster 1
Spawn → Monster 2
Spawn → Monster 3
Spawn → blocked
```

If one of those Monsters subsequently dies, the Spawner has still reached its limit.

`0` means unlimited spawning.

-------------------------

### Inputs

| Input | Description |
| :--- | :--- |
| `Spawn` | Spawn one entity |
| `Enable` | Allow spawning |
| `Disable` | Prevent spawning |
| `SetTargetNode` | Set the spawn location to a PathNode `[string]` |

### Outputs

| Output | Description |
| :--- | :--- |
| `OnSpawn` | Fired each time an entity is successfully spawned |
| `OnMaxReached` | Fired when the `Max Spawn` limit is reached |

-------------------------

### Example

A timer can be used to create an enemy wave:

```text
LogicTimer
    │
    │ OnTimer
    ▼
LogicSpawner
    │
    │ Spawn
    ▼
Monster
    │
    └── created at Target Node
```

The Spawner can then use `OnMaxReached` to trigger another event:

```text
LogicSpawner
    │
    └── OnMaxReached → Door.Open
```

This allows spawning to be combined with Fio's existing I/O system to create enemy waves, pickups, dynamic encounters, scripted events, and other runtime behaviours.