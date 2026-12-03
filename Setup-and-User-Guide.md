
# Page 6: Setup and User Guide

## Downloading the Project

To download and run Package Hockey, another student will need a DE1-SoC FPGA board, Quartus Prime, a PS/2 keyboard, and a VGA monitor.

Follow these steps to set up the project:

1. Open the Package Hockey GitHub repository.
2. Download the repository by selecting **Code → Download ZIP**, or clone the repository using Git.
3. Extract the downloaded ZIP file if necessary.
4. Open Quartus Prime.
5. Open the project file named `ECE287_Hockey_Game.qpf`.
6. Verify that the selected FPGA device is the Cyclone V `5CSEMA5F31C6`.
7. Verify that the top-level entity is `Hockey_Top`.
8. Run a full compilation of the project.
9. Wait for Quartus to finish compiling and check that compilation completes successfully.
10. Connect the DE1-SoC board to the computer using the USB connection.
11. Open **Tools → Programmer** in Quartus.
12. Make sure the USB-Blaster hardware is selected.
13. Locate the compiled `.sof` file in the project's `output_files` folder.
14. Add the `.sof` file to the Programmer if it is not already listed.
15. Check the **Program/Configure** box.
16. Select **Start** to program the FPGA.
17. Connect a PS/2 keyboard to the board.
18. Connect a VGA monitor to the VGA output.
19. Once the hardware is connected, use the keyboard controls to start and play the game.

## Keyboard Controls

Package Hockey supports two players using a single PS/2 keyboard. Each player has separate movement controls and a shooting button.

### Player 1 – Red

| Key | Function |
|---|---|
| W | Move up |
| A | Move left |
| S | Move down |
| D | Move right |
| Space | Shoot the puck |

### Player 2 – Blue

| Key | Function |
|---|---|
| Up Arrow | Move up |
| Left Arrow | Move left |
| Down Arrow | Move down |
| Right Arrow | Move right |
| Enter | Shoot the puck |

### Starting and Resetting the Game

- Press **P** on the keyboard to start the game.
- The game begins with a two-minute regulation timer.
- If the score is tied when regulation ends, the game enters sudden-death overtime.
- The first goal during overtime determines the winner.
- Use the board's `KEY[0]` reset button to reset the FPGA design.

<img width="520" height="280" alt="keyboard-arrows-wasd-buttons-seet-260nw-2360933433" src="https://github.com/user-attachments/assets/2c3afa3c-78a0-4f93-a995-8381b4448a09" width = "400">


**Figure 6.1:** Keyboard layout showing the movement and shooting controls for the red and blue players.

## Playing the Game

Once the FPGA has been programmed and the keyboard and monitor are connected, Package Hockey is ready to play.

The red player uses WASD to move around the rink, while the blue player uses the arrow keys. Each player can shoot the puck using their assigned shooting button.

Players can gain possession of the puck, move around the rink, and attempt to score in the opposing goal. The scoreboard displays each team's score while the game timer counts down from two minutes.

If the game is tied when regulation ends, overtime begins automatically. Overtime continues until one player scores. The game then displays the winning team.

## Hardware Requirements

The following hardware is required to run Package Hockey:

| Hardware | Purpose |
|---|---|
| DE1-SoC FPGA board | Runs the hockey game |
| USB-Blaster connection | Programs the FPGA |
| PS/2 keyboard | Controls both players |
| VGA monitor | Displays the game |
| VGA cable | Connects the FPGA to the monitor |

## Software Requirements

| Software | Purpose |
|---|---|
| Quartus Prime 23.1 Standard Edition | Opens, compiles, and programs the project |
| GitHub | Provides access to the project source files |

Following these instructions allows another student to download, compile, and run Package Hockey on a DE1-SoC FPGA board.
