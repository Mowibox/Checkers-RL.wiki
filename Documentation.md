# Checkers-RL

<p align="center">
  <img src=https://github.com/user-attachments/assets/ad665ed8-6272-40bf-997f-f7facd41e5c7 alt="checkers_env">
  <br>
</p>

<p align="center">
This wiki contains general informations about the [Checkers-RL](https://github.com/Mowibox/Checkers-RL/tree/main) environment.
</p>

## Description 

The Checkers-RL environment is designed to simulate a game of [Checkers](https://en.wikipedia.org/wiki/Checkers) (Draughts). It includes player human support and customizable parameters.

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

Rewards schedule:
- Win condition: +1 for the current player or -1 for the opponent upon victory.
- Stalemate: 0 if the maximum number of uncaptured actions (`stalemate_threshold`) is reached.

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

