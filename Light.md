<img width="50" height="50" alt="image" src="https://github.com/user-attachments/assets/cd16b58e-d215-4af0-8e57-8ae26089c443" />

A dynamic source  of light in the world

---------------------

* **Colour** : _[RGB value] example: 255,255,255_
* **Intensity** : _default 1.0_
* **Name**
* **Radius**
* **State** : _on/off_

> Lights can be attached to moving brushes (see `maps/dLight_Test.json` )


-------------------------

### Inputs

| Input | Description |
| :--- | :--- |
| `Toggle` | Toggle the light on/off |
| `SetColor` | Set the light color [RGB value] example: 255,255,255 |
| `SetIntensity` | Set the light intensity [float] |
| `SetRadius` | Set the light radius [float] |
| `Show` | Show the light |
| `Hide` | Hide the light |
| `ToggleVisibility` | Toggle visibility |

### Outputs

| Output | Description |
| :--- | :--- |
| `OnLightChanged` | Fired when the light properties change |

