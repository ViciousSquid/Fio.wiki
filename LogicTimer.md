<img width="50" height="50" alt="image" src="https://github.com/user-attachments/assets/49fd7ffe-a11a-4edd-bc8e-d58bb1aa591d" />
LogicTimer

#### Creates a countdown or interval timer that can trigger events after a specified duration.
Used for time-based logic in the game, such as:

* Delaying actions (e.g., opening a door after 5 seconds).
* Repeating actions at intervals (e.g., spawning enemies every 10 seconds).
* Synchronizing events (e.g., starting a sequence after a delay).



---------------------

Can be activated via a [trigger or the I/O system](https://github.com/ViciousSquid/Fio/wiki/Triggers-&-The-I-O-Logic-System) <br><br>

### Inputs

| Input | Description |
| :--- | :--- |
| `Start` | Start the timer |
| `Stop` | Stop the timer |
| `Reset` | Reset the timer |
| `SetTime` | Set the timer duration [float] |

### Outputs

| Output | Description |
| :--- | :--- |
| `OnTimerEnd` | Fired when the timer ends |

