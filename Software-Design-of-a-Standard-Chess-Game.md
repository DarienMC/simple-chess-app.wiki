> Note that we want to keep **modularity**, **space optimization**, and **future-proofing** in mind. We should think of how to maximize re-use of code to implement **puzzles**, chess **variants**, and chess **bots** at a later time. 

A **Player** has a _unique_ `ID` of type String.

A **Player** has an `chess elo rating` of type Integer.

***

A **Chess Game** has _exactly two_ `players` of type **Player** in sequential order.
* A 2-element array `players`. Index 0 for White. Index 1 for Black.

A **Chess Game** has _exactly one_ `state` of enum **Chess Game State**.

A **Chess Game** has _exactly one_ **position** of type **Position**.

A **Chess Game** has _many_ **moves** in sequential order of type **Move**.

A **Chess Game** has a method `initialize()` that sets the `current_position` to a default initial position and other rules of the game.

A **Chess Game** has a method `calculate_subsequent_position(Move move)` that returns a `subsequent_position` of type Position.

A **Chess Game** has a `play()` method that: 
* while `state` == `ChessGameState.in_progress`:
  * if Position `current_position.legal_moves` is not empty:
  * wait for Player `players[current_position.turn_index]` to select a Move `move` from `current_position.legal_moves`.
  * set `current_position` = `calculate_subsequent_position(move)`
  * else 
    * if `current_position.in_check`:
      * if `current_position.turn_index` == `0` then set `state` = `win_for_White`
      * else then set `state` = `win_for_Black`
    * set `state` = `draw`
***

A **Chess Game State** is either `in_progress`, a `win_for_White`, a `win_for_Black`, or a `draw`.

***

A **Position** has a fixed-sized two-dimensional list `pieces` with elements of type Piece.
* Number of `columns` is 8 by default.
* Number of `rows` is 8 by default.
* A `columns`x`rows` array of Pieces

A **Position** has a `turn_index` of type Integer.
* Index 0 for White by default. Index 1 for Black by default.

A **Position** has an `in_check` of type Boolean.

A **Position** has a list of `legal_moves` of type Move.

A **Position** has a method to `calculate_legal_moves()` that returns a list of type Move.

***

A **Move** has a `piece` of type Piece.

A **Move** has an 2-tuple `initial_square` of type (Integer, Integer).
* the 0-element is a `column`
* the 1-element is a `row`

A **Move** has a 2-tuple `destination_square` of type (Integer, Integer).
* the 0-element is a `column`
* the 1-element is a `row`

***

A **Piece** has a `color` of type Integer.
* color 0 for White by default. color 1 for Black by default.

A **Piece** has a 2-tuple `occupied_square` of type (Integer, Integer).
* the 0-element is a `column`
* the 1-element is a `row`

A **Piece** has a `has_moved` of type Boolean.