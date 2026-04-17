Fio uses a powerful Input/Output (I/O) event system, allowing you to chain actions together without writing code.

### What is a Trigger?

A trigger is an invisible volume of space (created by drawing a brush and checking `Is Trigger` in the properties). It waits for the player to touch it, or for another entity to send it a signal:

* Inputs: Actions the trigger can receive (e.g., `Enable`, `Disable`).
* Outputs: Events the trigger fires (e.g., `OnTrigger`, `OnStartTouch`, `OnEndTouch`)

### How to Trigger a Brush or Entity

There are three ways to wire entities together:

#### Method 1: Quick Wire (2D View)

1. Hold Ctrl and Left-Click + Drag from a Trigger brush to your target entity (like a Door or Light) in a 2D view.
2. A visual connection line will appear.

#### Method 2: The Logic Wizard

1. Open the Logic Wizard (`Ctrl+Shift+W` or via the top menu).
2. Select a pre-built scenario (e.g., "Button Door", "Ambush Swarm", "Security System").
3. The wizard will ask you to select which entities fulfill which roles, automatically generating the connections

#### Method 3: The [Logic Graph Editor](https://github.com/ViciousSquid/Fio/wiki/Logic-Graph-Editor)

1. Open the Logic Graph (`Ctrl+L` or via the top menu)
2. This opens a visual node-based editor
3. Drag a wire from an orange Output pin on the source node to a blue Input pin on the target node.
4. Right-click the connection wire to set parameters, like adding a time delay (e.g., open a door 2 seconds after the trigger is hit).
5. Click Apply to save the connections to the level


### Dedicated [Logic Entities](https://github.com/ViciousSquid/Fio/wiki/Logic-Entities)

For complex setups, you can right-click the 2D view and spawn abstract logic ["Things"](https://github.com/ViciousSquid/Fio/wiki/Entities-(Things))

* LogicRelay: Used to chain multiple events together or centralize a single trigger action.
* LogicTimer: Fires an event repeatedly on a set interval (great for flickering lights or crushing traps).
* LogicGate: Requires multiple inputs before firing its output (e.g., an AND gate that requires the player to hit three separate switches before a boss door opens).