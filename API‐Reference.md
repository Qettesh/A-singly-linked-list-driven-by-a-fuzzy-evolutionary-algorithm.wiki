# API Reference (`package dva.lpi`)

## `FuzzyOutput`
Represents a linguistic variable and its truth degree.
* `FuzzyOutput(String label, double degreeOfMembership)` — Constructs a fuzzy state.
* `getLabel()` / `setLabel(String)` — Accesses or updates the linguistic descriptor.
* `getDegreeOfMembership()` / `setDegreeOfMembership(double)` — Accesses or updates the membership scalar in $[0.0, 1.0]$.

## `Node<T>`
Generic container for singly linked traversal.
* `T data` — Payload reference.
* `Node<T> next` — Reference to the subsequent node (or `null` at tail).

## `SinglyLinkedList<T>`
Custom generic linked collection.
* `void add(T data)` — Wraps `data` in a `Node<T>` and appends it to the list.
* `Node<T> getHead()` — Returns the head pointer for external traversal engines.
* `void display()` — Prints each node's label and degree of membership to `stdout`.
* `void clear()` — Resets the list to an empty state.

## `FuzzyEvolutionaryAlgorithm`
Stateless or configurable mutation processor.
* `<T extends FuzzyOutput> void evolve(SinglyLinkedList<T> list)` — Iterates from `list.getHead()` through `next` pointers, mutating each payload's `degreeOfMembership` by $\Delta \in [-0.05, +0.05]$ and clamping to $[0.0, 1.0]$.
