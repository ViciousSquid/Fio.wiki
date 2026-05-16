
#### World portal for non-Euclidean environmental design

_Humanhead Prey (2006) style rather than Valve Portal style_

```
Introduced in Beta with version 1.2.6.0
```
<br>
Portal A will show what Portal B sees (when linked via `Portal Target` field)<br>
Portals act as doorways which the player can step through. Use this to make endless corridors or similar confusing designs.<br>
Height and width can be customised - Portals A and B should be the same.
<br><br>

Portal features are demonstrated in `maps/Portal_Test.json` and `maps/Portal_Test_dynamic.json`

_**BUG:** Portal B does not show what Portal A sees (camera is one-way)_ - This will be fixed in a future build

Also see: [portal-specific console commands](https://github.com/ViciousSquid/Fio/wiki/Console-commands#portals-1260)

---------------------

`Portal Target`: Name of the paired Portal entity

`Width`: Aperture width in world units (default 128)

`Height`: Aperture height in world units (default 256)

`Rotation` (Angle): orientation

`Active` - True/False - when False the portal acts as a solid wall

`Color`: [r, g, b] 0-255 rim/glow tint (default white)

----------------

Inputs:

* `Enable`: Sets active = True and fires OnActivate
* `Disable`: Sets active = False and fires OnDeactivate
* `Toggle`: Flips the active state


Outputs:

* `OnPlayerEnter`: Fired once per transit when the player passes through
* `OnActivate`: Fired when the portal is enabled
* `OnDeactivate`: Fired when the portal is disabled



