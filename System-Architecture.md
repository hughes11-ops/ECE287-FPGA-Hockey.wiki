
## Verilog Module Summary

The Package Hockey game is divided into several Verilog modules, each responsible for a specific part of the system. Separating the design into modules makes the code easier to organize, test, and maintain.

<p align="center">
  <img src="https://github.com/user-attachments/assets/78c5c5f3-9cff-424b-b317-3f34d468b6a1" width="400" alt="Package Hockey system diagram">
</p>

| **Verilog Module** | **Purpose** |
|---|---|
| `hockey_top.v` | Connects the entire digital system and integrates all modules. |
| `vga_controller.v` | Generates VGA timing signals and pixel coordinates for the display. |
| `rink_renderer.v` | Draws the rink, players, puck, and game information. |
| `keyboard_input.v` | Contains the PS/2 receiver and converts keyboard scan codes into player control signals. |
| `player_control.v` | Updates player positions and prevents players from overlapping. |
| `puck_physics.v` | Handles puck movement, collisions, and goal detection. |
| `game_fsm.v` | Controls game states, regulation timing, overtime, and game completion. |

Each module performs an individual function while working together through the top-level module, `hockey_top.v`. The `keyboard_input.v` module contains the PS/2 receiver functionality, so a separate `ps2_receiver.v` file is not required. This modular design allows the game to process player inputs, update gameplay, detect scoring events, and display graphics on the monitor.
