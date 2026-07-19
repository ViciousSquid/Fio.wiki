<img width="50" height="50" alt="image" src="https://github.com/user-attachments/assets/cd16b58e-d215-4af0-8e57-8ae26089c443" />

A dynamic source of light in the world

---------------------

* **Colour** : _[RGB value] example: 255,255,255_
* **Intensity** : _default 1.0_
* **Name**
* **Radius** : _default 512_
* **State** : _on/off_
* **Casts Shadows** : _on/off — when enabled, this light renders depth cube-map shadows (default off)_

> Lights can be attached to moving brushes (see `maps/dLight_Test.json` )

> Shadows only appear when the global **Enable Dynamic Shadows** setting is on, the light's **Casts Shadows** is enabled, and the light is one of the first 4 shadow-casting lights in view.

-------------------------

### Inputs

| Input | Parameter | Description |
| :--- | :--- | :--- |
| `TurnOn` | — | Turn the light on |
| `TurnOff` | — | Turn the light off |
| `Toggle` | — | Toggle the light on/off |
| `SetBrightness` | float `0`–`10` | Set the light intensity |
| `SetColor` | `R G B` (0–255, space-separated) | Set the light colour, e.g. `255 128 0` |
| `EnableShadows` | — | Start casting depth cube-map shadows |
| `DisableShadows` | — | Stop casting shadows |
| `ToggleShadows` | — | Toggle shadow casting on/off |
| `Hide` | — | Hide the light entity |
| `Show` | — | Show the light entity |
| `ToggleVisibility` | — | Toggle the light entity's visibility |
| `FadeIn` | float (seconds) | Fade the light in over time _(declared, not yet implemented)_ |
| `FadeOut` | float (seconds) | Fade the light out over time _(declared, not yet implemented)_ |

### Outputs

| Output | Description |
| :--- | :--- |
| `OnTurnedOn` | Fired when the light turns on |
| `OnTurnedOff` | Fired when the light turns off |
| `OnShadowsEnabled` | Fired when shadow casting is enabled |
| `OnShadowsDisabled` | Fired when shadow casting is disabled |
