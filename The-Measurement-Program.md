This next section is pretty much directly inspired by Jamis Buck's implementation of colorizing his mazes based upon distance from a starting point, most commonly the center. All settings for this section are based on being able to see some aspect of maze quality rated with a color heat map. The program works by painting the maze, starting at a single point, based on some criterion such as distance from that point. This can help us assess the quality of the mazes that we produce. Here are the settings to use the program.

```zsh
$ cd maze_progs/
$ cargo build --release
$ cargo run --release --bin measure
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
- `-p` Painter flag. Set maze measuring algorithm.
    - `distance` - Distance from the center.
    - `runs` - Run length bias of straight passages.
- `-d` Draw flag. Set the line style for the maze.
	- `sharp` - The default straight lines.
	- `round` - Rounded corners.
	- `doubles` - Sharp double lines.
	- `bold` - Thicker straight lines.
	- `contrast` - Full block width and height walls.
	- `spikes` - Connected lines with spikes.
- `-pa` Painter Animation flag. Watch the maze solution.
	- Any number 1-7. Speed increases with number.
- `-ba` Builder Animation flag. Watch the maze build.
	- Any number 1-7. Speed increases with number.
- `-h` Help flag. Make this prompt appear.

If any flags are omitted, defaults are used.

Examples:

```zsh
cargo run --release --bin measure
cargo run --release --bin measure -- -r 51 -c 111 -b rdfs
cargo run --release --bin measure -- -c 111 -p distance -ba 5 -pa 5
cargo run --release --bin measure -- -h
```

### Distance

This is a basic concept that can reveal great details about mazes that are hard for use to notice just by looking them over. Starting from the center, every cell is simple coded with an intensity corresponding to the distance from the center. Lighter colors mean a path cell is closer to the center while darker colors are further from the center. You can choose to view the image as a static complete image all at once or animate the coloring process. I randomize the color you may see between red, green, and blue. There is no deeper significance to the color channel choice.

![measure-distance-static](https://github.com/agl-alexglopez/multithreading-with-mazes-in-rust/blob/main/images/measure-distance-static.png)

The animated version is basically a visual representation of a breadth first search with coloring parameters added in.

![measure-distance-animated](https://github.com/agl-alexglopez/multithreading-with-mazes-in-rust/blob/main/images/measure-distance-animated.gif)

### Run Length

This measurement will tell you the bias for straight passages that a maze has. Relative to the center of the maze you will see the bias for straight passages illustrated with a color heat map. For example, compare the tendency for long passages in a algorithm like the recursive backtracker when compared to the short dead ends in one like prim.

![measure-runs-static](https://github.com/agl-alexglopez/multithreading-with-mazes-in-rust/blob/main/images/measure-runs-static.png)

The animated version illustrates the process of finding the runs from a breadth first search perspective.

![measure-runs-animated](https://github.com/agl-alexglopez/multithreading-with-mazes-in-rust/blob/main/images/measure-runs-animated.gif)

## Settings Detailed

### Painter

#### Distance

This is a basic concept that can reveal great details about mazes that are hard for use to notice just by looking them over. Starting from the center, every cell is simple coded with an intensity corresponding to the distance from the center. Lighter colors mean a path cell is closer to the center while darker colors are further from the center. You can choose to view the image as a static complete image all at once or animate the coloring process. I randomize the color you may see between red, green, and blue. There is no deeper significance to the color channel choice.

![measure-distance-static](https://github.com/agl-alexglopez/multithreading-with-mazes-in-rust/blob/main/images/measure-distance-static.png)

The animated version is basically a visual representation of a breadth first search with coloring parameters added in.

![measure-distance-animated](https://github.com/agl-alexglopez/multithreading-with-mazes-in-rust/blob/main/images/measure-distance-animated.gif)

#### Run Length

This measurement will tell you the bias for straight passages that a maze has. Relative to the center of the maze you will see the bias for straight passages illustrated with a color heat map. For example, compare the tendency for long passages in a algorithm like the recursive backtracker when compared to the short dead ends in one like prim.

![measure-runs-static](https://github.com/agl-alexglopez/multithreading-with-mazes-in-rust/blob/main/images/measure-runs-static.png)

The animated version illustrates the process of finding the runs from a breadth first search perspective.

![measure-runs-animated](https://github.com/agl-alexglopez/multithreading-with-mazes-in-rust/blob/main/images/measure-runs-animated.gif)

### Row and Column

![dimensions](https://github.com/agl-alexglopez/multithreading-with-mazes-in-rust/blob/main/images/dimension-showcase.png)

The `-r` and `-c` flags let you set the dimensions of the maze. Note that my programs enforce that rows and columns must be odd, and it will enforce this by incrementing an even value, but this does not affect your usage of the program. As the image above demonstrates, zooming out with `<CTRL-(-)>`, or `CTRL-(+)` allows you to test huge mazes. Note that performance will decrease with size and WSL2 on Windows seems to struggle the most, while MacOS runs quite smoothly regardless of size. Try the `-d contrast` option as pictured if performance is an issue. This options seems to provide smooth performance on all tested platforms.

### Builder Flag

The `-b` flag allows you to specify the algorithm that builds the maze. Maze generation is a deep and fascinating topic because it touches on so many interesting ideas, data structures, and implementation details. I will try to add a writeup for each algorithm in this repository in further detail below.

### Modification Flag

![modification-demo](https://github.com/agl-alexglopez/multithreading-with-mazes-in-rust/blob/main/images/modification-demo.png)

The `-m` flag places user designated paths in a maze. Most algorithms in the maze generator produce *perfect* mazes. This means that there is a unique path between any two points in the maze, there are no loops, and all locations in the maze are reachable. We can completely ruin this concept by cutting a path through the maze, destroying all walls that lie in the path of our modification. This can create chaotic paths and overlaps between threads.

### Draw Flag

The `-d` flag determines the lines used to draw the maze. The walls are an interesting problem in this project and the way I chose to address walls has allowed me to easily implement both wall adder and path carver algorithms, which I am happy with. Unfortunately, Windows Terminal running WSL2 cannot perfectly connect the horizontal Unicode wall lines, but the result still looks good. MacOS and Linux distributions like PopOS draw everything perfectly and smoothly. You can try all the wall styles out to see which you like the most.

### Animation Flags

The `-ba` flag indicates the speed of the builder animation on a scale from 1-7. The `-sa` flag does the same for the solver animation. This allows you to decide how fast the build or solve process should run. Faster speeds are needed if you zoom out to draw very large mazes.
