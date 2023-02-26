This option finds the cycles in a directed graph

# Input

## format

The first line specifies the calculation required.  It must contain

`format cycle`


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

The starting node is important, unless every node is reachable from every other node.  If the vertices of a cycle cannot be reached from the starting node then the cycle will not be found.

## Example

```
format cycle
l a b
l b c
l c d
l d a
s a





