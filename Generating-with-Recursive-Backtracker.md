# Randomized Recursive Depth First Search

![rdfs-loop](https://github.com/agl-alexglopez/multithreading-with-mazes/blob/main/images/rdfs-loop.gif)

This is the classic maze building algorithm. It works by randomly carving out valid walls into passages until it can no longer progress down its current branch. Then it takes one step back and repeats the process. More formally here is the pseudocode.

```txt
mark a random starting point as the origin of all paths

while there are valid maze paths to carve

	mark the current square as visited

	for every neighboring square divided by a wall in random order

		if the neighbor is valid and not seen

			break the wall between current and neighbor

			mark neighbor with the direction you came from

			current becomes next

			continue the outer while loop

	if we are not at the origin

		backtrack to the previous square
```

This is an algorithm that has many optimization possibilities. The most notable actually makes an appearance in the gif that you see above. I encode the directions for backtracking into the bits of a square. In fact, we only need three bits to know how to backtrack and we use them to index into a table with the row and column directions we need to step to. Fortunately for the animation we can also encode those backtracking directions as color coded arrows with those same three bits so you can actually see the markers that we are leaving on the squares. Overall, this is a great algorithm to watch and solve. It is especially fun to watch zoomed out on massive mazes.
