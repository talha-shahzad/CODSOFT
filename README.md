<div align="center">

# CODSOFT

**C++ console programs written for the CodSoft C++ programming internship.**

Five tasks, one file each: a number guessing game, a calculator, tic-tac-toe, a to-do manager and a library management system.

![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat&logo=cplusplus&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

</div>

---

## Overview

Each task is a self-contained program in a single `.cpp` file. All of them run in the terminal and use only the C++ standard library. The to-do manager and the library system store their data in hand-written singly linked lists rather than STL containers.

## Tasks

| Task | Program | What it does | File |
| --- | --- | --- | --- |
| 1 | Number guesser | Asks for a range, picks a random number from 0 to one less than that range, and answers each guess with "Too High" or "Too Low" until it is found. | [`Task1.cpp`](Task1.cpp) |
| 2 | Calculator | Reads two numbers and an operator (`+`, `-`, `*`, `/`) and prints the result in a small boxed output. | [`Task2.cpp`](Task2.cpp) |
| 3 | Tic-tac-toe | Two players on one keyboard. Player 1 picks O or X, players take turns entering a cell (1-9), and the board is checked for rows, columns and diagonals after every move. Reports a win or a draw and offers a rematch. | [`Task3.cpp`](Task3.cpp) |
| 4 | To-do manager | Menu to add a task, view all tasks with their status, mark a task as completed (1) or pending (0) by name, and remove a task by name. Tasks are kept in a linked list. | [`Task4.cpp`](Task4.cpp) |
| 5 | Library management system | Menu to add books (name, author, ISBN), search for a book, check a book out for a number of days, return it, and list all books with availability. A late return is fined 10 rupees per extra day. Books are kept in a linked list. | [`Task5.cpp`](Task5.cpp) |

## Build and run

You need a C++ compiler such as `g++`.

```bash
git clone https://github.com/talha-shahzad/CODSOFT.git
cd CODSOFT

g++ Task1.cpp -o task1
./task1
```

Replace `Task1` with `Task2` to `Task5` to build the other programs. On Windows the output file is `task1.exe`.

## License

Released under the [MIT License](LICENSE).
