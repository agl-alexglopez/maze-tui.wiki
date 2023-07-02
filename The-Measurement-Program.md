# Measure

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