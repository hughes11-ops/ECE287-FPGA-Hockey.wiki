
# Page 5: Testing and Results

## Testing Overview

Throughout development, we tested the individual parts of Package Hockey as they were implemented. After integrating the modules, we tested the complete game on the DE1-SoC FPGA to verify that the controls, graphics, puck physics, scoring, and game logic worked together.

| Test | Result |
|---|---|
| VGA rink display | Pass |
| Red player movement | Pass |
| Blue player movement | Pass |
| Diagonal movement | Pass |
| Player collision detection | Pass |
| Rink boundaries | Pass |
| Player and puck interaction | Pass |
| Scoreboard display | Pass |
| Regulation timer | Pass |
| Overtime transition | Pass |
| Overtime winner display | Pass |
| Reset functionality | Pass |
| Regulation win without overtime | Pass |
| Final integrated simultaneous controls | Pass |

## FPGA Resource Utilization

The following values were obtained from the Quartus Flow Summary:

| Metric | Result |
|---|---|
| FPGA device | Cyclone V 5CSEMA5F31C6 |
| Board clock | 50 MHz |
| Logic utilization (ALMs) | 2,542 / 32,070 (8%) |
| Total registers | 308 |
| Total pins | 36 / 457 (8%) |
| Memory bits | 0 / 4,065,280 (0%) |
| DSP blocks | 10 / 87 (11%) |
| PLLs | 0 / 6 |
| VGA resolution | 640 × 480 |
| Regulation game duration | 120 seconds |

### Quartus Compilation Results

The following screenshot shows the Flow Summary from the successful Quartus compilation.



<img width="719" height="434" alt="Screenshot 2026-12-02 210505" src="https://github.com/user-attachments/assets/9b60cac0-882a-47c0-9f24-19e40cf8ad30" width = 600>


**Figure 5.1:** Quartus Prime Flow Summary showing the FPGA resource utilization for Package Hockey.

The design uses approximately 8% of the available Adaptive Logic Modules (ALMs) and 11% of the available DSP blocks. This shows that the game fits comfortably within the available FPGA resources.

## Problems Encountered and Improvements

During development, we encountered several problems that required changes to the design. These problems were addressed as we tested and improved individual parts of the system.

| Problem | Improvement |
|---|---|
| Players initially appeared in the upper-left corner | Corrected player position handling and initialization |
| Players could overlap | Implemented player collision detection |
| Puck movement lacked directional control | Added player direction-based puck movement |
| Center line displayed incorrectly | Corrected graphics rendering logic |
| Games could end in a tie | Implemented sudden-death overtime |
| Game completion needed visual feedback | Implemented a winner display |

These improvements demonstrate the spiral development process used throughout the project. We developed and tested individual features, identified problems, and made changes to improve the overall design.

## Final Testing

The final integrated version was tested to verify that the individual modules worked together correctly. Testing included player movement, puck interaction, scoring, the regulation timer, overtime, and the winner display.
