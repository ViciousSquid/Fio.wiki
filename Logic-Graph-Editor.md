## Press CTRL-L to open the Logic Graph Editor

<img src="https://github.com/user-attachments/assets/22283623-21a2-4776-a2ae-71649f5276f0" width="800">

### Manage Inputs and Outputs (I/O) between game objects.

```
Mousewheel zooms in and out
```

* **Nodes**: Represent entities in a game scene (e.g., a "Trigger" node or a "Door" node).

* **Pins**: Output pins (orange, on the right) are dragged to Input pins (blue, on the left).

* **Logic Flow**: For example, you might drag a line from a "Trigger" node's OnPressed output to a "Door" node's Open input.

```
NOTE: changes in the graph aren't live until you hit "Apply" (or Ctrl+S),
```


### Key Visual Features

* Nodes are colour-coded based on their type (e.g., red for monsters, yellow for lights, green for logic gates).

* Automatic Layout: "source" nodes always sit to the left of "target" nodes