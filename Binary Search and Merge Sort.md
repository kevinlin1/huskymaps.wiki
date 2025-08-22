**Sequential search** returns the index of an element in an array in worst case linear time by scanning across the array and comparing each element to the target. Although linear time algorithms are much more efficient than quadratic time algorithms, there are many situations where we need to make a large number of searches on a large amount of data.

A **linear time algorithm** like worst case sequential search might have the following real-world runtimes.

- When $N = 1 million$, about 1 second.
- When $N = 10 million$, about 10 seconds.
- When $N = 100 million$, about 100 seconds.

Imagine how differently we would interact with technologies if search results took 100 or more seconds to process. Sorting elements is one way to enable more efficient searching.

## Binary search

**Binary search** returns the index of an element in a _sorted array_ in worst case logarithmic time by using the sorted order to discard half the remaining elements after each comparison. Instead of checking each element one-by-one from left-to-right in the array, binary search instead starts at the middle of the current problem and compares to the middle element to decide whether the proceed left or right. Watch the video through the 10:41 mark.

[![Binary search video screencapture](https://img.youtube.com/vi/RfoP3xULk70/maxresdefault.jpg)](https://www.youtube-nocookie.com/embed/RfoP3xULk70?start=11&end=641)

```java
public static int binarySearch(int[] sorted, int target) {
    return binarySearch(sorted, target, 0, sorted.length);
}

private static int binarySearch(int[] sorted, int target, int low, int high) {
    if (low > high) {
        return -1;
    }
    int N = high - low;
    int mid = low + (high - low) / 2;
    if (sorted[mid] < target) {
        return binarySearch(sorted, target, mid + 1, high);
    } else if (sorted[mid] > target) {
        return binarySearch(sorted, target, low, mid - 1);
    } else {
        return mid;
    }
}
```

<details>
<summary><strong>When does the best case runtime occur for binary search?</strong></summary>

In the best case, the `target` is the exact middle element in the `sorted` array, which can be found in constant time.
</details>

How about the worst case? In the worst case, we don't find the `target` immediately. In fact, we might not even find the `target` at all in the array, and instead return -1. In each recursive call, half the remaining elements under consideration can be discarded. In other words, the number of recursive calls is given by the answer to the question, **How many times do we need to divide $N$ by 2 until only 1 element remains?**

This is the definition of the **base-2 logarithm**, often written as either $\log_2$ or the shorthand $\lg$. Therefore, the worst case order of growth for the runtime for `binarySearch` is **logarithmic** with respect to $N$, the number of elements that still need to be examined. Initially, all the elements need to be examined. But as the recursion proceeds, fewer and fewer items remain until we find the `target` or report that it's not found by returning -1.

How long would a logarithmic time algorithm take to process large amounts of data? Let's compute the base-2 logarithm for big data.

- The base-2 logarithm of $N = 1 million$ is about 20.
- The base-2 logarithm of $N = 10 million$ is about 23.
- The base-2 logarithm of $N = 100 million$ is about 27.

## Recurrences

The runtime of a recursive program like binary search can be more effectively modeled using recurrence relations. **Recurrence relations** (aka recurrences) are recursive equations that represent the order of growth for a function in two parts: (1) non-recursive work and (2) recursive work. A recurrence relation describing the worst-case asymptotic runtime for binary search is $T(N) = T(N / 2) + 1$.

- On the left hand side of the equals sign, $T(N)$ refers to the runtime for binary search in terms of the size of the current subproblem, $N$. In the code above, note that `N = high - low`.
- On the right hand side of the equals sign, there are two components. The **recursive work** is given by the expression $T(N / 2)$ because binary search makes a single recursive call to itself on a subproblem of half the size. The **non-recursive work** is given by the expression 1 because, ignoring the recursive calls, binary search spends a constant amount of time comparing `sorted[mid] < target`.

One way to solve a recurrence is by **unrolling the recurrence**, an approach that works by plugging the recurrence back into itself.

1. $T(N) = T(N / 2) + 1$
1. $T(N) = [T(N / 4) + 1] + 1$
1. $T(N) = [[T(N / 8) + 1] + 1] + 1$
1. $T(N) = [[[T(N / 16) + 1] + 1] + 1] + 1$

We can start to see a pattern emerge. The recursive work will eventually go down to $T(1)$ when it calls the base case. Along the way to the base case, a lot of 1's are added together. How many times are we comparing `sorted[mid]` to the `target`? Put another way, we can ask: How many times do we need to divide $N$ by 2 in order to reduce it to the number 1? This is the base-2 logarithm again!

## Merge sort

Both selection sort and insertion sort have worst case quadratic order of growth, and relied on iterative improvement where a _sorted elements_ portion was maintained at the front of the sequence at all times. **Merge sort** represents a different approach to sorting based on the idea of recursion.

> [!important]
> Review the [**merge operation**](https://docs.google.com/presentation/d/e/2PACX-1vSTbbKZWOb-ebm9ZjDJld6DsHH_eVsANjWn9RXKKlBdWKTu592cry09QMdq8WK6xDJiOVVdp7W_JBDp/pub) (merge sort's namesake), which takes two _sorted arrays_ and returns a _sorted result_ containing all the elements in both arrays.

Merge sort is a recursive sorting algorithm that can be described as follows.

1. If the array is of size 1, return.
1. Recursively merge sort the left half.
1. Recursively merge sort the right half.
1. Merge the two sorted halves.

Watch the following video through the 5:39 mark.

[![Merge sort video screencapture](https://img.youtube.com/vi/Ns7tGNbtvV4/maxresdefault.jpg)](https://www.youtube-nocookie.com/embed/Ns7tGNbtvV4?start=78&end=519)

The recurrence relation for the runtime of merge sort can be given as $T(N) = T(N / 2) + T(N / 2) + N + 1$. The first recursive call to $T(N / 2)$ represents the time it takes to merge sort the left half while the second call represents the time it takes to merge sort the right half. But we could also state it more simply as just $T(N) = 2T(N / 2) + N$ because the runtime is the same regardless of which half we're discussing.

## Recurrence diagrams

Unrolling this equation ends up producing a mess of parentheses and brackets, so let's try drawing a recurrence diagram to explain what's going on and use visuals to help organize our analysis. In a **recurrence diagram**, the recursive work is drawn as nodes (with the current subproblem depicted inside the node) while the non-recursive work is drawn beside the node. If we can add up all of the non-recursive work (numbers outside the node), then we've computed the total work done by the algorithm.

Here's an example of a recurrence diagram for merge sort on a 64-element array.

- The top layer takes about 64 units of time merging 2 sorted halves of 32 elements each.
- The second layer also takes about 64 units of time merging 4 sorted halves of 16 elements each.
- The third layer also takes about 64 units of time merging 8 sorted halves of 8 elements each.
- And on and on until the algorithm reaches its base case.

![Merge sort recurrence diagram](merge-sort-recurrence.svg)

By identifying the pattern in the recurrence diagram, we can see that all the nodes that are on the same layer will take about 64 units of time. Since the entire runtime of merge sort is represented by this diagram, we can find the total time spent by multiplying the number of layers by the time spent on each layer. If we think about the problem more generally in terms of the size of the current subproblem $N$, then:

- Each layer divides $N$ in half until the base case of 1 element. Therefore, there are $\log_2 N$ layers.
- Each layer takes about $N$ total non-recursive time.
- Therefore, the runtime of merge sort is in $\Theta(N \log N)$

We call this $N \log N$ order of growth **linearithmic** (a portmanteau of "linear" and "logarithmic").
