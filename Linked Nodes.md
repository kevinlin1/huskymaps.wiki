> [!note]
> **Objectives**
> 1. Explain the performance problem with `ArrayList.remove`.
> 1. Explain the role of encapsulation in both linked lists and resizing array lists.
>
> **Code**: [LinkedStack.java](https://github.com/kevin-wayne/algs4/blob/master/src/main/java/edu/princeton/cs/algs4/LinkedStack.java), [LinkedQueue.java](https://github.com/kevin-wayne/algs4/blob/master/src/main/java/edu/princeton/cs/algs4/LinkedQueue.java)

Dynamic arrays aren't the only way to implement lists. In fact, for some methods, they can actually be quite slow. Lists not only allow adding elements, but also removing elements by a given index. How might we implement the `remove(int index)` method for the above `ArrayList` class?

```java
// This method also returns the element that was removed.
public E remove(int index) {
    // Return null if the index is not in the given list.
    if (index >= size) {
        return null;
    }

    // Hold onto the element so that it can be returned later.
    E result = elementData[index];

    // Shift all following elements left by 1 position, thereby
    // removing the element at the given index.
    for (int i = index + 1; i < size; i += 1) {
        elementData[i - 1] = elementData[i];
    }

    // Decrement the size to indicate the list has shrunk.
    size -= 1;

    // Return the saved element.
    return result;
}
```

<details>
<summary><strong>Why do we need to shift all the following elements down by 1 spot?</strong></summary>

We need to shift all the following elements down by 1 to maintain the `ArrayList` class invariant. The i-th index in the array must hold the i-th value in the list; we can't have any gaps in the array! If we didn't shift all the following elements down by 1, methods like `toString` would no longer work.
</details>

Shifting elements can take a lot of time: if we want to remove the first element in an `ArrayList`, every other element needs to move over too. **Linked nodes** are an alternative to arrays for representing an ordered sequence of elements. Whereas arrays store all the elements together in memory, each linked node contains its own element and a "link" or reference to the next node. For example, our `LinkedList` class can represent linked nodes with a `Node` class consisting of two fields:

- The value of the node's element as the `value` field.
- A reference to the `next` element in the list.

```java
public class Node<E> {
    private final E value;
    private Node<E> next;

    public Node(E value) {
        // Calls the other constructor to set the next field to null,
        // meaning that there is no next linked node in the sequence.
        this(value, null);
    }

    public Node(E value, Node<E> next) {
        this.value = value;
        this.next = next;
    }
}
```

It might seem strange for the `Node` class to contain a field referencing itself, but this is allowed in Java. We use the `next` field to access the node in the list after the current one. Remember that this is only a reference and does not store the actual object itself. A `null` `next` field indicates the end of a sequence of linked nodes.

The `value` field is marked `final` to prevent changes to `value` after the `Node` is created. In this course, we focus our study of linked nodes on changing only the references to `next`. For example, the following code represents the linked list `[1, 2, 3]`.

```java
Node<Integer> n1 = new Node<>(1);
Node<Integer> n3 = new Node<>(3);
Node<Integer> n2 = new Node<>(2, n3);
n1.next = n2;
```

> [!important]
> Open the preloaded [**Java Tutor**](https://pythontutor.com/render.html#code=public%20class%20Node%3CE%3E%20%7B%0A%20%20%20%20private%20final%20E%20value%3B%0A%20%20%20%20private%20Node%3CE%3E%20next%3B%0A%0A%20%20%20%20public%20Node%28E%20value%29%20%7B%0A%20%20%20%20%20%20%20%20this%28value,%20null%29%3B%0A%20%20%20%20%7D%0A%0A%20%20%20%20public%20Node%28E%20value,%20Node%3CE%3E%20next%29%20%7B%0A%20%20%20%20%20%20%20%20this.value%20%3D%20value%3B%0A%20%20%20%20%20%20%20%20this.next%20%3D%20next%3B%0A%20%20%20%20%7D%0A%0A%20%20%20%20public%20static%20void%20main%28String%5B%5D%20args%29%20%7B%0A%20%20%20%20%20%20%20%20Node%3CInteger%3E%20n1%20%3D%20new%20Node%3C%3E%281%29%3B%0A%20%20%20%20%20%20%20%20Node%3CInteger%3E%20n3%20%3D%20new%20Node%3C%3E%283%29%3B%0A%20%20%20%20%20%20%20%20Node%3CInteger%3E%20n2%20%3D%20new%20Node%3C%3E%282,%20n3%29%3B%0A%20%20%20%20%20%20%20%20n1.next%20%3D%20n2%3B%0A%0A%20%20%20%20%20%20%20%20Node%3CInteger%3E%20temp%20%3D%20n1.next.next%3B%0A%20%20%20%20%20%20%20%20System.out.println%28temp.value%29%3B%0A%20%20%20%20%7D%0A%7D&cumulative=false&curInstr=1&heapPrimitives=nevernest&mode=display&origin=opt-frontend.js&py=java&rawInputLstJSON=%5B%5D&textReferences=false) environment to visualize this code one step at a time. Before each time you press **Next >**, predict what will change in the visualization.

<details>
<summary><strong>After running the entire block of code, what is the value of <code>n1.next.next.value</code>?</strong></summary>

Let's reason about this one subexpression at a time.

1. `n1` refers to the node storing the value 1.
1. `n1.next` refers to the node storing the value 2, or `n2`.
1. `n1.next.next` refers to the node storing the value 3, or `n3`.
1. `n1.next.next.value` evaluates to 3, the value stored in `n3`.
</details>

Where do we write the `add`, `remove`, `size`, and `toString` methods? If each `Node` stores a single element's value, how do we refer to all the elements? We need a `LinkedList` class that **encapsulates** all the `Node` objects by bundling together all the data with the methods for operating on all of it.

```java
public class LinkedList<E> implements List<E> {
    // Reference to the first node in the sequence.
    private Node front;

    public void add(E element) {
        if (front == null) {
            // If the list is empty, assign the new node to the front.
            front = new Node(element);
        } else {
            // Otherwise, add the element to the end of the list.
            Node current = front;
            while (current.next != null) {
                current = current.next;
            }
            current.next = new Node(element);
        }
    }

    public E remove(int index) {
        // You'll implement this in your project.
    }

    public int size() {
        // Count the number of nodes starting from front.
        int result = 0;
        Node current = front;
        while (current != null) {
            result += 1;
            current = current.next;
        }
        return result;
    }

    private class Node {
        private final E value;
        private Node next;

        public Node(E value) {
            this(value, null);
        }

        public Node(E value, Node next) {
            this.value = value;
            this.next = next;
        }
    }
}
```

> [!tip]
> Java allows classes to be nested within other classes. In this case, we say that `Node` is an **inner class** of `LinkedList`. Note that the `<E>` generic type does not have to be repeated in the inner class because each `Node` is associated with its encapsulating `LinkedList`. We also changed the `Node` access modifier from `public` to `private` to indicate that `Node` is only relevant to the implementer of `LinkedList`.

Encapsulation doesn't only describe the relationship between linked lists and their linked nodes. It can also be used to describe the relationship between array lists and their underlying arrays. Or really any class whose implementation details are hidden from clients---which is just about any program that we will write in this course! Encapsulation is the most common way to define an abstraction in data structures and algorithms.
