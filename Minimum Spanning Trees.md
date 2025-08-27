> [!note]
> **Objectives**
> 1. Trace Prim's algorithm to find a minimum spanning tree in a graph.
> 1. Compare and contrast Prim's algorithm and breadth-first search.
> 1. Apply the super-source node pattern to simplify graph problems.
>
> **Code**: [PrimMST.java](https://github.com/kevin-wayne/algs4/blob/master/src/main/java/edu/princeton/cs/algs4/PrimMST.java), [KruskalMST.java](https://github.com/kevin-wayne/algs4/blob/master/src/main/java/edu/princeton/cs/algs4/KruskalMST.java)

The **minimum spanning tree** (MST) problem is about finding a spanning tree of minimum total weight in a _connected and weighted undirected graph_. In graph theory, a **tree** is a selection of vertices and edges in an undirected graph where there is only a single path between any two vertices. A **spanning tree** is a tree that connects all the vertices in an undirected graph. Watch the complete video.

[![Minimum spanning tree video screencapture](https://img.youtube.com/vi_webp/czV7-J9x4wc/maxresdefault.webp)](https://www.youtube-nocookie.com/embed/czV7-J9x4wc)

## Prim's algorithm

**Prim's algorithm** for finding an MST builds on the foundation of Dijkstra's for finding a shortest paths tree. Just like Dijkstra's algorithm, Prim's algorithm starts from a given vertex and gradually builds the tree structure on each iteration of the `while` loop. But there is 1 major difference: it selects the next unvisited vertex based on edge weight alone, not the sum total cost of its shortest path. In other words, Prim's algorithm builds a MST by repeatedly choosing the next-smallest edge to an unvisited vertex. The algorithm is finished once all the reachable vertices are visited. Watch the following video through the 1:56 mark.

[![Prim's algorithm video screencapture](https://img.youtube.com/vi_webp/cplfcGZmX7I/maxresdefault.webp)](https://www.youtube-nocookie.com/embed/cplfcGZmX7I?start=28&end=116)

```java
public class PrimMST<V> implements MSTSolver<V> {
    // Same edgeTo map as in Dijkstra's for shortest paths trees.
    private final Map<V, Edge<V>> edgeTo;
    // Same distTo map as in Dijkstra's for shortest paths trees.
    private final Map<V, Double> distTo;

    public PrimMST(Graph<V> graph) {
        edgeTo = new HashMap<>();
        distTo = new HashMap<>();

        // The MST problem does not specify a start vertex.
        // But, like Dijkstra's, Prim's algorithm requires a start vertex, so pick any vertex.
        V start = graph.randomVertex();

        // Unvisited vertices are considered in order of edge weight.
        MinPQ<V> perimeter = new DoubleMapMinPQ<>();
        perimeter.add(start, 0.0);

        Set<V> visited = new HashSet<>();

        while (!perimeter.isEmpty()) {
            // Remove the next-smallest weight vertex from the perimeter.
            V from = perimeter.removeMin();

            // Mark a vertex as visited only after it's removed from the perimeter.
            visited.add(from);

            for (Edge<V> edge : graph.neighbors(from)) {
                V to = edge.to;
                double oldWeight = distTo.getOrDefault(to, Double.POSITIVE_INFINITY);
                // Check that we haven't added the vertex to the MST already...
                // Diff 1. AND this edge weight is better than the previous best edge weight to this vertex
                //     (infinity if this vertex has not been encountered before).
                if (!visited.contains(to) && edge.weight < oldWeight) {
                    edgeTo.put(to, edge);
                    // Diff 1. Store the edge weight rather than distance from start.
                    distTo.put(to, edge.weight);
                    perimeter.addOrChangePriority(to, edge.weight);
                }
                // This entire if block is called "relaxing" an edge.
            }
        }
    }

    /** Returns a collection of edges representing a minimum spanning tree in the graph. */
    public Collection<Edge<V>> mst() {
        return edgeTo.values();
    }
}
```

## Cut property

**How do we know Prim's algorithm works?** Prim's algorithm stores all the next potential vertices to visit sorted by lowest-cost edge weight. In each iteration of the `while` loop, Prim's algorithm grows the MST-in-progress by 1 vertex. When Prim's algorithm "grows the MST-in-progress" by selecting the lowest-cost edge to an unvisited vertex, it's actually applying the **cut property**. Watch the following video through the 5:37 mark.

[![Cut property video screencapture](https://img.youtube.com/vi_webp/wHlOA6cfFh4/maxresdefault.webp)](https://www.youtube-nocookie.com/embed/wHlOA6cfFh4?end=337)

A **cut** is a partitioning of the vertices of a graph into two non-empty sets. A **crossing edge** is an edge that has one endpoint in each set of a cut. And the **cut property** is the idea that, for any cut, a minimum-weight crossing edge must be in an MST. Prim's algorithm can be understood as the repeated application of the cut property.

1. Start with a single vertex in one set and every other unvisited vertex in the other set.
1. On each iteration of the `while` loop, apply the cut property to choose the minimum-weight crossing edge. This expands the visited set by taking 1 vertex from the unvisited vertices.
1. Once the `while` loop is done and all reachable vertices have been visited, return the MST.
