> [!note]
> **Objectives**
> 1. Compare and contrast runtime analysis, asymptotic analysis, and case analysis.
> 1. Analyze the order of growth of a function as constant, linear, or quadratic.
> 1. Identify big-theta asymptotic notation for the order of growth of a function.

In your previous programming experience, we focused on **correctness** and **maintainability**: code that produces the expected output given a particular input, and code that is easy to improve or extend in the future. But, as we'll see throughout this course, it's also important that we design programs with a focus on **efficiency** too.

**Experimental runtime analysis** is a method for empirically measuring how long a _program_ takes to run by recording exactly how long it takes to run on different inputs. Experimental analysis is particularly helpful for identifying and addressing performance issues by indicating exactly which operations are contributing to high runtime. This data can be used to create graphs that plot the runtime as the input to the program grows larger and larger.

But what if we want to _predict_ the runtime of a program _before_ writing any code? What other methods can we use to help us design the specification to a program so that it meets our performance needs?

**Asymptotic runtime analysis** is the process of predicting the amount of time an _algorithm_ will take to run on large inputs. Asymptotic analysis focuses on analyzing **algorithms**, the concepts underlying how programs work. Compared to experimental analysis, which focuses on empirical measurement, asymptotic analysis focuses on reasoning and logic to analyze the runtime of an algorithm.

Computer scientists specifically focus on large inputs (as the size of the input approaches infinity, or its _asymptote_) rather than small inputs because larger inputs more clearly demonstrate differences in efficiency. For example, the performance issue in `ArrayListDeque` only appears when a large number of web pages have been stored in browser history; `ArrayListDeque` is quite fast when only a few web pages have been stored. The differences in runtime become more appreciable when we're working with a very large number of elements.

The goal of asymptotic runtime analysis is to produce a (1) _predictive_ and (2) _easy-to-compare_ description of the running time of an algorithm. Consider the `indexOf` method, which returns the index of a `target` number in an `int[] A` or -1 if `target` is not in the array.

```java
static int indexOf(int[] A, int target) {
    for (int i = 0; i < A.length; i += 1) {
        if (A[i] == target) {
            return i;
        }
    }
    return -1;
}
```

The behavior of the `indexOf` algorithm depends on the input values.

1. Initialize an integer index counter, `i`.
1. Loop over the length of the array. On each iteration, if the `A[i]` is the same as the given `target`, return the current index. Otherwise, increment `i`.
1. If no elements in the array are the same as the given `target`, return -1.

## Model the number of steps

**How many steps (or operations) are needed to run the algorithm?** Operations include assignments, boolean evaluations, arithmetic operations, method calls, etc.

Let's take a look at these two assignment statements to illustrate how to count steps.

```java
int a = 4 * 6;
int b = 9 * (a - 24) / (8 - 7);
```

<details>
<summary><strong>How many steps are needed to run these two lines of Java code?</strong></summary>

1. The first assignment to `a` takes one step (1) to compute `4 * 6` and another step (2) to assign the result to the variable `a`.
1. The second assignment to `b` takes one step (1) to compute `a - 24`, another step (2) to compute `9 * (a - 24)`, another step (3) to compute `8 - 7`, another step (4) to compute `9 * (a - 24) / (8 - 7)`, and a final step (5) to assign the result to the variable `b`.

In total, these two lines of code take 7 steps for the computer to run. The first goal of runtime analysis was to produce a _predictive_ description of the runtime of an algorithm, but in this example, there's not much to predict: the two assignment statements always take precisely 7 steps.
</details>

`indexOf` is different: it has a loop and an `if` statement that depends on the values in the `A` compared to the `target`. **How do we model the number of steps it takes to run an algorithm _in general_?** Here are two factors that can affect the number of steps to compute `indexOf`.

1. The length of the `A`.
1. The values of each `int` in the `A` compared to the value of the `target`.

The runtime of many algorithms is greatly affected by the size of the input. A small array typically takes little time to run regardless of whether the algorithm is fast or slow. Where we really start to appreciate the differences in runtime is when the array is very large. Therefore, when computer scientists talk about runtime analysis, the default assumption is asymptotic analysis.

**Asymptotic analysis** is a way of evaluating the efficiency of an algorithm on large inputs. The choice for the "large input" is called the **asymptotic variable**. For `indexOf`, the length of the `A` can be the asymptotic variable.

> [!tip]
> The asymptotic variable is often given using the phrases, "with respect to" or "in terms of". Asymptotic analysis is defined in terms of the asymptotic variable, so make sure to confirm the asymptotic variable before analyzing a program.

But we also know that the runtime depends on other factors such as the relationship between the `target` and the numbers in the `A`. **Case analysis** is a way to account for variation in the model based on interactions between other factors besides the asymptotic variable.

- The **best case** occurs when the `target` is the same as the `A[0]` even when the array is very large.
- The **worst case** occurs when the `target` is the same as the last element in the `A` or not even in the `A` at all.

All other factors not covered by the asymptotic variable are considered in case analysis. In this course, we'll focus only on the best and worst case: take all the remaining factors that you have at your disposal and choose a situation that produces the fastest (best case) or the slowest (worst case) runtime.

We now have a predictive model for the number of steps (a proxy for the time) it takes to run an algorithm. But this model is not easy to compare. To communicate our model, we'll introduce some new vocabulary used to express asymptotic analysis.

## Formalize the runtime model

**How do we express our model to others so that we can communicate results?**

The **order of growth** relates the size of the input to the time that it takes to run the algorithm on that input. Often, we'll use a mathematical variable like $N$ to refer to the asymptotic variable.

- In the **best case**, the order of growth for the runtime of `indexOf` is **constant**.
- In the **worst case**, the order of growth for the runtime of `indexOf` is **linear** with respect to $N$, the length of `A`.

When the order of growth is constant, we don't specify "with respect to $N$" because constant order of growth implies that the runtime does not scale with $N$.

Orders of growth help us compare runtime in terms of words like _constant_, _linear_, and _quadratic_. In practice, though, you'll rarely see computer scientists writing out the full orders of growth sentence. Instead, computer scientists communicate orders of growth using asymptotic notation.

## Asymptotic notation

Asymptotic notation provides precise, mathematical shorthand for orders of growth. Watch the video below until the 4-minute mark.

[![Big-Theta: Formal Definition video screencapture](https://img.youtube.com/vi_webp/CGdubALgQw4/maxresdefault.webp)](https://www.youtube-nocookie.com/embed/CGdubALgQw4?start=4&end=240)

Consider this graph that depicts three functions of $N$.

![Graph of three functions in blue, red, green, and an orange fill between the blue and green functions](asymptotic-analysis-graph.svg)

<details>
<summary><strong>What do the x-axis and the y-axis represent in the graph?</strong></summary>

The x-axis represents the size of the input, $N$. The y-axis represents the model's prediction for the number of steps that the algorithm will require for an input of a given size.
</details>

This graph depicts:

1. The top blue function depicts $5N^2$.
1. The middle red function depicts $40 \sin(N) + 4N^2$.
1. The bottom green function depicts $3N^2$.
1. The orange shaded area representing the range between the top and bottom functions.

This graph provides a visual demonstration of the big-theta definition. We can say that the function $40 \sin(N) + 4N^2$ _is in_ $\Theta(N^2)$ because because it is bounded below by the green function $3N^2$ for $k_1 \geq 6$ and bounded above by the blue function $5N^2$ for $k_2 \geq 6$.

The red function is only "squeezed" between the blue and green functions for roughly $N \geq 6$. This is why big-theta is an _asymptotic notation_: its logic applies to all values of $N$ greater than some initial $N_0$. When we make a claim about asymptotic runtime, we must make sure that our analysis holds true for all possible "large inputs" $N$.

Now that we've learned the steps to perform asymptotic analysis, we can finally answer the question.

<details>
<summary><strong>What is the asymptotic runtime of <code>indexOf</code> with respect to N, the length of the input array <code>A</code>?</strong></summary>

- In the best case, the order of growth for the runtime of `indexOf` is constant or $\Theta(1)$.
- In the worst case, the order of growth for the runtime of `indexOf` is linear or $\Theta(N)$, with respect to $N$, the length of `A`.
</details>
