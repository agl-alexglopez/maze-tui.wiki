If you would like to see some cool mazes right away, run the demo I have included. It runs infinite random permutations of maze builder, solver, and measurement animations so you can see a wide range of what the project has to offer. Stop the loop at any time with `CTRL<C>`. I would recommend the TUI application instead.

```zsh
$ cd maze_progs/
$ cargo build --release
$ cargo run --release --bin demo
# Or set the rows and columns to your liking for bigger or smaller demo mazes.
$ cargo run --release --bin demo -- -r 50 -c 50
```
## Animation Flags

The `-ba` flag indicates the speed of the builder animation on a scale from 1-7. The `-sa` flag does the same for the solver animation. This allows you to decide how fast the build or solve process should run. Faster speeds are needed if you zoom out to draw very large mazes.
