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

<img src="https://github.com/user-attachments/assets/4bd7e619-cf73-4b0a-a7ae-429c294d0700" width="800">


## 1. Room<br>
Create a room from the selected brush. Light entities will be placed automatically.

## 2. Hollow<br>
Hollow the selected brush (with specified wall thickness)

## 3. Clone<br>
Duplicate the selected brush _(keyboard shortcut: SPACE)_

## 4. Rotate<br>
Rotate the selected brush 90 degrees (relative to the current 2D view)

## 5. Subtract<br>
Subtract the selected brush from any brushes that touch it (CSG subtraction)

## 6. Tint<br>
Apply a tint to the selected brush

## 7. Terrain<br>
Open the Terrain Editor

## 8. Asset Browser<br>
Show/Hide the [Asset Browser](https://github.com/ViciousSquid/Fio/wiki/Asset-Browser)

## 9. 3D Grid<br>
Show/Hide the 3D Grid

## 10. PLAY<br>
Launch into Play Mode