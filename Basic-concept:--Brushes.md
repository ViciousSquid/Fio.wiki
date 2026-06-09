<img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/d39826f6-4f00-433c-a6f7-4776590a37a0" />

Brushes are the fundamental building blocks of a level. They are solid 3D rectangles used to build floors, walls, ceilings, and interactive volumes. 

**All  Fio geometry is constructed from right-angled brushes**. _This makes collision maths (AABB) fast & easy._
<br> Ramps/angled surfaces are not supported.

> NOTE: STEPS are supported, see example maps `Simple_Map_Test_Extended.json` and `Maze.json` 

### Creating and Editing Brushes

1. Drawing: In any 2D view (Top, Front, or Side), simply Left-Click and Drag in an empty space to draw a new brush
2. Resizing: Select a brush, then click and drag the white square handles on its edges in the 2D view to resize it.
3. The Spacebar (Context Sensitive): 
* If you are flying the camera (holding RMB), Space moves you up
* If you have a brush (or entity) selected, pressing Space will instantly Clone the object.

4. CSG Subtraction: You can hollow out geometry. Select a brush and click the Subtract tool in the top toolbar to carve its shape out of overlapping brushes. You can also use the Hollow tool to instantly turn a solid block into a room.

### Special Brush Types

In the Properties panel, a standard solid brush can be converted into interactive elements:

* `Mover`: Moves back and forth between two points or can follow a track of [PathNodes](https://github.com/ViciousSquid/Fio/wiki/PathNodes)
* `Door`: A brush that opens when triggered and can be set to require keys
* `Trigger`: An invisible volume used to detect the player
* `Shader`: Apply special surface properties like Glass, Water, Fog and Glow (overbright)

Brushes can be non-solid, invisible or both. They can be shown/hidden, deleted and/or change colour by being [triggered](https://github.com/ViciousSquid/Fio/wiki/Triggers-&-The-I-O-Logic-System)



------------------
### Brushes can accept inputs from the I/O system:


Inputs:

* `Show`
* `Hide`
* `Solid`
* `Nonsolid`
* `SetTint`: Set tint colour [color] _(RGB 255 255 255)_
* `ClearTint`: Remove tint