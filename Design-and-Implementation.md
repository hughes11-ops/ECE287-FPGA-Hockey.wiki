
# Page 4: Design and Implementation

This section explains how Package Hockey was designed and implemented using Verilog on the DE1-SoC FPGA development board. The game is divided into several modules, with each module responsible for a different part of the system. Together, these modules handle keyboard input, player movement, puck physics, scoring, game timing, and VGA graphics.


<p align="center">
  <img width="540" height="640" alt="IMG_2735 (1)" src="https://github.com/user-attachments/assets/f65ff705-a180-4302-99ec-8a95014ca310" width="500">
</p>


## 4.1 VGA Graphics

The VGA display generates the visual elements of the hockey game. Two modules work together to produce the display: `vga_controller.v` and `rink_renderer.v`.

The `vga_controller.v` module generates horizontal and vertical synchronization signals along with the pixel coordinates used to determine what appears on the monitor.

In `hockey_top.v`, the 50 MHz board clock is divided by two to create an approximately 25 MHz pixel clock. The VGA controller uses counters to track horizontal and vertical pixel positions. The horizontal counter counts from 0 to 799, while the vertical counter counts from 0 to 524.

The active display region is identified using the `video_on` signal.

An example from `vga_controller.v` is:

```verilog
assign pixel_x = h_count;
assign pixel_y = v_count;

assign hsync = ~(h_count < 96);
assign vsync = ~(v_count < 2);

assign video_on =
    (h_count >= 144 && h_count < 784) &&
    (v_count >= 35 && v_count < 515);
```

The `rink_renderer.v` module uses these coordinates to draw the hockey rink, center line, goals, players, puck, scoreboard, game timer, and game-over message.

Each pixel is assigned a color using red, green, and blue values. The renderer checks the current X and Y coordinates to determine which object should appear at each location on the screen.

For example, the game-over banner uses coordinate comparisons to create a dark rectangular background behind the winner message.

This coordinate-based approach allows the game to draw objects without needing separate graphics hardware.

<img width="480" height="640" alt="IMG_2748" src="https://github.com/user-attachments/assets/8723a83d-a7f7-4349-9b61-020ff8fd5446" width="600">



## 4.2 Keyboard Interface

The keyboard interface allows two players to control their hockey players using a PS/2 keyboard connected to the DE1-SoC board.

The keyboard system is implemented inside `keyboard_input.v`. This file contains two modules:

- `ps2_receiver` receives serial data from the keyboard and converts it into scan codes.
- `keyboard_input` interprets the scan codes and generates player control signals.

The PS/2 receiver synchronizes the keyboard clock and data signals before processing incoming information. It detects falling edges of the PS/2 clock and collects the serial bits into an 11-bit shift register.

Once a complete keyboard transmission is received, the module outputs an 8-bit scan code and activates `scan_valid`.

The receiver interface is:

```verilog
module ps2_receiver (
    input wire clk,
    input wire ps2_clk,
    input wire ps2_data,

    output reg [7:0] scan_code,
    output reg scan_valid
);
```

The `keyboard_input` module interprets the scan codes. It also tracks the PS/2 break code (`F0`) for key releases and the extended code (`E0`) used by the arrow keys.

The keyboard controls are divided between the two players:

| Player | Movement Controls | Shooting Control |
|---|---|---|
| Red | W, A, S, D | Space |
| Blue | Arrow Keys | Enter |

The P key is used to start the game.

When a key is pressed, its corresponding control signal becomes active. When the key is released, the signal becomes inactive. These signals are passed to `player_control.v` and `puck_physics.v` to control gameplay.

## 4.3 Player Movement

Player movement is handled by the `player_control.v` module. This module updates the X and Y coordinates of both players based on their keyboard inputs.

The design uses coordinate registers to keep track of each player's position. Red starts at coordinates (220, 240), while Blue starts at (420, 240).

The system calculates the next player positions using combinational logic before updating the coordinate registers.

For example, the following code handles upward and downward movement for the red player:

```verilog
if (p1_up && !p1_down && p1_y > 47)
    next_p1_y = p1_y - 3;
else if (p1_down && !p1_up && p1_y < 433)
    next_p1_y = p1_y + 3;
```

Each movement changes the player's position by three pixels. Similar logic is used for horizontal movement and for the blue player.

The system uses a movement timing signal called `move_tick` to control how frequently player positions are updated.

In `hockey_top.v`, a counter connected to the 50 MHz clock generates this signal approximately 60 times per second.

```verilog
if (move_counter >= 833332) begin
    move_counter <= 0;
    move_tick <= 1;
end
else begin
    move_counter <= move_counter + 1'b1;
end
```

This prevents the players from moving too quickly relative to the FPGA's main clock.

The player control system also checks rink boundaries to prevent either player from moving outside the playable area.

When a goal is scored, the `goal_reset` input resets both players to their original starting positions.

## 4.4 Player Collision

Player collision detection is implemented within `player_control.v`.

Because both players can move independently, the system must prevent them from occupying the same space.

The module calculates the horizontal and vertical distance between the players' proposed next positions.

The collision calculation is:

```verilog
wire collision =
    (dx > -32 && dx < 32) &&
    (dy > -32 && dy < 32);
```

If both coordinate differences fall within the specified range, a collision is detected.

The system checks the collision signal before updating the player coordinate registers.

If a collision would occur, neither player's proposed movement is accepted during that movement update.

This prevents the players from overlapping and keeps gameplay within the intended boundaries.

## 4.5 Puck Physics

The `puck_physics.v` module controls the movement and behavior of the hockey puck.

One of the main design decisions was to base the puck's shooting direction on the player's movement. When a player picks up the puck, it stays attached to that player. When the player shoots, the puck travels in the direction that player was last moving.

If a player is stationary, the puck travels straight toward the opposite side of the rink.

The puck physics system uses three possession states:

- `FREE`: The puck is moving independently or is available to be picked up.
- `RED`: The red player has possession of the puck.
- `BLUE`: The blue player has possession of the puck.

These states are defined in `puck_physics.v`:

```verilog
localparam FREE = 2'd0;
localparam RED  = 2'd1;
localparam BLUE = 2'd2;

reg [1:0] possession;

reg signed [4:0] velocity_x;
reg signed [4:0] velocity_y;
```

The velocity registers determine how far the puck moves horizontally and vertically during each movement update.

The puck's shooting velocity depends on the player's direction. Straight shots use a velocity of five, while diagonal shots use a velocity of three in each direction.

For example:

```verilog
wire signed [4:0] red_vx =
    red_dx * ((red_dx != 0 && red_dy != 0) ? 5'sd3 : 5'sd5);

wire signed [4:0] red_vy =
    red_dy * ((red_dx != 0 && red_dy != 0) ? 5'sd3 : 5'sd5);
```

The blue player uses the same approach.

When a player has possession, the puck is positioned 20 pixels away from the player's center. When the player shoots, the puck is launched 26 pixels away from the player to prevent it from immediately colliding with the player again.

The puck physics system also handles wall collisions. When the puck reaches the top, bottom, left, or right boundaries, the corresponding velocity component is reversed.

For example, the left wall collision logic reverses the horizontal velocity when the puck reaches the left boundary, except when it is entering the goal opening.

## 4.6 Goal Detection

Goal detection is implemented directly within `puck_physics.v`.

The system continuously checks the puck's calculated position to determine whether it has entered either goal.

The goal opening is restricted to a specific vertical coordinate range:

```verilog
wire puck_in_goal_height =
    (candidate_y >= 197 && candidate_y <= 283);
```

The left and right goals are detected using horizontal position and movement direction:

```verilog
wire left_goal =
    (candidate_x <= 39) &&
    (velocity_x < 0) &&
    puck_in_goal_height;

wire right_goal =
    (candidate_x >= 601) &&
    (velocity_x > 0) &&
    puck_in_goal_height;
```

The blue team scores in the left goal, while the red team scores in the right goal.

When a goal is detected, the appropriate score register is incremented and the `goal_scored` signal is activated.

For example, when the blue team scores:

```verilog
if (left_goal) begin
    score_blue <= score_blue + 1'b1;
    goal_scored <= 1'b1;

    puck_x <= 320;
    puck_y <= 240;

    velocity_x <= 0;
    velocity_y <= 0;
end
```

The red team uses the same process when the puck enters the right goal.

After a goal, the puck returns to the center of the rink, and its velocity is reset. The goal signal is also passed to the player control and game state systems.

## 4.7 Scoreboard

The scoreboard displays the current scores for both teams on the VGA monitor.

The score registers are maintained directly within `puck_physics.v`, rather than in a separate scoring module.

The module provides two 4-bit score outputs:

```verilog
output reg [3:0] score_red,
output reg [3:0] score_blue
```

These values are updated whenever a goal is detected.

The `rink_renderer.v` module receives the score values and converts them into visible numerical digits.

The renderer uses a custom 3-by-5 pixel font to draw the numbers on the monitor. The red team's score is displayed in red, while the blue team's score is displayed in blue.

This allows the scoreboard to update whenever a goal is scored without interrupting the rest of the display.

## 4.8 Game Timer

The game timer is implemented in `game_fsm.v` using the DE1-SoC's 50 MHz clock.

Since the FPGA clock runs at 50 million cycles per second, a counter can be used to generate a one-second timing event.

The timer uses the following constant:

```verilog
localparam ONE_SECOND = 26'd49_999_999;
```

The counter increments on every rising edge of the clock. When it reaches the required value, it resets and updates the remaining game time.

The game begins with two minutes and zero seconds:

```verilog
minutes <= 7'd2;
seconds <= 6'd0;
```

The countdown decreases the seconds value once every second. When seconds reach zero, the minutes decrease and seconds reset to 59.

The timer continues during regulation gameplay and stops when regulation ends.

When both minutes and seconds reach zero, the game checks the scores to determine whether overtime is necessary.

This allows the game to maintain a countdown using the board's existing clock without requiring an external timer.

## 4.9 Finite State Machine

The `game_fsm.v` module controls the overall progression of the hockey game.

A finite state machine (FSM) allows the game to transition between different operating conditions based on inputs such as the start signal, remaining time, and team scores.

The four states are defined as:

```verilog
localparam START      = 2'b00;
localparam REGULATION = 2'b01;
localparam OVERTIME   = 2'b10;
localparam GAME_OVER  = 2'b11;
```

Each state has a specific purpose:

- **START:** Displays the starting screen and waits for the P key.
- **REGULATION:** Runs normal gameplay with a two-minute countdown.
- **OVERTIME:** Runs unlimited sudden-death gameplay when regulation ends in a tie.
- **GAME_OVER:** Ends gameplay and displays the winning team.

When regulation time expires, the FSM compares the two scores.

If the scores are tied, the game transitions into overtime. If one team has a higher score, the FSM transitions directly to the game-over state and identifies the winner.

Overtime continues until another goal is scored. The goal-scored signal causes the FSM to check the updated scores and select the winning team.

The module produces several outputs that communicate the current game condition:

- `game_active` indicates whether gameplay is running.
- `overtime` indicates whether the game is in overtime.
- `game_over` indicates that the game has ended.
- `winner` identifies the winning team.
- `minutes` and `seconds` provide the remaining regulation time.

These outputs are connected to the other modules through `hockey_top.v`.

Using a state machine keeps game progression organized and ensures that regulation, overtime, and game-ending conditions are handled consistently.



<img width="1072" height="505" alt="Screenshot 2026-12-02 211434" src="https://github.com/user-attachments/assets/0199f5cd-9ead-43a7-a585-ef3403d3f052" width="500">


## 4.10 Top-Level Integration

The `Hockey_Top` module, located in `hockey_top.v`, connects all the individual Verilog modules together.

It serves as the main entry point for the entire hockey game and coordinates communication between the keyboard interface, player controls, puck physics, scoring logic, game timer, and VGA display.

The top-level module receives the DE1-SoC clock, PS/2 keyboard signals, and push-button reset input. It also connects the VGA output signals to the monitor.

The main connections include:

- Keyboard signals are passed to `player_control.v` and `puck_physics.v`.
- Player coordinates and movement directions are passed to `puck_physics.v`.
- Puck coordinates and scores are passed to `rink_renderer.v`.
- The goal-scored signal is passed to the game state machine and player control system.
- Timer values and game state outputs are passed to the VGA renderer.

The top-level module also generates the approximately 60 Hz movement timing signal and ensures that player and puck movement only update during active gameplay.

The following table summarizes the Verilog source files used in the project:

| Verilog File | Purpose |
|---|---|
| `hockey_top.v` | Connects and coordinates the entire digital system. |
| `vga_controller.v` | Generates VGA synchronization signals and pixel coordinates. |
| `rink_renderer.v` | Draws the rink, players, puck, scoreboard, start screen, and game-over message. |
| `keyboard_input.v` | Contains the PS/2 receiver and converts keyboard scan codes into player control signals. |
| `player_control.v` | Updates player positions, tracks movement directions, and prevents overlapping. |
| `puck_physics.v` | Handles puck possession, movement, shooting, collisions, goal detection, and score tracking. |
| `game_fsm.v` | Controls regulation timing, overtime, game states, and winner selection. |

The top-level integration allows all modules to operate together as one complete system.

By dividing the project into smaller modules, we were able to develop, test, and debug individual parts of the game before integrating them into the final design.

This modular design made the overall system easier to understand and maintain while allowing each major game feature to work together as part of a complete two-player hockey game.
