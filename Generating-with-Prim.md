# Prim

![prim-loop](https://github.com/agl-alexglopez/multithreading-with-mazes-in-rust/blob/main/images/prim-loop.gif)

There are many versions of Prim's algorithm: simplified, true, and truest are three that I am aware of. I went with true Prim's algorithm and here is how it works.

```txt
load all path cell into a lookup table and give each a random cost

choose a random starting cell

enqueue this cell into a min priority queue by cost

while the min priority queue is not empty

	mark the current cell as visited

	set cell MIN with cost = INFINITY

	for each valid neighbor

		if this neighbor has a lower cost than MIN

			MIN = neighbor

	if MIN is not equal to INFINITY

		break the wall between current and MIN joining squares

		push MIN into the min priority queue

	else

		pop from the min priority

```

This algorithm spreads out nicely as it builds like clusters all over the grid. It is also space inefficient at this time. I hear there are optimizations and will try to learn more.