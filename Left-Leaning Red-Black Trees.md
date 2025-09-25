> [!note]
> **Objectives**
> 1. Given a 2-3 tree, identify its corresponding LLRB tree (and vice-versa).
> 1. Apply rotations and color flips for a single LLRB tree insertion.
> 1. Using 1-1 correspondence, give the LLRB tree for a series of insertions.
>
> **Code**: [RedBlackBST.java](https://github.com/kevin-wayne/algs4/blob/master/src/main/java/edu/princeton/cs/algs4/RedBlackBST.java)
>
> **Cool**: Nonverbal instructions for another type of balanced binary search tree, the [AVL Tree](https://idea-instructions.com/avl-tree/)

Although 2–3 trees addressed the worst-case runtime problem with binary search trees by overstuffing and splitting nodes, they are rarely used in the real world. Overstuffing and splitting nodes involves constructing many 2-nodes and 3-nodes, which is not only complicated to design and implement, but also incurs a significant runtime cost since new nodes are constantly created or removed from a 2–3 tree. While this doesn't affect the asymptotic analysis, it can be noticeable in experimental analysis.

In Java, `TreeSet` is the standard implementation of a set that uses a self-balancing binary search tree data structure called a **red-black tree**. We were careful to note that 2–3 trees were not binary search trees because 3-nodes (nodes with 2 keys and 3 non-null children) can't be found in a binary search tree. The difference with red-black trees is that they are valid binary search trees. Red-black trees take the idea of overstuffing and splitting in a 2–3 tree and map them back to binary search tree operations. This data structure has all the asymptotic runtime guarantees of a 2–3 tree without the experimental runtime drawback.

## Rotation

Before we introduce red-black trees formally, we'll first need a way to reorganize elements in a binary search tree. Depending on the order elements are inserted into the tree, there are many different ways to construct a binary search tree containing the same set of elements. But insertion order is not the only way to build different configurations of the same set of elements. We can change the structure of a binary tree through **rotation**. Watch the following through the end.

[![Tree rotation video screencapture](https://img.youtube.com/vi_webp/kkd8d0QhiQ0/maxresdefault.webp)](https://www.youtube-nocookie.com/embed/kkd8d0QhiQ0?start=202)

Each rotation makes a local adjustment to the tree. Sometimes, this local adjustment increases the height of the tree; other times, it decreases the height of the tree; and in yet other times the overall height of the tree might not change at all. However, rotations always respect the binary search tree invariant. Elements that are ordered between **B** and **D** in the example below stay ordered after a rotation.

![Rotations respect the binary search tree invariant](rotation-invariants.svg)

Given a particular node in a tree, we can either rotate it to the left or to the right by making it the child of one of its parents. In these definitions, **G** and **P** correspond to their labels in the tree shown below.

- `rotateLeft(G)` temporarily merges **G** and **P** into a 3-node before splitting and sending **G** down left.

  ![Rotate left on G makes P the new overall root](rotate-left.svg)

- `rotateRight(P)` temporarily merges **G** and **P** into a 3-node before splitting and sending **P** down right.

  ![Rotate right on P makes G the new overall root](rotate-right.svg)

> [!tip]
> These two rotations are reversible operations: `rotateLeft(G)` undoes `rotateRight(P)` and vice versa.

<details>
<summary><strong>Since our goal is to develop a self-balancing binary search tree, are there certain 2–3 trees that are already valid binary search trees?</strong></summary>

Yes, 2–3 trees that only contain 2-nodes (nodes with 1 key and 2 non-null children) are already valid binary search trees. Our challenge is to determine how to represent 3-nodes (nodes with 2 keys and 3 non-null children) in a binary search tree.
</details>

## Definitions

Using an idea from rotation, we can separate a 3-node with the keys **B** and **D** into two nodes exactly as shown during the node rotation process. A **left-leaning binary search tree** is a binary search tree representation of a 2–3 tree where 3-nodes are represented as two binary tree nodes connected with a left-leaning "glue" edge.

![Prefer the left-leaning orientation for a BST representation of a 2–3 tree](left-leaning-bst.svg)

The preference for left-leaning is cultural: perhaps if the data structure inventors preferred how right-leaning looked, we might instead be learning about right-leaning binary search trees instead. Either approach is equally good as long as we're consistent in our decision: the data structure designer chooses the invariants!

We now have a complete binary search tree representation for any 2–3 tree. The steps for converting a 2–3 tree are as follows. For each node:

- If the node is a 2-node, then leave it the same since it's already a valid binary tree node.
- Otherwise, the node is a 3-node, so represent it with 2 binary tree nodes with a left-leaning "glue" edge.

> [!important]
> Review the slides on how to [**Convert 2–3 Trees**](https://docs.google.com/presentation/d/e/2PACX-1vTl2zOUnaGhELE38k29HpJOYXvYGiwKBl0XGE-fSyqIiR3qvcJOEwabqvYMEaLD_SlmNG0OMjHuhEGd/pub) to see these rules in action.

Converting from 2–3 trees to left-leaning BSTs is not too bad. But the opposite is not so easy! In the slides above, it's hard to tell that **d** and **f** are the two nodes that are connected in the 2–3 tree. This is also hard to do in code, so we can introduce an extra field to indicate whether an edge is part of a 2-node or a 3-node in the original 2–3 tree. Watch the following video through the end.

[![Left-leaning red-black tree video screencapture](https://img.youtube.com/vi_webp/q7sfCkdrtEs/maxresdefault.webp)](https://www.youtube-nocookie.com/embed/q7sfCkdrtEs?start=217)

A **left-leaning red-black (LLRB) tree** is a left-leaning BSTs where each node also keeps track of the color (red or black) to its parent edge where edges representing a pair of keys in a 3-node are colored red.

This red edge makes it easy to convert between a LLRB tree to its _corresponding 2–3 tree_. We say that there is a **one-to-one correspondence** between LLRB trees and 2–3 trees: every 2–3 tree has a unique corresponding LLRB tree associated with it and vice versa. The invariants of a LLRB tree invariant follow entirely from one-to-one correspondence with 2–3 trees:

- **Red edges lean left** because that's the convention we chose to represent 3-nodes.
- **No node has two red edges connected to it** because 2–3 trees only allow 2-nodes and 3-nodes.
- **Every root-to-null path has the same number of black edges** because all 2–3 tree leaf nodes are the same depth from the root.

## Optional: What would a 2–3 tree do?

> [!note]
> We'll practice the following principle in class, so the remainder of this lesson is not required.

One-to-one correspondence enables a powerful way of thinking about LLRB tree operations. In any situation, we can always ask: **What would a 2–3 tree do?** Watch the complete video.

[![What would a 2–3 tree do? video screencapture](https://img.youtube.com/vi_webp/GjTDBrB7QV4/maxresdefault.webp)](https://www.youtube-nocookie.com/embed/GjTDBrB7QV4)

> [!important]
> Review the [**Red-Black BST Demo**](https://www.cs.princeton.edu/courses/archive/spring23/cos226/demos/33DemoRedBlackBST/index.html), which visualizes the procedure for adding several elements to a LLRB tree. Nodes are recursively added to the LLRB tree as new leaf nodes just like in a binary search tree.

<details>
<summary><strong>If a 2–3 tree splits to maintain balance, how does a LLRB tree maintain balance?</strong></summary>

A LLRB tree uses _rotation_ and _color flips_ to maintain balance. This maintenance is performed when returning from each recursive call. After reaching the recursive base case and creating the new leaf node, as the program returns from each call, it will perform rotations and color flips to [maintain LLRB tree invariants](https://github.com/kevin-wayne/algs4/blob/48ad6a3fa0e062941aa93c43860be331c2ad57a1/src/main/java/edu/princeton/cs/algs4/RedBlackBST.java#L183-L221).

LLRB tree balance is maintained using only [3 lines of code](https://github.com/kevin-wayne/algs4/blob/48ad6a3fa0e062941aa93c43860be331c2ad57a1/src/main/java/edu/princeton/cs/algs4/RedBlackBST.java#L215-L217). But it's also possible to reason about the data structure by visualizing the corresponding 2–3 tree: try simulating the sequence of insertions from the demo in the [2–3 Tree Visualization](https://www.cs.usfca.edu/~galles/visualization/BTree.html) and compare the results.
</details>
