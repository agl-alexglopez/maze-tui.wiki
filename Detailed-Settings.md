The settings I have written here apply to any programs remaining in this repository. I have consolidated them here because there are smaller input/output based programs that were prototypes in the leadup to the tui program. Any settings specific to those programs are left in their respective pages.

## Builder Flag

The `-b` flag allows you to specify the algorithm that builds the maze. Maze generation is a deep and fascinating topic because it touches on so many interesting ideas, data structures, and implementation details. I will try to add a writeup for each algorithm in this repository in further detail below.

## Modification Flag

![modification-demo](https://github.com/agl-alexglopez/multithreading-with-mazes-in-rust/blob/main/images/modification-demo.png)

The `-m` flag places user designated paths in a maze. Most algorithms in the maze generator produce *perfect* mazes. This means that there is a unique path between any two points in the maze, there are no loops, and all locations in the maze are reachable. We can completely ruin this concept by cutting a path through the maze, destroying all walls that lie in the path of our modification. This can create chaotic paths and overlaps between threads.

## Solver Flag

![rdfs-solver-demo](https://github.com/agl-alexglopez/multithreading-with-mazes-in-rust/blob/main/images/rdfs-solver-demo.png)

The `-s` flag allows you to select the maze solver algorithm. The purpose of this repository is to explore how multithreading can apply to maze algorithms. So far, I have only implemented maze solvers that are multithreading, but I am looking forward to multithreading the maze generation algorithms that would support it. The options are simple for now with breadth and depth first search. However, randomized depth first search can provide interesting results on some maps, like the arena pictured above. As a bonus, breadth first search provides the shortest path for the winning thread, as highlighted in the title image in this repository, when threads are searching for one finish.

### Color Key

An important detail for the solvers is that you can trace the exact path of every thread due to my use of colors. Each thread has a unique color. When a thread walks along a maze path it will leave its color mark behind. If another thread crosses the same path, it will leave its color as well. Internally I use a single bit for each thread to help in determining what color should result in various threads passing a square. Underneath the mazes you are seeing that color key. Each thread gets their own bit and there are fifteen possible color combinations, not including no color for zero. This creates mixed colors that help you identify exactly where threads have gone in the maze. For depth first searches, I only have the threads paint the path they are currently on, not every square they have visited. This makes it easier to distinguish this algorithm from a breadth first search that paints every seen maze square. If you are looking at static images, not the live animations, the solution you are seeing is a freeze frame of all the threads at the time the game is over: depth first search shows the current position of each thread and the path it took from the start to get there, and breadth first search shows every square visited by all threads at the time a game finishes. Finally, there is `floodfs` solver that is the exact same as a normal depth first search. However, I leave all squares visited by each depth first search colored. This creates a very colorful depth first flooding of the map as threads explore in their respective biased directions. These solvers and their colors create interesting results for the games they play.

![games-showcase](https://github.com/agl-alexglopez/multithreading-with-mazes-in-rust/blob/main/images/games-showcase.png)

The `hunt` game randomly places a start and a finish then sets the threads loose to see who finds it first.

![hunt-demo](https://github.com/agl-alexglopez/multithreading-with-mazes-in-rust/blob/main/images/hunt-demo.gif)

The `gather` game forces every thread to find a finish square and will not stop until each has found their own. This is a colorful game to watch with a breadth first search solving algorithm.

![gather-demo](https://github.com/agl-alexglopez/multithreading-with-mazes-in-rust/blob/main/images/gather-demo.gif)

The `corners` game places each thread in a corner of the maze and they all race to the center to get the finish square. This is a good test to make sure the mazes that the builder algorithms produce are perfect, especially when run with a breadth first search.

![corners-demo](https://github.com/agl-alexglopez/multithreading-with-mazes-in-rust/blob/main/images/corners-demo.gif)

## Measurements

If you happen to choose the `distance` or `runs` solvers you will be greeted with a slightly different process. The measurement programs solve mazes based on some criteria we want measured. We can make a heat map of the distance from a single point or measure the bias of straight paths, for example. This section may grow in the future but these types of programs are helpful for understanding the features of the mazes.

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

## Wall Flag

The `-w` flag determines the lines used to draw the maze. The walls are an interesting problem in this project and the way I chose to address walls has allowed me to easily implement both wall adder and path carver algorithms, which I am happy with. Unfortunately, Windows Terminal running WSL2 cannot perfectly connect the horizontal Unicode wall lines, but the result still looks good. MacOS and Linux distributions like PopOS draw everything perfectly and smoothly. You can try all the wall styles out to see which you like the most.

## Animation Flags

The `-ba` flag indicates the speed of the builder animation on a scale from 1-7. The `-sa` flag does the same for the solver animation. This allows you to decide how fast the build or solve process should run. Faster speeds are needed if you zoom out to draw very large mazes.
