> [!note]
> **Objectives**
> 1. Identify element promotions during the 2–3 tree insertion process.
> 1. Identify an insertion order that will increase the height of a 2–3 tree.
> 1. Analyze the best-case and worst-case height of a 2–3 tree.
>
> **Code**: [BTree.java](https://github.com/kevin-wayne/algs4/blob/master/src/main/java/edu/princeton/cs/algs4/BTree.java)

Binary search trees aimed to address the linear-time worst case for adding or removing elements from a sorted array set. Yet we now know that binary search trees not only fail to improve on this worst case runtime, but can also degrade performance on methods like `contains` that were much faster when we performed a binary search on a sorted array. Watch the following video through to the end.

[![Binary search tree analysis video screencapture](https://img.youtube.com/vi_webp/yz850zzjrHQ/maxresdefault.webp)](https://www.youtube-nocookie.com/embed/yz850zzjrHQ?start=220)

To realize the promise of a more efficient tree data structure, we need stronger invariants that ensure the tree never becomes unbalanced. **How does a binary search tree become unbalanced?** One explanation is that unbalanced growth occurs when adding an element (a new leaf node) _unevenly increases_ the height of the tree. For example, when elements are added in ascending order to a binary search tree, the overall height of the tree increases because the height of only the right child increases.

Given that creating new leaves can lead to unbalanced growth, 2–3 trees avoid creating new leaf nodes entirely. Instead, the nodes of a 2–3 tree can expand to fit more than one key (element) so new elements can be added by fitting them into existing nodes rather than creating new leaves. If new leaf nodes are never created, the tree can never become unbalanced! Watch the following video through the 6:58 mark.

[![2–3 search tree video screencapture](https://img.youtube.com/vi_webp/-ECGVvUHA5c/maxresdefault.webp)](https://www.youtube-nocookie.com/embed/-ECGVvUHA5c?start=12&end=418)

The **2–3 search tree** (often shortened to just "2–3 tree") is a _self-balancing_ search tree designed to ensure a logarithmic-height tree no matter the order that elements are added to the data structure. Whereas each node in a binary search tree can only contain a single key per node, the nodes of a 2–3 tree can be either:

- A **2-node** that contains exactly 1 key and 2 non-null children.
- A **3-node** that contains exactly 2 keys and 3 non-null children.

<details>
<summary><strong>If we allowed 4-nodes, how many keys and non-null children would they have?</strong></summary>

A 2-3 tree doesn't contain 4-nodes. But if it did, it could have exactly 3 keys and 4 non-null children. The number of non-null children in each node is always one greater than the number of keys because the keys serve as dividers in the search process. For example, in binary search, the middle element exactly splits the left part from the right part. This corresponds to a 2-node: 1 key with 2 non-null children. If we have 2 keys, then we must have 3 non-null children—a 3-node! If we have 3 keys, then we must have 4 non-null children.
</details>

This definition forbids nodes that have just 1 non-null child. A 2-3 tree ensures that all nodes have either 2 or 3 non-null children so that the height will always be balanced between the left and right sides for every subtree! Furthermore, because height is added evenly to all children, all leaf nodes in a 2–3 tree are the same distance from the overall root.

> [!important]
> Review the [**2–3 Tree Demo**](https://www.cs.princeton.edu/courses/archive/spring23/cos226/demos/33Demo23Tree/index.html).
>
> Then, open the Algorithm Visualizations module on [**B-Trees**](https://www.cs.usfca.edu/~galles/visualization/BTree.html) and set the max degree = 3. Insert words or numbers and predict how the data structure will change.
