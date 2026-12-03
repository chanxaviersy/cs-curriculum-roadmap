# Electives

Most programmes require six electives out of a large menu, grouped into areas. The areas below mirror the standard HKU grouping: AI, media and vision, systems and languages, data and business, security, and interdisciplinary.

Pick deliberately. A coherent set of three or four that builds toward a specialisation beats six unrelated courses.

```text
AI & Data Science
├── Machine Learning
├── Artificial Intelligence
├── AI Applications
└── Statistical Learning

Media & Vision
├── Computer Graphics
├── Computer Vision
└── Game Design and Programming

Systems & Languages
├── Object-oriented Programming and Java
├── Computer Architecture
├── Compiling Techniques
├── Functional Programming
├── Principles of Programming Languages
└── Distributed and Parallel Computing

Data & Business
├── Advanced Database Systems
├── Electronic Commerce Technology
├── Modern Technologies on the Web
├── Interactive Mobile Application Design
└── Legal Aspects of Computing

Security
├── Cybersecurity
├── Cryptography
└── Quantum Information and Computation

Interdisciplinary
├── Bioinformatics
├── Robotics
├── Scientific Computing
├── Engineering Quality Software
└── Software Quality and Project Management
```

## Object-oriented Programming and Java

**What it is.** The language-specific course. In most programmes it is taught in Java because Java forces you to think about types, references, and interface contracts that scripting languages hide.

**What you should be able to do afterwards.**
- Work fluently in a statically typed, garbage-collected language
- Know when you are passing a reference and when you are copying
- Design an interface and implement it more than once
- Use collections and generics correctly

**Core topics.**
- Static typing, type inference, autoboxing
- Value types vs reference types, aliasing
- Interfaces, abstract classes, and the design intent of each
- Generics and type erasure
- The collections framework: `List`, `Map`, `Set`, and their contracts
- Iterators, `Comparable` and `Comparator`
- Exceptions, checked vs unchecked, and when to use each
- I/O, streams, and `try`-with-resources
- Basic testing with JUnit

**Hands-on exercise.** Implement a complete, generic in-memory database with a `Map`-backed store, a `Query<T>` builder with a fluent interface, and pluggable serialisation. Then write a test suite covering the corner cases that generics usually break: `null` handling, raw types, and wildcards.

**Resources.**
- [Java Tutorials (Oracle)](https://docs.oracle.com/javase/tutorial/) — the official walkthrough
- [Effective Java, 3rd edition](https://www.oreilly.com/library/view/effective-java-3rd-edition/9780134686097/) — read this twice
- [Java Language Specification (JLS SE 21)](https://docs.oracle.com/javase/specs/jls/se21/html/)
- [DEV Java articles](https://dev.to/tag/java) — practical recipes, community-written

## Machine Learning

**Portfolio project.** [PayGuard](../../projects/README.md) and [DocQA](../../projects/README.md) build on this material.

**What it is.** Learning patterns from data instead of hand-coding the rules. The core undergraduate ML course, and the foundation for everything in the AI area.

**What you should be able to do afterwards.**
- Frame a problem as a supervised or unsupervised learning task and pick a metric
- Train and regularise a model, and detect overfitting
- Explain the bias-variance tradeoff in your own words
- Know what a training, validation, and test split is for, and why leakage matters
- Read a paper and tell what the baseline was

**Core topics.**
- Supervised learning: regression and classification
- Linear models: ordinary least squares, regularisation, logistic regression
- Optimisation: gradient descent, stochastic variants
- Model selection, cross-validation, the bias-variance tradeoff
- Neural networks and backpropagation
- Convolutional and recurrent architectures
- Representation learning and embeddings
- Transformers and attention
- Unsupervised learning: clustering, dimensionality reduction
- Reinforcement learning basics: MDPs, value iteration, Q-learning

**Hands-on exercise.** Take a real dataset, build a strong baseline (a linear model), then a gradient-boosted tree model, then a small neural network. Hold the split protocol fixed and report the metric with an error bar. Deliberately introduce data leakage in a branch and show how it inflates the score. Write it up as if for a team review.

**Resources.**
- [MIT 6.390 Intro to Machine Learning (Fall 2026)](https://introml.mit.edu/fall26/info) — full notes, exercises, and labs, free
- [MIT 6.390 course notes](https://introml.mit.edu/notes/)
- [CS231n notes](https://cs231n.github.io/) — the standard deep learning notes
- [An Introduction to Statistical Learning](https://www.statlearning.com/) — free PDF with Python labs
- [fast.ai Practical Deep Learning for Coders](https://course.fast.ai/) — top-down, free
- [Dive into Deep Learning](https://d2l.ai/) — free online book, code included
- [scikit-learn User Guide](https://scikit-learn.org/stable/user_guide.html)

## Artificial Intelligence

**What it is.** Search, reasoning, and planning. The classical AI course, complementary to machine learning: ML fits a model to data, AI searches over spaces of possibilities.

**What you should be able to do afterwards.**
- Formulate a problem as a search problem and choose a representation
- Explain uninformed, informed, and adversarial search
- Build a constraint satisfaction solver
- Describe how planning and probabilistic reasoning differ

**Core topics.**
- Agents and environments
- Uninformed search: BFS, DFS, iterative deepening, bidirectional
- Informed search: greedy best-first, A*, heuristics and admissibility
- Adversarial search: minimax, alpha-beta pruning
- Constraint satisfaction: backtracking, forward checking, arc consistency
- Local search and optimisation: hill climbing, simulated annealing
- Planning: STRIPS, PDDL, state-space search
- Knowledge representation: logic, inference, Bayesian networks, Markov networks
- Multi-agent systems
- Foundations of AI ethics and interpretability

**Hands-on exercise.** Build a solver for a constraint satisfaction problem (scheduling, Sudoku with additional constraints, or a puzzle). Implement backtracking with forward checking, then add arc consistency and compare solve times. Separately, implement alpha-beta pruning for a game and measure the branching factor reduction.

**Resources.**
- [MIT 6.034 Artificial Intelligence (Fall 2010)](https://ocw.mit.edu/courses/6-034-artificial-intelligence-fall-2010/) — full notes, recitation notes, and exams
- [Stanford CS221: Principles of Artificial Intelligence](https://stanford-cs221.github.io/) — modern slides and notes
- [Russell and Norvig, Artificial Intelligence: A Modern Approach](https://aima.cs.berkeley.edu/) — free online edition
- [Berkeley CS188](https://inst.eecs.berkeley.edu/~cs188/sp24/) — the course with the best public materials

## AI Applications

**What it is.** Applying the above to real products. Usually a project-heavy course: you build an end-to-end system with real data and real users.

**What you should be able to do afterwards.**
- Take an ML model from notebook to deployed service
- Design a system where the model is one component, not the whole thing
- Build an evaluation harness and a monitoring plan
- Handle the failure modes that appear in production

**Core topics.**
- Problem framing for applied ML
- Data collection, labelling, and drift
- Model selection and baseline discipline
- Serving: batch vs streaming, latency budgets, model versioning
- Evaluation beyond accuracy: precision-recall, calibration, human evaluation
- Human-in-the-loop design
- Failure analysis and debugging
- Responsible deployment and monitoring

**Hands-on exercise.** Take one of the [project briefs](../../projects/) and build it to a deployable standard: containerised, with a reproducible training pipeline, an evaluation report, and a README that lets someone else run it.

**Resources.**
- [Rules of Machine Learning](https://developers.google.com/machine-learning/guides/rules-of-ml) — free, practical
- [Hidden Technical Debt in Machine Learning Systems](https://proceedings.neurips.cc/paper_files/paper/2015/hash/86df7dcfd896fcaf2674f757a2463eba-Abstract.html) — the paper every ML engineer should read
- [Made With ML](https://madewithml.com/) — free course on the full ML lifecycle
- [Full Stack Deep Learning](https://fullstackdeeplearning.com/) — free course
- [Designing Machine Learning Systems](https://www.oreilly.com/library/view/designing-machine-learning-systems/9781098107959/)

## Statistical Learning

**What it is.** The statistical foundations of learning: what generalisation means, how to estimate it, and why fancy models sometimes lose to simple ones.

**What you should be able to do afterwards.**
- Explain the bias-variance tradeoff precisely
- Choose the right model complexity for the amount of data you have
- Do model selection honestly
- Explain why a model can fail on deployment data despite good validation scores

**Core topics.**
- Consistency, convergence, and asymptotics
- Bias-variance decomposition
- Model selection and cross-validation
- Shrinkage methods: ridge, lasso, elastic net
- Dimension reduction: PCA, PLS
- Resampling and bootstrap
- Classification: logistic regression, discriminant analysis, SVMs
- Ensemble methods: bagging, boosting, random forests
- Non-parametric methods: k-NN, kernel methods
- High-dimensional statistics and the danger of over-plotting

**Hands-on exercise.** On the same dataset as your ML project, fit ridge and lasso across a path of regularisation strengths, plot the coefficient paths, and explain the bias-variance story the plot tells. Then compare a random forest against a well-tuned linear model and give an honest account of when each wins.

**Resources.**
- [An Introduction to Statistical Learning](https://www.statlearning.com/) — the book, free PDF, with labs
- [ISLR Python Lab](https://www.statlearning.com/resources/)
- [The Elements of Statistical Learning](https://hastie.su.domains/ElemStatLearn/download.html) — free PDF, the deeper version
- [scikit-learn: Cross-validation guidance](https://scikit-learn.org/stable/modules/cross_validation.html)

## Computer Graphics

**What it is.** Turning numbers into images and images into interactive worlds. The course with the highest wow-to-effort ratio in computer science.

**What you should be able to do afterwards.**
- Build a renderer from scratch: camera, rasterisation, shading
- Explain the graphics pipeline in detail
- Implement a rasteriser with z-buffer, clipping, and anti-aliasing
- Model scene objects with transformations

**Core topics.**
- The graphics pipeline: vertex processing, rasterisation, fragment processing
- Transformations: translation, rotation, scale, and their matrices
- Camera models, projection, view frustum
- Rasterisation: scanline, edge rules, anti-aliasing
- Shading: Phong, Blinn-Phong, and the rendering equation
- Texturing, mipmaps, anisotropic filtering
- Ray tracing: intersection, recursion, Monte Carlo methods
- Curves and surfaces: Bezier, B-splines, subdivision
- Global illumination basics
- Performance: GPU pipeline, shaders, modern rasterisation tricks

**Hands-on exercise.** Write a software ray tracer in Python first (100 lines is enough for a sphere and a plane), then port it to C++ or Rust and add reflections, soft shadows, and a BVH for acceleration. Render a scene with at least three materials and colour-correct the output.

**Resources.**
- [MIT 6.837 Computer Graphics](https://ocw.mit.edu/courses/6-837-computer-graphics-fall-2012/)
- [Ray Tracing in One Weekend](https://www.realtimerendering.com/raytracing/) — free book series, in-depth companion
- [LearnOpenGL](https://learnopengl.com/) — free, the practical modern path
- [The Graphics Codex](https://www.graphicscodex.com/)
- [Scratchapixel](https://www.scratchapixel.com/) — full tutorials
- [Peter Shirley's Ray Tracing in One Weekend series](https://www.realtimerendering.com/raytracing/)

## Computer Vision

**What it is.** Extracting meaning from images and video. The companion to graphics: where graphics go from scene to pixels, vision goes from pixels to scene.

**What you should be able to do afterwards.**
- Build a classical vision pipeline: filter, detect features, estimate geometry
- Train and evaluate a CNN classifier and explain its design choices
- Do detection and segmentation with modern architectures
- Understand what self-supervised learning changed

**Core topics.**
- Image formation: camera model, radiometry, colour spaces
- Filtering: convolution, Gaussian, edge detection
- Feature detection: corners, SIFT, and learned keypoints
- Geometry: camera calibration, epipolar geometry, stereo
- CNNs: architectures, training, batch normalisation, transfer learning
- Detection: R-CNN family, YOLO, DETR
- Segmentation: FCN, U-Net, panoptic segmentation
- Video: optical flow, recurrent models, temporal modelling
- Generative models: VAEs, GANs, diffusion
- Vision-language models, 3D vision, embodied perception

**Hands-on exercise.** Train an image classifier from scratch on a small dataset, then fine-tune a pretrained backbone and compare. Implement a classical feature-matching pipeline (SIFT + RANSAC) to estimate the homography between two images of the same scene, and plot the inliers on the second image.

**Resources.**
- [Stanford CS231n](https://cs231n.stanford.edu/2025/) — notes, slides, and assignments, free
- [CS231n (2024) schedule](https://cs231n.stanford.edu/2024/schedule.html)
- [OpenCV Tutorials](https://docs.opencv.org/4.x/d9/df8/tutorial_root.html)
- [Deep Learning for Computer Vision](https://cvg.cit.tum.de/teaching/ss2021/ml4cv) — free course
- [Multiple View Geometry (Hartley and Zisserman)](http://www.robots.ox.ac.uk/~vgg/hzbook/) — free PDF

## Game Design and Programming

**What it is.** Game mechanics, design, and the programming behind them. A course many students take for fun and later use for the interactive graphics skills.

**What you should be able to do afterwards.**
- Design and prototype a game loop with a coherent feel
- Implement 2D collision, physics, and state machines
- Explain the role of playtesting and iteration in design
- Ship a small complete game

**Core topics.**
- Game design: mechanics, dynamics, aesthetics
- Game feel, juice, and player onboarding
- 2D physics: rigid bodies, collision detection and response
- Fixed timestep, interpolation, and the game loop
- AI: pathfinding, behaviour trees, utility systems
- Procedural generation
- Level design and pacing
- Networking and multiplayer basics
- Audio and asset pipelines

**Hands-on exercise.** Build a complete small game in a few weeks: a roguelike, a puzzle game, or an arcade game. Include a tutorial, a scoring system, and a settings menu. Playtest it with five people and write down what broke.

**Resources.**
- [Game Programming Patterns](https://gameprogrammingpatterns.com/) — free online
- [The Book of Shaders](https://thebookofshaders.com/) — free, live shader editor
- [Handmade Hero](https://handmadehero.fandom.com/wiki/Handmade_Hero) — full course, free
- [GDC Vault](https://www.gdcvault.com/) — free talks from the industry
- [Unity Learn](https://learn.unity.com/) — free tutorials

## Computer Architecture

**What it is.** The next level below computer organisation: how processors are actually designed, and how you write code that respects the machine.

**What you should be able to do afterwards.**
- Explain pipelining, superscalar execution, and out-of-order execution
- Reason about instruction-level parallelism
- Understand branch prediction and how it affects performance
- Write code that is cache- and pipeline-friendly, and measure why it matters

**Core topics.**
- Instruction set design: RISC vs CISC, addressing modes
- Pipelining: hazards, forwarding, stalling, branch prediction
- Superscalar and out-of-order execution
- ILP and the limits of it
- Cache design: direct-mapped, set-associative, write policies
- Memory consistency models
- Multicore: shared memory, message passing, coherence
- Accelerators: GPUs, TPUs, and specialised architectures
- Domain-specific hardware and the cost of generality

**Hands-on exercise.** Write a small CPU emulator with a simple ISA, then implement a pipelined version and measure the speedup. Separately, benchmark a deliberately cache-hostile loop against a cache-friendly rewrite and explain the difference with hardware counters.

**Resources.**
- [MIT 6.004 Computation Structures](https://computationstructures.org/) — the Beta processor labs
- [Harris and Harris, Digital Design and Computer Architecture](https://pages.hmc.edu/harris/ddca/ddcarv.html) — companion site with free videos, exercises, and a RISC-V visualiser
- [CSAPP (Bryant and O'Hallaron) chapters](https://www.cs.cmu.edu/afs/cs/academic/class/15213-f15/www/lectures/)
- [riscv-isa.org specs](https://riscv.org/technical/specifications/)
- [chipyard and Rocket Chip](https://chipyard.readthedocs.io/) — for building a processor in the open

## Compiling Techniques

**What it is.** How source becomes machine code. Lexing, parsing, optimising, and code generation, plus the theory of parsing itself.

**What you should be able to do afterwards.**
- Write a lexer and a parser for a real language
- Explain how LL and LR parsing work and pick the right one
- Implement a simple code generator
- Explain what optimisations a compiler performs and why

**Core topics.**
- Lexical analysis: regular expressions, tokenisers, maximal munch
- Syntax: context-free grammars, parse trees
- Parsing: top-down (LL, recursive descent, predictive parsing), bottom-up (LR, SLR, LALR)
- Semantic analysis and symbol tables
- Intermediate representations: SSA, three-address code
- Optimisation: constant folding, dead code elimination, common subexpression elimination, loop transformations
- Instruction selection, register allocation, scheduling
- Just-in-time compilation and runtime optimisation
- Compilers for managed languages: bytecode, JIT, tiered compilation

**Hands-on exercise.** Write a compiler for a small imperative language. Start with a lexer and a recursive-descent parser producing an AST, then add type checking, then generate code for a toy stack machine. Measure the speedup from adding a simple constant-folding pass.

**Resources.**
- [MIT 6.035 Computer Language Engineering (Spring 2010)](https://ocw.mit.edu/courses/6-035-computer-language-engineering-spring-2010/)
- [Crafting Interpreters by Bob Nystrom](https://craftinginterpreters.com/) — free online, the best way to learn this
- [Princeton COS 320 Compiling Techniques](https://www.cs.princeton.edu/courses/archive/spr26/cos320/) — lecture notes and assignments, following the Dragon Book
- [Stanford CS143](https://web.stanford.edu/class/cs143/) — the companion course
- [LLVM Tutorial](https://llvm.org/docs/TableGen/) — understand IR by reading it

## Functional Programming

**What it is.** Programming without mutable state and side effects. The course that changes how you think about code, even if you never write Haskell professionally.

**What you should be able to do afterwards.**
- Write in a purely functional style in whatever language you use
- Use higher-order functions, closures, and pattern matching fluently
- Reason about laziness and why it matters
- Model a problem with algebraic data types

**Core topics.**
- Pure functions, referential transparency, side effects
- Higher-order functions, closures, currying, partial application
- Lambda calculus and the Church encoding
- Algebraic data types, pattern matching, recursion
- Type inference and Hindley-Milner
- Laziness, thunks, and strictness
- Monads: list, option, state, and IO
- Immutable data structures and persistent data structures
- Tail call optimisation and trampolines

**Hands-on exercise.** Write a small expression language evaluator in a purely functional style with a parser, a typed AST, and an environment-based evaluator. Then implement a list library (map, filter, fold) with laziness, and compare its performance against a strict version on a large infinite stream.

**Resources.**
- [Learn You a Haskell for Great Good](https://www.haskell.org/onlinereport/) — free online
- [Programming in Haskell, 2nd edition](https://people.cs.nott.ac.uk/pszgmh/pih.html) — author's page, with free slides, code, and videos
- [MIT 6.001 Structure and Interpretation of Computer Programs](https://ocw.mit.edu/courses/6-001-structure-and-interpretation-of-computer-programs-spring-2005/) — the SICP course
- [MIT 6.001 Structure and Interpretation of Computer Programs](https://ocw.mit.edu/courses/6-001-structure-and-interpretation-of-computer-programs-spring-2005/) — the Scheme course, with the full video lecture series
- [Haskell.org Learn](https://wiki.haskell.org/Functional_programming)
- [Elm Guide](https://guide.elm-lang.org/) — friendly on-ramp to functional thinking

## Principles of Programming Languages

**What it is.** What language designers actually decide, and why. Type systems, evaluation strategies, and abstraction mechanisms compared across languages.

**What you should be able to do afterwards.**
- Compare static and dynamic typing, and the tradeoffs of each
- Explain type inference and the limits of Hindley-Milner
- Explain how scope, closures, and evaluation order interact
- Evaluate a language design on its own terms

**Core topics.**
- Binding, scope, and lexical vs dynamic scoping
- Evaluation strategies: call-by-value, call-by-name, call-by-need
- Higher-order functions and closures
- Type systems: nominal vs structural, gradual typing, union and intersection types
- Type inference and Hindley-Milner
- Subtyping, variance, and parametric polymorphism
- Object systems: class-based vs prototype-based
- Modules, interfaces, and information hiding
- Memory management: tracing vs reference counting, ownership
- Domain-specific languages and language workbenches
- Type soundness and the progress theorem

**Hands-on exercise.** Write a small type checker for a dynamically typed language with gradual typing annotations, using the theory of row polymorphism or union types. Implement a Hindley-Milner inference algorithm for a small expression language and show it inferring annotations you did not write.

**Resources.**
- [MIT 6.821 Programming Language Pragmatics](https://ocw.mit.edu/courses/6-821-programming-languages-fall-2002/)
- [Programming Language Pragmatics (Scott)](https://www.cs.cornell.edu/courses/cs312/2007sp/lectures/lec02.html)
- [Stanford CS143](https://web.stanford.edu/class/cs143/)
- [Types and Programming Languages (Pierce)](https://www.cis.upenn.edu/~bcpierce/tapl/index.html) — the author's site, with exercises and supplementary material
- [A Type System for Ruby](https://github.com/sorbet/sorbet) — a modern case study in gradual typing

## Distributed and Parallel Computing

**What it is.** Using many cores, and many machines, effectively. The course that turns "just add more servers" into an engineering discipline.

**What you should be able to do afterwards.**
- Distinguish parallelism from concurrency and pick the right tool
- Design a parallel algorithm and reason about its complexity and communication cost
- Avoid the classic concurrency bugs
- Work with GPUs and cluster schedulers

**Core topics.**
- Amdahl's law and the limits of scaling
- Parallel patterns: map-reduce, fork-join, pipeline, work stealing
- Shared memory: OpenMP, pthreads, atomics, memory ordering
- Message passing: MPI, collective operations
- GPU programming: CUDA, the SIMT model, memory coalescing
- Distributed systems foundations: failure models, clocks, consistency
- Consensus: Paxos, Raft
- Distributed storage and replication
- MapReduce and its successors
- Fault tolerance, checkpointing, and stragglers

**Hands-on exercise.** Parallelise a CPU-bound workload across threads, then across a cluster, and measure scaling efficiency at each step. Separately, implement Raft in a simulator with an injected network partition, and demonstrate that the cluster maintains a single leader.

**Resources.**
- [MIT 6.172 Performance Engineering of Software Systems](https://ocw.mit.edu/courses/6-172-performance-engineering-of-software-systems-fall-2018/)
- [MIT 12.950 Parallel Programming for Multicore Machines](https://ocw.mit.edu/courses/12-950-parallel-programming-for-multicore-machines-using-openmp-and-mpi-january-iap-2010/)
- [The Art of Multiprocessor Programming, 2nd ed](https://mitpress.mit.edu/9780267681469/the-art-of-multiprocessor-programming/) — free PDF
- [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/)
- [OpenMP Specification](https://www.openmp.org/specifications/)
- [Glasgow Parallel Programming Courses](https://www.dcs.gla.ac.uk/research/gpg/)

## Advanced Database Systems

**What it is.** The research-level end of databases: query processing at scale, storage engines, and the systems behind modern analytics and OLTP.

**What you should be able to do afterwards.**
- Design a columnar store and explain why columnar beats row-oriented for analytics
- Explain vectorised execution and why it matters
- Build a distributed query engine or understand how one works
- Explain the consistency and availability tradeoffs in distributed databases

**Core topics.**
- Storage engines: LSM trees, B+ trees, bitcask
- Columnar storage and compression (RLE, dictionary, bitpacking)
- Vectorised query execution
- Query compilation and interpreted vs compiled pipelines
- Distributed query planning and shuffling
- OLAP: star schemas, cube, materialised views
- Data warehouse architectures
- Transactional analytics and HTAP
- Modern distributed SQL: consensus, sharding, vectorised storage
- Lakehouse formats and open table formats

**Hands-on exercise.** Implement a mini columnar store: compress a columnar dataset, and run an aggregation over it comparing row-oriented and column-oriented execution. Then read the query plan of a real analytical query and explain each operator's cost.

**Resources.**
- [CMU 15-445/645 Intro to Database Systems](https://15445.courses.cs.cmu.edu/fall2026/schedule.html)
- [CMU 15-445 Project: BusTub](https://15445.courses.cs.cmu.edu/fall2026/project1/)
- [CMU 15-445 Project 2: Hashing](https://15445.courses.cs.cmu.edu/fall2026/project2/)
- [The BusTub Educational Database Management System](https://github.com/cmu-db/bustub)
- [DuckDB architecture blog](https://www.duckdb.org/2026/11/10/ducks-in-a-column)
- [CMU 15-795 Advanced Database Systems](https://www.cs.cmu.edu/~15721-f25/)

## Electronic Commerce Technology

**What it is.** How technology enables business processes: payments, marketplaces, trust, and the software patterns behind them.

**What you should be able to do afterwards.**
- Design a marketplace and reason about its two-sided dynamics
- Implement a payment flow correctly, including failure handling
- Explain the business model and economics of a platform
- Discuss the regulatory and ethical issues in e-commerce

**Core topics.**
- E-commerce models: B2C, C2C, B2B, marketplace, subscription
- Platform economics: network effects, two-sided markets, chicken-and-egg
- Payments: card networks, digital wallets, ACH, micropayments, stablecoins
- Transaction security, fraud, chargebacks, PCI DSS
- Trust mechanisms: reviews, reputation, escrow, dispute resolution
- Order fulfilment, logistics, and inventory
- Pricing, auctions, and dynamic pricing
- Recommendation and merchandising
- Regulation, privacy, and data protection
- Platform design: dark patterns, engagement, and ethics

**Hands-on exercise.** Design and build a two-sided marketplace: sellers list items, buyers purchase, and the system handles payments, escrow, disputes, and seller payouts. Write the economics section: how does the platform make money, and what happens to both sides when you change the take rate?

**Resources.**
- [MIT 14.27 Economics and E-Commerce](https://ocw.mit.edu/courses/14-27-economics-and-e-commerce-fall-2014/) — the economics of internet businesses: pricing, differentiation, and barriers to entry
- [Electronic Commerce (Turban, King, Lee)](https://ocw.mit.edu/courses/14-27-economics-and-e-commerce-fall-2014/) — the MIT companion course, with full lecture notes and assignments on the economics of e-commerce
- [Stripe API docs and guides](https://docs.stripe.com/)
- [Platform Revolution](https://platformrevolution.com/) — the platform economics framing
- [Matchmakers: The Economics of Multisided Platforms](https://www.harvard.com/chan/economics_of_multisided_platforms/January2014.pdf)

## Modern Technologies on the Web

**What it is.** How the modern web actually works: browsers, HTTP, rendering, and the client-side application stack.

**What you should be able to do afterwards.**
- Explain the request lifecycle from DNS to render
- Build a responsive, accessible single-page application
- Apply performance budgets and measure with real tools
- Understand progressive enhancement and the tradeoffs of SPAs

**Core topics.**
- HTTP/1.1, HTTP/2, HTTP/3 and QUIC
- Browser internals: parsing, the DOM, CSSOM, the render tree
- Critical rendering path, reflow and repaint
- JavaScript engines and the event loop
- Rendering: HTML parsing, style resolution, layout, paint, compositing
- CSS layout: flexbox, grid, responsive design
- Web performance: Core Web Vitals, lazy loading, code splitting
- Accessibility: ARIA, semantic HTML, keyboard navigation
- Progressive enhancement and service workers
- Web security: same-origin policy, CSP, XSS defence

**Hands-on exercise.** Build a single-page application that renders a large, interactive data view and stays under a performance budget. Then use Chrome DevTools to record a trace, find the layout thrashing in your code, and fix it. Document the before and after metrics.

**Resources.**
- [MIT 6.171 Software Engineering for Web Applications](https://ocw.mit.edu/courses/6-171-software-engineering-for-web-applications-fall-2003/) — concurrency, caching, and the failure modes specific to internet applications
- [web.dev](https://web.dev/) — Chrome team's guidance, excellent
- [MDN Web Docs](https://developer.mozilla.org/en-US/) — the reference
- [HTML Crash Course](https://www.roadmap.sh/frontend)
- [High Performance Browser Networking](https://hpbn.co/) — free online
- [Chrome DevTools docs](https://developer.chrome.com/docs/devtools/)

## Interactive Mobile Application Design

**What it is.** Building apps for phones: platform conventions, UI, sensors, location, and the network reality of mobile.

**What you should be able to do afterwards.**
- Build a native-feeling app with a sensible architecture
- Handle offline, sync, and conflict
- Use sensors and location responsibly
- Pass the platform's review and performance expectations

**Core topics.**
- Platform models: Android, iOS, and cross-platform
- App lifecycle and state restoration
- UI frameworks and the layout system
- Lists, scrolling, and view recycling
- Networking, caching, and offline-first design
- Sensors: accelerometer, gyroscope, GPS
- Location and maps
- Permissions and privacy
- Push notifications
- Performance and battery
- Publishing and release

**Hands-on exercise.** Build an offline-first mobile app: a habit tracker or a note app with local storage, background sync, and conflict resolution. Test it with the network disabled and mid-sync.

**Resources.**
- [Android Developers](https://developer.android.com/) — official guides
- [Apple Developer Documentation](https://developer.apple.com/documentation/) — official guides
- [Android Architecture Blueprints](https://github.com/android/architecture-samples) — real-world patterns
- [Flutter Learning](https://docs.flutter.dev/get-started)
- [React Native Docs](https://reactnative.dev/docs/getting-started)

## Legal Aspects of Computing

**What it is.** The legal environment software operates in. Not a law course: a course about which constraints actually affect engineering decisions.

**What you should be able to do afterwards.**
- Reason about copyright, licensing, and what you can legally reuse
- Understand privacy regulation and data handling obligations
- Know what contracts and terms of service oblige you to do
- Recognise when to involve a lawyer

**Core topics.**
- Copyright in software: what is and is not protectable
- Open source licensing: MIT, Apache, GPL, and their obligations
- Patents and the software patent landscape
- Data protection law: GDPR, PDPO, and principles
- Data minimisation, consent, and the right to erasure
- Cybersecurity law and breach notification duties
- AI-specific regulation: the EU AI Act, and emerging rules
- Contract: terms of service, SLAs, liability
- IP, trademarks, and naming
- Ethics, professional codes, and where the line is
- Practical risk: what to do when a legal question arises at work

**Hands-on exercise.** Take three open source projects you use and read their licences. Write a short internal memo on what your organisation can and cannot do with each. Then design a data collection flow for a mobile app and identify the legal obligations it triggers.

**Resources.**
- [Choose a License](https://choosealicense.com/) — practical starting point
- [GitHub's licensing guide](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository)
- [Creative Commons licences](https://creativecommons.org/share-your-work/cclicenses/)
- [ICO guidance on data protection](https://ico.org.uk/) — practical GDPR guidance
- [The Official Stanford Copyright and Fair Use Centre](https://fairuse.stanford.edu/)
- [Electronic Frontier Foundation](https://www.eff.org/issues/coders)

## Cybersecurity

**What it is.** Attacking and defending computer systems. The course where you learn that every line of code is a potential vulnerability.

**What you should be able to do afterwards.**
- Explain the common vulnerability classes and how to prevent each
- Write secure code and review for security issues
- Perform a basic penetration test within scope
- Respond to an incident

**Core topics.**
- Security models: confidentiality, integrity, availability, the CIA triad
- Vulnerability classes: buffer overflows, injection, XSS, CSRF, SSRF, deserialisation, path traversal
- Memory safety and the case for safe languages
- Authentication and authorisation: passwords, MFA, OAuth, session management
- Cryptographic primitives in use: symmetric, asymmetric, hashing, HMAC, AEAD
- TLS and the PKI
- Network attacks: sniffing, spoofing, MITM, DDoS
- Binary exploitation basics: stack, heap, ROP
- Fuzzing and static analysis
- Secure development lifecycle and code review
- Incident response and forensics

**Hands-on exercise.** In a deliberately vulnerable application, find and exploit at least five vulnerabilities of different classes, then fix each one in code and explain the fix. Build a fuzzing harness for one parser and report the crashes it finds.

**Resources.**
- [MIT 6.858 Computer Systems Security](https://pdos.csail.mit.edu/6.858/2023/)
- [MIT 6.858 OCW lecture notes](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Google's Fuzzing Blog](https://googleprojectzero.blogspot.com/) — the best fuzzing writing
- [Computer Networks and Internets (Comer)](https://www.mcmaster.ca/~comer/TCPIP/)

## Cryptography

**What it is.** The mathematics of keeping information secret. The course that separates "I encrypted it" from "I encrypted it correctly".

**What you should be able to do afterwards.**
- Explain the security guarantees of each primitive and what they do not guarantee
- Design a protocol using primitives correctly
- Recognise the classic implementation mistakes that break real systems
- Explain the difference between theoretical and practical security

**Core topics.**
- Perfect secrecy and the one-time pad
- Classical ciphers: substitution, transposition, Feistel networks
- Information theory: entropy, key space
- Symmetric encryption: block ciphers, modes of operation (ECB, CBC, CTR, GCM)
- Stream ciphers and the PRF/PRP distinction
- Hash functions: Merkle-Damgard, SHA family
- Message authentication codes: HMAC
- Public-key cryptography: RSA, ElGamal, elliptic curves
- Key exchange: Diffie-Hellman, and the role of certificates
- Digital signatures
- Zero-knowledge proofs
- Cryptographic protocols: commit-reveal, coin flips, and secret sharing
- Post-quantum cryptography
- Common implementation failures: padding oracles, weak randomness, nonce reuse

**Hands-on exercise.** Implement, in Python, the AES block cipher and the GCM mode, then break a deliberately broken variant (e.g. ECB mode or a reused nonce) and demonstrate the failure. Then implement a toy zero-knowledge proof of knowledge of a discrete log and verify it end to end.

**Resources.**
- [Dan Boneh's Cryptography Course (Stanford/ Coursera)](https://crypto.stanford.edu/~dabo/courses/OnlineCrypto/) — the best online cryptography course
- [Cryptography I and II (Boneh, Coursera)](https://www.coursera.org/learn/cryptography) — with Dan Boneh
- [A Graduate Course in Applied Cryptography (Boneh, Shoup)](https://crypto.stanford.edu/~dabo/cryptobook/) — free PDF
- [Cornell CS 4830 Cryptography lecture notes](http://www.cs.cornell.edu/courses/cs4830/2010fa/lecnotes.pdf) — Ristenpart's course notes on the engineering side: what breaks in practice, and why textbook constructions fail when implemented
- [Serious Crypto](https://seriouscrypto.com/) — practical API misuse
- [Cryptohack](https://cryptohack.org/) — challenges

## Quantum Information and Computation

**What it is.** The physics and algorithms of quantum computing. The course that shows you how a fundamentally different model of computation changes what is hard.

**What you should be able to do afterwards.**
- Explain superposition, entanglement, and measurement
- Write quantum circuits and use a simulator
- Explain how Shor's algorithm threatens RSA and how Grover's algorithm affects search
- Understand where quantum advantage is real, and where it is hype

**Core topics.**
- Quantum states, superposition, amplitude and phase
- Quantum gates and circuits
- Entanglement, Bell states, and measurement
- The Bloch sphere and single-qubit operations
- Quantum algorithms: Deutsch-Jozsa, Grover, Simon, Shor, quantum Fourier transform
- Quantum error correction: no-cloning, stabiliser codes, surface codes
- Quantum supremacy experiments and what they proved
- Quantum simulation and chemistry
- Quantum communication: teleportation, QKD
- Post-quantum cryptography and migration

**Hands-on exercise.** Implement a quantum circuit simulator supporting at least 10 qubits, then implement Grover's search and Shor's algorithm on it, and verify the results against classical brute force on small inputs. Then estimate the qubit count a real RSA-2048 attack would need.

**Resources.**
- [MIT 18.435J Quantum Computation](https://ocw.mit.edu/courses/18-435j-quantum-computation-fall-2003/) — the standard graduate treatment
- [MIT 6.3700 Quantum Information Science](https://ocw.mit.edu/courses/8-370x-quantum-information-science-i-spring-2018/) — the newer course, in its first offering
- [Nielsen and Chuang, Quantum Computation and Quantum Information](http://www.mcmaster.ca/~nielsen/quantum/) — the standard reference
- [Qiskit textbook](https://qiskit.qotlabs.org/learning/) — free, practical
- [Quantum Country](https://quantum.country/) — the best explanations
- [IBM Quantum Platform](https://quantum.cloud.ibm.com/) — free access to real hardware

## Bioinformatics

**What it is.** Computational methods for biological data. The classic interdisciplinary course where computer science meets a domain with genuinely hard data.

**What you should be able to do afterwards.**
- Handle sequence, alignment, and structure data
- Apply standard algorithms to biological problems
- Build a reproducible analysis pipeline
- Recognise the statistical pitfalls in biological data

**Core topics.**
- Biological background: molecular biology essentials, genomics vocabulary
- Sequence analysis: alignment (Needleman-Wunsch, Smith-Waterman), BLAST
- Hidden Markov models for gene finding and protein families
- Phylogenetics and evolutionary models
- Protein structure prediction: contact maps, homology modelling
- Next-generation sequencing and read alignment
- Single-cell data analysis
- Variants and functional genomics
- Protein language models
- Reproducible and scalable bioinformatics pipelines

**Hands-on exercise.** Take a public gene expression dataset, run a full analysis: quality control, normalisation, differential expression, and pathway enrichment. Write the pipeline as a reproducible container.

**Resources.**
- [MIT 7.90J Computational Functional Genomics](https://ocw.mit.edu/courses/7-90j-computational-functional-genomics-spring-2005/)
- [Stanford CS262 Advanced Topics in Computational Biology](https://web.stanford.edu/class/cs262/)
- [Biopython Tutorial](https://biopython.org/docs/latest/Tutorial/)
- [Rosalind](https://rosalind.info/) — problems, excellent for interview prep
- [The Human Genome Project](https://www.genome.gov/)
- [Bioconductor](https://bioconductor.org/) — the R ecosystem for this field

## Robotics

**What it is.** Perception, planning, and control for physical machines. The course where every assumption about the real world gets tested.

**What you should be able to do afterwards.**
- Model a robot's state and uncertainty
- Implement localisation and mapping
- Write a controller and tune it
- Simulate and test safely before touching hardware

**Core topics.**
- Robot kinematics: forward and inverse kinematics, the configuration space
- Locomotion: wheeled and legged
- Perception: lidar, cameras, state estimation
- Probability, Bayes filters, particle filters, and the EKF
- SLAM
- Planning: A*, RRT, sampling-based methods, motion planning
- Control: PID, feedback linearisation, MPC
- Reinforcement learning for robotics
- Simulation: physics engines, sim-to-real transfer
- Hardware: actuators, sensors, and embedded control

**Hands-on exercise.** In a physics simulator, build a 2D robot that reaches a goal while avoiding obstacles: implement a global A* planner, a local controller, and add sensor noise. Then reproduce a known failure mode and diagnose it from the logs.

**Resources.**
- [MIT 6.941 Robotics: Science and Systems](https://ocw.mit.edu/courses/6-4210-robotic-manipulation-fall-2022/)
- [MIT 6.4210 Robotic Manipulation](https://ocw.mit.edu/courses/6-4210-robotic-manipulation-fall-2022/) — perception, planning, and control for manipulation, with simulation-based projects
- [Modern Robotics (Lynch and Park)](https://modernrobotics.northwestern.edu/) — free book and videos
- [Probabilistic Robotics (Thrun, Burgard, Fox)](http://robots.stanford.edu/probabilistic-robotics/) — the standard reference
- [Gazebo](https://gazebosim.org/) — free simulator
- [Understanding RL](https://spinningup.openai.com/en/latest/index.html) — free course with RL fundamentals

## Scientific Computing

**What it is.** Numerical methods, high-performance computing, and reproducible science. The course for anyone who will run simulations or analyse numerical data.

**What you should be able to do afterwards.**
- Choose the right numerical method for a problem and know its error bounds
- Write stable, efficient numerical code
- Use HPC resources properly
- Make results reproducible

**Core topics.**
- Floating point: representation, error, stability
- Numerical linear algebra: conditioning, direct vs iterative solvers
- Root finding and optimisation: Newton, gradient descent, line search
- Numerical integration: quadrature, adaptive methods
- Ordinary and partial differential equations: finite difference, finite element
- Monte Carlo methods and importance sampling
- High-performance computing: MPI, OpenMP, GPU acceleration
- Floating-point optimisation and vectorisation
- Reproducible workflows: containers, environments, versioning
- Verification and validation

**Hands-on exercise.** Implement a solver for a 2D heat equation with finite differences, then verify convergence order empirically against the analytical solution. Then optimise it with vectorisation and report the speedup and where it came from.

**Resources.**
- [MIT 18.335J Introduction to Numerical Methods](https://ocw.mit.edu/courses/18-335j-introduction-to-numerical-methods-spring-2019/)
- [Scientific Computing (Heath)](https://heath.cs.illinois.edu/scicomp/notes/) — free lecture slides for every chapter
- [Computational Physics](https://github.com/CompPhysics/ComputationalPhysics) — free book
- [Julia: Numerical Computing](https://docs.julialang.org/en/v1/manual/parallel-computing/)
- [Reproducible Research](https://www.scipy.org/)
- [Netlib Repository](https://www.netlib.org/)

## Engineering Quality Software

**What it is.** The practical engineering course: reading code, debugging efficiently, testing in practice, and keeping software alive. Earlier versions of the curriculum split this across two courses, on implementation and testing, and on quality and project management; they are now one course with both strands.

**A note on naming.** The course was previously listed under separate titles for implementation, testing and maintenance, and for software quality and project management. If you are reading an older study plan or a programme handbook from an earlier year, those are the same material, and the older course codes still appear in student records.

**What you should be able to do afterwards.**
- Debug systematically rather than randomly
- Write tests that catch real bugs and let you refactor safely
- Estimate and schedule work
- Review code well, and receive review well

**Core topics.**
- Debugging methodology: reproducing, bisecting, hypothesis testing
- Reading unfamiliar code: navigation, call graph tools, legacy patterns
- Test pyramid and test doubles
- Property-based and fuzz testing
- Integration and end-to-end testing
- Test coverage: what it does and does not tell you
- Continuous integration pipelines
- Release management, versioning, and rollbacks
- Maintenance of long-lived systems
- Technical debt management
- Working with legacy code safely

**Hands-on exercise.** Take an unfamiliar open source project, set up a working test environment, and add a test suite that covers the core paths. Then introduce a bug, watch your tests catch it, and fix it.

**Resources.**
- [MIT 6.005 Elements of Software Construction](https://ocw.mit.edu/courses/6-005-elements-of-software-construction-fall-2008/)
- [The Missing Semester](https://missing.csail.mit.edu/) — free, covers tooling every engineer needs
- [Google's Software Engineering Practices](https://google.github.io/eng-practices/)
- [The Pragmatic Programmer](https://pragprog.com/titles/tpp20/the-pragmatic-programmer-20th-anniversary-edition/)
- [Software Testing Best Practices](https://www.oreilly.com/library/view/software-testing-best/9780133578829/)
- [Understandable Code](https://www.martinfowler.com/articles/microservices.html)

## Software Quality and Project Management

**What it is.** The organisational course: how software projects actually succeed and fail, and what your role in them means. This is the second strand of the engineering quality software course, listed separately here because it is worth planning for on its own.

**What you should be able to do afterwards.**
- Plan a project with realistic estimates and a risk register
- Choose a process that fits the project rather than dogma
- Run a retrospective and turn it into concrete changes
- Communicate status honestly to stakeholders

**Core topics.**
- Project lifecycle models: waterfall, iterative, agile, and when each fits
- Estimation: story points, planning poker, velocity, and their limits
- Risk management and contingency planning
- Quality attributes and how to trade them
- Code review as a quality tool
- Release management and deployment strategies
- Team communication and handoffs
- Documentation as an engineering artefact
- Metrics: velocity, defect rates, cycle time, and their misuse
- Technical debt as a managed liability
- Stakeholder management and expectation setting
- Post-mortems and blameless retrospectives

**Hands-on exercise.** Plan a six-month software project: break it into epics and stories, estimate, build a dependency graph, identify the top five risks with mitigations, and define the release plan. Then run the plan against reality for one sprint and write a retrospective with three concrete process changes.

**Resources.**
- [Google's Software Engineering Practices](https://google.github.io/eng-practices/) — free and complete
- [Software Engineering at Google](https://abseil.io/resources/swe-book) — free online
- [Agile Manifesto](https://agilemanifesto.org/) — read the principles
- [Scrum Guide](https://scrumguides.org/scrum-guide.html)
- [Accelerate](https://itrevolution.com/product/accelerate/) — the research behind the DORA metrics
- [Peopleware](https://www.oreilly.com/library/view/peopleware-2nd/9780321837527/)

---

**Continue reading.** [Engineering Foundations](../engineering-foundations/) · [Core Courses](../core-courses/) · [Capstone and Internship](../capstone/)
