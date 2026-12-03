# AI and Machine Learning

The AI area of the MSc catalogue, covering classical machine learning through to the current foundation-model era. This is where most of the master's students are concentrated in 2024-2026.

```text
Core ML          Computational Intelligence and Machine Learning
                 Data Mining, Advanced Topics in Data Science
                 Natural Language Processing
                 Large Language Models
                 Topic in Artificial Intelligence
Specialised      Quantum Computing and AI
                 Artificial Intelligence of Things
                 Introduction to Bioinformatics
                 Security and Privacy in AI Systems
                 Legal Issues in AI and Data Science
                 Machine Learning in Trading and Finance
```

## Computational Intelligence and Machine Learning

**What it is.** The methodological core: how to frame a learning problem, fit a model, and know whether the result is real.

**What you should be able to do afterwards.**
- Choose an appropriate model family for a problem and defend the choice
- Tune a model without overfitting your validation set
- Quantify uncertainty in a prediction
- Diagnose why a model fails on a specific subgroup
- Reason about the computational cost of training and inference

**Core topics.**
- Supervised learning: linear models, kernel methods, ensemble methods
- Unsupervised learning: clustering, dimensionality reduction, matrix factorisation
- Model selection and regularisation
- Gradient-based optimisation and its failure modes
- Neural networks and representation learning
- Convolutional and recurrent architectures
- Ensemble methods and their theory
- Probabilistic modelling and inference
- Computational complexity of learning
- Fairness and interpretability

**Hands-on exercise.** Reproduce a published result from scratch: pick a paper with a public dataset and a simple method, implement it, and verify you match the reported numbers. Then break it deliberately by changing one hyperparameter and explain the sensitivity.

**Resources.**
- [MIT 6.390 Intro to Machine Learning](https://introml.mit.edu/fall26/info) — notes and labs
- [An Introduction to Statistical Learning](https://www.statlearning.com/) — free PDF
- [The Elements of Statistical Learning](https://hastie.su.domains/ElemStatLearn/download.html) — free corrected PDF, the deeper reference
- [scikit-learn User Guide](https://scikit-learn.org/stable/user_guide.html)
- [Understanding Machine Learning (Shalev-Shwartz and Ben-David)](https://www.cs.huji.ac.il/~shais/UnderstandingMachineLearning/index.html) — the author's official page, which links the free PDF; the most rigorous of the introductory texts

## Data Mining

**What it is.** Extracting patterns from large datasets, with emphasis on the pipeline rather than the model.

**What you should be able to do afterwards.**
- Take a raw dataset and build a reproducible pipeline from ingestion to output
- Apply association rule mining and sequence pattern mining
- Detect anomalies in high-dimensional data
- Handle streaming data where the whole dataset does not fit in memory

**Core topics.**
- Data preprocessing and cleaning at scale
- Frequent pattern and association rule mining
- Sequential pattern mining
- Classification on large datasets
- Clustering at scale
- Anomaly and outlier detection
- Stream mining and concept drift
- Graph mining
- Text mining fundamentals
- Practical constraints: memory, I/O, and cost

**Hands-on exercise.** Build a streaming anomaly detector over a public data feed with concept drift, measuring how performance decays over time and what would be needed to retrain without downtime.

**Resources.**
- [CMU 15-445 Advanced Database Systems](https://www.cs.cmu.edu/~15721-f25/)
- [Mining of Massive Datasets (Leskovec, Rajaraman, Ullman)](http://www.mmds.org/) — free PDF, the standard graduate text
- [Spark Streaming docs](https://spark.apache.org/docs/latest/streaming/)
- [Apache Flink documentation](https://flink.apache.org/)

## Advanced Topics in Data Science

**What it is.** The survey course covering the modern data science stack: problem formulation, feature engineering, and the operational aspects of shipping models.

**What you should be able to do afterwards.**
- Run a complete data science workflow from question to deployed artefact
- Engineer features that generalise rather than memorise
- Communicate results to a non-technical decision maker
- Design an experiment and read its results critically

**Core topics.**
- Data science workflow and problem formulation
- Exploratory analysis and visualisation
- Feature engineering and selection
- Model evaluation and experiment design
- Statistical inference for data scientists
- Data quality and validation
- Reproducible analysis
- Communicating with stakeholders
- Ethics and fairness in data practice

**Hands-on exercise.** Take a business question, write it up as an analysis plan with success criteria before touching data, execute it, and present the findings in a format a decision maker can act on.

**Resources.**
- [Data Science at MIT Learn](https://learn.mit.edu/c/topic/data-science) — the practical data science courses, several free
- [Statistical Inference via Data Science](https://www.statlearning.com/) — free PDF
- [Tidy Data (Wickham)](https://r4ds.had.co.nz/)
- [Communicating Data Effectively](https://www.storytellingwithdata.com/)

## Natural Language Processing

**Portfolio project.** [RegulaRAG](../../projects/README.md) builds on this material.

**What it is.** How text became a modality that transformers could consume. The course where word embeddings, attention, and pretraining meet.

**What you should be able to do afterwards.**
- Build a complete NLP pipeline: tokenisation, embeddings, model, evaluation
- Explain attention and why it replaced recurrence
- Fine-tune a pretrained model for a task of your own
- Evaluate text generation properly, beyond eyeballing it

**Core topics.**
- Text preprocessing and tokenisation: BPE, SentencePiece, subword vocabularies
- Word embeddings: word2vec, GloVe, and their limitations
- Language models: n-gram, RNN/LSTM, then Transformer
- Attention mechanisms and self-attention in detail
- Pretraining: BERT and masked language models
- Machine translation and sequence-to-sequence models
- Information extraction: named entity recognition, relation extraction
- Question answering and reading comprehension
- Evaluation: BLEU, ROUGE, and what they miss
- Multilingual and low-resource NLP
- Bias in language models

**Hands-on exercise.** Fine-tune a small pretrained transformer for named entity recognition on a domain dataset. Compare against a CRF baseline. Do the error analysis that shows which entity types fail and why, since that analysis is where the learning is.

**Resources.**
- [Stanford CS224N (Winter 2025)](https://web.stanford.edu/class/archive/cs/cs224n/cs224n.1254/index.html) — full notes, slides, and assignments
- [CS224N current course](https://web.stanford.edu/class/cs224n/)
- [The Annotated Transformer](https://nlp.seas.harvard.edu/2018/04/03/attention.html) — the clearest implementation explanation
- [Hugging Face NLP Course](https://huggingface.co/learn/nlp-course) — free, hands-on
- [Jurafsky and Martin, Speech and Language Processing](https://web.stanford.edu/~jurafsky/slp3/) — free draft chapters
- [Datasets](https://huggingface.co/datasets) and [Models](https://huggingface.co/models)

## Large Language Models

**Portfolio project.** [RegulaRAG](../../projects/README.md) and [MarketAgent](../../projects/README.md) build on this material.

**What it is.** The course dedicated to the model class that reshaped the field in 2022-2026. Where NLP covers the pipeline, this covers the specific mechanics and evaluation of large pretrained models.

**What you should be able to do afterwards.**
- Explain pretraining, post-training, and instruction tuning as distinct stages
- Choose between prompting, retrieval augmentation, and fine-tuning for a given problem
- Evaluate a model on a task with the right methodology, including cost
- Reason about hallucination, context limits, and degradation on long inputs

**Core topics.**
- Transformer architecture in full detail: attention variants, positional encoding, normalisation
- Scaling laws and what they predict
- Pretraining objectives: causal language modelling, denoising
- Post-training: supervised fine-tuning, preference optimisation, reinforcement learning from human feedback
- Prompting and prompt engineering, in-context learning
- Retrieval-augmented generation
- Instruction tuning and model alignment
- Evaluation: benchmarks, contamination, human evaluation, LLM-as-judge
- Reasoning models and inference-time scaling
- Agentic systems: tool use, planning, memory
- Efficiency: quantisation, distillation, speculative decoding, KV-cache optimisation
- Multilingual and long-context models
- Interpretability and the limits of mechanistic analysis

**Hands-on exercise.** Take one task and compare three approaches rigorously: prompting only, prompting with retrieval, and fine-tuning. Use the same evaluation set and report quality against cost. Then build an agent that uses tools over the same task and explain where it fails.

**Resources.**
- [Stanford CS336 Language Modeling from Scratch](https://stanford-cs336.github.io/spring2025/) — build a model from the ground up, the best course for this
- [Stanford CS224N LLM lectures](https://web.stanford.edu/class/archive/cs/cs224n/cs224n.1254/index.html)
- [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/)
- [Karpathy, Let's build GPT](https://karpathy.ai/2025/01/31/llm-intro/) — and the nanoGPT repository
- [Hugging Face LLM Course](https://huggingface.co/learn/llm-course)
- [Full Stack LLM Bootcamp](https://fullstackllm.com/)
- [Ai Engineer](https://www.ai.engineer/)

## Topic in Artificial Intelligence

**What it is.** A research seminar where the topic changes each year, following whichever AI area is moving fastest. The readings are recent papers, and the expectation is that you present and critique.

**How to use it well.** Read the papers before the seminar, pick the one you disagree with, and argue your position. This is the course where you learn to read a paper critically, which is the single most transferable skill in this list.

**Resources.**
- [arXiv listings: cs.AI, cs.LG](https://arxiv.org/list/cs.AI/recent)
- [Papers with Code](https://paperswithcode.com/) — implementation index
- [Semantic Scholar](https://www.semanticscholar.org/) — citation graph and influence metrics

## Quantum Computing and AI

**What it is.** The intersection of quantum algorithms and machine learning: quantum speedups for learning problems, and quantum-inspired methods that turn out to be classically efficient.

**What you should be able to do afterwards.**
- Distinguish genuine quantum advantage from quantum-inspired classical algorithms
- Explain variational quantum circuits and where they sit
- Understand the evidence standards for claiming a quantum speedup

**Core topics.**
- Quantum computing foundations: gates, circuits, measurement
- Variational algorithms and parameterised circuits
- Quantum kernel methods and quantum feature maps
- Quantum generative models
- Quantum optimisation
- Quantum error correction overhead and its effect on practical advantage
- Quantum-inspired classical algorithms
- Barren plateaus and trainability
- Quantum advantage claims and how to evaluate them

**Resources.**
- [MIT 18.435J Quantum Computation](https://ocw.mit.edu/courses/18-435j-quantum-computation-fall-2003/) — the standard graduate treatment
- [MIT 6.3700 Quantum Information Science I](https://ocw.mit.edu/courses/8-370x-quantum-information-science-i-spring-2018/) — the newer course, in its first offering
- [Qiskit textbook](https://qiskit.qotlabs.org/learning/)
- [PennyLane documentation](https://pennylane.ai/qml/) — the library most courses use

## Artificial Intelligence of Things

**What it is.** Deploying machine learning on constrained devices: sensors, microcontrollers, and edge inference.

**What you should be able to do afterwards.**
- Quantify the memory, compute, and power budget of an edge deployment
- Compress and quantise a model for a target device
- Design a sensor pipeline that produces usable training data

**Core topics.**
- IoT architecture and sensor platforms
- Edge computing and fog architectures
- On-device inference: quantisation, pruning, distillation, and their accuracy cost
- Microcontroller ML toolchains
- TinyML: memory-constrained training and inference
- Sensor data: sampling, noise, and calibration
- Time-series forecasting for sensor streams
- Edge-cloud hybrid inference
- Power and thermal constraints
- On-device privacy

**Resources.**
- [MIT 6.S965 TinyML and Efficient deep learning computing](https://hanlab.mit.edu/courses/2026-fall-65940)
- [TensorFlow Lite for Microcontrollers](https://www.tensorflow.org/lite/microcontrollers)
- [Edge Impulse docs](https://docs.edgeimpulse.com/docs)
- [MLPerf Tiny benchmarks](https://mlcommons.org/benchmarks/inference-tiny/)
- [Harvard TinyML](https://github.com/tinyMLx/courseware)

## Introduction to Bioinformatics

**What it is.** Computational methods for biological data, at the level of a computer scientist rather than a biologist. The interdisciplinary course that opens a specific industry domain.

**What you should be able to do afterwards.**
- Handle the major biological data types competently
- Apply standard algorithmic technique to sequence and structure problems
- Build a reproducible bioinformatics pipeline

**Core topics.**
- Molecular biology and genomics vocabulary
- Sequence alignment: global, local, and multiple
- BLAST and database search
- Hidden Markov models for gene finding
- Phylogenetics
- Protein structure and homology modelling
- Read alignment for next-generation sequencing
- Single-cell analysis
- Functional genomics and pathway analysis
- Reproducible pipeline construction

**Resources.**
- [Stanford CS262 Computational Biology](https://web.stanford.edu/class/cs262/)
- [MIT 7.90J Computational Functional Genomics](https://ocw.mit.edu/courses/7-90j-computational-functional-genomics-spring-2005/)
- [Biopython Tutorial](https://biopython.org/docs/latest/Tutorial/)
- [Rosalind](https://rosalind.info/)
- [Bioconductor](https://bioconductor.org/)

## Security and Privacy in AI Systems

**Portfolio project.** [AgentShield](../../projects/README.md) builds on this material.

**What it is.** How AI systems break, and how to defend them. This course exists because the 2024-2026 deployment of LLM agents turned AI-specific attack surface into a distinct discipline.

**What you should be able to do afterwards.**
- Enumerate the attack surface of an AI system: data, model, prompt, tool, and output
- Explain prompt injection and design mitigations that actually hold
- Assess privacy leakage from a trained model
- Build a threat model for an agentic application

**Core topics.**
- Threat modelling for ML systems: assets, adversaries, trust boundaries
- Data poisoning and backdoor attacks
- Membership inference and model inversion
- Model extraction and intellectual property theft
- Adversarial examples and their limits in the real world
- Prompt injection: direct, indirect, and multi-hop
- Jailbreaking and guardrail bypass
- Tool-use risks: confused deputy, excessive agency, prompt leakage
- Privacy-preserving training: differential privacy, federated learning
- Output validation and filtering
- Alignment and its limits
- Supply chain security for models and datasets
- Regulatory context and audit requirements

**Hands-on exercise.** Build an agent with a tool-calling loop, then red-team it: craft direct and indirect injection attacks, measure the success rate, implement mitigations, and measure again. Write up both numbers honestly.

**Resources.**
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) — the current reference
- [MIT 6.858 Computer Systems Security](https://pdos.csail.mit.edu/6.858/2023/)
- [Simon Willison's prompt injection notes](https://simonwillison.net/tags/prompt-injection/)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [AI Security and Privacy papers](https://arxiv.org/list/cs.CR/recent)

## Legal Issues in Artificial Intelligence and Data Science

**What it is.** The regulatory and legal landscape for AI systems, focused on what actually affects engineering decisions: data rights, liability, and compliance obligations.

**What you should be able to do afterwards.**
- Identify the regulatory regimes your system falls under
- Reason about training data legality and licensing
- Understand what documentation your system needs
- Identify when to escalate to legal counsel

**Core topics.**
- Data protection regulation: GDPR, PDPO, and the extraterritorial reach
- Legal bases for processing and consent
- Automated decision-making and profiling rules
- Rights of data subjects, including the right to erasure
- Training data: copyright, licensing, and fair use for ML
- The EU AI Act: risk tiers and obligations
- Liability allocation across the value chain
- Transparency and disclosure requirements
- Documentation, records, and audit trails
- Bias, discrimination, and disparate impact
- Intellectual property and the generated-output question
- Contractual allocation of risk

**Resources.**
- [ICO guidance](https://ico.org.uk/) — the most practical GDPR guidance available
- [EU AI Act text](https://artificialintelligenceact.eu/) — with explanations
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [Creative Commons licensing](https://creativecommons.org/share-your-work/cclicenses/)
- [Model Cards for Model Reporting](https://arxiv.org/abs/1810.03993)

---

**Continue reading.** [Structure and Streams](../structure/) · [Cyber Security](../security/) · [Projects](../../projects/)
