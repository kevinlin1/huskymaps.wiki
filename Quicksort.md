> [!note]
> **Objectives**
> 1. Compare comparison sorting algorithms on efficiency and stability.
> 1. Given the runtime of a partitioning algorithm, describe the runtime of quicksort.
> 1. Describe the search trees analogies for quicksort algorithms.
>
> **Code**: [Quick.java](https://github.com/kevin-wayne/algs4/blob/master/src/main/java/edu/princeton/cs/algs4/Quick.java)
>
> **Cool**: Nonverbal instructions for [Quicksort](https://idea-instructions.com/quick-sort/)

One-to-one correspondence not only inspires new ideas for data structures, but also new ideas for algorithms too. In our study of sorting algorithms, we learned that a sorting algorithm is considered **stable** if it preserves the original order of equivalent keys. Which sorting algorithms does Java use when you call `Arrays.sort`? It depends on whether we need stability.

- When sorting an array of objects (like emails), Java uses a sorting algorithm called **Timsort**, which is based on merge sort and has the same linearithmic worst-case runtime as merge sort.
- When sorting an array of numbers or booleans, Java uses a sorting algorithm called **quicksort**. Quicksort has many variants, but we'll focus on two in this course: single-pivot quicksort and dual-pivot quicksort.

<details>
<summary><strong>Why might we prefer Timsort over merge sort if they have the same worst-case runtime?</strong></summary>

It turns out that Timsort is faster in experimental analysis. It also has a linear-time best-case asymptotic runtime.

Timsort is a _hybrid sort_ that combines ideas from merge sort with insertion sort. Experimental analysis reveals that the fastest sorting algorithm for small arrays is often insertion sort. Instead of merge sort's base case of 1 element, Java Timsort uses a base case of 32 elements which are then insertion sorted. Insertion sort can be further sped up by using binary search to find the insertion point for the next unsorted element.

Timsort is also an _adaptive sort_ that changes behavior depending on the input array. Many real-world arrays are not truly random. They often contain _natural runs_, or sorted subsequences of elements that could be efficiently merged. Rather than recursively dividing top-down, Timsort works bottom-up by identifying natural runs in the input array and combining them from left to right.
</details>

## Partitioning

Quicksort relies on the idea of recursively partitioning an array around a pivot element, `data[i]`. Watch the following video through the end.

[![Partitioning video screencapture](https://img.youtube.com/vi_webp/Z8G5oWSCQjU/maxresdefault.webp)](https://www.youtube-nocookie.com/embed/Z8G5oWSCQjU?start=9)

A **partitioning** an array around the pivot element $p$ rearranges all elements according to the following order (ignoring the case of equality for now):

- All elements less than $p$.
- The element $p$, which is now in its final, sorted position.
- All elements greater than $p$.

## Single-pivot quicksort

Partitioning an array around a pivot element in quicksort is like selecting a root element in a binary search tree. All the elements in the left subtree will be less than the root element, and all the elements in the right subtree will be greater than the root element. Watch the complete video.

[![Single-pivot quicksort video screencapture](https://img.youtube.com/vi_webp/9NEzYoZmM3Y/maxresdefault.webp)](https://www.youtube-nocookie.com/embed/9NEzYoZmM3Y)

On the left side of the following picture, quicksort always chooses the leftmost element as the pivot element and uses an ideal partitioning that maintains the relative order of the remaining elements. On the right side of the following picture, the binary search tree represents the result of inserting each element in the input order given by the array.

![Quicksort correspondence to binary search trees](quicksort-bst.svg)

> [!important]
> Open the VisuAlgo module on [**sorting algorithms**](https://visualgo.net/en/sorting). Press `Esc` to exit the e-Lecture Mode, and choose **QUI** from the top navigation bar to switch to quicksort. Run the sorting algorithm using **Sort** from the bottom left menu. Note that the visualization does not use an ideal partitioning algorithm for quicksort.

## Dual-pivot quicksort

Dual-pivot quicksort chooses 2 pivots on each recursive call, just like how 3-child nodes in 2–3 trees maintain 2 keys and 3 children. If choosing 1 pivot element is like choosing 1 root element in a binary node, then choosing 2 pivot elements is like choosing 2 root elements in a 3-child node.

<details>
<summary><strong>If single-pivot quicksort is like a binary search tree, what is a dual-pivot quicksort like?</strong></summary>

A dual-pivot quicksort is like a 2–3 tree that only contains 3-nodes (nodes with 2 keys and 3 non-null children).
</details>

<details>
<summary><strong>Are these analogies proper one-to-one correspondences?</strong></summary>

Single-pivot quicksort has a one-to-one correspondence with binary search trees. But dual-pivot quicksort does not have a one-to-one correspondence with 2–3 trees since there 2–3 trees can also have 2-nodes (nodes with 1 key and 2 non-null children).
</details>

Partitioning an array around 2 pivot elements, $p_1$ and $p_2$ where $p_1 < p_2$, rearranges all elements according to the following order (ignoring the case of equality for now):

- All elements less than $p_1$.
- The pivot element $p_1$.
- All elements $x$ where $p_1 < x < p_2$.
- The pivot element $p_2$.
- All elements greater than $p_2$.

Dual-pivot quicksort is a relatively new algorithm published in 2009. Experimental analysis revealed that dual-pivot quicksort is significantly faster than single-pivot quicksort on modern computers. Computer scientists attribute the performance improvement due to advances in CPU caching and memory hierarchy since the 1960s and 1970s when single-pivot quicksort was first introduced.
