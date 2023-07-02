This is a companion project to my original maze repository written in C++ ([multithreading-with-mazes](https://github.com/agl-alexglopez/multithreading-with-mazes/tree/main)). I used this project to learn much about Rust. There are a wide range of data structures, algorithms, and design patterns utilized in the project so it's a good one for learning new languages. There are a number of benefits I have found in the rust version. First, it seems that this project can build on Linux, Mac, and Windows, while the C++ version was not compatible with Windows. The Windows version has slow performance and I'm working on that, but the project should run just fine everywhere else. This project is built and run with cargo.

Currently, this project contains the following programs with corresponding wiki page you can read more about.

- `run_maze`- This program provides fine-grained controls over maze building and solving algorithms. Every detail of generating and solving mazes can be controlled to provide whatever visual you find most appealing or interesting.
- `measure`- This program allows you to visualize characteristics of different mazes such as distance distributions or run length bias.
- `demo`- This program showcases infinite random permutations of maze building, solving, and measuring in quick succession.

In this wiki you will also find a dedicated page to each maze generating algorithm with a corresponding animation illustration.