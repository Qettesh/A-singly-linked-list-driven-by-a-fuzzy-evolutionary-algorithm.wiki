# Roadmap & Rust Port

## Planned Java Enhancements
1. **Multi-Generation Fitness Loops:** Extend `FuzzyEvolutionaryAlgorithm` to support configurable generation counts, objective fitness evaluation, and node pruning thresholds for low-membership states.
2. **JUnit 5 Verification Suite:** Add deterministic boundary tests (using seeded PRNGs) to verify strict clamping at $0.0$ and $1.0$, empty list handling, and null-safety edge cases.

## Rust Port Exploration (`Option<Box<Node<T>>>`)
A planned companion implementation will port `SinglyLinkedList<T>` and the bounded mutation engine to **Rust** to compare execution models:

| Dimension | Java (`dva.lpi`) | Planned Rust Port |
| :--- | :--- | :--- |
| **Node Ownership** | JVM garbage-collected object references | Explicit heap ownership via `Option<Box<Node<T>>>` |
| **Type Bounds** | `<T extends FuzzyOutput>` | Trait bounds (`T: FuzzyState`) |
| **Traversal & Mutation** | Reference iteration (`curr = curr.next`) | Mutable reference borrowing (`&mut self`) with zero runtime GC overhead |
