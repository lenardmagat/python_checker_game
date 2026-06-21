This repository is a fork and adaptation of an open-source project originally developed by another user. It has been structured and analyzed to demonstrate the core pillars of Object-Oriented Programming (OOP) in Python.

This project is built upon the foundational code from the following repository:
* **Original Creator / Source:** Tech With Tim
* **Original Repository Link:** [https://github.com/techwithtim/Python-Checkers-AI](https://github.com/techwithtim/Python-Checkers-AI)

This repository contains a fully playable Checkers game equipped with an AI opponent running on the Minimax algorithm. The entire architecture relies heavily on Object-Oriented Programming concepts to handle game states, piece movements, and visual rendering via `pygame`.

This project serves as a practical demonstration of the 4 Pillars of OOP:
1.  **Encapsulation:** Used to bundle data (such as piece positions, color, and king status) and methods within the `Piece` and `Board` classes.
2.  **Inheritance:** Extended to manage different types of game entities or specialized behaviors cleanly.
3.  **Polymorphism:** Leveraged so that human and AI players can interact with the game engine seamlessly through a unified interface.
4.  **Abstraction:** Applied to hide complex background mechanics (like the Minimax AI evaluation or board drawing logic) from the main execution loop.