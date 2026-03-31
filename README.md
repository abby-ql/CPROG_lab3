### **Concurrent DFS Sudoku Solver**

This lab implements a concurrent depth first search (DFS) solving Sudoku.

Abstractions:

```scala
trait Graph[N] {
  def succs(n: N): List[N]
}

abstract class GraphSearch[N](g: Graph[N]) {
  def apply(start: N, isTarget: N => Boolean): Option[N]
}
```

1. Concurrent Work Structure

- thread-safe shared stack
- Multiple worker threads pop nodes and expand successors concurrently

2. Early Termination

- Once a target node is found, all workers must stop promptly

3. Correctness under Concurrency

4. Tree Search Model

---

Run:

```bash
scala Sudoku <file>.sud --conc
```

Example:

```bash
scala Sudoku test1.sud --conc
```

testing:

- Correctness of solutions against known Sudoku inputs
- Behaviour on different puzzle sizes
- Handling of unsolvable cases (`impossible.sud`)
- Comparison with sequential implementation

Example output:

```
643287951
592316487
817459263
...
```
