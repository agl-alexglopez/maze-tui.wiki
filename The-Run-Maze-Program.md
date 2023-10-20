This program remains solely for rapid prototyping of new visualization ideas and design decisions. It completely clears the command line and outputs directly to stdout. Please don't use it if that would upset you. Use the TUI program instead! The program `run_maze` is intended to handle many combinations of user specified settings in any order so that you can control exactly the maze that you see built and solved. Here are the flags and arguments provided by the program.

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
- `-w` Wall flag. Set the line style for the maze.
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

For the full list of settings see the [Detailed-Settings](https://github.com/agl-alexglopez/maze-tui/wiki/Detailed-Settings) page.

### Row and Column

![dimensions](https://github.com/agl-alexglopez/multithreading-with-mazes-in-rust/blob/main/images/dimension-showcase.png)

The `-r` and `-c` flags let you set the dimensions of the maze. Note that my programs enforce that rows and columns must be odd, and it will enforce this by incrementing an even value, but this does not affect your usage of the program. As the image above demonstrates, zooming out with `<CTRL-(-)>`, or `CTRL-(+)` allows you to test huge mazes. Note that performance will decrease with size and WSL2 on Windows seems to struggle the most, while MacOS runs quite smoothly regardless of size. Try the `-d contrast` option as pictured if performance is an issue. This options seems to provide smooth performance on all tested platforms.
