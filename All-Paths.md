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

 1. Apply Dijkstra to find cheapest path
 2. Increment cost of links in path
 3. Repeat until no new path found


        





