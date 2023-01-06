The goal of this document is to state the core rules of chess in the most concise language possible such that noun analysis may be used to design our application's model.

Referenced FIDE's basic rules of play as outlined in their handbook [here](https://handbook.fide.com/chapter/E012023). 

> Note: to distinguish the location of a single piece on a chessboard from a configuration of pieces on a chessboard, we use the term **placement** for the former and **position** to refer to the latter.

# Overview

Chess is an abstract strategy board game where **two competing players** take **alternating turns** to **place their pieces** over a **chessboard**. 

The player assigned to **White** controls the **set of white pieces**. The player assigned to **Black** controls the **set of black pieces**. 

The assignment of player **roles** is made **arbitrarily** before a game begins. 

A player **wins** a chess game if they **checkmate** their opponent's king or if their opponent **resigns**. Optionally, a player wins a chess game that incorporates time controls if their opponent's **timer runs out**. 

A **draw** occurs when a **stalemate**, a **threefold repetition**, a **dead position**, or a **draw agreement** is reached. 

## Chessboard Setup
![image](https://user-images.githubusercontent.com/18519341/210668055-bd2c9b1a-94af-402c-935d-1cabc171e1ec.png)

Figure 1: The initial chessboard position for a standard game of chess.

A standard chessboard is an **8x8 grid** where the rows are referred to as **ranks (1-8)**, the columns are referred to as **files (a-h)**, and the cells are referred to as **squares**. Each square may either be **unoccupied** or **occupied by a single piece**.

A set of **white pieces** and **black pieces** initially occupy **specific squares** as shown in Fig. 1. 

The set of white pieces and the set of black pieces have equal material: 1 **King** ♔, 1 **Queen** ♕, 2 **Bishops** ♗, 2 **Knights** ♘, 2 **Rooks** ♖, and 8 **Pawns** ♙.

Moreover, the chessboard contains an equal number of alternating **light squares** and **dark squares**. Note that square **a1** is always a dark square.

## Taking Turns
**White always moves first**. **Black** moves afterwards. 

When it is a player's turn, they **must choose one legal move** that **alters the position**. 

This involves a **change in placement** of at least **one of their pieces onto a square they are not currently occupying**. 

If they do not have any legal moves, then the game ends in either a win for their opponent or a stalemate.

![chess_game_flow drawio](https://user-images.githubusercontent.com/18519341/210721851-998aaf79-3089-48c0-a77d-ae914200d673.png)

Figure 2: The expected high-level flow of a typical chess game

## Checks
A **check** condition occurs when a player makes a move such that it exposes an attack to the opponent's king. 

When the opponent is **in check**, their moves are **strictly limited** to legal moves that **remove the check**. If no such moves exist, then the player wins by **checkmate**.

A player cannot make a move such that it **exposes** its own king to an immediate check in the subsequent position.

# Legal Moves
On each turn, a player must make a move. To make a move, they **select exactly one move** from a **finite set of legal moves** determined by their **assigned role** and the **position** on their turn. 

A player's set of **legal moves** is **partitioned** by the **movement of each their pieces** in a given **position** .

A chess piece's **movement** is a piece's **finite set of potential new placements** that changes the position such that the same-color king is not exposed to an attack.

Pseudocode for calculating a player's set of a legal moves on any given turn is below.

```
calculateLegalMoves(position, turnColor):
  Empty List legalMoves
  for each piece in position.pieces:
    if piece.color equals turnColor then 
      legalMoves.add(position.calculateLegalMovement(piece))
  return legalMoves
```

## General Piece Movement Rules
A piece can only occupy up to one square in any given position.

A piece can never be placed onto a square that is currently occupied by a same-color piece in any subsequent position.

A piece can never be placed onto a square such that it exposes its same-color king to an immediate check in the subsequent position. 

A piece is said to **travel** to a square when it is placed onto an currently unoccupied square in the subsequent position.

A piece is said to **capture** onto a square when it is placed onto square such that it results in the removal of a piece from the chessboard in the subsequent position.

A piece can only capture opposite-color pieces in any given position. 

A piece that gets captured is immediately removed from the chessboard in the subsequent position.

Each piece class has a unique set of **travel** and **capture** rules.

## The King
The King may travel to exactly one square away from its current placement in any direction (horizontally, vertically, diagonally) unless a piece intervenes in the position. 

The King may capture any intervening opposite-color piece. 

Upon capturing a piece, the King is placed on the square the captured piece occupied in the subsequent position.

![image](https://user-images.githubusercontent.com/18519341/211101447-e246e5d5-a60b-4bb7-8cb6-150feb2f33cc.png)

Figure 3: A white King on d4 with travel options highlighted in blue and capture options highlighted in orange to visually demonstrate a King's general movement options. Note how the white King cannot travel to c5 because that would expose itself to an attack by the black Bishop on f8 in the subsequent position. Note how the white King cannot capture on e3 because that would expose itself to an attack by the black Rook on e4 in the subsequent position. 

### Castling
Castling involves the movement of two pieces on one turn: a King and a Rook.

There exists two types of castling: king-side and queen-side.
#### King-side Castling

#### Queen-side Castling

## The Queen
The Queen may travel to any square away from its current placement in any continuous direction (horizontally, vertically, diagonally) unless a piece intervenes in the position. 

The Queen can never travel beyond an intervening piece. 

The Queen may capture any intervening opposite-color piece. 

Upon capturing a piece, the Queen is placed on the square the captured piece occupied in the subsequent position.

![image](https://user-images.githubusercontent.com/18519341/211104180-3af77aa4-b917-4c48-b947-f81d473a24ec.png)

Figure 4: A white Queen on d4 with placement options highlighted in blue and capture options highlighted in orange to visually demonstrate a Queen's general movement options.

## The Bishop
The Bishop may travel to any square away from its current placement in any continuous diagonal direction unless a piece intervenes in the position. 

The Bishop can never travel beyond an intervening piece. 

The Bishop may capture any intervening opposite-color piece.

Upon capturing a piece, the Bishop is placed on the square the captured piece occupied in the subsequent position.

![image](https://user-images.githubusercontent.com/18519341/211096438-bd9839c6-de4c-486b-918c-901cec4b4316.png)

Figure 5: A white Bishop on d4 with placement options highlighted in blue and capture options highlighted in orange to visually demonstrate a Bishop's general movement options.

## The Knight
The Knight may travel to any square that is exactly at an L-distance away from its current placement unless a piece intervenes in the position. We're defining this L-distance kinda terribly at this time. 

The Knight may capture any intervening opposite-color piece.

Upon capturing a piece, the Knight is placed on the square the captured piece occupied in the subsequent position.

![image](https://user-images.githubusercontent.com/18519341/211103449-417fce25-6511-406f-a49d-13473813425a.png)

Figure 6: A white Knight on d4 with placement options highlighted in blue and capture options highlighted in orange to visually demonstrate a Knight's general movement options.

## The Rook
The Rook may travel to any square away from its current placement in any continuous horizontal or vertical direction unless a piece intervenes in the position. 

The Rook can never travel beyond an intervening piece. 

The Rook may capture any intervening opposite-color piece.

Upon capturing a piece, the Rook is placed on the square the captured piece occupied in the subsequent position.

![image](https://user-images.githubusercontent.com/18519341/211104043-62261344-d4c0-4520-a7e6-659ab2b561ca.png)

Figure 7: A white Rook on d4 with placement options highlighted in blue and capture options highlighted in orange to visually demonstrate a Rook's general movement options.

## The Pawn
The Pawn may only travel to squares in front of it.

The pawn may travel to exactly one square away from its current placement in front of it, so long as no piece intervenes.

Only on its first move, the pawn may be placed exactly two squares away from its current placement in front of it, so long as no other piece intervenes. However, this may leave the pawn vulnerable to an **en passant** capture in the subsequent position.

A pawn may normally capture an opposite-color piece occupying one square diagonally in front of it.

Upon normally capturing a piece, the Pawn is placed on the square the captured piece occupied in the subsequent position.

### Promotion
Upon being placed onto a square along the opponent's back rank, a pawn must be exchanged for either a new same-color Queen, Rook, Knight, or Bishop.

### En Passant
A pawn may capture an opposite-color pawn by en passant on the same rank and adjacent file that has just advanced by two squares. Essentially, we temporarily allow pawns to capture opposite-color pawns that would have given the opportunity had they advanced by only one square. 

You may think of this as a pawn casting a "**shadow**" onto one square behind itself that can be only be exploited by opposite-color pawns and only exists during the turn following its 2-square movement. The capture of this shadow by an opposite-color pawn leads to the pawn's capture.

Upon capturing a pawn by en passant, the pawn is placed on the square behind the captured pawn in the subsequent position.

# Notation System
The **Algebraic Notation** as described [here](https://www.chess.com/article/view/chess-notation) records the **sequence of moves** played during any given standard game of chess. Many existing chess games have been recorded using this notation system. Given a sequence of moves and the fact that the **initial position** and **turn order** is always the same, we can "walk" through the **sequence of positions for each player** to **interpret** and **analyze** a chess game recorded using this system.

# Rating System
The **ELO Rating System** as described [here](https://www.chess.com/terms/elo-rating-chess) assigns an **ELO rating** to chess players to measure their relative skill. Once a **rated** game of chess ends, the winning player takes some points from their opponent's rating and adds it to their own. ELO ratings may be used to predict the outcome of a chess game between two rated players.