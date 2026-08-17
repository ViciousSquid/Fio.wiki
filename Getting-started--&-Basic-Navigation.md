Fio is a hybrid 2D/3D level editor and engine designed for rapid block-out, logic wiring, and gameplay testing.

This page covers the absolute basics of navigating the viewport and managing your project.



## Viewport Controls & Camera
### Navigating the 3D viewport requires a combination of mouse and keyboard inputs:

* **Free Camera / Mouselook:** Hold the Right Mouse Button and use W, A, S, D to fly around the 3D viewport.

* **Vertical Movement:** Space to move the camera straight up, C to move straight down<br> (when nothing is selected)

* **Zoom:** Use the Mouse Wheel to zoom in and out in both 2D and 3D views.

* Click or SHIFT-Click to select things. ESC to deselect.

* Hold left mouse to drag out a box in the 2D view and click the ROOM button <img width="40" height="40" alt="image" src="https://github.com/user-attachments/assets/addd994b-0f55-4b68-b3d5-b8a61fc63681" /> to instantly make a room.

* Right click inside the room and select **`PlayerStart`** from the menu to create a player spawn.  Click Play to enter the game. 



-----------------------


## Global Keyboard Shortcuts

* Ctrl + Tab: _Cycle through the 2D viewpanes (Top, Side, Front)_
* F1: _Toggle connection lines (Logic Links) visibility_
* F2: _Toggle Wireframe render mode_
* F3: _Toggle the [System Monitor](https://github.com/ViciousSquid/Fio/wiki/System-Monitor-(SysMon)) overlay_
* F5: _Enter/Exit Play Mode_
* ` (Tilde): _Show the [debug Console](https://github.com/ViciousSquid/Fio/wiki/Debug-console)_
* T: _Toggle the Asset Browser_
* Ctrl + Shift + R: _Reset UI layout_

-------------

# Toolbar

<img src="https://github.com/user-attachments/assets/1c98a6a8-731e-440c-a0c9-a9dbd60ad309" width="700">


## 1. SELECT tool<br>
For selecting entities and brushes

## 2. BRUSH tool<br>
For creating/resizing brushes

## 3. Room<br>
Create a room from the selected brush. Light entities will be placed automatically.

## 4. Hollow<br>
Hollow the selected brush (with specified wall thickness)

## 5. Clone<br>
Duplicate the selected brush _(keyboard shortcut: SPACE)_

## 6. Rotate<br>
Rotate the selected brush 15 degrees (relative to the current 2D view)

## 7. Subtract<br>
Subtract the selected brush from any brushes that touch it (CSG subtraction)

## 8. Scissor<br>
Shortcut: `x` - Click to place two points then slice a brush along that plane

## 9. Tint<br>
Apply a tint to the selected brush

## 10. Tools menu<br>
* Visual Scripting Wizards
* Logic Validator
* Terrain Generator
* Procedural level generator


## 11. 3D Grid<br>
Show/Hide the 3D Grid

## 12. PLAY<br>
Launch into Play Mode