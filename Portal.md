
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

Inputs:

* `Enable`: Sets active = True and fires OnActivate
* `Disable`: Sets active = False and fires OnDeactivate
* `Toggle`: Flips the active state


Outputs:

* `OnPlayerEnter`: Fired once per transit when the player passes through
* `OnActivate`: Fired when the portal is enabled
* `OnDeactivate`: Fired when the portal is disabled



