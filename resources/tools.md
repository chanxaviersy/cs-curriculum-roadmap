# Tools

The software stack these courses assume. Learn the tool for each area properly rather than collecting shallow familiarity with everything.

## Languages

| Language | Used for | Why |
| --- | --- | --- |
| Python | Scripting, data, ML, notebooks | The lingua franca of data science. Also the first language most courses teach. |
| Java | Core coursework, Android | Forces you to deal with types, references, and interface contracts. |
| C | Operating systems, compilers, embedded | No abstraction between you and the machine. |
| C++ | Systems, graphics, performance | The language of the graphics course and most systems libraries. |
| Rust | Systems, memory safety | The modern answer to C's safety problems. Worth learning for the memory safety course. |
| Haskell or OCaml | Functional programming | Whichever your course uses; the concepts transfer. |
| SQL | Everything data | You will use it regardless of role. |
| Go | Distributed systems | Simple concurrency model, easy to read. |
| JavaScript or TypeScript | Web | Required for the web course and any full-stack project. |
| R | Statistics | Still the best tool for statistical analysis in academia. |
| Julia | Numerical computing | If you care about performance in scientific code. |

## Version control and collaboration

**Git**
Essential. Learn branching, rebasing, `git bisect`, `git reflog`, and how to write a commit message that helps the next person.
- [Pro Git](https://git-scm.com/book/en/v2) — free
- [Learn Git Branching](https://learngitbranching.js.org/) — interactive
- [Oh Sh*t, Git!?!](https://ohshitgit.com/) — the recovery situations

**GitHub**
Pull requests, code review, CI. Learn to write a pull request description that answers "why" before "what".
- [GitHub Docs](https://docs.github.com/en)

**Conventional Commits**
Worth adopting early. Machine-readable history is a gift to your future self.
- [conventionalcommits.org](https://www.conventionalcommits.org/)

## Development environments

**Visual Studio Code**
The default editor. Learn the debugger, the integrated terminal, and remote development.
- [code.visualstudio.com/docs](https://code.visualstudio.com/docs)

**JetBrains IDEs**
PyCharm, IntelliJ, CLion. Their refactoring tools are genuinely excellent, particularly for the software engineering course.
- [jetbrains.com/ides](https://www.jetbrains.com/ides/)

**Neovim**
Worth learning if you want speed. Steep learning curve, pay off over years.
- [neovim.io](https://neovim.io/) and [LazyVim](https://www.lazyvim.org/)

## Python ecosystem

**Package management: uv**
Fast, modern, replaces pip and virtualenv with one tool.
- [docs.astral.sh/uv](https://docs.astral.sh/uv/)

**Environment management: conda**
Still the right tool for scientific stacks with compiled dependencies.
- [conda docs](https://docs.conda.io/)

**Testing: pytest**
The standard. Learn fixtures, parametrisation, and marks.
- [pytest docs](https://docs.pytest.org/)

**Type checking: mypy, pyright**
Gradual typing in Python, and increasingly expected in professional code.
- [mypy docs](https://mypy.readthedocs.io/)

**Formatting: ruff**
Fast linter and formatter. Replaces flake8, isort, and black.
- [ruff docs](https://docs.astral.sh/ruff/)

**Data: pandas, polars**
pandas for exploration and familiarity; polars for speed and cleaner API.
- [pandas docs](https://pandas.pydata.org/docs/)
- [polars docs](https://docs.pola.rs/)

**Numerical: numpy, scipy**
- [numpy docs](https://numpy.org/doc/stable/)
- [scipy docs](https://docs.scipy.org/doc/scipy/)

**Machine learning: scikit-learn, PyTorch**
scikit-learn for classical methods and pipelines; PyTorch for deep learning and everything custom.
- [scikit-learn user guide](https://scikit-learn.org/stable/user_guide.html)
- [PyTorch tutorials](https://pytorch.org/tutorials/)

**Notebooks: Jupyter, Marimo**
- [Jupyter](https://jupyter.org/)
- [Marimo](https://marimo.io/) — reactive notebooks, a better default for exploratory work

**Data versioning and experiment tracking: DVC, MLflow, Weights & Biases**
Essential for the ML projects. Reproducible results are part of the deliverable.
- [dvc.org](https://dvc.org/doc)
- [mlflow.org](https://mlflow.org/)
- [wandb.ai](https://wandb.ai/site)

**Model and dataset serving: vLLM, ONNX Runtime, Triton**
- [vLLM docs](https://docs.vllm.ai/)
- [ONNX Runtime docs](https://onnxruntime.ai/)
- [Triton Inference Server](https://docs.nvidia.com/deeplearning/triton-inference-server)

## Data engineering

**Apache Spark**
The batch engine of the data world.
- [spark.apache.org/docs](https://spark.apache.org/docs/latest/)

**Apache Kafka**
Event streaming.
- [kafka.apache.org/documentation](https://kafka.apache.org/documentation/)

**Apache Flink**
Stream processing with real-time semantics.
- [flink.apache.org](https://flink.apache.org/)

**Apache Arrow and Parquet**
The columnar formats that made analytics fast.
- [arrow.apache.org](https://arrow.apache.org/docs/)
- [parquet.apache.org](https://parquet.apache.org/docs/)

**DuckDB**
An in-process analytical database. Excellent for local analysis and teaching query execution.
- [duckdb.org](https://duckdb.org/docs/)

**dbt**
Data transformation with version control and testing.
- [docs.getdbt.com](https://docs.getdbt.com/)

**Airflow**
Workflow orchestration.
- [airflow.apache.org/docs](https://airflow.apache.org/docs/apache-airflow/stable/)

## Infrastructure

**Docker**
Essential for reproducibility and for the cloud course.
- [docs.docker.com](https://docs.docker.com/)

**Kubernetes**
The container orchestrator. Learn the concepts (pods, deployments, services, probes) rather than the YAML by heart.
- [kubernetes.io/docs](https://kubernetes.io/docs/home/)
- [Kubernetes the Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way)

**Terraform**
Infrastructure as code.
- [developer.hashicorp.com/terraform](https://developer.hashicorp.com/terraform/docs)

**Ansible**
Configuration management.
- [ansible.com](https://www.ansible.com/)

## Databases

**PostgreSQL**
The default choice. Learn indexing, query plans, and `EXPLAIN`.
- [postgresql.org/docs](https://www.postgresql.org/docs/current/)

**SQLite**
For local development and embedded use.
- [sqlite.org/docs](https://sqlite.org/docs.html)

**Redis**
In-memory data structures and caching.
- [redis.io/docs](https://redis.io/docs/latest/)

**Elasticsearch / OpenSearch**
Full-text search.
- [elastic.co/guide](https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html)

**Neo4j**
Graph database.
- [neo4j.com/docs](https://neo4j.com/docs/)

**Qdrant or Milvus**
Vector search.
- [qdrant.tech/documentation](https://qdrant.tech/documentation/)
- [milvus.io/docs](https://milvus.io/docs)

## Web

**Node.js**
- [nodejs.org/docs](https://nodejs.org/docs/latest/)

**React**
The dominant UI library. Learn the fundamentals, then the framework (Next.js) if you need it.
- [react.dev/learn](https://react.dev/learn)

**Next.js**
Full-stack React framework.
- [nextjs.org/docs](https://nextjs.org/docs)

**Vite**
Build tooling. Fast.
- [vite.dev](https://vite.dev/)

**Tailwind CSS**
Utility-first styling.
- [tailwindcss.com/docs](https://tailwindcss.com/docs)

**Playwright**
End-to-end testing in a real browser.
- [playwright.dev](https://playwright.dev/)

**Chrome DevTools**
The debugging and performance tool you will use constantly.
- [developer.chrome.com/docs/devtools](https://developer.chrome.com/docs/devtools/)

## Observability

**Prometheus and Grafana**
Metrics, dashboards, and alerting.
- [prometheus.io/docs](https://prometheus.io/docs/introduction/overview/)
- [grafana.com/docs](https://grafana.com/docs/grafana/latest/)

**OpenTelemetry**
Vendor-neutral tracing and metrics.
- [opentelemetry.io/docs](https://opentelemetry.io/docs/)

**Sentry**
Error tracking.
- [docs.sentry.io](https://docs.sentry.io/)

**OpenCost**
Cost monitoring for Kubernetes, worth knowing if you run cloud infrastructure.
- [opencost.io](https://www.opencost.io/docs/)

## Security

**Burp Suite Community**
Web vulnerability testing.
- [portswigger.net/burp](https://portswigger.net/burp)

**Wireshark**
Packet analysis.
- [wireshark.org/docs](https://www.wireshark.org/docs/)

**Ghidra**
Free reverse engineering suite.
- [ghidra-sre.org](https://ghidra-sre.org/)

**sqlmap**
SQL injection testing, for authorised targets only.
- [github.com/sqlmapproject/sqlmap](https://github.com/sqlmapproject/sqlmap)

**Hashcat**
Password hash cracking, for authorised targets and CTFs.
- [hashcat.net](https://hashcat.net/hashcat/)

**trivy**
Container and dependency vulnerability scanning.
- [aquasecurity.github.io/trivy](https://aquasecurity.github.io/trivy/)

## Systems and low-level

**strace, ltrace, perf**
See what a program is actually doing.
- [man7.org/linux/man-pages/man1/strace.1.html](http://man7.org/linux/man-pages/man1/strace.1.html)
- [perf wiki](https://perfwiki.github.io/main/)

**GDB and LLDB**
Debuggers. Learn to read a backtrace properly.
- [sourceware.org/gdb](https://www.sourceware.org/gdb/)

**QEMU**
Emulation, for testing kernels and operating systems.
- [qemu.org/docs](https://www.qemu.org/docs/master/)

**LLVM**
Compiler infrastructure. Reading IR is a good way to understand what a compiler does.
- [llvm.org/docs](https://llvm.org/docs/)

**Frida**
Dynamic instrumentation for mobile and desktop reversing.
- [frida.re](https://frida.re/)

## Mathematics

**SymPy**
Symbolic computation.
- [sympy.org](https://www.sympy.org/en/index.html)

**NumPy and SciPy**
Numerical methods.
- [numpy.org](https://numpy.org/)
- [scipy.org](https://scipy.org/)

**Jupyter**
Interactive notebooks.
- [jupyter.org](https://jupyter.org/)

**MATLAB or Julia**
If your course requires one.
- [julialang.org](https://julialang.org/)

**Desmos**
Visualising functions, for building intuition.
- [desmos.com/calculator](https://www.desmos.com/calculator)

## Learning the tools properly

- [The Missing Semester](https://missing.csail.mit.edu/) — the gap between a CS degree and a working engineer's toolkit
- [The Shell Guide](https://mywiki.wooledge.org/BashGuide) — the best bash reference
- [Explaining Shell to Your Friends](https://explainshell.com/) — understand what a command line actually does
- [git-scm.com/book](https://git-scm.com/book/en/v2) — Pro Git, free
- [Docker official getting-started workshop](https://docs.docker.com/get-started/workshop/) — free and well structured
