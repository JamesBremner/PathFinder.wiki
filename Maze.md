Find path through a 2D grid maze

The generated mazes are specified in a text file using "ascii art".  

<pre>
C:\Users\James\code\PathFinder\bin>maze ../dat/maze1.txt
format maze
+---+---+---+---+---+---+---+---+
|   |   |       |       |       |
+   +   +   +   +---+   +---+   +
|       |   |   |               |
+   +---+   +---+   +---+---+---+
|       |       |       | *   *  
+   +---+---+   +---+   +   +---+
  *   *         |     *   *     |
+---+   +---+---+---+   +---+---+
|     *   *   * | *   *         |
+   +---+---+   +   +---+---+   +
|       |     * | *     |       |
+---+---+---+   +   +---+---+---+
|       |     *   * |   |       |
+   +   +---+   +   +   +   +   +
|   |           |           |   |
+---+---+---+---+---+---+---+---+
</pre>

```
'+' represents the corner of a cell
'|' represents a vertical wall between two cells
'---' represents a horizontal wall between two cells
'*' represents a cell visited on the solution path
```

The path through the maze is found using the Dijkstra algorithm. 
