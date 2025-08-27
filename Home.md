Why does `373 + 1` evaluate to `374` while `"373" + "1"` evaluate to `"3731"`? Underlying this question is the concept of a data type. In Java, every variable has a **data type** like `int` or `String`. Data types combine representation and functionality. An `int` can only represent integer numbers within a certain range and the plus operator computes the sum of the two values. A `String`, on the other hand, represents data as a sequence of characters and the plus operator appends the two strings.

**Abstract data types** (ADTs) are data types that do not specify a single representation of data and only include a specification for the functionality of the data type. In Java, abstract data types are often represented using interfaces like `List`, `Set`, or `Map`. Java provides implementations or specific representations of each interface through classes like `ArrayList`, `TreeSet`, or `HashMap`. All modern software is built with abstractions. Millions of programmers have written code using list types like Java's `ArrayList`. But have you ever wondered how lists are actually implemented in Java? Someone had to write the code to define the behavior for `ArrayList`. These lessons will explore how they designed their abstractions.

In software engineering, there's a distinction between being a **client** of a program versus being an **implementer** of a program. If you're working with a team of people on a software project, one person on your team might be responsible for writing the client while another person is responsible for writing the implementation. This distinction not only provides a blueprint for dividing a programming project into independent components, but it also allows for abstraction: the idea that we can change the implementation of the program without needing to rewrite all the client code too!

<details>
<summary><strong>What would programming look like without abstraction?</strong></summary>

Without abstraction, everyone who wrote a program using lists would have to go back and fix their code by copying-and-pasting updates every time the Java developers issue a fix for the list data type. There are millions of people using Java, and many of them use lists. Software development would grind to a halt if every update to Java required everyone who used a list to also make many changes.
</details>

Lessons are intended to be read in the following order:

1. [Dynamic Arrays](Dynamic-Arrays)
1. [Linked Nodes](Linked-Nodes)
1. [Asymptotic Analysis](Asymptotic-Analysis)
1. [Iterative Sorts](Iterative-Sorts)
1. [Binary Search](Binary-Search)
1. [Merge Sort](Merge-Sort)
1. [Binary Search Trees](Binary-Search-Trees)
1. [Tries](Tries)
1. [2–3 Trees](2–3-Trees)
1. [Left-Leaning Red-Black Trees](Left-Leaning-Red-Black-Trees)
1. [Quicksort](Quicksort)
1. [Counting Sorts](Counting-Sorts)
1. [Binary Heaps](Binary-Heaps)
1. [Hash Tables](Hash-Tables)
1. [Affordance Analysis](Affordance-Analysis)
1. [Graph Data Type](Graph-Data-Type)
1. [Graph Traversals](Graph-Traversals)
1. [Shortest Paths Trees](Shortest-Paths-Trees)
1. [Problems and Solutions](Problems-and-Solutions)
1. [Topological Sorting](Topological-Sorting)
1. [Dynamic Programming](Dynamic-Programming)
1. [Minimum Spanning Trees](Minimum-Spanning-Trees)
1. [Disjoint Sets](Disjoint-Sets)
