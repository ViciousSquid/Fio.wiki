"Things" are non-brush entities. They represent lights, spawn points, monsters, items, and abstract logic controllers.<br>
Analogous to Quake `entities` or Unreal `Actors`

<img width="45" height="40" alt="PlayerStart" title="PlayerStart" src="https://github.com/user-attachments/assets/29d6b0bb-5285-4b21-8e04-e230aca0bbbc" />
<img width="45" height="45" alt="Light" title="Light" src="https://github.com/user-attachments/assets/cd16b58e-d215-4af0-8e57-8ae26089c443" />
<img width="45" height="45" alt="Speaker" title="Speaker" src="https://github.com/user-attachments/assets/5bee9c20-a701-4d9a-b860-a3a6381a4e79" />
<img width="45" height="45" alt="Monster" title="Monster" src="https://github.com/user-attachments/assets/e3c10063-cbcf-4e7d-9531-7fb1a22864fb" />
<img width="45" height="45" alt="Pickup" title="Pickup" src="https://github.com/user-attachments/assets/3f8c7df3-b540-43a5-8a54-8c8bf73ae29b" />
<img width="45" height="45" alt="LevelChanger" title="LevelChanger" src="https://github.com/user-attachments/assets/c13839a3-4a4a-4ace-a20b-872e3bf3f4c1" />
<img width="45" height="45" alt="Logic Gates" title="Logic Gates" src="https://github.com/user-attachments/assets/8ceb4c08-1524-4d53-95cc-5245ce3270df" />
<img width="45" height="45" alt="Relays" title="Relays/timers" src="https://github.com/user-attachments/assets/5e794714-b5f9-4a05-a3a8-0af16e819a10" />

<img width="45" height="45" alt="Camera" title="Camera" src="https://github.com/user-attachments/assets/c1462757-f244-4df0-a6ab-fe2e1abf2b9b" />

<img width="45" height="45" alt="Camera" title="Spawner" src="https://github.com/user-attachments/assets/ba2fec59-e3cb-421e-9632-9fa09e568323" />

<img width="45" height="45" alt="LogicKeyValueStore" title="LogicKeyValueStore" src="https://github.com/user-attachments/assets/fec15fb9-afa8-4b7b-8bd2-b3bf3e7e723f" />

<img width="45" height="45" alt="LogicCommand" title="LogicCommand" src="https://github.com/user-attachments/assets/4e08659a-720d-40af-a127-483dec2171dc" />




## To place:

1. Navigate to a 2D view (Top, Front, or Side).
2. Right-Click on an empty grid space to open the context menu.
3. Select the desired entity type from the list. It will snap to the grid at your cursor's location

<img src="https://github.com/user-attachments/assets/4f6f0b7d-025a-41b2-83b8-653a4326d6d5" width="120">


### Available Entity Types

* [PlayerStart](https://github.com/ViciousSquid/Fio/wiki/Player-Start): Defines where the player spawns when entering Play Mode
* [Light](https://github.com/ViciousSquid/Fio/wiki/Light): A dynamic light source.
* [Speaker](https://github.com/ViciousSquid/Fio/wiki/Speaker): Emits 3D or global audio from .wav or .mp3 files
* [Monster](https://github.com/ViciousSquid/Fio/wiki/Monster): Can be set to 'human' or 'flying'. Monsters can be set to sleep until triggered, or wake on sight.
* [Pickup](https://github.com/ViciousSquid/Fio/wiki/Pickup): Collectible items including Health, Keys (Red, Blue, Yellow, Green), and Weapons (Gun1, Gun2)
* [Model](https://github.com/ViciousSquid/Fio/wiki/Asset-Browser#models-tab-allows-browsing-and-importing-of-some-obj-models): Imports external .obj 3D models into the scene
* [LevelChanger](https://github.com/ViciousSquid/Fio/wiki/LevelChanger): Transitions the player to a new .json map when activated.
* [Logic entities](https://github.com/ViciousSquid/Fio/wiki/Logic-Entities) like timers, gates and relays
* [PathNodes](https://github.com/ViciousSquid/Fio/wiki/PathNodes) - reference points in 3D space
* [Camera](https://github.com/ViciousSquid/Fio/wiki/Camera) - First-person camera that moves along a path (for cutscenes)
* [Spawner](https://github.com/ViciousSquid/Fio/wiki/Spawner) - An entity that can create other entities
* [Portal](https://github.com/ViciousSquid/Fio/wiki/Portal) - Connected doorway/window through space
* [KeyValueStore](https://github.com/ViciousSquid/Fio/wiki/LogicKeyValueStore) - Stores key/value pairs that survive level changes
* [Command](https://github.com/ViciousSquid/Fio/wiki/LogicCommand) - Runs a console command when triggered
