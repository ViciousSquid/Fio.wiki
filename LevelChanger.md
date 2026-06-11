<img width="50" height="50" alt="image" src="https://github.com/user-attachments/assets/c13839a3-4a4a-4ace-a20b-872e3bf3f4c1" />
LevelChanger

#### Transitions the player to a new map when activated

---------------------

Can be activated via a [trigger or the I/O system](https://github.com/ViciousSquid/Fio/wiki/Triggers-&-The-I-O-Logic-System) <br><br>


> For examples see `maps/Office_Corridor.json` and `maps/Simple_Map_Test_Extended.json` 

--------------------------

* _All fields are optional except `Target Map`_<br><br>

* `Delay` - wait (in seconds) before changing map
* `Fade Time` - fade-out time before changing map
* `Radius` - unused
* `Show Radius` - unused
* `Target Map` - filename of the map to load (Example: `maps/simple_map_test.json`)

* `Usable` - If checked, player can press E to "use" the Levelchanger<br>
otherwise it must be triggered via I/O or a trigger


-----------------------

### Inputs

| Input | Description |
| :--- | :--- |
| `Trigger` | Trigger the level change |
| `ChangeLevel` | Change to the target map [string] |

### Outputs

| Output | Description |
| :--- | :--- |
| `OnLevelChanged` | Fired when the level changes |
