# Checkers-RL

<p align="center">
  <img src=https://github.com/user-attachments/assets/ad665ed8-6272-40bf-997f-f7facd41e5c7 alt="checkers_env">
  <br>
</p>

<p align="center">
This wiki contains general informations about the Checkers-RL environment.
</p>

## Description 

The [Checkers-RL](https://github.com/Mowibox/Checkers-RL/tree/main) environment is designed to simulate a game of [Checkers](https://en.wikipedia.org/wiki/Checkers) (Draughts). It includes player human support and customizable parameters.

## Action space

The action space is a tuple of coordinates representing a move on the board:

`((row, col), (new_row, new_col))`
- `(row, col)`: The actual position of the pawn.
- `(new_row, new_col)`: The target position of the pawn after moving.

The valid moves include:

- Normal moves: Moving to an adjacent empty tile.
- Capture moves: Jumping over an opponent's pawn to capture it. Captures are mandatory.

## Observation space 

The observation space is a NxN grid (by default, N=8), where each cell can hold on the following values:
- `0`: Empty tile
- `1`: White pawn
- `2`: White king
- `3`: Black pawn
- `4`: Black king 

## Starting state

For an 8x8 board, the game begins with:
- 12 white pawns (`1`) positioned on the bottom three rows of the board.
- 12 Black pawns (`3`) positioned on the top three rows of the board.
- The current player is set to `1` (White).

## Rewards  

The reward function is defined as:

```math
R = W + w_0p + w_1t + w_2c_m + w_3d + w_4b + w_5c_c + w_6c_{kc}
```

where:
Symbol | Meaning | Description
-- | -- | --
$W$ | Win/Loss/Draw reward | +250 for win, -250 for loss, 0 for draw
$p$ | Pawn advantage | Difference in pawn count
$t$ | Threatened pawns | Pawns threatened by the opponent
$c_m$ | Captures available | Number of captures that can be made
$d$ | Diagonal pairs | Number of diagonally aligned pawns
$b$ | Backrow bridge control | Whether the backrow is controlled
$c_c$ | Central control (pawns) | Pawns controlling central tiles
$c_{kc}$ | Central control (kings) | Kings controlling central tiles

The weights $w_i$ can be adjusted to modify the reward function based on strategic importance (Some components have a greater impact because they occur more frequently).

## Episode end

The episode terminates if the following happens:
- Termination: A player has no valid moves or pieces remaining.
- Truncation: A stalemate is reached (draw), when the number of consecutives non-capture action is above the `stalemate_threshold`.

## Information

The `step()` method applies a chosen action, updates the game state, and provides:
- The new state
- The reward
- The done flag
- The next player

The `render()` method displays the board using [pygame](https://www.pygame.org).

The `reset()` method reinitializes the board to its starting state and sets the current player.

## Arguments

The environment accepts the following parameters during initialization:

- `human_play`: (Optional) Specifies if a human will play and which player (1 for White, 3 for Black).
- `stalemate_threshold`: (Default: 25) Number of consecutive non-capture moves before declaring a draw.

Usage example:
```python
from CheckersRL import CheckersRL

# Initialization with a human player controlling white and 15 maximum consecutives non-capture moves 
env = CheckersRL(human_play=1, stalemate_threshold=15)
```

