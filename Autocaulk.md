### Tools > Autocaulk


Scans every brush face; any faces that are obscured by other faces are textured with `textures/nodraw` so they are not rendered

This concept is identical to implementations used by Radiant and Hammer


--------------

Consider a room made from 6 brushes (walls, floor and ceiling) :
The following faces are always invisible to the player:

* the "outside" faces of the walls
* the top face of the ceiling (because the bottom face of the ceiling brush is "the ceiling")
* the bottom face of the floor (because the top face of the floor brush is "the floor")

in this case it makes sense to apply the nodraw texture to the above 6 faces to would prevent them from being rendered since it would be unnecessary anyway.
