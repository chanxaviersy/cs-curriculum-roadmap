# Books

The books worth owning. Each entry says what the book is genuinely good at, and where it falls short. Nothing here is required reading for every course; pick per subject.

## Foundations

**Structure and Interpretation of Computer Programs (Abelson, Sussman)**
The book that makes you a better programmer by teaching you to reason about programs rather than write them. Free online. The second edition (with the Java and Python translations) is the one to use if you want modern examples.
- Good at: the idea that programs are data, the evaluator as an object, and the discipline of small composable abstractions
- Weak at: dated Scheme examples; some chapters read as exercises in philosophy
- Free at [MIT Press open access](https://mitpress.mit.edu/sites/default/files/sicp/index.html)

**The Algorithm Design Manual (Skiena)**
More approachable than CLRS and more practical. Good reference for interviews and for "what algorithm do I use here" moments.
- Good at: practical heuristics, the design process, worked examples
- Weak at: less rigorous proofs than CLRS
- [2nd edition PDF](https://www.algorist.com/)

**Introduction to Algorithms (CLRS)**
The reference. Not a book to read cover to cover, but the one you open when you need the exact statement of a theorem or the correct way to implement a data structure.
- Good at: completeness, rigour, the standard terminology
- Weak at: dense, and the prose is not friendly

**Concrete Mathematics (Graham, Knuth, Patashnik)**
Discrete mathematics for people who will use it. The bridge between "mathematics for computer science" and "I need to count something".
- Good at: the recurrence section alone justifies the book
- Weak at: the tone takes a while to settle
- Free PDF available from Keith Devin

## Systems

**Computer Systems: A Programmer's Perspective (Bryant, O'Hallaron)**
The best systems textbook. You learn the machine, the compiler, and the toolchain together, which is exactly how they interact.
- Good at: the lab assignments, the "write your own shell and cache simulator" approach, the C code reading skill
- Weak at: dense
- [Author's site with code and labs](https://www.cs.cmu.edu/afs/cs/academic/class/15213-f15/www/)

**Operating Systems: Three Easy Pieces (Arpaci-Dusseau)**
Free, modern, and clear. The standard first systems text.
- Good at: the virtual memory abstraction, concurrency, and the persistence chapter
- Weak at: light on kernels and drivers
- Free at [pages.cs.wisc.edu](https://pages.cs.wisc.edu/~remzi/OSTEP/)

**The Art of Multiprocessor Programming (Herlihy, Shavit)**
The concurrency book. Necessary for the parallel computing course.
- Good at: memory models, lock-free programming, and transactional memory
- Weak at: dated examples in some chapters
- Free PDF

**Designing Data-Intensive Applications (Kleppmann)**
The book that connects storage, distribution, and consistency into one picture. Required reading for anyone working on backend systems.
- Good at: the chapters on replication, partitioning, transactions, and stream processing
- Weak at: the early chapters on storage assume some background
- [Book site with free chapters](https://dataintensive.net/)

**Site Reliability Engineering (Google)**
Free. How large systems actually fail and how teams respond.
- Good at: the SLO discussion, error budgets, and the incident response chapters
- Free at [sre.google/books](https://sre.google/books/)

**The Missing Semester (Hershkovits)**
Free. Shell, editors, version control, debugging, and tooling. The course your degree probably skipped.
- Free at [missing.csail.mit.edu](https://missing.csail.mit.edu/)

**Computer Networks: A Top-Down Approach (Kurose, Ross)**
The networking textbook. Clear enough to read cover to cover.
- Good at: building up from applications downward, with the socket programming project
- Weak at: less on modern QUIC and HTTP/3 than you would hope
- [Free online version](https://gaia.cs.umass.edu/kurose_ross/index.php)

**Computer Networks and Internets (Comer)**
The deeper, more protocol-centric alternative.
- Good at: the actual protocol mechanics and socket-level detail
- Weak at: less approachable

## Databases

**Database System Concepts (Silberschatz, Korth, Sudarshan)**
The standard text. Clear, thorough, and it includes real SQL practice.
- Good at: the textbook structure that most courses follow
- Weak at: less on modern distributed and analytical systems
- [Free slides](https://15445.courses.cs.cmu.edu/)

**Designing Data-Intensive Applications** covers the modern side better.

**The Art of PostgreSQL (Dmitry Dolgov)**
Free. A practical, opinionated guide to using Postgres well, including indexing and query planning.
- Free at [postgrespro.com/education](https://www.postgrespro.com/education/)

## Machine Learning and AI

**Pattern Recognition and Machine Learning (Bishop)**
The best mathematical introduction. Every equation earns its place.
- Good at: the Bayesian framing and the clear treatment of linear models and Gaussian processes
- Weak at: limited coverage of modern deep learning
- [Free PDF](https://www.microsoft.com/en-us/research/wp-content/uploads/2006/01/Bishop-Pattern-Recognition-and-Machine-Learning-2006.pdf)

**An Introduction to Statistical Learning (James, Witten, Hastie, Tibshirani)**
More accessible, with Python labs. The right first book.
- Good at: the labs and the intuition behind regularisation
- Weak at: shallower mathematics than Bishop
- [Free PDF](https://www.statlearning.com/)

**The Elements of Statistical Learning (Hastie, Tibshirani, Friedman)**
The deeper one, and the reference for anything statistical.
- Good at: the treatment of ensembles, kernels, and inference
- Weak at: dense
- [Free PDF](https://hastie.su.domains/ElemStatLearn/download.html)

**Deep Learning (Goodfellow, Bengio, Courville)**
The canonical deep learning text. Free online.
- Good at: the mathematical treatment of optimisation, regularisation, and generative models
- Weak at: dated in its transformer coverage, since it predates the LLM era
- [Free online](https://www.deeplearningbook.org/)

**Dive into Deep Learning (Li, Zhao, Zhang)**
Free, interactive, with runnable code in PyTorch and MXNet. Better for hands-on learning than Goodfellow.
- Good at: the live notebooks and the progression from fundamentals to modern architectures
- [d2l.ai](https://d2l.ai/)

**Hands-On Large Language Models (Alammar, Grootendorst)**
Free and practical. Builds LLM applications rather than teaching theory.
- Good at: the applied, task-oriented approach with working code
- Weak at: little theory
- [handsOnLLM](https://github.com/HandsOnLLM/Hands-On-Large-Language-Models)

**The Alignment Problem (Brian Christian)**
Required reading if you work on AI safety. Not technical, and it will change how you think about the field.
- [thealignmentproblem.com](https://www.thealignmentproblem.com/)

## Security

**Computer Security: Principles and Practice (Stallings, Brown)
**The standard reference. Systematic coverage of the whole field.
- Good at: the breadth and the cryptography chapters
- Weak at: dry

**Serious Cryptography (Jean-Philippe Aumasson)**
Free. The best practical cryptography book, and unusually honest about what implementations get wrong.
- Good at: real-world API misuse, the reasons behind design choices, and the NaCl approach
- Free at [seriouscrypto.com](https://seriouscrypto.com/)

**The Web Application Hacker's Handbook (DOWS, White, Muthukumaran)**
The best book for understanding web vulnerabilities technically rather than by checklist.
- Good at: the attack methodology and the root causes
- Weak at: some tools are dated
- [free 2007 edition](https://dl.packetstormsecurity.net/files/download/68/Book_WebAppHacking.pdf)

**The Tangled Web (Michał Zalewski)**
How browser security actually works, and how the boundaries keep failing.
- Good at: the sandboxing model and the history of the mess
- [Free PDF](https://archive.org/details/thetangledwebaguidetosecuringmodernwebapplications)

## Graphics and Vision

**Real-Time Rendering (Akenine-Möller, Hearn, Baker)
**The graphics reference.
- Good at: the pipeline, shading models, and the maths
- Weak at: limited modern GPU programming
- [Free online](https://www.realtimerendering.com/)

**Ray Tracing in One Weekend (Peter Shirley)
**Free book series. The clearest introduction to a real renderer.
- Good at: building it incrementally and understanding every piece
- [realtimerendering.com](https://www.realtimerendering.com/raytracing/)

**Computer Vision: Algorithms and Applications (Szeliski)
**Free PDF. The definitive computer vision textbook.
- Good at: breadth, the geometric methods, and the extensive references
- Weak at: limited modern deep learning coverage in later editions
- [Free PDF](http://szeliski.org/Book/)

**Multiple View Geometry (Hartley, Zisserman)
**Free PDF. The book for if you want to understand what a camera is mathematically.
- Good at: the geometry and the derivations
- Weak at: dense; a graduate-level treatment
- [Free PDF](http://www.robots.ox.ac.uk/~vgg/hzbook/)

## Software Engineering

**Clean Code (Robert C. Martin)
**Controversial for good reason. Some advice is wrong, but the habit of naming and structuring deliberately is worth having.
- Good at: making you notice smells
- Weak at: overstates the case against comments and against defensive programming
- [Publisher page](https://www.oreilly.com/library/view/clean-code-a/9780136083238/)

**Refactoring, 2nd edition (Fowler, Evans)
**The catalogue of safe transformations.
- Good at: the refactoring recipes and the discipline of small steps
- [refactoring.com](https://martinfowler.com/books/refactoring.html)

**The Pragmatic Programmer (Hunt, Thomas)
**The book about being a working developer. Practical and unfussy.
- Good at: the pragmatism framing and the career advice
- [pragprog.com](https://pragprog.com/titles/tpp20/the-pragmatic-programmer-20th-anniversary-edition/)

**Software Engineering at Google (Winters, Manshneck, Wright)
**Free online. How a large organisation actually does it.
- Good at: the code review and testing chapters
- Free at [abseil.io](https://abseil.io/resources/swe-book)

**Accelerate (Forsgren, Humble, Kim)
**The research behind DORA metrics. Changes how you think about delivery.
- [itrevolution.com](https://itrevolution.com/product/accelerate/)

## Finance and Quant

**Algorithmic Trading and DMA (Barry Johnson)
**The most complete practical reference for how trading systems work.
- Good at: execution algorithms, order handling, and the real-world details
- Weak at: not a beginner's book

**Trading and Exchanges (Larry Harris)
**Free PDF. The microstructure foundation.
- Good at: explaining why prices move the way they do
- [Free PDF](https://global.oup.com/academic/product/trading-and-exchanges-9780195144703)

**Advances in Financial Machine Learning (Marcos López de Prado)
**Advanced, and the chapters on backtest overfitting and the Deflated Sharpe Ratio are worth the whole book.
- Good at: the statistical discipline the field mostly lacks
- Weak at: assumes you already have the foundations
- [Free chapters](https://github.com/BlackArbsCEO/Adv_Fin_ML_Exercises)

**Quantitative Trading (Ernest Chan)
**Accessible introduction to backtesting and strategy construction.

## Functional Programming

**Learn You a Haskell for Great Good (Miran Lipovača)
**Free, friendly, and genuinely good.
- Good at: building intuition for monads without assuming the reader
- [learnyouahaskell.com](https://www.haskell.org/onlinereport/)

**Programming in Haskell (Hutton, Jones)
**Free PDF. The cleaner academic treatment.
- Good at: the structure and the exercises
- [Author's page, with free slides, code, and videos](https://people.cs.nott.ac.uk/pszgmh/pih.html)

## Design and HCI

**The Design of Everyday Things (Norman)
**Still the best book on why interfaces feel wrong.
- Good at: affordances, feedback, and the psychological errors
- Weak at: dated examples; the principles endure

**Refactoring UI (Adam Wathan, Steve Schoger)
**Half the book is free online. Practical visual design for developers.
- [refactoringui.com](https://www.refactoringui.com/)

**Don't Make Me Think (Steve Krug)
**Short, cheap, and will make your interfaces better immediately.
- [sensible.com](https://sensible.com/dont-make-me-think/)
