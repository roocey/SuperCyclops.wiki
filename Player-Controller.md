The player and the camera are controlled by "playerController.cs". This script checks for player inputs and applies the appropriate physics-based reactions or, in certain cases, transforms the position of the player or the camera directly. 

This page will not explicitly detail every value because those are available within the script itself. Instead, the focus of this page will be on detailing the broader mechanics of how the player & the camera are controlled.

## The Player ##

The player is controlled by monitoring for 3 things: horizontal input, pressing the Jump button ("Fire1"), or pressing the Dash button ("Fire2").

The player's movement speed varies with how much horizontal input they are giving. Note that this only applies with controllers and not with keyboards. On keyboards, the horizontal input can only be set to -1, 0, or 1 (left, not moving, or right).

The player will be launched into the air when they press the Jump button. If you assume the player is 1 meter high, than the player can jump approximately 2 meters high (slightly more to be forgiving). 

The player has partial control of their horizontal movement while in the air. In general, if the player jumps right they have full control of how much they're moving right or neutral. However, if they attempt to move left, they'll only be able to move at half of the standard maximum speed. This "penalty" applies in BOTH directions if the player jumps with no horizontal input. Note that this is one of the main reasons to play the game with a controller instead of a keyboard. An analog stick allows the player to very easily adjust their jumps midair by slowing down or speeding up.

The player may also perform a wall jump. A wall jump may be performed when the player is actively pushing against a wall and presses the Jump button. A successful wall jump will launch the player in the opposite direction of their input (e.g., pressing Left into a wall will bounce the player to the Right) and up. 

The player will receive a massive, temporary speed boost by pressing the Dash button. On the ground, the player can dash again as soon as their previous dash ends. In the air, the player can dash once per jump. Note that wall jumping resets the player's ability to dash. Thus, the player can jump > dash > wall jump > dash again > wall jump > dash yet again and so on. Dashing midair will significantly reduce the player's current y-velocity (a dash can be used to stifle a jump or slow a fall).

## The Camera #

The camera in Super Cyclops is slightly more complex than a simple "center on the player" style. Instead, the camera has been designed to suit the typical nature of 2D platformers and to show the optimal amount of information while still keeping the player in mind.

The camera's x-axis will center on the player while the player is moving forward (Right). Otherwise, when the player is still, the camera will show slightly more to the right. This is a deliberate design to ensure the player can generally see more of the challenges to come and less of the challenges they've (presumably) already conquered. Note that the x-axis of the camera is bound within the level. The camera will not move further left than the player's spawn point or further right than the goal flag.

The camera's y-axis primarily works with platform snapping. When the player lands the camera will move up or down accordingly. The camera will not follow the player as they're jumping - only once they've landed! Note that there is an "emergency" exception where the camera will automatically move to the player moves out of the camera's vision. This shouldn't happen in most cases, but may occur when the player is falling long distances or going through a lengthy series of wall jumps.