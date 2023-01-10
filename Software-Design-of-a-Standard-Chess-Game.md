> Note that we want to keep **modularity**, **space optimization**, and **future-proofing** in mind. We should think of how to maximize re-use of code to implement **puzzles**, chess **variants**, and chess **bots** at a later time. 

A **Player** has a _unique_ `name` of type String.

A **Player** has an `elo` of type Integer.

***

A **Chess Game** has _exactly two_ `players` of type **Player** in sequential order.
* A 2-element array `players`. Index 0 for White. Index 1 for Black.

A **Chess Game** has _exactly one_ `state` of enum **Chess Game State**.

A **Chess Game** has _exactly one_ `current_position` of type **Position**.

A **Chess Game** has _many_ **moves** in sequential order of type **Move**.

A **Chess Game** has a method `calculate_subsequent_position(Move move)` that sets its `current_position` to the `subsequent_position` after a `move`.

A **Chess Game** has a `play()` method that: 
* while `state` == `ChessGameState.in_progress`:
  * if Position `current_position.legal_moves` is not empty:
  * wait for Player `players[current_position.turn_index]` to select a Move `move` from `current_position.legal_moves`.
  * `calculate_subsequent_position(move)`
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
* Square a1 is `pieces[0][0]`

|     |  0  |  1  |  2  |  3  |  4  |  5  |  6  |  7  |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|**0**|  R  |  P  |     |     |     |     |  P  |  R  |
|**1**|  N  |  P  |     |     |     |     |  P  |  N  |
|**2**|  B  |  P  |     |     |     |     |  P  |  B  |
|**3**|  Q  |  P  |     |     |     |     |  P  |  Q  |
|**4**|  K  |  P  |     |     |     |     |  P  |  K  |
|**5**|  B  |  P  |     |     |     |     |  P  |  B  |
|**6**|  N  |  P  |     |     |     |     |  P  |  N  |
|**7**|  R  |  P  |     |     |     |     |  P  |  R  |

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