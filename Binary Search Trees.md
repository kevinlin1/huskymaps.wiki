> [!note]
> **Objectives**
> 1. Identify how the properties of sorting algorithms inform BST invariants.
> 1. Identify a best/worst-case height BST insertion order for given elements.
> 1. Trace the search and insertion procedures in a BST.
>
> **Code**: [BST.java](https://github.com/kevin-wayne/algs4/blob/master/src/main/java/edu/princeton/cs/algs4/BST.java)

A sorted array enables logarithmic-time algorithms like binary search. To determine if a certain element is in a sorted array containing 100,000,000 elements, binary search only needed about 27 comparisons! The combination of **sorting algorithms** and **searching algorithms** can enable efficient features like autocomplete that shape how people make sense of the world.

Let's say we wanted to implement the autocomplete feature in Husky Maps. One approach is to implement a `BinarySearchAutocomplete` data type where potential search results are added to their proper position in a sorted array. The `allMatches` method, which should return all the elements that start with the given prefix, can be efficiently implemented with the help of binary search: we use it to find the first matching term in the sorted array and then iterate to the right to collect the all the remaining prefix-matching terms.

`BinarySearchAutocomplete` provides a very efficient `allMatches`, but needs to spend a lot of time sorting all the elements in the data type after each call to `addAll`. Even if we add only one element, putting that element in the right place in the sorted array takes at least linear time. If `addAll` is called infrequently, this might not be a problem. But, in real-world mapping applications, we might need to respond to new information about the world. How might we design a more robust data type that can not only find elements efficiently, but also add or remove elements efficiently too?

When designing data structure representations, computer scientists often compare arrays and nodes.

- **Arrays** enable efficient access to elements by index because each array access takes constant time no matter where the element is located inside the array. For the same reason, it's also efficient to change a single element in an array if we have its index.
- **Nodes** are almost the opposite of arrays. Nodes are inefficient at accessing elements by index, but efficient at adding or removing elements without having to shift over all other elements so long as there's a reference to the node that needs to change.

The **binary search tree** (BST) is a hierarchical node-based data structure that aims to combine the efficient binary search algorithm (a strength of arrays) with efficient operations for adding or removing elements (a strength of nodes). Each node in a binary search tree has a left and right child node, where all the elements to the left are less than the current element and all the elements to the right are greater than the current element.

> [!important]
> Review the slides on [**optimizing linked nodes**](https://docs.google.com/presentation/d/e/2PACX-1vTGFBnc04g8rghiLpJWiM9VEINE9taRs5qZyM8ImLgi5zNBqpvEei0YWGwkj2pOgV2_SqmGAXRJKw4v/pub) to learn how binary trees arise from sequences of _sorted linked nodes_.

Binary search trees are commonly used to implement sets or maps.

- A **set** is a collection of unique elements or "keys". Unlike lists and deques, sets do not maintain indices for each element, which enables more efficient data structure implementations.
- A **map** is a collection that associates each unique key with a value. Maps are like sets except each key can have a (not necessarily unique) value.

The letters in the tree are arranged in sorted order when flattened vertically: "A" is the leftmost letter in the tree while "G" is the rightmost letter in the tree. At any given node, we can decide whether to go left or right and ignore up to half the remaining elements. Just as binary search was able to find an element by recursively narrowing-down the search window, a binary search tree also shrinks its search window when considering each node. Elements can be added to a binary search tree as a new leaf in its sorted position within the tree.

The runtime of binary search tree methods depend on the **height** of the tree, or the number of references on the path from the overall root to the deepest leaf node. For example, the ABCDEFG tree depicted above has a height of 2 because there are only two edges from the overall root to any of the deepest leaf nodes. In this case, the height of the binary search tree (height 2) is logarithmic with respect to the total size of the tree (size 7). But BSTs are not necessarily balanced.

> [!important]
> Open the VisuAlgo module on [**binary search trees**](https://visualgo.net/en/bst). Press `Esc` to exit the e-Lecture Mode and use **Create** from the bottom left menu. Try creating all of the different types of trees and comparing their properties. Try searching or inserting an element into some of the trees.

Watch the following video through the 7:41 mark.

[![Binary search trees video screencapture](https://img.youtube.com/vi_webp/0SCtnf84QrI/maxresdefault.webp)](https://www.youtube-nocookie.com/embed/0SCtnf84QrI?start=15&end=461)

But our asymptotic analysis of binary search trees ignores one potentially important cost: the time it takes to compare two strings by calling `compareTo`. We've assumed that the time it takes to compare any two elements is always constant and not a factor in the asymptotic runtime analysis. In a computer, characters are represented as numbers: the character 'a' has the numeric value 97, for example. Computers can compare these the numeric values for each character using the `<`, `==`, and `>` operators in constant time.

<details>
<summary><strong>If comparing characters takes constant time, why might string comparison take longer?</strong></summary>

Strings can be composed of many characters. Given two strings, Java checks both strings character-by-character until the first difference or the end of the strings. Even though each character comparison may take constant time, these comparisons may need to be repeated through the length of the string. For example, DNA strings that store genetic information for organisms are composed of a large number of base pairs represented by the letters A, C, G, and T. In this situation, we might need to store a large number of very long and very similar-looking strings. To enable efficient DNA search, we'll need more specialized data structures designed for handling strings.
</details>
