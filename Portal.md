
#### World portal for non-Euclidean environmental design -  _Inspired by Prey (2006)_


Portals act as windows which the player can step through. Use this to make endless corridors or similar confusing designs.

> Renderer intensive, use sparingly

> ### Demonstrated in `maps/Portal_Test.json`


Also see: [portal-specific console commands](https://github.com/ViciousSquid/Fio/wiki/Console-commands#portals-1260)

---------------------

* `Attach to mover`
* `Portal Target` - Name of partner Portal
* `Active`
* `Angle`
* `Color`
* `Height`
* `Visible`
* `Width`


----------------
### Inputs

| Input | Description |
| :--- | :--- |
| `Enable` | Sets `active` to `True` and triggers the `OnActivate` event |
| `Disable` | Sets `active` to `False` and triggers the `OnDeactivate` event |
| `Toggle` | Flips the current `active` state |

### Outputs

| Output | Description |
| :--- | :--- |
| `OnPlayerEnter` | Fired once per transit when the player passes through |
| `OnActivate` | Fired when the portal is enabled |
| `OnDeactivate` | Fired when the portal is disabled |


<img src="https://raw.githubusercontent.com/ViciousSquid/Fio/1.3.0.0_Latest/assets/__portal.gif" width="800">



