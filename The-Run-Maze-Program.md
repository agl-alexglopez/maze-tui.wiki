# Run Maze

The program `run_maze` is intended to handle many combinations of user specified settings in any order so that you can control exactly the maze that you see built and solved. Here are the flags and arguments provided by the program.

```zsh
$ cd maze_progs/
$ cargo build --release
$ cargo run --release --bin run_maze
```

Use flags, followed by arguments, in any order:

- `-r` Rows flag. Set rows for the maze.
	- Any number > 7. Zoom out for larger mazes!
- `-c` Columns flag. Set columns for the maze.
	- Any number > 7. Zoom out for larger mazes!
- `-b` Builder flag. Set maze building algorithm.
	- `rdfs` - Randomized Depth First Search.
	- `kruskal` - Randomized Kruskal's algorithm.
	- `prim` - Randomized Prim's algorithm.
	- `eller` - Randomized Eller's algorithm.
	- `wilson` - Loop-Erased Random Path Carver.
	- `wilson-walls` - Loop-Erased Random Wall Adder.
	- `fractal` - Randomized recursive subdivision.
	- `grid` - A random grid pattern.
	- `arena` - Open floor with no walls.
- `-m` Modification flag. Add shortcuts to the maze.
	- `cross` - Add crossroads through the center.
	- `x` - Add an x of crossing paths through center.
- `-s` Solver flag. Set maze solving algorithm.
	- `dfs-hunt` - Depth First Search
	- `dfs-gather` - Depth First Search
	- `dfs-corners` - Depth First Search
	- `floodfs-hunt` - Depth First Search
	- `floodfs-gather` - Depth First Search
	- `floodfs-corners` - Depth First Search
	- `rdfs-hunt` - Randomized Depth First Search
	- `rdfs-gather` - Randomized Depth First Search
	- `rdfs-corners` - Randomized Depth First Search
	- `bfs-hunt` - Breadth First Search
	- `bfs-gather` - Breadth First Search
	- `bfs-corners` - Breadth First Search
- `-d` Draw flag. Set the line style for the maze.
	- `sharp` - The default straight lines.
	- `round` - Rounded corners.
	- `doubles` - Sharp double lines.
	- `bold` - Thicker straight lines.
	- `contrast` - Full block width and height walls.
	- `spikes` - Connected lines with spikes.
- `-sa` Solver Animation flag. Watch the maze solution.
	- Any number 1-7. Speed increases with number.
- `-ba` Builder Animation flag. Watch the maze build.
	- Any number 1-7. Speed increases with number.
- `-h` Help flag. Make this prompt appear.

If any flags are omitted, defaults are used.

Examples:

```zsh
cargo run --release --bin run_maze
cargo run --release --bin run_maze -- -r 51 -c 111 -b rdfs -s bfs-hunt
cargo run --release --bin run_maze -- -c 111 -s bfs-gather
cargo run --release --bin run_maze -- -s bfs-corners -d round -b fractal
cargo run --release --bin run_maze -- -s dfs-hunt -ba 4 -sa 5 -b wilson-walls -m x
cargo run --release --bin run_maze -- -h
```

## Settings Detailed

### Row and Column

![dimensions](https://github.com/agl-alexglopez/multithreading-with-mazes-in-rust/blob/main/images/dimension-showcase.png)

The `-r` and `-c` flags let you set the dimensions of the maze. Note that my programs enforce that rows and columns must be odd, and it will enforce this by incrementing an even value, but this does not affect your usage of the program. As the image above demonstrates, zooming out with `<CTRL-(-)>`, or `CTRL-(+)` allows you to test huge mazes. Note that performance will decrease with size and WSL2 on Windows seems to struggle the most, while MacOS runs quite smoothly regardless of size. Try the `-d contrast` option as pictured if performance is an issue. This options seems to provide smooth performance on all tested platforms.

### Builder Flag

The `-b` flag allows you to specify the algorithm that builds the maze. Maze generation is a deep and fascinating topic because it touches on so many interesting ideas, data structures, and implementation details. I will try to add a writeup for each algorithm in this repository in further detail below.

### Modification Flag

![modification-demo](https://github.com/agl-alexglopez/multithreading-with-mazes-in-rust/blob/main/images/modification-demo.png)

The `-m` flag places user designated paths in a maze. Most algorithms in the maze generator produce *perfect* mazes. This means that there is a unique path between any two points in the maze, there are no loops, and all locations in the maze are reachable. We can completely ruin this concept by cutting a path through the maze, destroying all walls that lie in the path of our modification. This can create chaotic paths and overlaps between threads.

### Solver Flag

![rdfs-solver-demo](https://github.com/agl-alexglopez/multithreading-with-mazes-in-rust/blob/main/images/rdfs-solver-demo.png)

The `-s` flag allows you to select the maze solver algorithm. The purpose of this repository is to explore how multithreading can apply to maze algorithms. So far, I have only implemented maze solvers that are multithreading, but I am looking forward to multithreading the maze generation algorithms that would support it. The options are simple for now with breadth and depth first search. However, randomized depth first search can provide interesting results on some maps, like the arena pictured above. As a bonus, breadth first search provides the shortest path for the winning thread, as highlighted in the title image in this repository, when threads are searching for one finish.

An important detail for the solvers is that you can trace the exact path of every thread due to my use of colors. Each thread has a unique color. When a thread walks along a maze path it will leave its color mark behind. If another thread crosses the same path, it will leave its color as well. This creates mixed colors that help you identify exactly where threads have gone in the maze. For depth first searches, I only have the threads paint the path they are currently on, not every square they have visited. This makes it easier to distinguish this algorithm from a breadth first search that paints every seen maze square. If you are looking at static images, not the live animations, the solution you are seeing is a freeze frame of all the threads at the time the game is over: depth first search shows the current position of each thread and the path it took from the start to get there, and breadth first search shows every square visited by all threads at the time a game finishes. Finally, there is `floodfs` solver that is the exact same as a normal depth first search. However, I leave all squares visited by each depth first search colored. This creates a very colorful depth first flooding of the map as threads explore in their respective biased directions. These solvers and their colors create interesting results for the games they play.

![games-showcase](https://github.com/agl-alexglopez/multithreading-with-mazes-in-rust/blob/main/images/games-showcase.png)

The `hunt` game randomly places a start and a finish then sets the threads loose to see who finds it first.

![hunt-demo](https://github.com/agl-alexglopez/multithreading-with-mazes-in-rust/blob/main/images/hunt-demo.gif)

The `gather` game forces every thread to find a finish square and will not stop until each has found their own. This is a colorful game to watch with a breadth first search solving algorithm.

![gather-demo](https://github.com/agl-alexglopez/multithreading-with-mazes-in-rust/blob/main/images/gather-demo.gif)

The `corners` game places each thread in a corner of the maze and they all race to the center to get the finish square. This is a good test to make sure the mazes that the builder algorithms produce are perfect, especially when run with a breadth first search.

![corners-demo](https://github.com/agl-alexglopez/multithreading-with-mazes-in-rust/blob/main/images/corners-demo.gif)

### Draw Flag

The `-d` flag determines the lines used to draw the maze. The walls are an interesting problem in this project and the way I chose to address walls has allowed me to easily implement both wall adder and path carver algorithms, which I am happy with. Unfortunately, Windows Terminal running WSL2 cannot perfectly connect the horizontal Unicode wall lines, but the result still looks good. MacOS and Linux distributions like PopOS draw everything perfectly and smoothly. You can try all the wall styles out to see which you like the most.

### Animation Flags

The `-ba` flag indicates the speed of the builder animation on a scale from 1-7. The `-sa` flag does the same for the solver animation. This allows you to decide how fast the build or solve process should run. Faster speeds are needed if you zoom out to draw very large mazes.