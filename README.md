# Muhammad Bilal — AI Engineering & Scientific Computing Portfolio

Location: Gujranwala, Pakistan · Focus: Algorithmic Search, Probabilistic Inference & Deep Learning Systems

* **Focus:** Exact & approximate inference, adversarial search, constraint satisfaction, and deep learning in Python 3.14.
* **Engineering Standard:** Sub-millisecond algorithmic profiling, formal mathematical specifications, and automated edge-case verification.
* **Academic Integrity:** Public architectural telemetry only; full coursework implementations reside in a private repository (`cs50-ai-scientific-implementations`) in strict compliance with Harvard University's Academic Honesty Policy.

---

### Harvard CS50's Introduction to Artificial Intelligence with Python (Nov – Dec 2026)

A rigorous, research-oriented implementation portfolio covering Harvard CS50's *Introduction to Artificial Intelligence with Python*. Each module includes formal mathematical problem definitions, Mermaid architectural flowcharts, automated edge-case verification suites, and hardware-measured runtime telemetry. ([Verified Harvard Certificate: https://cs50.harvard.edu/certificates/3047d47e-22ca-47c9-a07e-bad03d92ad38](https://cs50.harvard.edu/certificates/3047d47e-22ca-47c9-a07e-bad03d92ad38))

| Module | Project | Algorithmic Architecture & Optimization | Empirical Hardware Benchmark | Status |
| :--- | :--- | :--- | :--- | :---: |
| **00. Search** | `Degrees` | Breadth-First Search with O(1) dual hash-set frontier tracking & early goal-test termination | **`17.09 ms`** query across 1.1M+ IMDb edges | **Completed** |
| **00. Search** | `Tic-Tac-Toe` | Adversarial zero-sum Minimax with α-β game-tree pruning | **`95.8%`** node reduction (`549,946 -> 22,847` states; `237.5 ms`) | **Completed** |
| **01. Knowledge** | `Knights` & `Minesweeper` | Propositional modal-logic entailment & fixed-point CNF set-subtraction | `Knights`: **`1.749 ms`** · `Minesweeper`: **`68%` win (`0.52 ms`/board)** | **Completed** |
| **02. Uncertainty** | `PageRank` & `Heredity` | Markov chain transition sampling & Bayesian network exact inference | `PageRank`: **`0.338 ms`** (`0.02061` L₁) · `Heredity`: **`0.0192 ms`** (`1.0000` norm sum) | **Completed** |
| **03. Optimization** | `Crossword` | Backtracking CSP with AC-3 arc consistency, MRV & LCV heuristics | `AC-3`: **`52.661 ms`** · `Backtrack`: **`236.932 ms`** (`6` vars) | **Completed** |
| **04. Learning** | `Shopping` & `Nim` | k-NN classification (`Sensitivity, Specificity & F1 %`) & tabular Q-learning reinforcement agent | `Shopping`: **`90.89%` Spec / `40.28%` F1** · `Nim`: **`99.7%` win (`3.67 s`)** | **Completed** |
| **05. Neural Networks** | `Traffic` | Multi-layer Convolutional Neural Network on 43-class GTSRB (`Test Accuracy & Macro-F1 %`) | **`99.22%` Test Acc · `99.16%` Macro-F1 (`89.09 s`)** | **Completed** |
| **06. Language** | `Parser` & `Attention` | Context-Free Grammar syntax trees & BERT self-attention head visualization | `Parser`: **`67.177 ms`** (`22` trees) · `Attention`: **`144` heads (`736.72 ms`)** | **Completed** |

*Benchmark Environment: Evaluated locally on Python 3.14 (64-bit), Windows 11, single-threaded execution.*


