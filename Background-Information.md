
# Page 2: Background Information
Understanding the following technical concepts provides the foundation for understanding how Package Hockey was designed and implemented. These concepts relate to the hardware, programming language, display system, and game logic used in our project.

| **Topic** | **What to Explain** |
|---|---|
| **FPGA (Field-Programmable Gate Array)** | An FPGA is a programmable chip that allows engineers to configure digital hardware circuits to perform specific tasks. Unlike a traditional processor that executes software instructions, an FPGA can perform multiple hardware operations simultaneously. |
| **DE1-SoC Development Board** | The DE1-SoC is the FPGA development board used for this project. It provides the hardware interfaces needed to run our game, including VGA output, PS/2 keyboard input, switches, push buttons, and clock signals. |
| **Verilog** | Verilog is a hardware description language used to design and describe digital circuits. We used it to create the individual modules responsible for player movement, puck physics, scoring, game timing, and graphics rendering. |
| **VGA (Video Graphics Array)** | VGA is a display interface that sends video signals to a monitor. It uses horizontal and vertical synchronization signals to control the position of each pixel on the screen, along with RGB signals to determine pixel color. Our game uses pixel coordinates to draw the rink, players, puck, and scoreboard. |
| **PS/2 Keyboard Interface** | PS/2 is a serial communication protocol used by keyboards to send key information to the FPGA. When a key is pressed, the keyboard transmits a scan code that our PS/2 receiver decodes into signals used to control the two players. |
| **FSM (Finite State Machine)** | A finite state machine controls a system through a set of defined states and transitions. In our game, the FSM manages gameplay conditions such as starting the game, active gameplay, overtime, and game over. |
| **Sequential Logic** | Sequential logic uses clock signals and registers to store and update information over time. We use it for functions such as player positions, puck movement, score tracking, and the game countdown timer. |
| **Combinational Logic** | Combinational logic produces outputs based on current input values without storing previous states. In our project, it is used for graphics rendering, collision detection, boundary checking, and determining the colors displayed at each pixel. |

These concepts work together to allow the DE1-SoC FPGA to process keyboard inputs, update game logic, and generate the graphics needed to display a playable two-player hockey game.

**Dark Blue:** Power Supply


**Orange:** USB-Blaster 2


**Purple:** PS2


**Green:** VGA Port


**Light Blue**: Key0



<img width="961" height="1280" alt="IMG_2733 (1)" src="https://github.com/user-attachments/assets/726022b2-c33b-4d39-8002-77065ebf4b60" />



