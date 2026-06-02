## Engine Scale Reference

**1 Fio world unit is equal to 1 inch**

The map geometry and placement tools are built around standard grid cells known as **Tiles** defined in `engine/constants.py` :

### `TILE_SIZE` = `64 world units` (64 inches / 5.4 feet)
<br><br>

## Player Dimensions

* Height: 128 units
* Camera Height (Eye Level): absolute viewpoint sits at 104 world units above the floor.

<br><br>

## Monster Dimensions

> NOTE: Individual dimensions can be customized within the editor

* `human` type: 192 units (default)
* `flying` type: 160 units (default)

AI pathfinding keeps monsters a minimum distance of `100` units away from walls to prevent clipping issues.

<br><br>

## Physics & Environment Constants

| Physics Variable | Value | Units | Description |
| :--- | :--- | :--- | :--- |
| `GRAVITY` | `800.0` | $\text{units/sec}^2$ | Standard player gravity. |
| `MONSTER_GRAVITY` | `-500.0` | $\text{units/sec}^2$ | Gravity constant applied to monsters. |
| `TERMINAL_VELOCITY` | `1000.0` | $\text{units/sec}$ | Absolute downward velocity cap for the player. |
| `MONSTER_TERMINAL_VEL` | `-500.0` | $\text{units/sec}$ | Absolute downward velocity cap for active monsters. |
| `MONSTER_DEAD_FALL_SPEED`| `300.0` | $\text{units/sec}$ | Constant rate at which a monster sprite drops to the ground upon death. |

Note on Signs: The player physics uses a positive number and subtracts gravity (`-GRAVITY`), while the monster physics uses a negative number and adds gravity (`+GRAVITY`). Both pull entities downward at different math steps:

* `player.py` handles user input and immediate physics.

* `monster_ai.py` (with constants in `monster_constants.py`) handles behaviour trees, vision checks, state machines, and a light weight physics wrapper.