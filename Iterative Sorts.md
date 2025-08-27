> [!note]
> **Objectives**
> 1. Describe the problem of sorting, ordering relations, and stability.
> 1. Trace each iteration of selection sort and insertion sort.
> 1. Identify a run of selection sort and insertion sort on an array.
>
> **Code**: [Insertion.java](https://github.com/kevin-wayne/algs4/blob/master/src/main/java/edu/princeton/cs/algs4/Insertion.java), [Selection.java](https://github.com/kevin-wayne/algs4/blob/master/src/main/java/edu/princeton/cs/algs4/Selection.java)

There are different ways to find duplicates in an array. `dup1` represents one way to solve the problem: exhaustively check all possible pairs of elements and return whether a duplicate exists among them. In the worst case, `dup1` required quadratic time to return an answer.

How long might a quadratic time algorithm need to run?

- When $N = 10$, less than 1 second.
- When $N = 100$, less than 1 second.
- When $N = 1,000$, about 1 second.
- When $N = 10,000$, **about 2 minutes**.
- When $N = 100,000$, **about 3 hours**.
- When $N = 1,000,000$, **about 12 days**.

<details>
<summary><strong>How long might a linear time algorithm need to run?</strong></summary>

- When $N = 10$, less than 1 second.
- When $N = 100$, less than 1 second.
- When $N = 1,000$, less than 1 second.
- When $N = 10,000$, **less than 1 second**.
- When $N = 100,000$, **less than 1 second**.
- When $N = 1,000,000$, **about 1 second**.
</details>

<details>
<summary><strong>What can we conclude from this data?</strong></summary>

1. Many algorithms are fast on tiny inputs when $N < 1000$.
1. Differences become more appreciable when _inefficient algorithms_ run on inputs of size $N > 1000$. This can be a big problem if we need to run the inefficient algorithm frequently or even once a moderately-large dataset.
1. Therefore, _efficient algorithms_ are needed to process even moderately-large data frequently.
</details>

However, if our array is _sorted_, then returning whether there are duplicates in the array takes much less time in the worst case. In a sorted array, all duplicate elements must be stored right beside each other. It turns out that a significant number of problems in computer science get a lot easier and a lot more efficient to solve if we can first sort our data. Without sorting, many of the systems and software that we have today would not be possible purely because things (like duplicate finding) would take far too long to run.

But data doesn't always come to us in a pre-sorted form. How do we rearrange into order an array of elements? Watch the clip below through the 18:19 mark.

[![Types of sorts video screencapture](https://img.youtube.com/vi_webp/i2bdV3WfulE/maxresdefault.webp)](https://www.youtube-nocookie.com/embed/i2bdV3WfulE?start=618&end=1099)

## Sorting and stability

**Sorting** is the problem of rearranging a sequence of elements into non-decreasing order. For numbers, smaller values appear before larger values in non-decreasing order. But sorting objects are a bit more complicated.

For objects, the implementer of the class is responsible for defining the ordering relation. Just as numbers have a natural definition for less-than, equal-to, and greater-than relationships, the class's `compareTo` method provides a way to specify the relative order of any two elements of that class. For example, if we have emails where each `Email` object has a date, sender, and text, the `compareTo` method could be defined like an inbox where emails are sorted only by date.

```java
public int compareTo(Email other) {
    // Compare the date of this email to the date of the other email.
    return this.date.compareTo(other.date);
}
```

In other situations like searching for all the emails from a particular sender (ignoring date), it might be more helpful to sort by the sender primarily and the text of their message secondarily.

```java
public int compareTo(Email other) {
    // Compare the sender of this email to the sender of the other email.
    int cmp = this.sender.compareTo(other.sender);
    if (cmp != 0) {
        // If the senders are different, return the difference.
        return cmp;
    }
    // Otherwise, the senders are the same, so compare by text content.
    return this.text.compareTo(other.text);
}
```

<details>
<summary><strong>In the email example, where is the <code>compareTo</code> method defined?</strong></summary>

The `compareTo` method for the `Email` class is defined inside the `Email` class by the people who wrote the class. When we talk about sorting algorithms, the author of the sorting algorithm has no idea the exact objects that they're sorting or the ordering relation. A sorting algorithm just calls `compareTo` to determine whether an object should appear before or after another object. Sorting involves repeatedly asking, "Is this object less-than, equal-to, or greater-than this other object?" by repeatedly calling the `compareTo` method.
</details>

A sort is **stable** if it preserves the original order of equivalent keys. Stability can affect the final sorting output when there are two or more elements considered equal according to the ordering relation. For basic data types like numbers, stability doesn't matter: any two numbers that share the same numeric value are just the same either way. But for objects like emails, stability can make a big difference. Imagine sorting emails by sender name: you'll often receive many emails from the same sender, so a stable sort for emails will sort by sender name _and_, for each sender name, maintain the original order of emails that you received from that sender. An unstable sort doesn't guarantee the original order of emails for each person.

So how do we sort an array? In this lesson, we'll introduce two iterative sorting algorithms: selection sort and insertion sort. Watch the complete video below.

[![Sorting stability video screencapture](https://img.youtube.com/vi_webp/NLZHTAXcfpM/maxresdefault.webp)](https://www.youtube-nocookie.com/embed/NLZHTAXcfpM)

## Selection sort

In each iteration, **selection sort** selects the _smallest unsorted element_ and swaps it into its sorted place.

Selection sort has an important invariant that was introduced called **iterative improvement**. We keep track of a _sorted elements_ portion at the front of the array and gradually grow the number of _sorted elements_. Once the _sorted elements_ portion reaches the full length of the array, we're done sorting the array!

> [!important]
> Review the [**Selection Sort Demo**](https://www.cs.princeton.edu/courses/archive/spring23/cos226/demos/21DemoSelectionSort/index.html) by Robert Sedgewick and Kevin Wayne. Use your arrow keys to move forward and back through the slides.

<details>
<summary><strong>What is the asymptotic runtime of selection sort with respect to the number of elements?</strong></summary>

First, consider if there are any other factors besides number of elements (the asymptotic variable) that could require further case analysis. In selection sort, there are no other factors that affect the runtime because we always need to scan across the entire _unsorted elements_ portion of the array to find the _smallest unsorted element_.

The runtime for selection sort is similar to the runtime for `dup1`, which we described using the summation $(N - 1) + (N - 2) + \cdots + 3 + 2 + 1$, which we determined to have a quadratic order of growth. In other words, we can say that selection sort is in $\Theta(N^2)$.
</details>

## Insertion sort

In each iteration, **insertion sort** inserts the _next unsorted element_ into the _sorted elements_ portion at the front of the array by swapping it left one index at a time until it is in its correct position. Like selection sort, insertion sort is also an iterative improvement sorting algorithm.

> [!important]
> Review the [**Insertion Sort Demo**](https://www.cs.princeton.edu/courses/archive/spring23/cos226/demos/21DemoInsertionSort/index.html) by Robert Sedgewick and Kevin Wayne.
>
> Then, open the VisuAlgo module on [**sorting algorithms**](https://visualgo.net/en/sorting). Press `Esc` to exit the e-Lecture Mode, and choose either **SEL** or **INS** from the top navigation bar to switch to selection sort or insertion sort respectively. Run the sorting algorithm using **Sort** from the bottom left menu.

<details>
<summary><strong>What is the asymptotic runtime of insertion sort with respect to the number of elements?</strong></summary>

Unlike selection sort, insertion sort is affected by the order of elements. When the input is _already sorted_, insertion sort has a linear order of growth because there are no elements that need to be swapped to the left. On the other hand, given a reverse-sorted input, insertion sort needs to perform a very large number of swaps to move each _next unsorted element_ into its correct position. The summation is exactly the same as `dup1` and selection sort, which we determined to have a quadratic order of growth.
</details>
