# Financial Computing and Web3

The financial computing area of the MSc catalogue, plus the Web3 and blockchain courses that sit alongside it. This is Hong Kong's strongest area for a specialised master's, given the concentration of financial institutions and regulatory attention here.

```text
Financial           Introduction to Financial Computing
                    Machine Learning in Trading and Finance
                    Mastering the Markets: Financial Analytics and Algorithmic Trading
                    FinTech and Digital Currencies
Web3                Distributed Ledger and Blockchain Technology
                    Introduction to Web3 and Blockchain
                    Banking in Web3: Metaverse, DeFi, NFTs and beyond
                    Visualization for AI and Web3 Analytics
Research            Topic in Financial Computing
                    Topic in Web3
```

## Introduction to Financial Computing

**What it is.** The foundation course: what financial markets actually are, how markets are modelled computationally, and the structure of the trading technology stack.

**What you should be able to do afterwards.**
- Explain market microstructure: how a price forms and what moves it
- Model returns and reason about their statistical properties
- Describe the architecture of a trading system and its latency requirements
- Work with market data without fooling yourself

**Core topics.**
- Market structure: exchanges, order books, market makers, and venues
- Market microstructure: order types, queue position, and price formation
- Asset classes: equities, fixed income, FX, derivatives, and digital assets
- Return statistics: volatility, correlation, and the stylised facts
- Time series models: ARMA, GARCH, and regime switching
- Forecasting: fundamental, technical, and statistical approaches
- Risk measures: VaR, expected shortfall, and stress testing
- Portfolio construction and optimisation
- Transaction costs, slippage, and market impact
- Trading system architecture: order management, risk checks, execution
- Regulation: market structure rules and reporting obligations

**Hands-on exercise.** Build an order book simulator that generates synthetic order flow, maintains a matching engine, and produces a price series. Then implement a simple market-making strategy and measure its PnL after realistic transaction costs. The transaction cost part matters more than the strategy.

**Resources.**
- [Oxford Market Microstructure and Algorithmic Trading](https://courses.maths.ox.ac.uk/course/info.php?id=6483) — limit order books, Almgren-Chriss execution, and optimal market making
- [MIT 15.450 Analytics of Finance](https://ocw.mit.edu/courses/15-450-analytics-of-finance-fall-2010/) — simulation methods for pricing and portfolio choice
- [MIT 15.433 Investments](https://ocw.mit.edu/courses/15-433-investments-spring-2003/)
- [Algorithmic Trading (MIT 15.450 lecture notes and simulations)](https://ocw.mit.edu/courses/15-450-analytics-of-finance-fall-2010/pages/lecture-notes/)
- [Advances in Financial Machine Learning](https://www.wiley.com/en-us/Advances+in+Financial+Machine+Learning%2C+1st+Edition-p-9781119482086)
- [Quantitative Trading (Ernest Chan)](https://epchan.com/) — the author's own site, with book notes and essays

## Machine Learning in Trading and Finance

**Portfolio project.** [MarketAgent](../../projects/README.md) builds on this material.

**What it is.** Applying machine learning to financial problems, with the honest statistical framing that this domain requires. Financial data is non-stationary, the signal-to-noise ratio is low, and backtest overfitting is the central hazard.

**What you should be able to do afterwards.**
- Build a backtest framework that does not lie to you
- Detect and prevent look-ahead bias and survivorship bias
- Apply ML to time series with the right validation scheme
- Evaluate a strategy with the right metrics: Sharpe, drawdown, turnover

**Core topics.**
- Financial time series: stationarity, volatility clustering, fat tails
- Data problems: look-ahead bias, survivorship bias, and data snooping
- Walk-forward and purged cross-validation with embargo
- Feature engineering for financial data: returns, technical indicators, order flow
- Supervised models: linear, tree-based, and boosting
- Deep learning for financial time series, including LLM applications for finance
- Reinforcement learning for trading
- Sentiment analysis from news and social media
- Alternative data
- Position sizing and portfolio construction
- Risk models: factor models, VaR, stress testing
- Overfitting control: Deflated Sharpe Ratio, the probability of backtest overfitting

**Hands-on exercise.** Build a leak-free backtest framework, then test five strategies of increasing complexity. Apply the Deflated Sharpe Ratio to see which of them survive the multiple-testing correction. The ones that do not are the interesting result.

**Resources.**
- [Advances in Financial Machine Learning (free chapters)](https://github.com/BlackArbsCEO/Adv_Fin_ML_Exercises)
- [Machine Learning for Asset Managers](https://www.packtpub.com/en-gb/product/machine-learning-for-asset-managers-9781803246128)
- [Quantitative Trading (Ernest Chan)](https://www.wiley.com/en-us/-p-9781394428229) — the revised second edition, with updated backtests and Python examples
- [Chan's blog](http://epchan.blogspot.com) — where he writes about what actually works in practice
- [Machine Learning for Trading (code repo)](https://github.com/stefan-jansen/machine-learning-for-trading) — Jansen, 3rd edition: 27 chapters and nine case studies, from data sourcing to live execution
- [FinRL documentation](https://finrl.readthedocs.io/en/stable/)
- [CCKS (LSEG/Refinitiv) data](https://www.lseg.com/en/ftse-russell)

## Financial Analytics and Algorithmic Trading

**What it is.** The course on building and running actual trading strategies: signal generation, portfolio construction, execution, and the engineering that makes it reliable.

**What you should be able to do afterwards.**
- Design a complete strategy: alpha, risk, sizing, execution
- Model transaction costs accurately enough to decide if the edge exists
- Explain why a strategy works, not just that it did
- Operate a paper-trading system and monitor it

**Core topics.**
- Alpha generation: cross-sectional and time-series signals
- Factor models: value, momentum, quality, and their implementation
- Portfolio optimisation: mean-variance, risk parity, and constraints
- Transaction cost models: spread, fees, market impact, and slippage
- Execution algorithms: VWAP, TWAP, implementation shortfall, and POV
- Capacity and scalability of a strategy
- Intraday market microstructure effects
- High-frequency considerations: latency, co-location, and the arms race
- Evaluation: Sharpe, Sortino, drawdown, turnover, and capacity
- Live monitoring and kill switches
- Regulatory constraints on automated trading

**Hands-on exercise.** Implement a full strategy lifecycle: signal generation, portfolio construction, a cost-aware execution simulator, and a daily performance report with risk metrics. Then stress it: raise costs, delay the signal, and halve the capital, and document at what point the edge disappears.

**Resources.**
- [Algorithmic Trading and DMA](https://www.amazon.com/Algorithmic-Trading-DMA-introduction/dp/0956399207) — the standard reference
- [Trading and Exchanges](https://global.oup.com/academic/product/trading-and-exchanges-9780195144703) — free PDF
- [MIT 15.433 Investments](https://ocw.mit.edu/courses/15-433-investments-spring-2003/)
- [Python for Quantitative Finance](https://github.com/yhilpisch/py4qf) — Hilpisch's workshop notebooks, runnable in Colab
- [MIT 15.433 Investments lecture notes](https://ocw.mit.edu/courses/15-433-investments-spring-2003/pages/lecture-notes/)

## FinTech and Digital Currencies

**What it is.** The technology of money in its new forms: blockchain-based settlement, stablecoins, CBDCs, tokenisation, and the regulation around all of it.

**What you should be able to do afterwards.**
- Explain how a stablecoin maintains its peg, and what breaks it
- Describe the phases of money laundering that crypto exchanges must address
- Reason about tokenisation of real-world assets
- Assess a fintech product's regulatory and technical risk

**Core topics.**
- Digital currency landscape: cryptocurrencies, stablecoins, CBDCs, and tokens
- Stablecoin mechanisms: fiat-collateralised, algorithmic, and hybrid
- Tokenisation of assets: what it enables and what it does not
- Payment rails and interoperability
- DLT in payments: settlement finality, atomicity, and reconciliation
- Programmable money and its regulatory implications
- KYC, AML, and transaction monitoring
- Fraud and scams in crypto
- Regulatory frameworks: Hong Kong's licensing regime, the EU's MiCA
- Fintech business models and unit economics
- Open banking and embedded finance

**Hands-on exercise.** Write a compliance monitoring system for a crypto exchange: transaction graph analysis, threshold and anomaly-based alerts, and a SAR-style report generator. Test it against synthetic laundering patterns and measure detection rate against false positives.

**Resources.**
- [HKMA Fintech resources](https://www.hkma.gov.hk/eng/key-functions/international-financial-centre/fintech/)
- [SFC virtual asset trading guidelines](https://www.sfc.hk/en/Welcome-to-the-Fintech-Contact-Point/Virtual-assets/Virtual-asset-trading-platforms-operators)
- [FATF virtual asset guidance](https://www.fatf-gafi.org/en/topics/virtual-assets.html)
- [BIS reports on digital currencies](https://www.bis.org/topic/fintech.htm)
- [FSB virtual asset monitoring](https://www.fsb.org/2023/07/)
- [Chainalysis crypto crime reports](https://www.chainalysis.com/blog/)

## Distributed Ledger and Blockchain Technology

**What it is.** How blockchain systems work, technically and cryptographically, and where they genuinely fit versus where they are the wrong tool.

**What you should be able to do afterwards.**
- Explain the consensus mechanisms and their guarantees
- Implement a simple blockchain and a smart contract from first principles
- Reason about the performance and cost characteristics of a design
- Evaluate a blockchain proposal critically

**Core topics.**
- Cryptographic primitives: hash functions, digital signatures, and their properties
- Blockchain structure: blocks, chains, Merkle trees, and proof of work
- Consensus: proof of work, proof of stake, and Byzantine fault tolerance
- Permissioned versus permissionless designs
- Consensus in practice: Tendermint, HotStuff, and the finality guarantees
- Smart contract languages: Solidity, Rust-based chains, and their models
- Gas, fees, and resource pricing
- Transaction throughput and the scaling problem
- Layer 2: channels, rollups, and validity proofs
- Privacy: zero-knowledge proofs, mixers, and confidential transactions
- Wallet and key management
- Cross-chain interoperability
- Governance mechanisms
- Non-fungible tokens and the speculation around them

**Hands-on exercise.** Implement a blockchain from scratch: blocks, Merkle roots, proof-of-work with difficulty adjustment, and a simple transaction ledger. Then write a smart contract for a marketplace escrow and identify its vulnerability classes.

**Resources.**
- [Bitcoin whitepaper](https://bitcoin.org/bitcoin.pdf)
- [Ethereum whitepaper](https://ethereum.org/en/whitepaper/)
- [Mastering Ethereum](https://github.com/ethereumbook/ethereumbook) — free book
- [MIT 6.5840 Distributed Systems](https://pdos.csail.mit.edu/6.5840/schedule.html) — the consensus foundation
- [Zcash whitepaper (zk-SNARKs)](https://z.cash/technology/)
- [Hyperledger Fabric docs](https://hyperledger-fabric.readthedocs.io/)

## Introduction to Web3 and Blockchain

**What it is.** The developer-facing overview of the Web3 stack: how applications are structured, how wallets and transactions work, and how to build on a chain. Broader and more practical than the systems course above.

**What you should be able to do afterwards.**
- Build a decentralised application end to end
- Integrate a wallet connection and sign transactions correctly
- Explain token standards and when to use each
- Reason about gas costs and design for them

**Core topics.**
- Ethereum architecture: accounts, transactions, gas, and the EVM
- The EVM and its execution model
- Solidity: types, storage, and contract design
- Token standards: ERC-20, ERC-721, ERC-1155
- Decentralised finance: lending, exchanges, and stablecoins
- Decentralised exchanges and automated market makers
- Wallet integration and the signing flow
- Frontend interaction: ethers.js, viem, wagmi
- IPFS and content addressing
- Testing: local chains, forks, and property-based testing
- Deployment across chains
- Gas optimisation patterns
- Security considerations in client-side code

**Hands-on exercise.** Build a full decentralised application: a contract for tokenised listings with escrow, a frontend that connects a wallet, and a test suite that runs against a local chain. Include a security review of your own contract.

**Resources.**
- [Solidity documentation](https://docs.soliditylang.org/)
- [The Complete Guide to Smart Contracts](https://soliditybook.xyz/)
- [Ethereum.org developer docs](https://ethereum.org/en/developers/docs/)
- [ethers.js documentation](https://docs.ethers.org/)
- [wagmi documentation](https://wagmi.sh/)
- [Foundry book](https://getfoundry.sh/) — the modern Solidity toolchain
- [Ethereum Gas and Fees](https://ethereum.org/en/developers/docs/gas/)

## Banking in Web3: Metaverse, DeFi, NFTs and beyond

**What it is.** How banks are responding to Web3: digital assets, tokenised deposits, stablecoins, and the reshaping of payments and settlement. The course that connects the crypto world to the traditional financial system it is colliding with.

**What you should be able to do afterwards.**
- Explain tokenised deposits and how they differ from stablecoins
- Reason about the regulatory perimeter around digital assets
- Describe how on-chain settlement changes treasury operations
- Evaluate a bank's Web3 strategy critically

**Core topics.**
- Digital asset landscape: what banks are issuing and why
- Tokenised deposits and tokenised money market funds
- Stablecoins as settlement instruments and their regulatory treatment
- Distributed ledger technology in wholesale payments
- The Metaverse as a commercial space, and where the money is
- NFTs: the speculation, and the genuine use cases in 2026
- DeFi: what it offers, and what happened when it did not
- On-chain and off-chain collateral
- Custody and key management in a bank setting
- Money laundering and travel rule
- Regulatory perimeter: Hong Kong, Singapore, the EU, and the US
- Institutional infrastructure: the build versus buy question
- Governance and how token-based communities make decisions

**Resources.**
- [BIS annual economic reports on digital currencies](https://www.bis.org/publ/arpdf/ar2023e3.htm)
- [HKMA Project Ensemble](https://gov.hkma.hk/eng/key-functions/international-financial-centre/fintech/central-bank-digital-currency/index.html) — the tokenised-money sandbox, now in its pilot phase
- [HKMA tokenised deposits announcements](https://www.hkma.gov.hk/eng/news-and-media/press-releases/)
- [World Economic Forum digital assets reports](https://www.weforum.org/publications/digital-assets/)
- [IMF digital currency work](https://www.imf.org/en/Topics/fintech)

## Visualization for AI and Web3 Analytics

**What it is.** How to make the data legible: the overlap between visual design, statistical honesty, and the specific difficulties of analysing on-chain and financial time series.

**What you should be able to do afterwards.**
- Choose an appropriate chart for a data type and a question
- Apply perceptual principles so a chart is read correctly
- Visualise high-dimensional and temporal data without misleading
- Build an interactive dashboard that answers a question rather than displaying everything

**Core topics.**
- Visual encoding channels and perceptual effectiveness
- Chart selection by data type and analytical task
- Colour: categorical, sequential, diverging, and accessibility
- Aggregation and the danger of default binning
- Time series visualisation: seasonality, anomalies, and uncertainty bands
- Distributions: histograms, beeswarms, and why histograms lie
- High-dimensional data: dimensionality reduction for display
- Geospatial visualisation
- Network and graph visualisation
- Interactive dashboards: filters, brushing, and linked views
- Visualising uncertainty
- Animated and small-multiple designs
- The dark pattern of misleading visualisation
- Storytelling with data: annotation, sequencing, and focus

**Hands-on exercise.** Build a dashboard for on-chain market activity: daily transaction volume by category, wallet concentration over time, and flow between major entities. Design it so a reader without domain knowledge can draw the correct conclusion, and test that by showing it to someone outside the field.

**Resources.**
- [Data Visualization: Principles and Practice (Telea)](https://www.cs.rug.nl/svcg/DataVisualizationBook/) — free slides for the whole book, split into spatial and information visualisation sets
- [MIT 6.859 / 6.872 Visualization](https://vis.csail.mit.edu/classes/6.859/)
- [Data Visualization: A Practical Introduction (free online)](https://ncase.me/)
- [From Data to Viz](https://www.data-to-viz.com/) — the decision tree
- [Observable Plot documentation](https://observablehq.com/plot/)
- [Vega-Lite documentation](https://vega.github.io/vega-lite/docs/)
- [Fundamentals of Data Visualization (free online)](https://clauswilke.com/dataviz/)

## Topic in Financial Computing

**What it is.** A research seminar on current work in computational finance. Read recent papers, present, and argue.

**How to use it well.** Pick papers on the area you want to be known for. The paper reviews become the foundation of a conference talk or an industry interview later.

**Resources.**
- [arXiv q-fin listings](https://arxiv.org/list/q-fin/recent)
- [Journal of Finance](https://onlinelibrary.wiley.com/journal/15406261)
- [Journal of Financial Econometrics](https://academic.oup.com/jfec)
- [Quantitative Finance journal](https://www.tandfonline.com/journals/quantfin)
- [AQR Insights](https://www.aqr.com/Insights) — free research library

---

**Continue reading.** [Structure and Streams](../structure/) · [Data and Systems](../data-systems/) · [Projects](../../projects/)
