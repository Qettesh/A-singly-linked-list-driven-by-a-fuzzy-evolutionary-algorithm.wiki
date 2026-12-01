# Architecture & Data Structures

All classes reside under the `dva.lpi` namespace and are built using standard JDK 11+ libraries with zero external dependencies.

## Component Overview

```text
+-----------------------------------+

|               Main                |  (Entry point & state initialization)
+-----------------+-----------------+
                  |
                  v
+-----------------------------------+

|     FuzzyEvolutionaryAlgorithm    |  (Bounded traversal: <T extends FuzzyOutput>)
+-----------------+-----------------+
                  | mutates
                  v
+-----------------------------------+

|       SinglyLinkedList<T>         |  (Head/Tail pointer management)
+-----------------+-----------------+
                  | contains
                  v
+-----------------------------------+

|             Node<T>               |  (Generic wrapper: T data, Node<T> next)
+-----------------+-----------------+
                  | encapsulates
                  v
+-----------------------------------+

|            FuzzyOutput            |  (State: String label, double degreeOfMembership)
+-----------------------------------+
```

## Design Highlights

### 1. Bounded Type Parameters (`<T extends FuzzyOutput>`)
Rather than hardcoding `FuzzyOutput` directly into `FuzzyEvolutionaryAlgorithm`, the evolutionary engine uses an upper-bounded type parameter:
* **Compile-Time Safety:** Guarantees every element stored in the list exposes `getDegreeOfMembership()` and `setDegreeOfMembership(double)`.
* **Extensibility:** Allows subclasses of `FuzzyOutput` (e.g., multi-dimensional fuzzy rules or weighted nodes) to pass through the exact same evolutionary pipeline without modifying the list or engine.

### 2. Custom Singly Linked Structure (`SinglyLinkedList<T>`)
* **Sequential Insertion (`add`):** Appends new `Node<T>` instances to the chain.
* **In-Place Mutation:** Because `Node<T>` holds a reference to a mutable `FuzzyOutput` object, `FuzzyEvolutionaryAlgorithm` updates membership states in $O(n)$ time and $O(1)$ auxiliary space without allocating new nodes.
* **Lifecycle Reset (`clear`):** Severs head references so the JVM garbage collector can reclaim node chains cleanly between experimental runs.
