## **Game Of Life Assessment**
For this assessment you are required to write an implementation of Conway’s Game of Life using Test Driven Development. You have 1 hour to implement a Class or classes that manages the Game of Life, life cycle and provide an output of the universe state after each cycle. For the purpose of this assessment, assume a universe size of 20x20. 

## **The Rules of the Game**
The universe of the Game of Life is an infinite, two-dimensional orthogonal grid of square cells, each of which is in one of two possible states, alive or dead, (or populated and unpopulated, respectively). Every cell interacts with its eight neighbours, which are the cells that are horizontally, vertically, or diagonally adjacent. At each step in time, the following transitions occur:
* •	Any live cell with fewer than two live neighbours dies, as if by underpopulation.
* •	Any live cell with two or three live neighbours lives on to the next generation.
* •	Any live cell with more than three live neighbours dies, as if by overpopulation.
* •	Any dead cell with exactly three live neighbours becomes a live cell, as if by reproduction.
The initial pattern constitutes the seed of the system. The first generation is created by applying the above rules simultaneously to every cell in the seed; births and deaths occur simultaneously, and the discrete moment at which this happens is sometimes called a tick. Each generation is a pure function of the preceding one. The rules continue to be applied repeatedly to create further generations.
Seeding Your Universe
For seeding your implementation needs to be able to accept a collection of “alive” addresses in the universe.
