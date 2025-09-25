> [!note]
> **Objectives**
> 1. Trace Dijkstra's algorithm for shortest paths trees.
> 1. Explain why Dijkstra's algorithm might not work with negative edge weights.
> 1. Explain the runtime for Dijkstra's algorithm in terms of priority queue operations.
>
> **Code**: [DijkstraSP.java](https://github.com/kevin-wayne/algs4/blob/master/src/main/java/edu/princeton/cs/algs4/DijkstraSP.java)

Breadth-first search (BFS) can be used to solve the **unweighted shortest paths problem**, of which we've studied 3 variations:

1. **Single-pair shortest paths**: Given a source vertex $s$ and target $t$, what is the shortest path from $s$ to $t$?
1. **Single-source shortest paths**: Given a source vertex $s$ what are the shortest paths from $s$ to all vertices in the graph?
1. **Multiple-source shortest paths**: Given a set of source vertices $s$, what are the shortest paths from any vertex in $s$ to all vertices in the graph?

In the context of BFS and unweighted shortest paths, the metric by which we define "shortest" is the number of edges on the path. But, in Husky Maps, we need a metric that is sensitive to the fact that road segments are not all the same length: the weight of an edge represents the physical distance of a road segment. Longer road segments have larger weights than shorter road segments. We call this the **weighted shortest paths problem**: for the single pair variant, given a source vertex $s$ and target vertex $t$ what is the shortest path from $s$ to $t$ minimizing the _sum total weight of edges_? Watch the following video through the 11:20 mark.

[![Weighted shortest paths problem video screencapture](https://img.youtube.com/vi_webp/Qf8cBml2R2s/maxresdefault.webp)](https://www.youtube-nocookie.com/embed/Qf8cBml2R2s?start=473&end=680)

## Dijkstra's algorithm

**Dijkstra's algorithm** is the most well-known algorithm for finding a weighted SPT in a graph. The algorithm gradually builds a shortest paths tree on each iteration of the `while` loop, selecting the next unvisited vertex based on the **sum total cost of its shortest path**.

```java
public class DijkstraSolver<V> implements ShortestPathSolver<V> {
    private final Map<V, Edge<V>> edgeTo;
    // Maps each vertex to the weight of the best-known shortest path.
    private final Map<V, Double> distTo;

    /**
     * Constructs a new instance by executing Dijkstra's algorithm on the graph from the start.
     *
     * @param graph the input graph.
     * @param start the start vertex.
     */
    public DijkstraSolver(Graph<V> graph, V start) {
        edgeTo = new HashMap<>();
        distTo = new HashMap<>();

        MinPQ<V> perimeter = new DoubleMapMinPQ<>();
        perimeter.add(start, 0.0);

        // The shortest path from the start to the start requires no edges (0 cost).
        edgeTo.put(start, null);
        distTo.put(start, 0.0);

        Set<V> visited = new HashSet<>();

        while (!perimeter.isEmpty()) {
            V from = perimeter.removeMin();
            visited.add(from);

            for (Edge<V> edge : graph.neighbors(from)) {
                V to = edge.to;
                // oldDist is the weight of the best-known path not using this edge.
                double oldDist = distTo.getOrDefault(to, Double.POSITIVE_INFINITY);
                // newDist is the weight of the shortest path using this edge.
                double newDist = distTo.get(from) + edge.weight;
                // Check that we haven't added the vertex to the SPT already...
                // AND the path using this edge is better than the best-known path.
                if (!visited.contains(to) && newDist < oldDist) {
                    edgeTo.put(to, edge);
                    distTo.put(to, newDist);
                    perimeter.addOrChangePriority(to, newDist);
                }
                // This entire if block is called "relaxing" an edge.
            }
        }
    }

    /** Returns a single-pair weighted shortest path from start to goal. */
    public List<V> solution(V goal) {
        List<V> path = new ArrayList<>();
        V curr = goal;
        path.add(curr);
        while (edgeTo.get(curr) != null) {
            curr = edgeTo.get(curr).from;
            path.add(curr);
        }
        Collections.reverse(path);
        return path;
    }
}
```

Watch the following video through the 2:11 mark.

[![Dijkstra's algorithm video screencapture](https://img.youtube.com/vi_webp/_lHSawdgXpI/maxresdefault.webp)](https://www.youtube-nocookie.com/embed/_lHSawdgXpI?start=18&end=131)

> [!tip]
> This code works fine, but in practice, you'll often see a similar version of this code that is basically the same except it makes no mention of the `visited` set. If we were to remove the `visited` set from BFS, BFS can get stuck in a loop or cause other kinds of problems. But Dijkstra's algorithm actually runs the same with or without the `visited` set.
