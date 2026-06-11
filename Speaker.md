<img width="50" height="50" alt="image" src="https://github.com/user-attachments/assets/5bee9c20-a701-4d9a-b860-a3a6381a4e79" />Speaker

#### An audio source in the world

> See example map `speaker_test.json`
--------------


* Global `toggle` - _Sound is audible throughout entire level_
* Looping `toggle` - _Continuous looping of sound_
* Name
* Play On Start `toggle` - _Sound plays on level load_
* Radius
* Show Radius `toggle`
* Sound File
* Type
* Volume

-----------------------

### Inputs

| Input | Description |
| :--- | :--- |
| `Play` | Play the sound |
| `Stop` | Stop the sound |
| `SetVolume` | Set the volume [float] |
| `SetSoundFile` | Change the sound file [string] |
| `Show` | Show the speaker |
| `Hide` | Hide the speaker |
| `ToggleVisibility` | Toggle visibility |

### Outputs

| Output | Description |
| :--- | :--- |
| `OnSoundFinished` | Fired when the sound finishes playing |

