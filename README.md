
Project 3: Tic-Tac-Toe (X-O) Game
Description
This project is an object-oriented implementation of the classic Tic-Tac-Toe game on a 3x3 grid, written in Python with a graphical user interface built using Tkinter. The game supports two modes: Player vs Player and Player vs Computer. The computer opponent uses interchangeable strategies to provide three difficulty levels.
Key Features

* Two game modes: Player vs Player and Player vs Computer
* Turn management, move validation, and win/draw detection
* Three difficulty levels: Easy (random moves), Medium (wins and blocks when possible), and Hard (Minimax with alpha-beta pruning, unbeatable)
* Option to choose X or O and who moves first
* Score tracking across rounds, with Next Round and Restart options
* Graphical interface where the player plays by clicking cells, with the winning line highlighted

Design
The game logic is fully separated from the GUI. The main classes are:

* Board: stores the 3x3 grid, places marks, checks for a winner or draw, and resets
* Player (abstract): common interface with choose_move(board) and a symbol
* HumanPlayer: gets its move from mouse clicks
* ComputerPlayer: selects its move using a Strategy
* Strategy (interface): RandomStrategy, MediumStrategy, MinimaxStrategy
* Game: runs the game loop, alternates turns, tracks scores, and reports results

OOP Concepts Demonstrated

* Polymorphism: Game treats HumanPlayer and ComputerPlayer identically through Player.
* Inheritance and interfaces: the Player hierarchy and the Strategy implementations.
* Strategy pattern: the difficulty can be changed without modifying ComputerPlayer.
* Encapsulation: the board state is modified only through validated methods.

Minimax Algorithm
The Hard level uses Minimax, which explores all possible future moves, assuming both players play perfectly. The computer maximizes its score while the opponent minimizes it. A win scores 10 - depth, a loss depth - 10, and a draw 0, so the computer prefers faster wins and slower losses. Alpha-beta pruning skips branches that cannot affect the result, which gives the same answer with far fewer evaluations.
Testing
17 unit tests cover all 8 winning lines for both X and O, draw detection, invalid moves, score tracking, restart behavior, and all strategies. An exhaustive test also proves that the Hard computer never loses against any possible sequence of human moves.
How to Run

* Game: python tictactoe.py
* Tests: python -m unittest -v
