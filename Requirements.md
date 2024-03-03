The goal of this document is to state the core requirements of this simple chess application in the most concise language possible such that noun analysis may be used to assist in the application's design.

# Overview
The `simple-chess-app` repository is used to design and develop a simple chess application. Please visit the [Rules of Chess](https://github.com/DarienMC/simple-chess-app/wiki/Rules-of-Chess) page to see the requirements for a game of chess.

The main challenge of this project will be selecting how to model the game and how to calculate legal moves. We are aiming for simplicity, so we will seek "adequate" results over "optimal" results in this area. While we'll keep memory and performance in mind, it is not the priority here.

## Features
* To play a standard chess game against a friend or a computer

## Constraints
* **Simplicity**: Prioritize simple data structures and algorithms. For example, we will use Regular Arrays over Bit Vectors for board representation, we will prioritize arithmetic operations over bitwise operations, etc. The solution must be intuitive and easy to follow for novice programmers.