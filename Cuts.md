This option finds the Cut Vertices ( AKA Articulation Points ) in an undirected graph.  These are the vertices that, if any one is removed, then the graph is split into an increased number of unconnected components.

# Input

## format

The first line specifies the calculation required.  It must contain

`format cuts`

## Links
| Column | Description |
|---|---|
1 | l for link
2 | node name
3 | node name


# Algorithm

Finds cut vertices using the Tarjan algorithm.  https://en.wikipedia.org/wiki/Biconnected_component



