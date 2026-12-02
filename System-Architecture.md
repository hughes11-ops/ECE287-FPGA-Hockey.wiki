
## Verilog Module Summary

The Package Hockey game is divided into several Verilog modules, each responsible for a specific part of the system. Separating the design into modules makes the code easier to organize, test, and maintain.

<p align="center">
  <img src="https://github.com/user-attachments/assets/78c5c5f3-9cff-424b-b317-3f34d468b6a1" width="400">
</p>





| **Verilog Module** | **Purpose** |
|---|---|
| `Hockey_Top.v` | Connects the entire digital system and integrates all modules. |
| `vga_controller.v` | Generates VGA timing signals and pixel coordinates for the display. |
| `rink_renderer.v` | Draws the rink, players, puck, and game information. |
| `ps2_receiver.v` | Receives keyboard scan codes through PS/2 communication. |
| `keyboard_input.v` | Converts keyboard scan codes into player control signals. |
| `player_control.v` | Updates player positions and prevents players from overlapping. |
| `puck_physics.v` | Handles puck movement, collisions, and goal detection. |
| `game_fsm.v` | Controls game states, regulation timing, overtime, and game completion. |

Each module performs an individual function while working together through the top-level module, `Hockey_Top.v`. This modular design allows the game to process player inputs, update gameplay, detect scoring events, and display graphics on the monitor.
