The goal of this document is to state the core rules of chess in the most concise language possible such that noun analysis may be used to design our application's model.

Referenced FIDE's basic rules of play as outlined in their handbook [here](https://handbook.fide.com/chapter/E012023). 

> Note: to distinguish the location of a single piece on a chessboard from a configuration of pieces on a chessboard, we use the term **placement** for the former and **position** to refer to the latter.

# Overview

Chess is an abstract strategy game where **two competing players** take **alternating turns** to **move pieces** over a **chessboard**. 

The player assigned to **White** can only move the set of **white pieces** on the chessboard. 

The player assigned to **Black** can only move the set of **black pieces** on the chessboard. 

The assignment of player **roles** is made **arbitrarily** before a **game** begins. 

A player **wins** a chess game if they **checkmate** their opponent's king or if their opponent **resigns**. 

A player may also win a chess game that incorporates time controls if their opponent's **timer runs out**. 

A **draw** occurs when a **stalemate**, a **threefold repetition**, a **dead position**, or a **draw agreement** is reached. 

## Chessboard Setup
![image](https://user-images.githubusercontent.com/18519341/210668055-bd2c9b1a-94af-402c-935d-1cabc171e1ec.png)

Figure 1: The initial chessboard position for a standard game of chess.

A chessboard is an **8x8 grid** where the rows are referred to as **ranks (1-8)**, the columns are referred to as **files (a-h)**, and the cells are referred to as **squares**. 

A the chessboard contains an equal number of alternating **light squares** and **dark squares**.

A square is referenced by its **file-rank coordinate** on a chessboard.

A square may either be **occupied** by a single piece or **unoccupied**.

Square a1 is always a dark square.

A **piece** is a **resource** that a player **can potentially move** on their turn.

A piece's **placement** is the **square it occupies** on the chessboard.

A **position** is a **unique configuration of all pieces that occupy a square** on the chessboard.

A chess game could be interpreted as a **sequence of positions over time**.

A chess game's **initial position** is shown in Fig. 1. 

The set of white pieces and the set of black pieces in a chess game's initial position have equal material: 1 **King**, 1 **Queen**, 2 **Bishops**, 2 **Knights**, 2 **Rooks**, and 8 **Pawns**.

## Taking Turns
**White's turn** is always **first**. 

A player must **make one legal move** on their turn to **advance the chess game**. 

If a player has **no legal moves**, then the game **ends** in either a win for their opponent by checkmate or a stalemate.

![chess_game_flow drawio](https://user-images.githubusercontent.com/18519341/210721851-998aaf79-3089-48c0-a77d-ae914200d673.png)

Figure 2: The expected high-level flow of a typical chess game

## Checks
A **check** condition is in effect once a player makes a move such that it **exposes an attack on their opponent's king**. 

When a player is **in check**, their are **strictly limited** to play **legal moves** that **remove the check**. If no such moves exist, then their opponent wins by checkmate.

A player shall never make a move such that it **exposes their own king** to an immediate check in the **subsequent position** of the chess game.

# Legal Moves
A move is a **change in placement** of at least **one piece**.  

A move must **alter the subsequent position** of the chess game. 

A move shall never **violate the movement rules of the moved piece**. 

A player's **set of legal moves** in any given position is **partitioned** by the **possible movement options of each of their pieces**.

Pseudocode for calculating a player's set of a legal moves in any given position is below.

```
calculateLegalMoves(position, color):
  Empty List legalMoves
  for each piece in position.pieces:
    if piece.color equals color then 
      legalMoves.add(position.calculateLegalMovementOptions(piece))
  return legalMoves
```

## Piece Movement Options
A piece can only **occupy up to one square** in any given position.

A piece can never be placed onto a square that is currently occupied by a same-color piece in any subsequent position.

A piece can never be placed onto a square such that it exposes its same-color king to an immediate check in the subsequent position. 

A piece is said to **travel** to a square when it is placed onto an currently unoccupied square in the subsequent position.

A piece is said to **capture** onto a square when it is placed onto square such that it results in the removal of a piece from the subsequent position.

A piece that gets captured is immediately removed from the subsequent position.

A piece can only capture opposite-color pieces in any given position. 

Each piece class has a unique set of movement rules on top of the above.

## The King
A King may travel to exactly one square away from its current placement in any direction (horizontally, vertically, diagonally) unless a piece intervenes in the position. 

A King may capture any intervening opposite-color piece. 

Upon capturing a piece, a King is placed on the square the captured piece occupied in the subsequent position.

![image](https://user-images.githubusercontent.com/18519341/211101447-e246e5d5-a60b-4bb7-8cb6-150feb2f33cc.png)

Figure 3: A white King on d4 with travel options highlighted in blue and capture options highlighted in orange to visually demonstrate a King's general movement options. Note how the white King cannot travel to c5 because that would expose itself to an attack by the black Bishop on f8 in the subsequent position. Note how the white King cannot capture on e3 because that would expose itself to an attack by the black Rook on e4 in the subsequent position. 

### Castling
Castling involves the movement of two pieces on one turn: a King and a Rook.

There exists two types of castling: King-side and Queen-side.
#### King-side Castling

#### Queen-side Castling

## The Queen
A Queen may travel to any square away from its current placement in any continuous direction (horizontally, vertically, diagonally) unless a piece intervenes in the position. 

A Queen can never travel beyond an intervening piece. 

A Queen may capture any intervening opposite-color piece. 

Upon capturing a piece, a Queen is placed on the square the captured piece occupied in the subsequent position.

![image](https://user-images.githubusercontent.com/18519341/211104180-3af77aa4-b917-4c48-b947-f81d473a24ec.png)

Figure 4: A white Queen on d4 with travel options highlighted in blue and capture options highlighted in orange to visually demonstrate a Queen's general movement options.

## The Bishop
A Bishop may travel to any square away from its current placement in any continuous diagonal direction unless a piece intervenes in the position. 

A Bishop can never travel beyond an intervening piece. 

A Bishop may capture any intervening opposite-color piece.

Upon capturing a piece, a Bishop is placed on the square the captured piece occupied in the subsequent position.

![image](https://user-images.githubusercontent.com/18519341/211096438-bd9839c6-de4c-486b-918c-901cec4b4316.png)

Figure 5: A white Bishop on d4 with travel options highlighted in blue and capture options highlighted in orange to visually demonstrate a Bishop's general movement options.

## The Knight
A Knight may travel to any square that is exactly at an L-distance away from its current placement unless a piece intervenes in the position. We're defining this L-distance kinda terribly at this time. 

A Knight may capture any intervening opposite-color piece.

Upon capturing a piece, a Knight is placed on the square the captured piece occupied in the subsequent position.

![image](https://user-images.githubusercontent.com/18519341/211103449-417fce25-6511-406f-a49d-13473813425a.png)

Figure 6: A white Knight on d4 with travel options highlighted in blue and capture options highlighted in orange to visually demonstrate a Knight's general movement options.

## The Rook
A Rook may travel to any square away from its current placement in any continuous horizontal or vertical direction unless a piece intervenes in the position. 

A Rook can never travel beyond an intervening piece. 

A Rook may capture any intervening opposite-color piece.

Upon capturing a piece, a Rook is placed on the square the captured piece occupied in the subsequent position.

![image](https://user-images.githubusercontent.com/18519341/211104043-62261344-d4c0-4520-a7e6-659ab2b561ca.png)

Figure 7: A white Rook on d4 with travel options highlighted in blue and capture options highlighted in orange to visually demonstrate a Rook's general movement options.

## The Pawn
A Pawn may only travel to squares in front of it.

A Pawn may travel to exactly one square away from its current placement in front of it, so long as no piece intervenes.

Only on its first move, a Pawn may be placed exactly two squares away from its current placement in front of it, so long as no other piece intervenes. However, this may leave the Pawn vulnerable to an **en passant** capture in the subsequent position.

A Pawn may normally capture an opposite-color piece occupying one square diagonally in front of it.

Upon normally capturing a piece, a Pawn is placed on the square the captured piece occupied in the subsequent position.

![image](https://user-images.githubusercontent.com/18519341/211121120-554d3683-cd2a-405f-a9ee-fa15e52353fb.png)

Figure 7: A white Pawn on c2 with travel options highlighted in blue and capture options highlighted in orange to visually demonstrate a Rook's general movement options.

### Promotion
Upon being placed onto a square along the opponent's back rank, a Pawn must be exchanged for either a new same-color Queen, Rook, Knight, or Bishop before the next turn.

### En Passant
A Pawn may capture an opposite-color Pawn by **en passant** on the same rank and adjacent file that has just advanced by two squares. 

> You may think of this as a pawn casting a "**shadow**" onto one square behind itself that can be only be exploited by opposite-color pawns and only exists during the turn following its 2-square movement. The capture of this shadow by an opposite-color pawn leads to the pawn's capture. Essentially, we temporarily allow pawns to capture opposite-color pawns that would have given them opportunity had they advanced by only one square. 

Upon capturing a piece by **en passant**, a Pawn is placed on the square behind the captured piece in the subsequent position.

# Notation System
The **Algebraic Notation** as described [here](https://www.chess.com/article/view/chess-notation) records the **sequence of moves** played during any given standard game of chess. Many existing chess games have been recorded using this notation system. Given a sequence of moves and the fact that the **initial position** and **turn order** is always the same, we can "walk" through the **sequence of positions for each player** to **interpret** and **analyze** a chess game recorded using this system.

# Rating System
The **ELO Rating System** as described [here](https://www.chess.com/terms/elo-rating-chess) assigns an **ELO rating** to chess players to measure their relative skill. Once a **rated** game of chess ends, the winning player takes some points from their opponent's rating and adds it to their own. ELO ratings may be used to predict the outcome of a chess game between two rated players.