# Rules of Chess
The game of chess involves **two players** in perfect competition with one another by making **alternating turns**. A chess game is typically **won** when a player **checkmates** their opponent's king or if the other player **resigns**. A **draw** may occur when we reach a **stalemate**, a **threefold repetition**, a **dead position**, or a **draw agreement**. We may choose to expand on these endgame conditions should we incorporate time control in the future.

## Chessboard Setup
A chessboard's initial setup is always the same. It is an **8x8 grid** where the rows are referred to as **ranks (1-8)** and the columns are referred to as **files (a-h)** with a set of **white pieces** and **black pieces** occupying specific squares. Typically, the grid contains an equal number of alternating **light squares** and **dark squares**.

![image](https://user-images.githubusercontent.com/18519341/210668055-bd2c9b1a-94af-402c-935d-1cabc171e1ec.png)

## Turns
The player assigned to the **white pieces moves first**, while the player assigned to the **black pieces** moves afterwards. This assignment is **arbitrary**. Ideally, an agreement between the two players should occur before the game begins.

### Legal Moves
#### Captures
When a piece is captured, it is out of the game. We track which pieces are captured over the course of the game.
#### Movement Options Involving Check(mate)
When a check on a player's king occurs, their movement options are limited to legal moves that grants their king safety. When there exists no possible moves to secure their king, then that means their opponent checkmated them, and therefore won the game.
#### Castling
#### En Passant
#### Promotion

## Notation
We want to make use of the **Algebraic Notation** as described [here](https://www.chess.com/article/view/chess-notation) to have our program write down the moves being played as the game goes on. This would allow us to record and analyze our games in the future.

## Time Control
Optionally, a game of chess could make use of two timers (one for each player) to add some time pressure. If a chess game has this feature enabled, than player can win the game if their opponent's timer runs out.