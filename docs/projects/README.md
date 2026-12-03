# Projects

Six portfolio projects, three for the undergraduate sequence and three for the postgraduate sequence. Each demonstrates a different part of the curriculum.

**Undergraduate.** Build in order: the first teaches web engineering, the second applied ML with streaming data, the third modern NLP architecture.

**Postgraduate.** These are larger in scope and assume the undergraduate skills. RegulaRAG extends the DocQA pattern into production LLM engineering, AgentShield is an offensive-defensive security project, and MarketAgent is the capstone-style project for the financial computing stream.

A project is finished when someone else can clone it, run it, and understand what it does from the README alone.

---

# Undergraduate Projects

## CampusMart

**Area.** Full-stack web engineering, databases, software engineering
**Courses it exercises.** [Databases](../undergraduate/core-courses/#introduction-to-database-management-systems), [Software Engineering](../undergraduate/core-courses/#software-engineering), [Modern Technologies on the Web](../undergraduate/electives/#modern-technologies-on-the-web), [Mobile Application Design](../undergraduate/electives/#interactive-mobile-application-design)
**Difficulty.** Intermediate
**Time.** 8-12 weeks

### Brief

A campus marketplace where students list and buy second-hand goods. The point is not the marketplace concept; it is building a real application end to end, with the parts that make an application real: a schema you designed, an API with a contract, authentication, tests, and a deployment.

### Requirements

**Data model.** Users, listings, categories, orders, messages, and reviews, with a schema you design and normalise. Include at least one many-to-many relationship that needs a join table, and justify your index choices.

**API.** A REST or GraphQL API with a documented schema. Consistent error handling, pagination on every collection endpoint, and versioning strategy.

**Authentication.** Session-based or token-based login and registration, with password hashing done correctly. Role handling for buyer, seller, and admin.

**Interface.** A web interface that works on mobile, with server-side rendering or a small client-side app. Include search with filters, listing detail pages, and a checkout flow.

**Concurrency and correctness.** Handle at least two of: concurrent buyers on one listing, duplicate form submission, out-of-stock items, or idempotent payment callbacks.

**Engineering.** Automated tests covering the data model and the core API paths. Continuous integration on every push. A seed script for local development.

**Deployment.** A working deployed instance, or at minimum a documented one-command local run using containers.

### Milestones

| Milestone | Deliverable |
| --- | --- |
| 1 | Schema design, ER diagram, and a written justification of index and normalisation choices |
| 2 | Working API with migrations and seed data |
| 3 | Authentication and authorisation |
| 4 | Frontend with search and checkout |
| 5 | Tests and CI passing |
| 6 | Deployed, with monitoring and error reporting |

### Evaluation

The project is judged on whether it works, whether the code is readable, and whether you can defend your design. Prepare to answer: why this schema, why these indexes, how would this scale, what breaks first under load, and what did you cut and why.

### Extensions

- Full-text search with ranking
- Image upload with resizing and CDN delivery
- Real-time messaging with WebSockets
- Recommendations based on browsing behaviour
- A mobile client

---

## PayGuard

**Area.** Applied machine learning, streaming systems, anomaly detection
**Courses it exercises.** [Machine Learning](../undergraduate/electives/#machine-learning), [Cybersecurity](../undergraduate/electives/#cybersecurity), [Distributed and Parallel Computing](../undergraduate/electives/#distributed-and-parallel-computing), [Statistical Learning](../undergraduate/electives/#statistical-learning)
**Difficulty.** Intermediate to advanced
**Time.** 10-14 weeks

### Brief

Real-time detection of fraudulent payment transactions. The point is the modelling discipline: a defensible baseline, honest evaluation, and attention to the operational reality that a fraud model runs at millisecond latency with a class imbalance of one fraud per thousand transactions.

### Requirements

**Data.** Either a public transaction dataset or a synthetic generator you build that produces realistic class imbalance, temporal drift, and correlated features. Document which you chose and why.

**Baseline first.** A rule-based system (velocity checks, amount thresholds, geographic anomalies). This is your control. Any model that cannot beat it is not worth shipping.

**Model.** At least two learned models. Gradient boosting is the sensible default for tabular transactional data; a sequence model over recent transaction history is the interesting second option. Include proper handling of class imbalance: resampling, class weights, or threshold tuning.

**Streaming.** Inference on a stream rather than batch scoring. A Kafka consumer or equivalent, with feature computation that respects time order.

**Evaluation.** Precision-recall curve rather than accuracy, given the imbalance. Report at the operating threshold you would actually deploy at, and state the cost trade-off you are making between false positives and false negatives. Include per-segment performance, because aggregate metrics hide problems.

**Operations.** Model versioning, a way to roll back, and monitoring for input drift.

### Milestones

| Milestone | Deliverable |
| --- | --- |
| 1 | Data pipeline and an exploratory analysis of the class distribution |
| 2 | Rule-based baseline with measured precision and recall |
| 3 | Trained model beating the baseline on a fixed, honest split |
| 4 | Streaming inference service |
| 5 | Dashboard and drift monitoring |
| 6 | Deployment with a rollback path |

### Evaluation

Report: precision-recall curve, the chosen operating point, the cost of the confusion matrix in business terms, per-segment breakdowns, and the drift monitoring in place. An honest "this model does not beat the rule-based baseline on segment X" is worth more than a tuned aggregate number.

### Extensions

- Online learning as new transactions arrive
- Graph-based detection of fraud rings via shared entities
- Explainability for flagged transactions
- Adversarial evaluation of the model's robustness

---

## DocQA

**Area.** Natural language processing, retrieval, modern language models
**Courses it exercises.** [Machine Learning](../undergraduate/electives/#machine-learning), [Artificial Intelligence](../undergraduate/electives/#artificial-intelligence), [AI Applications](../undergraduate/electives/#ai-applications), [Statistical Learning](../undergraduate/electives/#statistical-learning)
**Difficulty.** Advanced
**Time.** 12-16 weeks

### Brief

Question answering over a document collection using retrieval-augmented generation. The point is modern NLP architecture: you build the full pipeline, not just a prompt, and you measure whether retrieval or generation is the bottleneck.

### Requirements

**Corpus.** A document collection with questions that genuinely require reading across documents, so that pure generation cannot answer them. Wikipedia, legal text, or a technical documentation set all work.

**Retrieval.** Two retrieval systems compared head to head: a lexical baseline (BM25 or TF-IDF) and a dense retriever with embeddings. Report the retrieval recall at k for each.

**Generation.** A small open-weight language model, fine-tuned with LoRA or served with careful prompting. Choose the generation architecture deliberately and justify the tradeoff between model size and latency.

**Evaluation.** Answer correctness scored by a rubric you define, plus retrieval recall reported separately. Include an ablation showing what happens when the retriever is replaced by a weaker one, and when the retriever is removed entirely. The second ablation is the interesting one: it quantifies what retrieval is actually contributing.

**Interface.** A working application where you can ask a question, see the retrieved passages, and see the generated answer with citations back to source documents.

**Engineering.** Reproducible training and evaluation, a pinned environment, and a documented data pipeline.

### Milestones

| Milestone | Deliverable |
| --- | --- |
| 1 | Corpus and question set, with a data card |
| 2 | Lexical retrieval baseline with measured recall |
| 3 | Dense retrieval and a head-to-head comparison |
| 4 | Generation pipeline and an end-to-end application |
| 5 | Evaluation harness with ablations |
| 6 | Documentation and a short write-up |

### Evaluation

Report retrieval recall at k, answer correctness with the rubric, and the ablation table. State clearly what the system cannot do and where it fails. Most systems in this space fail on questions requiring arithmetic over retrieved facts, or on questions whose answer spans many documents; find out which case applies to yours and say so.

### Extensions

- Hybrid retrieval combining lexical and dense scores
- Query rewriting and decomposition for multi-hop questions
- Citation verification, checking that the answer is actually supported by the cited passage
- A fine-tuning round with human feedback
- Hybrid retrieval evaluation on a multilingual corpus

---

# Postgraduate Projects

These assume the undergraduate foundation. Each is scoped to be a genuine capstone project: a question, a defensible evaluation plan, and a result you can defend in a viva.

---

## RegulaRAG

**Area.** Large language models, retrieval, production AI engineering
**Courses it exercises.** [Large Language Models](../postgraduate/ai-ml/#large-language-models), [Natural Language Processing](../postgraduate/ai-ml/#natural-language-processing), [Advanced Database Systems](../postgraduate/data-systems/#advanced-database-systems), [Security and Privacy in AI Systems](../postgraduate/ai-ml/#security-and-privacy-in-ai-systems)
**Stream.** AI & Decentralized Technologies
**Difficulty.** Advanced
**Time.** 12-16 weeks

### Brief

Retrieval-augmented question answering over a corpus of financial regulations. This is the production version of DocQA: the retrieval problem stays, but the engineering burden shifts from "does it work" to "would you deploy this to answer real compliance questions".

Regulatory text is a deliberately hard corpus. Definitions are scattered across documents, obligations are conditional, and a wrong answer carries real consequences. That makes it a good test of whether your system is merely fluent or actually correct.

### Requirements

**Corpus.** A real regulatory corpus: HKMA circulars, SFC guidelines, or Basel and IFRS standards. Include the version history, since regulations get amended and that is where most RAG systems quietly break.

**Retrieval.** Lexical and dense retrievers compared head to head, plus a hybrid combination. Financial language is full of acronyms and defined terms, so evaluate how each handles a query that uses the acronym versus the full defined term. Report recall at k.

**Generation.** An open-weight instruction model served locally. Since you are choosing between prompt engineering, fine-tuning, and retrieval, justify the choice and measure the cost of each.

**Groundedness.** A citation for every claim, plus a verifier that checks each claim against its cited passage and flags unsupported statements. This is the part that makes the system trustworthy, and it is what separates this from DocQA.

**Evaluation.** Answer correctness against a rubric written by someone who understands the domain, reported separately from citation correctness. Include the ablation set from DocQA: replace the retriever with a weaker one, and remove it entirely.

**Compliance.** Redaction of anything commercially sensitive. Log every query and citation, because a compliance system must be auditable.

### Milestones

| Milestone | Deliverable |
| --- | --- |
| 1 | Corpus, version history, and a question set with a data card |
| 2 | Lexical retrieval baseline with recall measured on defined-term queries |
| 3 | Dense retrieval and hybrid combination, with a head-to-head comparison |
| 4 | Generation pipeline with citation enforcement |
| 5 | Groundedness verifier and the full ablation table |
| 6 | Evaluation report and a short write-up |

### Evaluation

Report: retrieval recall at k broken down by query type, answer correctness against the rubric, citation precision and recall, and the ablation table. The finding that matters most is the grounding failure rate, and specifically whether it correlates with question difficulty. If the system is confidently wrong on conditional obligations, say so plainly, because that is exactly the failure mode a compliance reviewer needs to know about.

### Extensions

- Temporal retrieval, restricting results to regulations in force on a given date
- Multi-hop questions spanning a definition and the clause that uses it
- A change-detection pipeline that flags amendments affecting existing answers
- Structured output: extract obligations as machine-readable rules
- Red-teaming with adversarial question phrasings

---

## AgentShield

**Area.** AI security, red teaming, agentic systems
**Courses it exercises.** [Security and Privacy in AI Systems](../postgraduate/ai-ml/#security-and-privacy-in-ai-systems), [Introduction to Cyber Security](../postgraduate/security/#introduction-to-cyber-security), [Attacks and Defense](../postgraduate/security/#information-security-attacks-and-defense), [Large Language Models](../postgraduate/ai-ml/#large-language-models)
**Stream.** Cyber Security
**Difficulty.** Advanced
**Time.** 10-14 weeks

### Brief

A red-teaming and defence project on tool-using LLM agents. You build an agent with an actual tool-calling loop, attack it, and then defend it, measuring before and after.

This is the security course's central question applied to the newest attack surface. The interesting part is not that prompt injection works; it is that the published defences mostly do not hold, and establishing why requires building both sides.

### Requirements

**The agent.** An agent with a real tool-calling loop: at least one read tool, one write tool, and one external-content tool. The external content tool is essential, because indirect injection through tool output is the realistic threat, not a user typing "ignore your instructions".

**Attack taxonomy.** Implement and measure a structured set of attacks: direct injection, indirect injection through retrieved or fetched content, instruction smuggling in tool output, and attacks exploiting the tool protocol itself. Measure the success rate of each.

**Defences.** Implement and compare multiple defences rather than one. Options include instruction hierarchy, input sanitisation, output validation, capability restriction, and requiring human confirmation for destructive actions. Report which ones work against which attack class, because there is no single defence that covers everything.

**The hard case.** The one that matters: an attack where a legitimate instruction and an injected one are interleaved in the same tool output. Many defences that filter on patterns or rely on the model noticing the injection fail here. Show what happens.

**Evaluation.** A benchmark of your attacks with reproducible scripts. Measure attack success rate, and for the false-positive side, how often a benign task with similar content triggers a defence. A defence that blocks everything scores zero on utility.

**Responsible disclosure.** If you find a vulnerability in a real product, do not exploit it. Write it up for the maintainer instead.

### Milestones

| Milestone | Deliverable |
| --- | --- |
| 1 | Agent implementation with a tool-calling loop and a logging framework |
| 2 | Attack suite with reproducible scripts |
| 3 | Baseline measurements across attack classes |
| 4 | Defence implementations |
| 5 | Before-and-after evaluation with a utility cost measurement |
| 6 | Report including the failure cases you could not fix |

### Evaluation

Report: attack success rate per attack class before and after each defence, benign task success rate as the utility measure, and the combined defence configuration. Be honest about what remains broken. The most valuable result in this project is a well-characterised residual vulnerability, not a claim that the problem is solved.

### Extensions

- Automated red-teaming with an adversarial model generating new attacks
- A formal threat model document following the STRIDE or PASTA format
- Evaluation with a tool-calling protocol other than the one you built against
- Multimodal injection: the same attack through an image or audio channel
- A detection model that flags suspicious tool calls before they execute

---

## MarketAgent

**Area.** Financial computing, multimodal learning, agentic systems
**Courses it exercises.** [Machine Learning in Trading and Finance](../postgraduate/fintech-web3/#machine-learning-in-trading-and-finance), [Financial Analytics and Algorithmic Trading](../postgraduate/fintech-web3/#financial-analytics-and-algorithmic-trading), [Image Processing and Computer Vision](../postgraduate/multimedia/#image-processing-and-computer-vision), [Large Language Models](../postgraduate/ai-ml/#large-language-models)
**Stream.** Financial Computing
**Difficulty.** Advanced
**Time.** 14-18 weeks

### Brief

A multimodal agent that produces event-driven trading briefs from news, filings, and price data. This is the capstone project for the financial computing stream, and it is deliberately the hardest of the six, because it combines three areas that are usually taught separately.

The output is a written brief, not a trade. That framing matters: the interesting engineering is in grounding, attribution, and evaluation under genuine uncertainty, not in pretending the agent has a trading edge.

### Requirements

**Data.** Price data plus a text corpus of news and filings, with timestamps aligned. Handle the alignment carefully: publication time versus ingestion time is where most event-driven systems leak future information.

**Pipeline.** A retrieval or filtering stage that selects relevant events, a multimodal analysis stage that reads charts and documents alongside the text, and a generation stage producing the brief with attribution to specific sources.

**No leakage.** A timestamped information state, so a brief generated at time T only uses data available at T. This is the single most common and most damaging mistake in this kind of project, and it deserves its own test suite.

**Baseline.** A simple rule-based brief generator. If the learned pipeline cannot beat it on human evaluation, that is a legitimate and interesting result.

**Evaluation.** Human evaluation of the briefs against a rubric, since there is no automatic metric for brief quality. Combine that with automatic metrics on the intermediate stages: event selection precision and recall, and factual consistency between the brief and its sources. Then relate brief quality to a downstream financial outcome, carefully, with the caveat that correlation is not causation.

**Risk disclosure.** Include what the system cannot know, and how confident it is. Any brief that will be read by someone making a decision needs calibrated uncertainty.

### Milestones

| Milestone | Deliverable |
| --- | --- |
| 1 | Data pipeline with timestamped information state and a leakage test suite |
| 2 | Rule-based baseline and an evaluation rubric |
| 3 | Event selection stage with measured precision and recall |
| 4 | Multimodal analysis and generation pipeline |
| 5 | Human evaluation with at least three raters and inter-rater agreement |
| 6 | Final report with the downstream analysis and its caveats |

### Evaluation

Report: event selection precision and recall, human evaluation scores against the rubric with inter-rater agreement, factual consistency rates, and the downstream analysis with its caveats stated plainly. Include the baseline comparison, whatever it shows. And state the leakage test results explicitly, because a reader needs to know whether the evaluation was even possible.

### Extensions

- Backtesting the briefs against a real strategy, with careful attention to latency
- Explainability for each event, showing which data drove the conclusion
- Calibration analysis: are stated confidences meaningful
- Extending to filings only, to separate the signal from news noise
- A version that flags when the agent is operating outside its validated domain

---

**Continue reading.** [Undergraduate Core Courses](../undergraduate/core-courses/) · [Undergraduate Electives](../undergraduate/electives/) · [Capstone and Internship](../undergraduate/capstone/) · [MSc Structure and Streams](../postgraduate/structure/)
