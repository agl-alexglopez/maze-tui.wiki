This program remains solely for rapid prototyping of new visualization ideas and design decisions. It completely clears the command line and outputs directly to stdout. Please don't use it if that would upset you. Use the TUI program instead! The program `run_maze` is intended to handle many combinations of user specified settings in any order so that you can control exactly the maze that you see built and solved. Here are the flags and arguments provided by the program.

```zsh
$ cd maze_progs/
$ cargo build --release
$ cargo run --release --bin run_maze
```

Examples:

```zsh
cargo run --release --bin run_maze
cargo run --release --bin run_maze -- -r 51 -c 111 -b rdfs -s bfs-hunt
cargo run --release --bin run_maze -- -c 111 -s bfs-gather
cargo run --release --bin run_maze -- -s bfs-corners -w round -b fractal
cargo run --release --bin run_maze -- -s dfs-hunt -ba 4 -sa 5 -b wilson-walls -m x
cargo run --release --bin run_maze -- -h
```

## Settings Detailed

For the full list of settings see the [Detailed-Settings](https://github.com/agl-alexglopez/maze-tui/wiki/Detailed-Settings) page.

### Row and Column

![dimensions](https://github.com/agl-alexglopez/maze-tui/blob/main/images/dimension-showcase.png)

The `-r` and `-c` flags let you set the dimensions of the maze. Note that my programs enforce that rows and columns must be odd, and it will enforce this by incrementing an even value, but this does not affect your usage of the program. As the image above demonstrates, zooming out with `<CTRL-(-)>`, or `CTRL-(+)` allows you to test huge mazes. Note that performance will decrease with size and WSL2 on Windows seems to struggle the most, while MacOS runs quite smoothly regardless of size. Try the `-d contrast` option as pictured if performance is an issue. This options seems to provide smooth performance on all tested platforms.

## Animation Flags

The `-ba` flag indicates the speed of the builder animation on a scale from 1-7. The `-sa` flag does the same for the solver animation. This allows you to decide how fast the build or solve process should run. Faster speeds are needed if you zoom out to draw very large mazes.
