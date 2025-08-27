> [!note]
> **Objectives**
> 1. Identify how the properties of sorting algorithms inform trie invariants.
> 1. Trace the search and insertion procedures in a TST and a trie.
> 1. Explain the TST and trie collection and traversal algorithms.
>
> **Code**: [TrieST.java](https://github.com/kevin-wayne/algs4/blob/master/src/main/java/edu/princeton/cs/algs4/TrieST.java), [TST.java](https://github.com/kevin-wayne/algs4/blob/master/src/main/java/edu/princeton/cs/algs4/TST.java)

The **trie** (pronounced "try") data structure is a specialized tree designed for storing string data by subdividing strings into individual characters. Whereas each node in a binary search tree represents an entire element, each node in a trie represents a single character within a string. To indicate that a node represents a complete word, we often use a boolean field known as `isTerm` that is true when we have reached the end of a key.

> [!important]
> Review the [**Trie Construction Demo**](https://www.cs.princeton.edu/courses/archive/spring23/cos226/demos/52DemoTrie/index.html).
>
> Then, open the Algorithm Visualizations module on [**Tries**](https://www.cs.usfca.edu/~galles/visualization/Trie.html). Insert words and predict how the data structure will change.

The number of children per trie node can vary and depends on the size of the alphabet, which we often call $R$. In the case of English, there are 26 lowercase letters and 26 uppercase letters, so each node can maintain its own $R$ = 52 length array with references to other nodes. By splitting words into individual characters, tries bound the time to search for a single string to the length of the string rather than the total number of strings.

Tries, however, may need to consume a lot of memory space in order to store such a large number of $R$-length arrays. The unicode alphabet that represents all possible `char` values has $R$ = 65536. In other words, each node in this kind of trie would need to maintain its own 65536-length array. How might we reduce the memory space usage?

## Ternary search trees

The **ternary search tree** (TST) is a specialized data structure designed for storing string data that combine ideas from tries and search trees. Just like in a trie, TSTs also subdivide each string into individual characters, giving each character its own node. Whereas a trie can have up to 65536 non-null children, TST nodes can only have up to 3 non-null children:

- A **left child** representing all strings _not using_ the current character, and _preceding_ the current string in the alphabet.
- A **middle child** representing all strings _using_ the current character.
- A **right child** representing all strings _not using_ the current character, and _after_ the current string in the alphabet.

> [!important]
> Review the [**TST Construction Demo**](https://www.cs.princeton.edu/courses/archive/spring23/cos226/demos/52DemoTST/index.html).
>
> Then, open the Algorithm Visualizations module on [**Ternary Search Trees**](https://www.cs.usfca.edu/~galles/visualization/TST.html). Insert words and predict how the data structure will change. Note that the visualization differs from the slides in how it marks complete words by going down one more time and creating an an extra node.

## Memory hierarchy

Are tries actually more efficient than binary search trees in practice? Watch the following video through the end.

[![Memory and caching video screencapture](https://img.youtube.com/vi_webp/rhSySpkKD9I/maxresdefault.webp)](https://www.youtube-nocookie.com/embed/rhSySpkKD9I?start=652)

One limitation of asymptotic analysis is that it doesn't help us understand how computer hardware actually runs a program. In asymptotic analysis, we assume that each individual operation takes about the same time. Although each operation in a real computer might take constant time, there can still be some dramatic differences when running a program on real computer hardware. Watch the complete video.

[![Memory and caching video screencapture](https://img.youtube.com/vi_webp/QmUYOVuxtWo/maxresdefault.webp)](https://www.youtube-nocookie.com/embed/QmUYOVuxtWo)

There are 3 key components to take away from the memory hierarchy.

1. **Cache**, which is a temporary space for data in a running program that may be needed soon. CPUs have a physical cache that is extremely fast, extremely small (just a couple megabytes of storage), and relatively expensive to produce. Cache is cleared when your computer shuts down.
1. **Main memory** (RAM), which is a temporary space for your running programs that is much larger than caches. Many of today's computers come with 16 gigabytes of RAM. However, RAM is typically 10 or 100 times slower than cache. RAM is also cleared when your computer shuts down.
1. **Disk storage**, which is a permanent storage space for your files and programs. It's often much larger than main memory (usually 256GB or larger) but another 10, 100, 1000, or more times slower than RAM.

Programmers rarely have direct control over how data flows between these 3 components of a computer. Instead, these resources are typically managed by your computer's operating system and hardware. Memory and caching is designed around two general principles that attempt to predict the program data that will be needed next.

- **Spatial locality**, or the tendency for programs to access locations nearby to recent locations. For example, iteration patterns often continue in the same direction so spatial locality suggests that adjacent or nearby memory addresses will be accessed next.
- **Temporal locality**, or the tendency for programs to access data that was recently accessed. For example, variables that are most recently declared such as loop variables are probably more likely to be accessed than variables used a long time ago.

These two principles inform many software design decisions.

<details>
<summary><strong>Why would we generally prefer an <code>ArrayDeque</code> over a <code>LinkedList</code>?</strong></summary>

An `ArrayDeque` puts elements next to each other in a contiguous block of memory addresses. This provides spatial locality: the next element will be at the next address over from the current element.

A `LinkedList`, on the other hand, does not put elements next to each other. Linked lists require chasing down references to the next linked node, which could be very far away from the current linked node.
</details>
