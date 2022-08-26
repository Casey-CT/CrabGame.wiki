# Core Mechanics
## Player Input
Characters will be fed input, frame by frame. Each input will be either 'Pressed', 'Held', 'Released' or 'Not Present'. Each of the following button types makes up a single frame:
* MoveLeft
* MoveRight
* MoveForward
* MoveBackward
* AtkLeft
* AtkRight
* AtkSpecial

To allow for easier implementation of AI fighters, or training mode input playback, user input will be tracked in a component separate from the character controller.

##  Movement
Players will always be able to move, even when performing moves, or after taking a hit. Players can't build up additional speed while dashing, but existing momentum will continue to move the player while dashing.

### Dashing
Dashes are performed like any other move. Character's cannot dash during other moves, or during recovery states. Dashes will use a set movement speed, which will be used in place of the current built-up movement speed value.

## Moves
Each character will have a unique move set. Certain moves can be performed in a combo, after other moves. Moves are broken down into a number of stages.

### Move Stages
![AttackStateTransitionChart](https://user-images.githubusercontent.com/26220669/186945819-8d346030-f138-45e1-a5c4-5d0a755cb271.jpg)

All stages will be handled by the main character controlling logic, except for entering and exiting the active state (Wind-Up -> Active -> Recovery). Entering and exiting the active state will be handled by a separate component, which will handle animations.

### Move Combos/Transitions/Cancels
To allow for imprecise user inputs (eg. player intends to press L+R together, and presses L on one frame, and R one or two frames later) each move has a specified transition window. During this window, if the current buffered user input results in a move that transitions from the same point as the current move, and uses more total inputs, the current move will be cancelled into the newly selected move.

Certain moves can also be cancelled into other moves. For example, a fakeout jab while charging another move, or dashing to exit recovery early.

To allow imprecise user inputs to still flow in a sensible way, a single move can be queued up, and executed as early as possible. If a move is part of a combo from the move currently being performed, it can be queued up in the windup state (once the transition window has closed), the active state, or the recovery state. The move will execute after the minimum amount of recovery time for the current move has passed. If the move is not part of a combo, it can be queued up during either of the recovery states, and will be executed as soon as the character enters the idle state.

### Special Meter
Some moves will have an associated special meter cost. The special meter will increase slowly over time, as well as when the player deals and receives damage.