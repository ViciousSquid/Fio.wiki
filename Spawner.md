
<img width="45" height="45" alt="Camera" title="Spawner" src="https://github.com/user-attachments/assets/ba2fec59-e3cb-421e-9632-9fa09e568323" />
LogicSpawner

#### This is an entity that can create other entities (even itself!)<br> It is an I/O-controlled factory that looks up an entity class, constructs a new Thing, inserts it into the live world, and then fires an output.

> ### Demonstrated in  example map: `maps/Spawner_Test.json`

---------------------

_Target this entity with a trigger or call it via the I/O system_

---------------------

`Spawn Type:` - What to spawn 

`Target Node:` (optional) - Where to spawn it ([PathNode](https://github.com/ViciousSquid/Fio/wiki/PathNodes))

`Max Spawn:` - Maximum number of times to spawn (0 = unlimited)


```
If a Target Node is not specified then the position of the Spawner will be used
```


-------------------------


### Inputs

| Input | Description |
| :--- | :--- |
| `Spawn` | Spawn one entity |
| `Enable` | Allow spawning |
| `Disable` | Prevent spawning |
| `SetTargetNode` | Set spawn location to PathNode [string] |

### Outputs

| Output | Description |
| :--- | :--- |
| `OnSpawn` | Fired each time an entity is spawned |
| `OnMaxReached` | Fired when the max_spawn limit is hit |

