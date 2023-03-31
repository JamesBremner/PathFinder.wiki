This option finds a minimum cost path from a source node to a destination through costed links.

# Input

## format

The first line specifies the calculation required.  It must contain

`format costs`

## graph mode

| Column | Description |
|---|---|
1 | g for graph

If present, this must be the second line.  It specifies that the links are directed.  If absent the links are undirected.

## Links
| Column | Description |
|---|---|
1 | l for link
2 | src node name
3 | dst node name
4 | cost

Link costs can be negative.  In this case an offset cost will be added to every link so that all costs are zero or positive, and subtracted from the total cost of the path displayed.  Interpretation of the result when negative costs are present requires care.

## start
| Column | Description |
|---|---|
1 | s
2 | starting node name


## end
| Column | Description |
|---|---|
1 | e
2 | node name<br>-1 for paths to all nodes

## Examples


![image](https://user-images.githubusercontent.com/2046227/219882911-22384e7a-a841-4325-ab93-7df2ec108529.png)

![image](https://user-images.githubusercontent.com/2046227/219882826-46f04e52-dd65-46ed-9004-cfe24937cb2b.png)


# Algorithm

Finds path using the Dijkstra algorithm.  https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm

# Performance

Run time for running the Dijkstra algorithm to find the cheapest paths from one randomly selected vertex to every other vertex on large graphs downloaded from https://dyngraphlab.github.io/.  Longest result from 3 runs using the graphex application.

| Vertex Count | Edge Count | Run time ( secs ) |
|---|---|---|
|10,000 | 50,000 | 0.3 |
|145,000 | 2,200,000 | 40 |


