
#### World portal for non-Euclidean environmental design

Brute-force stencil implementation without a PVS  -- _Inspired by Prey (2006)_

```
Introduced in Beta with version 1.2.6.0
```
<br>
Portal A will show what Portal B sees (when linked via `Portal Target` field)<br>
Portals act as doorways which the player can step through. Use this to make endless corridors or similar confusing designs.<br>
Height and width can be customised - Portals A and B should be the same.
<br><br>

* Portals can be attached to moving brushes and will move/rotate with them (see example maps below)

> `maps/Portal_Test.json` and `maps/Portal_Test_dynamic.json` <br>

> _**BUG:** Portal B does not show what Portal A sees (camera is one-way)_ - This will be fixed in a future build<br>

Also see: [portal-specific console commands](https://github.com/ViciousSquid/Fio/wiki/Console-commands#portals-1260)

---------------------

* `Active` - Portal starts active
* `Angle` - Facing direction
* `Color` - Portal Border R G B
* `Height` - Aperture Height
* `Width` - Aperture Width
* `Parent Local Pos`
* `Parent Local Yaw`
* `Parent Mover`
* `Parent Offset`
* ****`Portal Target` - Name of Portal partner to link****
* `Visible` - If false, Portal is invisible


> The following fields are automatically filled by the engine when a Portal is attached to a mover:
> `Parent Local Pos` , `Parent Local Yaw` , `Parent Mover` , `Parent Offset`


----------------

Inputs:

* `Enable`: Sets active = True and fires OnActivate
* `Disable`: Sets active = False and fires OnDeactivate
* `Toggle`: Flips the active state


Outputs:

* `OnPlayerEnter`: Fired once per transit when the player passes through
* `OnActivate`: Fired when the portal is enabled
* `OnDeactivate`: Fired when the portal is disabled



