These rules are based on FIDE's laws of chess as published in their handbook [here](https://handbook.fide.com/chapter/E012023).

# Overview

Chess is an abstract strategy board game where **2 players** are in competition with one another by taking **alternating turns**. 

The player assigned to the **set of white pieces** is labeled as **White**. Likewise, the player assigned to the **set of black pieces** is labeled as **Black**. White is always **first to move**.

A player **wins** a chess game if they **checkmate** their opponent's king or if their opponent **resigns**. Optionally, a player wins a chess game that incorporates time controls if their opponent's **timer runs out**. 

A **draw** occurs when a **stalemate**, a **threefold repetition**, a **dead position**, or a **draw agreement** is reached. 

## Chessboard Setup
![image](https://user-images.githubusercontent.com/18519341/210668055-bd2c9b1a-94af-402c-935d-1cabc171e1ec.png)

Figure 1: The initial chessboard configuration for a standard game of chess.

A chessboard's initial setup (Fig. 1) is always the same. It is an **8x8 grid** where the rows are referred to as **ranks (1-8)** and the columns are referred to as **files (a-h)** with a set of **white pieces** and **black pieces** occupying specific squares. 

The set of white pieces and the set of black pieces have equal material: 1 **King** ♔, 1 **Queen** ♕, 2 **Bishops** ♗, 2 **Knights** ♘, 2 **Rooks** ♖, and 8 **Pawns** ♙. 

Moreover, the grid contains an equal number (32) of alternating **light squares** and **dark squares**.

# Taking Turns
The player assigned to the **white pieces moves first**, while the player assigned to the **black pieces** moves afterwards. This assignment is **arbitrary**. Ideally, an agreement between the two players should occur before the game begins. 

> Be sure to replace what's below with a flowchart instead

Pseudocode for the core game loop below.
```
while(!gameEnded) {
  whiteTurn();
  blackTurn();
}
```

When it is a player's turn, they **must choose one legal move**. If they do not have any legal moves, then the game ends, resulting in either a win for their opponent or a stalemate.

## Legal Moves
On each turn, a player has a finite set of legal moves that places at least one of their pieces onto a square it is not currently occupying. Each piece class has a set of unique movement and capture options. The set of finite legal moves that the player has is determined by the current configuration of all pieces on the chessboard.

In general, if a same-color piece intervenes, then a piece cannot move there. If an opposite-color piece intervenes, then a piece (other than a pawn) may capture there if and only if it does not lead to an immediate check on its same-color king. When a piece is captured, it is out of the game. We track which pieces are captured over the course of the game. 

> Be sure to replace what's below with a flowchart instead

Pseudocode for calculating the set of legal moves below.

```
calculateAllLegalMoves(pieces) {
  List legalMoves;  // empty
  foreach (p : pieces) {
    legalMove.add(p.calculateLegalMoves());
  }
  return legalMoves;
}
```

### The King
The King (K ♔ ♚) may move exactly one square away from its current position in any direction (horizontally, vertically, diagonally). 

#### Checks
A check condition occurs when a piece threatens it's opposite-color king. A piece cannot move such that it opens up its same-color king to an immediate check.

When a check on a player's king occurs, their movement options are **strictly limited** to legal moves that **grant their king safety**. If there exists no legal moves, then it's **checkmate**.

#### Castling
There exists two types of castling: king-side and queen-side.

### The Pawn

#### En Passant
#### Promotion

# Notation
We want to make use of the **Algebraic Notation** as described [here](https://www.chess.com/article/view/chess-notation) to have our program write down the moves being played as the game goes on. This would allow us to record and analyze our games in the future.