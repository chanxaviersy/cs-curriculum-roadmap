# Engineering Foundations

The maths and programming courses that the rest of the degree assumes. In most programmes these are split between an engineering faculty and a science faculty, but the content is stable everywhere.

**How this maps onto a concrete programme.** These pages are organised by topic rather than by any one university's course codes, because the same material is usually taught under different names in different places. At HKU, for instance, the foundation year is a mix of computer science and mathematics courses: computing and data science in everyday life, computer programming, and programming technologies, alongside university mathematics, fundamental concepts of mathematics, and multivariable calculus and linear algebra. Mechanics and electronics belong to the wider engineering requirement rather than to computer science itself, but the rest of an engineering degree assumes them, so they are here too.

The organising question for each page is not "what does course 2117 cover" but "what do I need to be able to do before the core courses start".

## Programming I

**What it is.** Your first contact with writing programs that someone else will have to read. The emphasis is on syntax, control flow, functions, and the habit of decomposing a problem into smaller pieces.

**What you should be able to do afterwards.**
- Write a program from a specification without copying a template
- Trace through your own code and predict what it prints
- Read unfamiliar code and explain what it does
- Recognise when a function is doing too much

**Core topics.**
- Values, types, and expressions
- Control flow: conditionals, loops, and their interaction
- Functions: parameters, return values, scope, and side effects
- Data structures you build yourself: lists, dictionaries, sets
- Reading and writing files, handling errors
- Testing: what to test, and why

**Hands-on exercise.** Rebuild a command-line tool from scratch: a text-based task tracker that reads from and writes to a file, supports add / list / complete / delete, and validates its input. Keep it under 300 lines. Write the tests before you write the code.

**Resources.**
- [MIT 6.0001 Introduction to Computer Science and Programming in Python](https://ocw.mit.edu/courses/6-0001-introduction-to-computer-science-and-programming-in-python-fall-2016/)
- [Python for Everybody](https://py4e.com/book/) — free, gentle, and complete
- [The Python Tutorial](https://docs.python.org/3/tutorial/) — the reference when the above is not enough

## Programming II

**What it is.** Object-oriented programming and larger program structure. Where Programming I taught you to write correct code, this teaches you to organise code that other people maintain.

**What you should be able to do afterwards.**
- Model a domain as classes with clear responsibilities
- Use inheritance and interfaces without over-engineering
- Write code that is testable in isolation
- Choose between composition and inheritance for a given problem

**Core topics.**
- Classes, objects, encapsulation, and visibility
- Inheritance, polymorphism, abstract classes, interfaces
- Collections and generic containers
- Exceptions and error propagation
- Iterators and generators
- File formats: CSV, JSON, and how to parse them properly
- Basic testing strategies and test doubles

**Hands-on exercise.** Take your Programming I task tracker and refactor it into classes: a `Task` value object, a `TaskStore` abstraction with two implementations (in-memory and file-backed), and a `CLI` front end. Add a third store implementation that persists to SQLite. Write a shared test suite that all three pass.

**Resources.**
- [MIT 6.0002 Introduction to Computational Thinking and Data Science](https://ocw.mit.edu/courses/6-0002-introduction-to-computational-thinking-and-data-science-fall-2016/)
- [Effective Java, 2nd edition](https://www.oreilly.com/library/view/effective-java-2nd/9780134685991/) — the ideas transfer to any OO language; read the chapters on types, classes, and exceptions
- [Java Language Specification (JLS)](https://docs.oracle.com/javase/specs/jls/se21/html/) — the authoritative answer when behaviour is unclear

## Calculus and Ordinary Differential Equations

**What it is.** The continuous mathematics behind graphics, physics simulation, optimisation, and signal processing. Most CS students underestimate this course and then struggle in computer graphics and machine learning.

**What you should be able to do afterwards.**
- Take a derivative and an integral, and know what they mean geometrically
- Read and produce a graph of a function
- Solve a first-order differential equation
- Explain what a partial derivative is and why gradients show up everywhere in optimisation

**Core topics.**
- Limits, continuity, derivatives
- The chain rule and implicit differentiation
- Integration: substitution, parts, partial fractions
- Sequences and series, convergence tests
- Ordinary differential equations: separation of variables, first-order linear
- Multivariable preview: partial derivatives, the gradient

**Hands-on exercise.** Numerically differentiate and integrate a function by hand in code (finite differences, trapezoid and Simpson's rule), then compare against the analytic answer on a few functions. Then plot trajectories of a damped oscillator solved by Euler and by RK4, and observe how the step size affects stability.

**Resources.**
- [MIT 18.01SC Single Variable Calculus](https://ocw.mit.edu/courses/18-01sc-single-variable-calculus-fall-2010/)
- [3Blue1Brown Essence of Calculus](https://www.3blue1brown.com/topics/calculus) — the best intuition-building series available
- [MIT 18.03SC Differential Equations](https://ocw.mit.edu/courses/18-03sc-differential-equations-fall-2011/)

## Linear Algebra, Probability and Statistics

**What it is.** Three areas in one course. Linear algebra is the language of machine learning and graphics; probability is the language of uncertainty and reasoning under noise; statistics is how you draw conclusions from data.

**What you should be able to do afterwards.**
- Multiply, invert, and decompose matrices, and explain what the decompositions are for
- Understand vector spaces, basis, rank, and projections
- Work with probability distributions and Bayes' rule
- Estimate uncertainty and run a basic significance test
- Explain why gradient descent works, in terms of a convex surface

**Core topics.**
- Vectors, matrices, matrix operations, inverses
- Systems of linear equations, Gaussian elimination
- Vector spaces, subspaces, linear independence, basis and dimension
- Orthogonality, projections, Gram-Schmidt, least squares
- Eigenvalues and eigenvectors, and the intuition behind PCA
- Probability spaces, conditional probability, Bayes' theorem
- Random variables, common distributions, expectation and variance
- Independence, covariance, and correlation
- Sampling, estimation, confidence intervals, hypothesis testing

**Hands-on exercise.** Implement matrix operations and an eigendecomposition from scratch with NumPy. Then use PCA to project a 2D dataset onto 1 dimension and visualise it. Separately, build a small Monte Carlo simulator for a simple stochastic process and use it to verify a probability by repeated sampling.

**Resources.**
- [MIT 18.06SC Linear Algebra](https://ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011/)
- [3Blue1Brown Essence of Linear Algebra](https://www.3blue1brown.com/topics/linear-algebra)
- [MIT 18.05 Introduction to Probability and Statistics](https://ocw.mit.edu/courses/18-05-introduction-to-probability-and-statistics-spring-2022/)
- [Seeing Theory](https://seeing-theory.brown.edu/) — interactive probability intuition
- [StatQuest](https://statquest.org/) — for when the statistics notation feels arbitrary

## Fundamental Mechanics

**What it is.** Classical physics. For CS students the value is the modelling habit and the exposure to continuous simulation, not the formulas.

**What you should be able to do afterwards.**
- Translate a physical description into a mathematical model
- Understand energy conservation and simple numerical integration
- Simulate a system and reason about its behaviour

**Core topics.**
- Motion in one and two dimensions
- Newton's laws, forces, free-body diagrams
- Work, energy, and power
- Momentum and collisions
- Rotational motion, angular momentum
- Oscillations and simple harmonic motion
- Gravitation and orbits

**Hands-on exercise.** Write a 2D rigid-body physics simulator with gravity, restitution, and collision detection against static geometry. Use it to build a pinball table layout and reason about whether the ball can reach the flipper.

**Resources.**
- [MIT 8.01SC Physics I: Classical Mechanics](https://ocw.mit.edu/courses/8-01sc-classical-mechanics-fall-2016/)
- [MIT 8.02 Physics II: Electricity and Magnetism](https://ocw.mit.edu/courses/8-02-physics-ii-electricity-and-magnetism-spring-2019/)
- [Computational Physics](https://github.com/CompPhysics/ComputationalPhysics) — free book, directly useful

## Electricity and Electronics

**What it is.** How bits become voltage and back. This is the course that makes computer organisation and embedded systems make sense.

**What you should be able to do afterwards.**
- Apply Kirchhoff's laws to a circuit
- Explain voltage, current, resistance, and power in a physical circuit
- Understand what a transistor does and how a gate is built from transistors
- Read a datasheet

**Core topics.**
- Charge, voltage, current, resistance
- Ohm's law, Kirchhoff's voltage and current laws
- Series and parallel combinations, voltage dividers
- Capacitors, inductors, and transient response
- Diodes, LEDs, rectifiers
- Transistors as switches, MOSFET characteristics
- Logic gates from transistors
- Basic sensor and actuator interfacing

**Hands-on exercise.** Simulate a digital adder circuit gate by gate in a logic simulator, then trace the ripple-carry timing to see why naive addition is slow and why carry-lookahead is faster.

**Resources.**
- [MIT 6.002 Circuits and Electronics](https://ocw.mit.edu/courses/6-002-circuits-and-electronics-spring-2007/)
- [All About Circuits](https://www.allaboutcircuits.com/textbook/) — free companion textbook
- [Falstad Circuit Simulator](https://www.falstad.com/circuit/) — instant interactive sandbox

---

**Continue reading.** [Core Courses](../core-courses/) · [Electives](../electives/) · [Capstone and Internship](../capstone/)
