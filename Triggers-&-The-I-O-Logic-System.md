Fio uses an **Input/Output (I/O) event system**, inspired by Half-Life 2 / Source, that lets you chain actions together **without writing any code**. Almost every object in a level — brushes, [Things](https://github.com/ViciousSquid/Fio/wiki/Entities-(Things)) and [Logic Entities](https://github.com/ViciousSquid/Fio/wiki/Logic-Entities) — can send and receive signals.

The system is event-driven: an entity fires an **Output**, the I/O system follows its configured **Connections**, and the target entity receives an **Input**.

## The three building blocks

* **Outputs** — *events* an entity fires when something happens to it (e.g. a trigger's `OnTrigger`, a monster's `OnDeath`, a pickup's `OnPickedUp`).
* **Inputs** — *actions* an entity can be told to perform (e.g. a door's `Open`, a light's `TurnOn`, a monster's `Kill`).
* **Connections** — the links you draw *from* one entity's output *to* another entity's input.

A connection reads like a sentence:

> **When** `button.OnTrigger` fires → **run** `door_main.Open` **after** `0.5s`.

Each connection stores:

| Field | Meaning |
| :--- | :--- |
| **Output** | The event on the source entity that starts it |
| **Target** | The entity that receives the signal |
| **Input** | The action to run on the target |
| **Parameter** | Optional value passed to the input |
| **Delay** | Seconds to wait before running the input |
| **Fire Once** | Whether the connection may fire only once |

Targets are stored using a stable **UUID** where available, with the entity name retained as a fallback for older maps.

There is also a **Fire Once** flag: a fire-once connection runs a single time and is then skipped forever, which is perfect for one-shot events like an ambush or an intro sequence.

> Because targets are addressed by their stable **UUID**, a connection keeps working even after you rename the target entity. The [Property editor](https://github.com/ViciousSquid/Fio/wiki/Property-editor) shows a **Targeted by** line so you can always see what points at a given entity.

---

## What is a Trigger?

A trigger is an invisible volume of space (created by drawing a brush and checking `Is Trigger` in the [Property editor](https://github.com/ViciousSquid/Fio/wiki/Property-editor)). It waits for the player to touch it — or for another entity to send it a signal — and then fires its outputs.

* **Inputs**: actions the trigger can receive (e.g. `Enable`, `Disable`, `Toggle`).
* **Outputs**: events the trigger fires (e.g. `OnTrigger`, `OnStartTouch`, `OnEndTouch`).

Triggers can also be set to **hurt** the player or **teleport** them to a [PathNode](https://github.com/ViciousSquid/Fio/wiki/PathNodes) instead of (or as well as) firing I/O — see the Trigger tab on the [Property editor](https://github.com/ViciousSquid/Fio/wiki/Property-editor) page.

Triggers are therefore often the starting point for larger I/O chains:

```text
Player enters trigger
        ↓
Trigger.OnTrigger
        ↓
Door.Open
        ↓
Door.OnFullyOpen
        ↓
Speaker.PlaySound
```

The trigger does not need to know how the rest of the sequence works. It simply fires its output; the I/O system handles the connections.

---

## How to wire a Brush or Entity

There are three ways to create connections. They all edit the **same** connection data, so you can start in the wizard and fine-tune in the graph.

### Method 1: The [Property editor](https://github.com/ViciousSquid/Fio/wiki/Property-editor) 'I/O' tab

Select the source entity, open its **⚡ I/O** tab, and click **Add**. Choose *My Output*, the *Target* entity, its *Input*, an optional *Parameter* and *Delay*, then confirm. The valid inputs for the target fill in automatically.

This is the most direct and precise method.

### Method 2: The Logic Wizard

1. Open the Logic Wizard (`Ctrl+Shift+W` or via the Tools menu).
2. Select a pre-built scenario, then pick which entities fill each role — the wizard generates all the connections for you.
3. Built-in scenarios are grouped into four categories:
   * **Monster Encounters** — Locked Room, Alarm System, Chain Reaction, Death Trap, Kill the Lights, Timed Patrol, Ambush Swarm
   * **Doors & Movers** — Button Door, Timed Door, Locked Door Hint, Pickup Unlocks Path, Elevator, Light Switch, Respawning Pickup
   * **Environment & Audio** — Flickering Light, Ambient Soundscape, Trap Corridor, Scripted Reveal, Timed Hazard
   * **Complex Logic** — Arena Battle, Security System, Puzzle Door (Multi-Switch), Gauntlet Sequence, Level Exit Sequence, Relay Chain, Disable on Trigger

### Method 3: The [Logic Graph Editor](https://github.com/ViciousSquid/Fio/wiki/Logic-Graph-Editor)

1. Open the Logic Graph (`Ctrl+L` or via the Tools menu). It's a visual node-based editor (you may need to press **Refresh**).
2. Drag a wire from an orange **Output** pin on the source node to a blue **Input** pin on the target node.
3. Right-click the wire to set parameters, such as a time delay.
4. Click **Apply** (or **Ctrl+S**) to save the connections to the level — changes aren't live until you do.

All three methods ultimately produce the same I/O connection records used by the runtime.

---

## Parameters and dynamic values

Inputs can accept an optional **Parameter**. The parameter is stored as part of the connection and passed to the target input when the connection fires.

For example:

```text
LightSwitch.OnTrigger
    → MainLight.SetBrightness
    → Parameter: 5
```

Fio also supports **parameter pass-through**. If a connection's own parameter is empty and the source output fires with a dynamic value, that value is passed through to the target.

An explicitly configured connection parameter always takes precedence over a dynamic output value.

This allows one entity to produce a value at runtime and another entity to consume it without requiring custom code. 

---

## Delayed events

Delays are handled by the I/O system itself rather than by the individual entities.

When an output fires with a non-zero delay, Fio places the event into an internal **pending-event queue**. Each pending event records:

* The target entity
* The target input
* The parameter
* The source entity
* The target UUID, when available
* The time at which the event should execute

The I/O manager advances this queue during runtime and executes events when their scheduled time is reached. 

For example:

```text
Trigger.OnTrigger
       │
       ├── Door.Open        delay 0.0s
       │
       ├── Speaker.PlaySound delay 0.5s
       │
       └── Light.TurnOff     delay 2.0s
```

This makes timed sequences possible without requiring every entity to implement its own timer.

---

## Stable entity targeting

Connections store both the target's **name** and, for modern maps, its stable **UUID**.

At runtime Fio:

1. Attempts to find the target by UUID.
2. Falls back to the target name if UUID lookup is unavailable or unsuccessful.
3. Resolves the target's entity type.
4. Finds the registered input handler.
5. Executes the input with the connection parameter.

This means renaming an entity does not normally break its connections. The name remains useful for display, debugging and compatibility with older maps, while the UUID provides the reliable runtime identity. 

---

## The I/O registry

Fio maintains a central **I/O registry** describing the inputs and outputs available for each entity type.

Each definition contains:

* **Name** — the input or output name.
* **Description** — information about what it does.
* **Parameter type** — where applicable, such as `float`, `int`, `string`, `bool` or `color`.

The editor uses these definitions to populate the available I/O choices for entities, while the runtime uses registered input handlers to actually perform the requested action. 

This separates the **description of an entity's I/O interface** from the code that implements its behaviour.

---

## Generic inputs

Not every possible entity action needs a dedicated handler.

The I/O system provides several generic inputs that can operate on entities without requiring an entity-specific implementation:

* `Enable`
* `Disable`
* `Kill`
* `Hide`
* `Show`
* `ToggleVisibility`
* `SetTint`
* `ClearTint`

For example:

```text
Trigger.OnTrigger
    → Monster.Disable
```

or:

```text
Trigger.OnTrigger
    → Brush.Hide
```

`SetTint` accepts an RGB value and stores it as the entity's tint, while `ClearTint` removes it. 

---

## Entity-specific input handlers

For actions that require actual gameplay behaviour, Fio registers **entity-specific input handlers**.

A handler receives:

* The target entity
* The input parameter
* The active logic thread

This allows inputs such as `Door.Open`, `Light.FadeOut`, `Mover.FollowPath` or `Trigger.Teleport` to invoke the appropriate runtime behaviour rather than merely changing a property.

The same I/O manager therefore provides a common dispatch mechanism while individual entity types retain control over what their inputs actually do. 

---

## Common outputs & inputs by entity type

A quick reference to the most-used I/O. Every type also accepts generic inputs where applicable.

**Trigger** — *outputs:* `OnTrigger`, `OnStartTouch`, `OnEndTouch`, `OnTeleport` · *inputs:* `Enable`, `Disable`, `Toggle`, `TouchTest`, `Teleport`, `SetTargetNode`

**Door** — *outputs:* `OnOpen`, `OnClose`, `OnFullyOpen`, `OnFullyClosed`, `OnLockedUse` · *inputs:* `Open`, `Close`, `Toggle`, `Lock`, `Unlock`, `SetSpeed`

**Mover** — *outputs:* `OnFullyOpen`, `OnFullyClosed`, `OnPathNodeReached` · *inputs:* `Open`, `Close`, `Toggle`, `SetPosition`, `SetSpeed`, `FollowPath`, `StopPath`

**[Light](https://github.com/ViciousSquid/Fio/wiki/Light)** — *outputs:* `OnTurnedOn`, `OnTurnedOff`, `OnShadowsEnabled/Disabled` · *inputs:* `TurnOn`, `TurnOff`, `Toggle`, `SetBrightness`, `SetColor`, `FadeIn`, `FadeOut`, `EnableShadows`

**[Speaker](https://github.com/ViciousSquid/Fio/wiki/Speaker)** — *outputs:* `OnSoundStarted`, `OnSoundFinished` · *inputs:* `PlaySound`, `StopSound`, `Toggle`, `SetVolume`

**[Monster](https://github.com/ViciousSquid/Fio/wiki/Monster)** — *outputs:* `OnDeath`, `OnDamaged`, `OnSeePlayer`, `OnLostPlayer`, `OnAttack` · *inputs:* `Enable`, `Disable`, `Kill`, `SetTarget`, `Wake`

**[Pickup](https://github.com/ViciousSquid/Fio/wiki/Pickup)** — *outputs:* `OnPickedUp`, `OnRespawn` · *inputs:* `Enable`, `Disable`, `Respawn`, `SetValue`

**[Player Start](https://github.com/ViciousSquid/Fio/wiki/Player-Start)** — *outputs:* `OnPlayerSpawn`, `OnPlayerDeath`

**[LevelChanger](https://github.com/ViciousSquid/Fio/wiki/LevelChanger)** — *outputs:* `OnUse` · *inputs:* `Trigger`, `ChangeLevel`

**[Portal](https://github.com/ViciousSquid/Fio/wiki/Portal)** — *outputs:* `OnEnabled`, `OnDisabled`, `OnTeleport`, `OnPlayerEnter` · *inputs:* `Enable`, `Disable`, `Toggle`, `SetTarget`

**[PathNode](https://github.com/ViciousSquid/Fio/wiki/PathNodes)** — *outputs:* `OnMonsterArrived`, `OnMonsterLeft`, `OnWaitStart`, `OnWaitEnd` · *inputs:* `Enable`, `Disable`, `Toggle`

*(See each entity's own wiki page, or the entity's I/O tab, for the complete list.)*

---

### Dedicated [Logic Entities](https://github.com/ViciousSquid/Fio/wiki/Logic-Entities)

For more complex setups, right-click the 2D view and spawn abstract logic ["Things"](https://github.com/ViciousSquid/Fio/wiki/Entities-(Things)) that shape the signal flow.

Full details are on the [Logic Entities](https://github.com/ViciousSquid/Fio/wiki/Logic-Entities) page. In brief:

* **LogicRelay** — chain multiple events together or centralise a single trigger action.
* **LogicGate** — require several inputs before firing, such as an `AND` gate requiring three switches before a boss door opens.
* **[LogicTimer](https://github.com/ViciousSquid/Fio/wiki/LogicTimer)** — fire an event once or on a repeating interval.
* **[LogicCommand](https://github.com/ViciousSquid/Fio/wiki/LogicConsoleCommand)** — run a [debug-console command](https://github.com/ViciousSquid/Fio/wiki/Console-commands) from map logic.
* **[LogicCamera](https://github.com/ViciousSquid/Fio/wiki/Camera)** — play a cinematic camera move along a PathNode chain.
* **[LogicSpawner](https://github.com/ViciousSquid/Fio/wiki/Spawner)** — spawn entities at a PathNode when triggered.
* **[LogicKeyValueStore](https://github.com/ViciousSquid/Fio/wiki/LogicKeyValueStore)** — store values that persist across level changes.

These entities are not separate from the I/O system; they are consumers and producers within the same event network.

---

## Runtime flow

At runtime, a typical I/O event follows this path:

```text
Entity behaviour
      ↓
Fire Output
      ↓
Find matching Connections
      ↓
Fire Once check
      ↓
Resolve Parameter
      ↓
Immediate execution ───────┐
      or                   │
Delayed-event queue        │
      ↓                    │
Target lookup              │
(UUID → name fallback)     │
      ↓                    │
Find Input Handler         │
      ↓                    │
Execute Input ◄────────────┘
```

The I/O manager is therefore the central dispatch layer rather than the entity itself. Entities are responsible for deciding **when** an output occurs; the I/O system is responsible for determining **what that output causes to happen**. 

---

## Testing & debugging

You can fire connections by hand and inspect them from the [Debug Console](https://github.com/ViciousSquid/Fio/wiki/Debug-console) / [Console commands](https://github.com/ViciousSquid/Fio/wiki/Console-commands):

* `ent_fire <entity> <input> [param]` — run an input directly
* `outputs <entity>` / `inputs <entity>` — list the I/O available on an entity
* `connections <entity>` — show the connections leaving an entity
* `connect <src> <out> <tgt> <in> [delay]` / `disconnect …` — add or remove connections live

I/O activity is also written to the debug console through the `IO` logging category, making it possible to trace output firing, delayed events and skipped fire-once connections during development. 

---

## See also

* [Property editor](https://github.com/ViciousSquid/Fio/wiki/Property-editor) — the I/O tab and per-entity settings
* [Logic Graph Editor](https://github.com/ViciousSquid/Fio/wiki/Logic-Graph-Editor) — visual node wiring
* [Logic Entities](https://github.com/ViciousSquid/Fio/wiki/Logic-Entities) — the abstract logic Things
* [PathNodes](https://github.com/ViciousSquid/Fio/wiki/PathNodes) — waypoints used by movers, cameras, spawners and teleport triggers
* [Debug console](https://github.com/ViciousSquid/Fio/wiki/Debug-console) — runtime I/O diagnostics