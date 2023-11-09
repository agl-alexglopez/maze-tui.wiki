Designing the structure and data of the maze was one of the more enjoyable parts of this project. From the beginning, I decided the maze would be made up of the smallest data necessary to achieve my design. I enjoy bit manipulations and found that everything needed for the design could be fit into an unsigned 32 bit integer. Here is how the bits are allotted.

```rust
// We may use some color mixing bits for backtracking info.
// However, they must be cleared if used before algorithm finishes.
// 24 bit thread color mixing-----|---------------------------|
// ------------------------------ |||| |||| |||| |||| |||| ||||
// walls / thread cache------|||| |||| |||| |||| |||| |||| ||||
// --------------------------|||| |||| |||| |||| |||| |||| ||||
// maze build bit----------| |||| |||| |||| |||| |||| |||| ||||
// maze paths bit---------|| |||| |||| |||| |||| |||| |||| ||||
// maze start bit--------||| |||| |||| |||| |||| |||| |||| ||||
// maze goals bit-------|||| |||| |||| |||| |||| |||| |||| ||||
//                    0b0000 0000 0000 0000 0000 0000 0000 0000
//
// The maze builder is responsible for zeroing out the direction bits as part of the
// building process. When solving the maze we adjust how we use the middle bits.
//
// 24 bit thread color mixing-----|---------------------------|
// ------------------------------ |||| |||| |||| |||| |||| ||||
// walls / thread cache------|||| |||| |||| |||| |||| |||| ||||
// --------------------------|||| |||| |||| |||| |||| |||| ||||
// maze build bit----------| |||| |||| |||| |||| |||| |||| ||||
// maze paths bit---------|| |||| |||| |||| |||| |||| |||| ||||
// maze start bit--------||| |||| |||| |||| |||| |||| |||| ||||
// maze goals bit-------|||| |||| |||| |||| |||| |||| |||| ||||
//                    0b0000 0000 0000 0000 0000 0000 0000 0000
pub type Square = u32;
pub type WallLine = u32;
```

We then place these `Square`'s in a flat `Vec<Square>`, using row by column multiplication to get to a square we want: `maze[row * row_width + col]`.

There is much happening in these bits, so let's break down the important allotments.

## Walls

Thinking of a good scheme for the walls was a great challenge. By serendipity, however, there is a great scheme for building walls to a maze that only needs four bits thanks to Unicode Box Drawing characters. These are usually used to create nice boxes around text and tables in command line applications, but they are **perfect** for building beautiful lines for walls in a maze.

The approach I took to building maze walls is as follows.

- Mark whether a cell is a path or a wall with a single bit.
- If it is a wall use 4 of the 32 bits to tell you how the wall is built.
- A wall is built by recording where other walls are in relation to it.
	- In other words, a wall cell might record the following: "I am a wall cell and I am connected to a wall to my North and East."
	- Because we have four bits available, there are 16 possible configurations and each bit is responsible for turning on if there is another wall in that cardinal direction or off if there is no wall.
- With this method, every wall records how it fits into the larger puzzle of connected wall cells.

With the data recorded for how each wall cell connects to others we have the instructions we need to draw the cell. It turns out that there are 16 unique Unicode Box Drawing characters that perfectly describe every possible wall configuration that can occur in a maze. All we need to do is make a table of size 16 that stores all of the possible wall configurations. Here is that table.

```rust
pub const NORTH_WALL: WallLine = 0x1000000;
pub const EAST_WALL: WallLine = 0x2000000;
pub const SOUTH_WALL: WallLine = 0x4000000;
pub const WEST_WALL: WallLine = 0x8000000;
// Walls are constructed in terms of other walls they need to connect to. For example, read
// 0b0011 as, "this is a wall square that must connect to other walls to the East and North."
const WALL_ROW: usize = 16;
pub static WALL_STYLES: [char; 128] = [
    // 0bWestSouthEastNorth. Note: 0b0000 is a floating wall with no walls around.
    // Then, count from 0 (0b0000) to 15 (0b1111) in binary to form different wall shapes.
    // mini
    '▀', '▀', '▀', '▀', '█', '█', '█', '█', '▀', '▀', '▀', '▀', '█', '█', '█', '█',
    // sharp
    '■', '╵', '╶', '└', '╷', '│', '┌', '├', '╴', '┘', '─', '┴', '┐', '┤', '┬', '┼',
    // rounded
    '●', '╵', '╶', '╰', '╷', '│', '╭', '├', '╴', '╯', '─', '┴', '╮', '┤', '┬', '┼',
    // doubles
    '◫', '║', '═', '╚', '║', '║', '╔', '╠', '═', '╝', '═', '╩', '╗', '╣', '╦', '╬',
    // bold
    '■', '╹', '╺', '┗', '╻', '┃', '┏', '┣', '╸', '┛', '━', '┻', '┓', '┫', '┳', '╋',
    // contrast
    '█', '█', '█', '█', '█', '█', '█', '█', '█', '█', '█', '█', '█', '█', '█', '█',
    // half
    '▄', '█', '▄', '█', '▄', '█', '▄', '█', '▄', '█', '▄', '█', '▄', '█', '▄', '█',
    // spikes
    '✸', '╀', '┾', '╊', '╁', '╂', '╆', '╊', '┽', '╃', '┿', '╇', '╅', '╉', '╈', '╋',
];
```

As you can see from the sharp, rounded, and bold wall designs, those arrays store the most detailed walls. There is a unique and exact wall shape to describe exactly how a wall should connect to other walls. The other styles are thrown in because they also look great even if they do not have as much detail as the original box drawing unicode characters. On terminals that appropriately render unicode box drawing characters, we can then get these beautifully connected mazes.

![unicode-walls](https://github.com/agl-alexglopez/maze-tui/blob/main/images/unicode-walls.png)

## Paint

Another notable use of bits is how we visualize the multithreaded solvers. In the TUI application I need the ability to record the history of every algorithm that acts on the mazes including the solving algorithms. To make this easier I chose an encoding for the solving threads that utilizes color theory and the bits of a maze square.

- Each of the 4 solver threads is given a unique color.
- This color is left as a stamp on any square the solver passes in the form of turning some combination of the lowest order 24 bits on to represent a 24 bit RGB color.
- If another solver passes the same square, it will also leave its color on the square with a bitwise OR operation.
- These colors mix to form logical colors that clearly indicate exactly where threads have travelled on the maze.

To choose these colors I looked to color theory. A tetradic color scheme is one in which four colors compliment each other by sharing a 90 or 180 degree relationship between one another. This effectively forms a rectangle, and sometimes a square, of colors that balanced and complement each other well.

![tetrad](https://github.com/agl-alexglopez/maze-tui/blob/main/images/tetrad.png)

The challenge with this approach is that I must choose 4 colors such that they do not have any overlapping bits among the 24 bit representations. This is because some solver algorithms use backtracking leading to not only stamping squares with their colors, but also removing their color as they backtrack. This backtracking operation cannot affect the information left by other threads regarding their color representation. In other words, if we have the following square in our maze, `let square = COLOR_1 | COLOR_2 | COLOR_3;`, then if thread one backtracks, the following statement must remain true, `(square & !COLOR_1) == COLOR_2 | COLOR_3`. Finding these four colors was a challenge that I was having trouble with until I got help from [StackOverflow](https://stackoverflow.com/questions/77441620/how-do-i-find-4-complementary-24bit-rgb-colors-with-no-overlapping-bits). The trickiest part was maintaining the tetradic property so that the colors would always be distinguishable from one another. While a perfect tetrad is not required it is a good starting point to ensure distinguishable colors.

```rust
pub const THREAD_MASK: ThreadPaint = 0xFFFFFF;
pub const RED_MASK: ThreadPaint = 0xFF0000;
pub const RED_SHIFT: ThreadPaint = 16;
pub const GREEN_MASK: ThreadPaint = 0xFF00;
pub const GREEN_SHIFT: ThreadPaint = 8;
pub const BLUE_MASK: ThreadPaint = 0xFF;
pub const ANSI_CYN: u8 = 14;
// Credit to Caesar on StackOverflow for writing the program to find this tetrad of colors.
pub const THREAD_MASKS: [ThreadPaint; 4] = [0x880044, 0x766002, 0x009531, 0x010a88];
```
## Backtracking

Finally, the last use of bits that I think is interesting is one utilized by backtracking builder algorithms such as randomized depth first search and Wilson's algorithm.

If a builder is progressing through its algorithm, but needs the ability to backtrack when it has terminated a branch of its exploration, we only need three bits. These three bits will be able to communicate the following about a square.

- I came from the North.
- I came from the East.
- I came from the South.
- I came from the West.

A builder algorithm can then use this instruction to return to the necessary square to continue backtracking. Here is the table we use to achieve this.

```rust
pub const MARKERS_MASK: BacktrackMarker = 0b1111;
pub const FROM_NORTH: BacktrackMarker = 0b0001;
pub const FROM_EAST: BacktrackMarker = 0b0010;
pub const FROM_SOUTH: BacktrackMarker = 0b0011;
pub const FROM_WEST: BacktrackMarker = 0b0100;
pub static BACKTRACKING_SYMBOLS: [BacktrackSymbol; 5] = [
    BacktrackSymbol {
        // Origin
        arrow: ' ',
        ansi: 0,
    },
    BacktrackSymbol {
        // From North
        arrow: '↑',
        ansi: 1,
    },
    BacktrackSymbol {
        // From East
        arrow: '→',
        ansi: 2,
    },
    BacktrackSymbol {
        // From South
        arrow: '↓',
        ansi: 3,
    },
    BacktrackSymbol {
        // From West
        arrow: '←',
        ansi: 4,
    },
];
pub const BACKTRACKING_POINTS: [maze::Point; 5] = [
    maze::Point { row: 0, col: 0 },
    maze::Point { row: -2, col: 0 },
    maze::Point { row: 0, col: 2 },
    maze::Point { row: 2, col: 0 },
    maze::Point { row: 0, col: -2 },
];
```

Having the `Point` type use signed integers, allows me to invariantly add two fields of a backtracking point to the current point without worrying about cases or directions. However, I understand the integer type mismatches and casts throughout this repo might not be ideal.

```rust
let next = maze::Point {row: cur.row + p.row, col: cur.col + p.col};
```

This pattern is used throughout the repository. Then, in addition to backtracking logically, we can visualize the exact marks a backtracking builder is using. Here is the randomized depth first search leaving color coded arrows behind as it builds.

![rdfs-loop](https://github.com/agl-alexglopez/maze-tui/blob/main/images/rdfs-loop.gif)

There are a few more uses of the bits that pop up, but those can be seen in the source code directly.
