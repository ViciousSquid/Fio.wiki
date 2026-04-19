**PathNodes** are invisible points in 3D space  _(similar to the `info_target` entity in source)_

Created by **Right Clicking in the 2D view** and selecting `Nodes > PathNode`


* Used by Monsters as `waypoints` to navigate through the world
* Used by moving brushes as 'coordinates' to move to/between
* Used by teleporters as a destination<br><br>


PathNodes appear as small orange cubes in the world with the following properties: <br> <br>



* `Radius` - How close a monster tries to get to the Node (default 256u)

* `Affects Type` - Node only affects monsters of this type: `human`, `flying` or `both`

* `Next Node` - If a monster/mover is following a path of nodes, this is the next one in the path

* `Wait Time` - Monster/mover will wait this amount before continuing to the next node

* `Patrol Speed` - Movement speed multiplier (default 1.00× - normal speed)