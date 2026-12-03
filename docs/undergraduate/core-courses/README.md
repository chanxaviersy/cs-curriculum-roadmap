# Core Courses

The compulsory core of a computer science degree, worth 54 credits. Every student takes all of it. It builds in dependency order: data structures first, then machine organisation, then the systems layer, then algorithms and data, and software engineering late because it needs everything else.

The core is worth 54 credits: 24 credits of introductory courses and 30 credits of advanced ones. Courses are 6 credits each, so that is nine course slots, one of which has a choice.

## The nine slots

| Slot | Course | Note |
| --- | --- | --- |
| 1 | Introduction to Data Structures and Algorithms | |
| 2 | Computer Organization | |
| 3 | Discrete Mathematics | |
| 4 | Probability and Statistics I | |
| 5 | Principles of Operating Systems | |
| 6 | Algorithm Design, or Algorithm Design and Analysis | Either version satisfies the requirement |
| 7 | Introduction to Database Management Systems, **or** Computer and Communication Networks | One slot, two options. Taking both does not give you two core courses |
| 8 | Software Engineering | |
| 9 | Introduction to Machine Learning | |

**On slot 7.** This is the part most people misread. Databases and Networks are alternatives, not a pair. You take one to satisfy the core. If you want the other, it becomes a disciplinary elective, and you cannot count it twice.

**On Object-oriented Programming.** It is not core. It sits in the foundation year, before the core starts, and it appears on the [Electives](../electives/) page because it is genuinely useful.

## Dependency order

```text
Programming I/II ──┐
                   ├──> Data Structures & Algorithms ──> Algorithm Design
Discrete Math ─────┘                    │                              │
                                        │                              │
Computer Organization ──> Operating Systems                         │
        │                                                              │
        └──> Computer & Communication Networks                         │
                   │                                                      │
        Discrete Math ──> Databases ────────────────────────────────────┤
                   │                                                      │
Probability & Statistics I ──> Introduction to Machine Learning ──────┤
                                                                     │
Programming II ──> Software Engineering ─────────────────────────────┘
```

## Introduction to Data Structures and Algorithms

**What it is.** The vocabulary course. Before anything else you need to know what a hash table is, why a balanced tree exists, and what amortised analysis means.

**What you should be able to do afterwards.**
- Choose an appropriate data structure for a given problem and justify the choice with a time or space complexity
- Implement a hash table, a heap, a balanced search tree, and a graph from scratch
- Analyse amortised cost, not just worst-case cost
- Recognise the four classic paradigms: divide and conquer, greedy, dynamic programming, and graph algorithms

**Core topics.**
- Abstract data types and interfaces
- Arrays, dynamic arrays, amortised resizing
- Linked lists, stacks, queues, deques
- Hash tables: chaining vs open addressing, load factor, resizing
- Sorting: insertion, merge, quicksort, heapsort; stability; comparison lower bound; counting and radix sort
- Binary search trees, traversal orders, AVL balancing
- Heaps and priority queues
- Graphs: representations, BFS, DFS, topological sort
- Shortest paths: Bellman-Ford, Dijkstra, Floyd-Warshall, Johnson's algorithm
- Dynamic programming: memoisation, tabulation, and classic problems
- Complexity: P vs NP, NP-completeness intuition

**Hands-on exercise.** Implement, in a language of your choice, a dynamic array, a hash table with chaining, a binary heap, and an AVL tree. Then implement BFS, DFS, Dijkstra, and a dynamic programming algorithm on top of them. Benchmark against the standard library and explain the gaps.

**Resources.**
- [MIT 6.006 Introduction to Algorithms (Spring 2020)](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/) — full lecture notes and recitations, free
- [MIT 6.006 (Fall 2011) lecture notes by unit](https://courses.csail.mit.edu/6.006/spring11/notes.shtml) — different pacing, same content
- [CLRS, 3rd edition](https://mitpress.mit.edu/9780262033848/introduction-to-algorithms/) — the reference book; buy it, do not read it cover to cover
- [VisuAlgo](https://visualgo.net/en) — step-through animations for every data structure
- [Big-O Cheat Sheet](https://www.bigocheatsheet.com/)

## Computer Organization

**What it is.** How a computer actually executes your program, from the transistor up to the instruction set. This is where "assembly" stops being a mystery.

**What you should be able to do afterwards.**
- Explain the fetch-decode-execute cycle
- Work in binary, hex, and two's complement without thinking about it
- Understand how a stack machine translates to assembly
- Explain why caches exist and why they miss

**Core topics.**
- Number representation: binary, hex, two's complement, floating point basics
- Boolean logic and gates
- Combinational and sequential logic
- Finite state machines
- Instruction set architecture and the fetch-decode-execute loop
- Assembly language, registers, addressing modes
- Calling conventions and the stack
- Pipelining: throughput vs latency
- Memory hierarchy, locality, and caches
- Virtual memory basics

**Hands-on exercise.** Write a small assembler for a toy stack-machine instruction set, then compile a simple expression language into it and execute the result. Measure how instruction count changes when you replace naive branching with jump tables.

**Resources.**
- [MIT 6.004 Computation Structures](https://computationstructures.org/) — full lecture notes, worksheets, and 11 online labs including a complete RISC processor
- [MIT 6.004 lecture notes PDF](https://computationstructures.org/lectures/lectures.pdf)
- [MIT 6.004 (Spring 2009) OCW lecture notes](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2009/pages/lecture-notes/)
- [riscv-isa.org](https://riscv.org/technical/specifications/) — RISC-V spec, well written
- [nand2tetris](https://www.nand2tetris.org/) — the best project-based route through this material

## Discrete Mathematics

**What it is.** The logic and counting that separate a computer science degree from a programming certificate.

**What you should be able to do afterwards.**
- Write a proof, and tell a good one from a bad one
- Reason about combinatorics and probability
- Model and reason about graphs
- Understand what a formal specification is and why it helps

**Core topics.**
- Logic: propositions, connectives, truth tables, equivalences, normal forms
- Proof techniques: direct, contrapositive, contradiction, induction, recursion
- Sets, relations, functions, and equivalence relations
- Counting: inclusion-exclusion, permutations, combinations
- Recurrence relations and generating functions
- Graph theory: colouring, Euler and Hamiltonian paths, planarity, trees
- Basic number theory: divisibility, modular arithmetic, primes
- Elementary computability: Turing machines, decidability intuition

**Hands-on exercise.** Formalise a small real-world specification (a vending machine, a parking garage, a simplified voting rule) as a set of invariants, and write a checker that verifies the invariants on random operation sequences. Then write a proper induction proof for a recursive algorithm and have it checked by a small theorem prover or by hand, carefully.

**Resources.**
- [MIT 6.042J Mathematics for Computer Science (Fall 2010)](https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-fall-2010/) — the standard course, full notes and exams
- [MIT 6.042J (Spring 2015) notes](https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-spring-2015/)
- [Discrete Mathematics: An Open Introduction](https://discrete.openmathbooks.org/dmoi4.html) — free, genuinely good
- [Mathematics for Computer Science (Lehman, Leighton, Meyer)](https://web.mit.edu/6.042/) — free PDF of the book

## Probability and Statistics I

**What it is.** The mathematics of uncertainty. It is the first course where a formula you have not seen before becomes a tool you reach for, and it is the foundation under every model you will fit later.

**What you should be able to do afterwards.**
- Work with probability distributions and reason about expectation and variance
- Read and use the central limit theorem instead of being surprised by it
- State and interpret a confidence interval, and know what it does not say
- Explain when a p-value is misleading and why model assumptions matter more than the test
- Choose a summary statistic that does not hide the shape of the data

**Core topics.**
- Random variables, events, and the axioms of probability
- Conditional probability and Bayes' rule
- Discrete and continuous distributions: binomial, Poisson, normal, and their relatives
- Joint distributions, covariance, and independence
- Expectation, variance, and the law of large numbers
- The central limit theorem and what it actually assumes
- Sampling distributions, and why the sample mean is not the population mean
- Estimation: point estimates, intervals, and the logic behind them
- Hypothesis testing, and the assumptions each test quietly requires
- Correlation versus causation, and the Simpson's paradox trap
- The normal approximation and when it fails

**Hands-on exercise.** Use a real dataset and do the analysis properly rather than reaching for a library. Sample from it repeatedly to see the sampling distribution of your estimate in practice, then compute a confidence interval by hand and check it against the bootstrap. Then find a case where a p-value is small but the effect is trivial, and explain in writing why that happens and what you would report instead.

**Resources.**
- [MIT 6.041 Probabilistic Systems Analysis and Applied Probability](https://ocw.mit.edu/courses/6-041-probabilistic-systems-analysis-and-applied-probability-fall-2010/) — full notes, exams, and solutions
- [MIT 18.05 Introduction to Probability and Statistics](https://ocw.mit.edu/courses/18-05-introduction-to-probability-and-statistics-spring-2022/) — the gentler route, with good intuition-building material
- [Seeing Theory](https://seeing-theory.brown.edu/) — interactive probability visualisations
- [Introduction to Probability, 2nd edition (Bertsekas and Tsitsiklis)](https://www.mit.edu/~dimitrib/probbook.html) — free chapter, preface, and problem solutions

## Principles of Operating Systems

**What it is.** What happens between your `printf` and the screen. Processes, threads, memory, files, scheduling.

**What you should be able to do afterwards.**
- Explain a context switch and what it costs
- Describe how virtual memory and paging work, and what a page fault is
- Explain why deadlock happens and how to prevent it
- Reason about race conditions and how to avoid them

**Core topics.**
- Processes: creation, states, fork/exec, PCB
- Threads: models, lifecycle, kernel vs user level
- Scheduling: preemptive vs non-preemptive, priority, round robin, multilevel feedback queues, real-time scheduling
- Synchronisation: mutexes, semaphores, condition variables, monitors
- Deadlock: conditions, Coffman conditions, prevention, avoidance, detection
- Memory management: segmentation, paging, virtual memory, page replacement (FIFO, LRU, clock)
- File systems: directories, allocation, indexing, file system API
- I/O and device management: polling, interrupts, DMA
- Security basics: protection, privilege levels

**Hands-on exercise.** Implement a small cooperative scheduler in C with green threads, plus a `pthread`-based version to compare. Then build a toy virtual memory layer over a file, with an LRU page cache and a page fault handler. Profile it to see the cost of a context switch.

**Resources.**
- [MIT 6.1810 Operating System Engineering](https://pdos.csail.mit.edu/6.1810/2026/overview.html) — the xv6 labs, the best systems course in the world
- [MIT 6.1810 OCW (Fall 2023)](https://ocw.mit.edu/courses/6-1810-operating-system-engineering-fall-2023/)
- [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/) — free, modern, well-written
- [The Little Book of Semaphores](https://mitpress.mit.edu/9780262546468/the-little-book-of-semaphores/) — free PDF
- [xv6 book](https://pdos.csail.mit.edu/6.1810/2025/xv6/book-riscv-rev5.pdf)

## Algorithm Design

**What it is.** Proof technique and complexity analysis taken seriously. Where the first algorithms course taught you the toolbox, this one teaches you to decide which tool applies and to prove it works.

**What you should be able to do afterwards.**
- Design a correct algorithm and prove it
- Derive a recurrence for a divide-and-conquer algorithm and solve it
- Recognise when greedy works, and prove the exchange argument
- Know when a problem is NP-hard and what that means practically

**Core topics.**
- Correctness proofs: loop invariants, induction, contradiction
- Asymptotic analysis and amortised analysis
- Divide and conquer: Master theorem, merge sort, FFT
- Greedy algorithms and the correctness of greedy choices
- Dynamic programming: optimal substructure, memoisation, tabulation
- Graph algorithms: topological sort, MST (Kruskal, Prim), shortest paths
- Approximation algorithms and randomised algorithms
- NP-completeness, reduction, and what it means for practice
- Advanced string algorithms: KMP, suffix structures
- Parameterised complexity intuition

**Hands-on exercise.** Solve a set of problems where the greedy choice is wrong, and design a correct DP for each. Then implement a heuristic for the NP-hard travelling salesman problem and compare it against exact search on small instances, reporting the gap. Finally, write a reduction between two NP-complete problems.

**Resources.**
- [MIT 6.006 Introduction to Algorithms](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/pages/lecture-notes/)
- [Algorithms by Jeff Erickson (UIUC)](https://jeffe.cs.illinois.edu/teaching/algorithms/) — the free graduate-level companion
- [Algorithms (Dasgupta, Papadimitriou, Vazirani)](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap4.pdf) — free PDF chapters
- [MIT 6.046J Design and Analysis of Algorithms (Spring 2015)](https://ocw.mit.edu/courses/6-046j-design-and-analysis-of-algorithms-spring-2015/)
- [Competitive Programmer's Handbook](https://cses.fi/book/book.pdf) — free PDF

## Introduction to Database Management Systems

**Portfolio project.** [CampusMart](../../projects/README.md) builds on this material.

**What it is.** How data is stored, indexed, queried, and kept consistent. Everything from SQL syntax up to query optimisation and transaction isolation.

**What you should be able to do afterwards.**
- Design a normalised schema and justify each normalisation step
- Write non-trivial SQL including window functions and CTEs
- Explain how an index works and when it helps
- Choose an isolation level and explain what anomalies it prevents
- Reason about query plans

**Core topics.**
- The relational model, schemas, keys, foreign keys
- ER modelling and normalisation (1NF through BCNF)
- SQL: DDL, DML, joins, subqueries, aggregation, window functions
- Storage: pages, files, records, tuple layout
- Buffer management and the buffer pool
- Indexes: B+ trees, hash indexes, covering and clustered indexes
- Query execution: iterators, join algorithms (nested loop, sort-merge, hash join)
- Query optimisation: plan space, cost models, join ordering, local search
- Transactions: ACID, isolation levels, anomalies, serialisability
- Concurrency control: locking, two-phase locking, timestamp ordering, MVCC
- Recovery: logging, write-ahead logging, checkpointing, ARIES
- Beyond relational: NoSQL models, key-value stores, document stores

**Hands-on exercise.** Build a small relational database from scratch in C++ or Rust: file pages, a buffer pool with clock eviction, a B+ tree index, and a query executor for a small SQL subset. Then implement a transaction manager with two-phase locking and expose MVCC snapshots.

**Resources.**
- [CMU 15-445/645 Intro to Database Systems (Fall 2026)](https://15445.courses.cs.cmu.edu/fall2026/schedule.html) — slides, notes, videos, and projects
- [CMU 15-445 (Spring 2025) schedule](https://15445.courses.cs.cmu.edu/spring2025/schedule.html)
- [Berkeley CS186 (Spring 2025)](https://cs186berkeley.net/sp25/) — notes and discussion slides
- [Database System Concepts](https://15445.courses.cs.cmu.edu/) — the standard textbook, free slides
- [PostgreSQL Documentation](https://www.postgresql.org/docs/current/) — read the internals chapters
- [CMU 15-445 Project: BusTub](https://15445.courses.cs.cmu.edu/fall2026/project1/) — the educational RDBMS to build

## Computer and Communication Networks

**What it is.** The layered structure of the internet and the protocols at each layer. Where the OS course taught you about system calls, this teaches you about packets.

**What you should be able to do afterwards.**
- Explain the OSI/TCP-IP layering and what each layer is responsible for
- Describe how a TCP connection is established and torn down
- Explain congestion control and why it exists
- Trace a DNS query
- Read a packet capture and understand what happened

**Core topics.**
- Layering and the design principles behind it
- Physical layer: signals, encoding, media
- Link layer: framing, error detection, MAC, Ethernet, switching, VLAN
- Network layer: IP, addressing, subnetting, CIDR, forwarding, ICMP, fragmentation
- Routing: intra-domain (RIP, OSPF) and inter-domain (BGP)
- Transport layer: UDP, TCP, reliability, sliding windows, flow control, congestion control
- Application layer: DNS, HTTP, email, and the modern web
- Network security: TLS, firewalls, NAT, VPNs
- Wireless networking: Wi-Fi, cellular
- Multimedia and content delivery: CDN, caching

**Hands-on exercise.** Implement a reliable transport protocol over UDP: sequence numbers, acknowledgements, retransmission with exponential backoff, and congestion control. Then write a toy DNS resolver that speaks the real wire protocol and caches responses. Capture and explain a full TCP handshake with Wireshark.

**Resources.**
- [Stanford CS144](https://bulletin.stanford.edu/courses/cs-144) — build your own TCP stack, the standout networking course
- [CS144 lecture notes](https://www.scs.stanford.edu/10au-cs144/notes/) — includes full source for every lab
- [Computer Networking: A Top-Down Approach](https://gaia.cs.umass.edu/kurose_ross/index.php) — free online version of the standard book
- [MIT 6.1810 networking lecture](https://pdos.csail.mit.edu/6.1810/2026/schedule.html)
- [Wireshark documentation](https://www.wireshark.org/docs/)

## Introduction to Machine Learning

**What it is.** The core course that connects the mathematics you have done so far to models that learn from data. It is a prerequisite for most of the AI electives and for any work in modern data science.

**What you should be able to do afterwards.**
- Distinguish a model that generalises from one that has memorised, and prove which you have
- Set up a train/validation/test split correctly, including for time series
- Fit and compare a baseline against a real model without fooling yourself
- Diagnose the classic failure modes: overfitting, data leakage, class imbalance, and distribution shift
- Know when not to use machine learning

**Core topics.**
- The supervised learning setup: hypothesis, loss, and generalisation
- Empirical risk minimisation and the bias-variance tradeoff
- Linear regression: least squares, regularisation, and interpretation
- Logistic regression and classification under class imbalance
- Gradient descent, and what the learning rate is actually doing
- Decision trees, and why they overfit so readily
- Ensembles: bagging, random forests, and boosting
- K-nearest neighbours and the curse of dimensionality
- Support vector machines and the kernel trick
- Unsupervised learning: clustering, dimensionality reduction, and embeddings
- Model evaluation: cross-validation, ROC and PR curves, and calibration
- Overfitting, regularisation, and honest splits
- The failure modes: leakage, imbalance, spurious correlation, and drift

**Hands-on exercise.** Work through a classification problem with a fixed, honest split. Fit a trivial baseline first and record its score. Then fit a decision tree, a random forest, and gradient boosting, and compare them on held-out data. Introduce data leakage deliberately in a branch and show how much it inflates the score. Write the report as if a colleague had to decide whether to ship the model.

**Resources.**
- [MIT 6.390 Intro to Machine Learning](https://introml.mit.edu/fall26/info) — full notes, exercises, and labs, free
- [Stanford CS229: Machine Learning](https://cs229.stanford.edu/main_notes.pdf) — the most complete free lecture notes
- [An Introduction to Statistical Learning (with Python)](https://www.statlearning.com/) — free PDF, the best bridge from theory to practice
- [scikit-learn user guide](https://scikit-learn.org/stable/user_guide.html) — the reference for implementation details
- [Mathematics for Machine Learning](https://mml-book.github.io/) — free PDF, for the proofs you want

## Software Engineering

**Portfolio project.** [CampusMart](../../projects/README.md) builds on this material.

**What it is.** The capstone of the core. How to build software that other people can change six months later.

**What you should be able to do afterwards.**
- Take a vague requirement and turn it into a specification with acceptance criteria
- Design a module boundary and justify it
- Write tests at the right level and know what not to test
- Use version control, branching, and code review well
- Estimate and communicate progress honestly

**Core topics.**
- Requirements: elicitation, user stories, acceptance criteria
- Design: modularity, coupling and cohesion, layering, design patterns
- UML and its practical subset
- Version control: branching strategies, merge conflicts, code review
- Testing: unit, integration, system, property-based, load
- Continuous integration and deployment
- Code quality: readability, naming, refactoring
- Agile and iterative development; estimation and tracking
- Documentation and technical communication
- Maintenance: legacy code, technical debt, refactoring under constraint

**Hands-on exercise.** Take a public-domain codebase of moderate size (or a well-scoped project of your own) and do a real maintenance cycle: write a characterisation test suite against current behaviour, identify and document three real defects, fix one and leave two with failing tests, then refactor one module behind the safety net of the tests. Write up the before and after.

**Resources.**
- [MIT 6.005 Elements of Software Construction](https://ocw.mit.edu/courses/6-005-elements-of-software-construction-fall-2008/) — the "how to write readable code" course
- [Google's Software Engineering Practices](https://google.github.io/eng-practices/) — free, short, and genuinely how it is done
- [Clean Code (Robert C. Martin)](https://www.oreilly.com/library/view/clean-code-a/9780136083238/) — controversial but useful
- [Refactoring, 2nd edition](https://martinfowler.com/books/refactoring.html)
- [Software Engineering at Google](https://abseil.io/resources/swe-book) — free online

---

**Continue reading.** [Engineering Foundations](../engineering-foundations/) · [Electives](../electives/) · [Capstone and Internship](../capstone/)
