This option finds the paths between two nodes in a directed graph

# Input

## format

The first line specifies the calculation required.  It must contain

`format allPaths`


## Links
| Column | Description |
|---|---|
1 | l for link
2 | src node name
3 | dst node name

## start
| Column | Description |
|---|---|
1 | s
2 | starting node name


## end
| Column | Description |
|---|---|
1 | e
2 | node name


# Example

```
format allpaths
l a b
l b c
l a d
l d c
l a e
l e c
s a
e c

```

![image](https://user-images.githubusercontent.com/2046227/224511275-a21fdd5d-8dcd-48f9-870e-d409d187f719.png)

# Algorithm

The algorithm is a modified depth first search

- Start by putting the start vertex on top of a stack.
- LOOP
    - IF stack empty, STOP
    - Take the top vertex of the stack and add it to the visited list and the current path
    - Add adjacent vertices which aren't in the visited list to the top of the stack.
    - If the destination has been reached
        - Add current path to output
        - Backtrack along path to vertex adjacent to vertex on top of stack, marking vertices as unvisited

# Performance

Run time for running the All Paths algorithm to find all the  paths between two randomly selected vertices on large graphs downloaded from https://dyngraphlab.github.io/. Longest result from 3 runs using the graphex application.

| Vertex Count | Edge Count | Run time ( secs ) |
|---|---|---|
|4,700 | 27,000 | 20 |




