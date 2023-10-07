# Welcome to the Brainfuck-Sudoku-Solver wiki!
Here I am going to explain how does this project work by breaking it down step by step.   
For this documentation I am going to assume that you are familiar with basic coding concepts. (Eg. loops, arrays, Boolean logic, etc)   
I am also going to assume that you are familiar with the programing language brainfuck (You can read about it [here](https://en.wikipedia.org/wiki/Brainfuck), and you can watch a video about it [here](https://www.youtube.com/watch?v=-3C200nCwpk&t=443s)).   
    
Contents:
- [Solving a Sudoku algorithmically]
- [The Structure of the Brainfuck Sudoku Solver]
- Important Brainfuck Snippets
    - Resetting a memory address
    - The importance of empty and non empty memory
    - Going to marked memory address
    - Going to a memory address via a index
- Implementation of the algorithm
    - The setup
    - Finding an empty cell
    - Checking 