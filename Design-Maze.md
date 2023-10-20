Designing the structure and data of the maze was one of the more enjoyable parts of this project. From the beginning, I decided the maze would be made up of the smallest data necessary to achieve my design. I enjoy bit manipulations and found that everything needed for the design could be fit into an unsigned 16 bit integer. Here is how the bits are allotted.

```rust
// When a builder uses the bits, here is what is available.
//
// wall structure----------------------||||
// ------------------------------------||||
// 0 backtrack marker bit------------| ||||
// 1 backtrack marker bit ----------|| ||||
// 2 backtrack marker bit----------||| ||||
// 3 unused-----------------------|||| ||||
// -------------------------------|||| ||||
// 0 unused bit-----------------| |||| ||||
// 1 unused bit----------------|| |||| ||||
// 2 unused bit---------------||| |||| ||||
// 3 unused bit--------------|||| |||| ||||
// --------------------------|||| |||| ||||
// maze build bit----------| |||| |||| ||||
// maze paths bit---------|| |||| |||| ||||
// maze start bit--------||| |||| |||| ||||
// maze goals bit-------|||| |||| |||| ||||
//                    0b0000 0000 0000 0000
//
// The builder must zero out any used middle 8 bits when done.
// The solver can then use those bits if they wish.
//
// wall structure----------------------||||
// ------------------------------------||||
// 0 thread paint--------------------| ||||
// 1 thread paint-------------------|| ||||
// 2 thread paint------------------||| ||||
// 3 thread paint-----------------|||| ||||
// -------------------------------|||| ||||
// 0 thread cache---------------| |||| ||||
// 1 thread cache--------------|| |||| ||||
// 2 thread cache-------------||| |||| ||||
// 3 thread cache------------|||| |||| ||||
// --------------------------|||| |||| ||||
// maze build bit----------| |||| |||| ||||
// maze paths bit---------|| |||| |||| ||||
// maze start bit--------||| |||| |||| ||||
// maze goals bit-------|||| |||| |||| ||||
//                    0b0000 0000 0000 0000
pub type Square = u16;
```

We then place these `Square`'s in a flat `Vec<Square>`, using row by column multiplication to get to a square we want: `maze[row * row_width + col]`.

There is much happening in these bits, so let's break down the important allotments.

## Walls

Thinking of a good scheme for the walls was a great challenge. By serendipity, however, there is a great scheme for building walls to a maze that only needs four bits thanks to Unicode Box Drawing characters. These are usually used to create nice boxes around text and tables in command line applications, but they are **perfect** for building beautiful lines for walls in a maze.  

The approach I took to building maze walls is as follows.

- Mark whether a cell is a path or a wall with a single bit.
- If it is a wall the least significant 4 bits will tell you how the wall is built.
- A wall is built by recording where other walls are in relation to it.
	- In other words, a wall cell might record the following: "I am a wall cell and I am connected to a wall to my North and East."
	- Because we have four bits available, there are 16 possible configurations and each bit is responsible for turning on if there is another wall in that cardinal direction or off if there is no wall.
- With this method, every wall records how it fits into the larger puzzle of connected wall cells.

With the data recorded for how each wall cell connects to others we have the instructions we need to draw the cell. It turns out that there are 16 unique Unicode Box Drawing characters that perfectly describe every possible wall configuration that can occur in a maze. All we need to do is make a table of size 16 that stores all of the possible wall configurations. Here is that table.

```rust
pub const NORTH_WALL: WallLine = 0b0001;
pub const EAST_WALL: WallLine = 0b0010;
pub const SOUTH_WALL: WallLine = 0b0100;
pub const WEST_WALL: WallLine = 0b1000;
// Walls are constructed in terms of other walls they need to connect to. For example, read
// 0b0011 as, "this is a wall square that must connect to other walls to the East and North."
const WALL_ROW: usize = 16;
pub static WALL_STYLES: [&str; 96] = [
    // 0bWestSouthEastNorth. Note: 0b0000 is a floating wall with no walls around.
    // Then, count from 0 (0b0000) to 15 (0b1111) in binary to form different wall shapes.
    // sharp
    "■", "╵", "╶", "└", "╷", "│", "┌", "├", "╴", "┘", "─", "┴", "┐", "┤", "┬", "┼",
    // rounded
    "●", "╵", "╶", "╰", "╷", "│", "╭", "├", "╴", "╯", "─", "┴", "╮", "┤", "┬", "┼",
    // doubles
    "◫", "║", "═", "╚", "║", "║", "╔", "╠", "═", "╝", "═", "╩", "╗", "╣", "╦", "╬",
    // bold
    "■", "╹", "╺", "┗", "╻", "┃", "┏", "┣", "╸", "┛", "━", "┻", "┓", "┫", "┳", "╋",
    // contrast
    "█", "█", "█", "█", "█", "█", "█", "█", "█", "█", "█", "█", "█", "█", "█", "█",
    // spikes
    "✸", "╀", "┾", "╊", "╁", "╂", "╆", "╊", "┽", "╃", "┿", "╇", "╅", "╉", "╈", "╋",
];
```

As you can see from the sharp, rounded, and bold wall designs, those arrays store the most detailed walls. There is a unique and exact wall shape to describe exactly how a wall should connect to other walls. The other styles are thrown in because they also look great even if they do not have as much detail as the original box drawing unicode characters. On terminals that appropriately render unicode box drawing characters, we can then get these beautifully connected mazes.

![unicode-walls](https://github.com/agl-alexglopez/multithreading-with-mazes-in-rust/blob/main/images/unicode-walls.png)

## Paint

Another notable use of bits is how we visualize the multithreaded solvers in real time. A similar design principle to the walls is at play. We choose 4 bits available to us in order to communicate some visual information about a square. In this case, we are recording which solvers have passed a square. Because we animate the solvers in real time if needed, I figured the maze already had all the storage we needed and there was no need to create complicated thread-safe data structures to try to animate thread interactions. Here are the basic principles.

- Each of the 4 solver threads is given a color.
- This color is left as a stamp on any square the solver passes in the form of turning on one of 4 bits.
- If another solver passes the same square, it will also turn on a bit.
- These colors mix to form somewhat logical colors that clearly indicate exactly where threads have travelled on the maze.

We will similarly set up a precomputed table of all 16 colors that can be produced. Then, if we see that a square is a path, we will use the value created by the four bits to index into the table. This is the same method we used for wall drawing, now it is just for thread colors on paths. I experimented with some differnet block styles based on traffic of the threads so these structs have an options to specify the block character we should use. I went back to a standard full block but there were some interesting ideas with changing the thickness of the block based on how many threads passed a square. In practice it did not look great however.

```rust
// Threads Overlaps. The zero thread is the zero index bit with a value of 1.
// Each of the four threads has a one bit that represents them. When they
// overlap during a solution their bits mix to form interesting colors.
pub static THREAD_COLORS: [ThreadColor; 16] = [
    // 0b0000
    ThreadColor {
        block: ' ',
        ansi: 0,
    },
    // 0b0001
    ThreadColor {
        block: BLOCK,
        ansi: ANSI_RED,
    },
    // 0b0010
    ThreadColor {
        block: BLOCK,
        ansi: ANSI_GRN,
    },
    // 0b0011
    ThreadColor {
        block: BLOCK,
        ansi: 3,
    },
    // 0b0100
    ThreadColor {
        block: BLOCK,
        ansi: ANSI_BLU,
    },
    // 0b0101
    ThreadColor {
        block: BLOCK,
        ansi: 201,
    },
    // 0b0110
    ThreadColor {
        block: BLOCK,
        ansi: ANSI_CYN,
    },
    // 0b0111
    ThreadColor {
        block: BLOCK,
        ansi: 121,
    },
    // 0b1000
    ThreadColor {
        block: BLOCK,
        ansi: ANSI_PRP,
    },
    // 0b1001
    ThreadColor {
        block: BLOCK,
        ansi: 204,
    },
    // 0b1010
    ThreadColor {
        block: BLOCK,
        ansi: 106,
    },
    // 0b1011
    ThreadColor {
        block: BLOCK,
        ansi: 105,
    },
    // 0b1100
    ThreadColor {
        block: BLOCK,
        ansi: 57,
    },
    // 0b1101
    ThreadColor {
        block: BLOCK,
        ansi: 89,
    },
    // 0b1110
    ThreadColor {
        block: BLOCK,
        ansi: 60,
    },
    // 0b1111
    ThreadColor {
        block: BLOCK,
        ansi: 231,
    },
];
```

I thought this color style would be more compatible with various terminals but will probably change it to a full RGB scheme color codes for better mixing of thread colors. However, for now the colors mix fine. This then produces images that make it easy to see where threads have gone. Or, if you animate the maze solvers, you will see in real time where every solver travels.

![solver-loop](https://github.com/agl-alexglopez/multithreading-with-mazes-in-rust/blob/main/images/solver-loop.gif)

## Backtracking

Finally, the last use of bits that I think is interesting is one utilized by backtracking builder algorithms such as randomized depth first search and Wilson's algorithm.

If a builder is progressing through its algorithm, but needs the ability to backtrack when it has terminated a branch of its exploration, we only need three bits. These three bits will be able to communicate the following about a square.

- I came from the North.
- I came from the East.
- I came from the South.
- I came from the West.

A builder algorithm can then use this instruction to return to the necessary square to continue backtracking. Here is the table we use to achieve this.

```rust
pub const MARKERS_MASK: BacktrackMarker = 0b1111_0000;
pub const FROM_NORTH: BacktrackMarker = 0b0001_0000;
pub const FROM_EAST: BacktrackMarker = 0b0010_0000;
pub const FROM_SOUTH: BacktrackMarker = 0b0011_0000;
pub const FROM_WEST: BacktrackMarker = 0b0100_0000;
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

![rdfs-loop](https://github.com/agl-alexglopez/multithreading-with-mazes-in-rust/blob/main/images/rdfs-loop.gif)

There are a few more uses of the bits that pop up, but those can be seen in the source code directly.
