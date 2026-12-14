# Awesome-Real-Time-Decisioning-Recommendations

# Top Real-Time Decisioning & Recommendations Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Next-Best-Action, Personalization Engines & Self-Hosted Recommendation Systems*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Real-Time Decisioning & Recommendations**. These tools evaluate customer context, behavior, and business rules in milliseconds to select the next-best action, offer, or content—turning live interaction signals into personalized experiences rather than waiting for overnight batch scores.

**Examples** include Oracle Real-Time Decisions, FICO Decision Management, Pega Customer Decision Hub, Algolia Recommend, Dynamic Yield, Bloomreach, Braze, Insider, Kameleoon, Optimizely, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This is a category where **open-source coverage is fragmented and early-stage**. The search results surface several promising self-hosted projects—**PersonaFlux AI** (Redis Streams-based personalization with rule evaluation) , **EdgePersona** (multi-armed bandits with Bayesian A/B testing) , **Veyra** (sub-30ms cold-to-warm recommendation engine) , and **Contextual Bandit Offer Recommendation** (Thompson Sampling with backtesting) —but all are alpha or early-production projects with small communities. No open-source project matches Pega's omnichannel decision orchestration or FICO's stateful real-time profiling at enterprise scale. Organizations seeking a self-hosted Pega CDH alternative will find building blocks, not a turnkey platform.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Real-Time Decisions (RTD)](https://www.oracle.com/middleware/technologies/real-time-decisions.html)**  
  Adaptive decision server combining rules and predictive analytics for real-time enterprise decision management. Continuously learns from business process transactions and optimizes each transaction via self-adjusting models. J2EE-based architecture for SOA integration . Best for organizations already on Oracle middleware stacks.

- **[FICO Decision Management](https://www.fico.com/)**  
  Decision intelligence platform recognized as a Leader by Gartner, IDC, and Forrester. Features **stateful real-time profiling** that synthesizes interactions continuously rather than treating each decision as stateless, with sub-millisecond latency for high-volume fraud detection . The benchmark for regulated, auditable decisioning at scale.

- **[Pega Customer Decision Hub](https://www.pega.com/products/decision-hub)**  
  Omnichannel decisioning engine that evaluates thousands of candidate actions in milliseconds to deliver next-best-actions across web, mobile, email, and agent channels. Self-learning Adaptive Decision Manager detects behavior changes in real time. Named a Leader in Forrester's Real-Time Interaction Management (RTIM) .

- **[Algolia Recommend](https://www.algolia.com/)**  
  Recommendation API focused on e-commerce and content discovery; leverages Algolia's search infrastructure for related products, frequently-bought-together, and personalized suggestions.

- **[Dynamic Yield (Mastercard)](https://www.dynamicyield.com/)**  
  Personalization and experimentation platform for web and mobile; supports real-time audience segmentation and algorithmic recommendations.

- **[Bloomreach](https://www.bloomreach.com/)**  
  Commerce experience platform with AI-driven product recommendations and personalized search; focused on e-commerce conversion optimization.

- **[Braze](https://www.braze.com/)**  
  Customer engagement platform with real-time decisioning for cross-channel messaging; selects next-best-message and offer per user across push, email, and in-app.

- **[Insider](https://useinsider.com/)**  
  Cross-channel personalization and decisioning platform; combines predictive segmentation with real-time recommendations for web, app, and messaging.

- **[Kameleoon](https://www.kameleoon.com/)**  
  Experimentation and personalization platform with AI-driven targeting; supports feature flags, A/B testing, and real-time content adaptation.

- **[Optimizely](https://www.optimizely.com/)**  
  Digital experience platform combining experimentation, feature management, and personalization; real-time decisioning for content and feature delivery.

## Open-Source GitHub Projects

- **[PersonaFlux AI](https://github.com/Sastik/persona-flux-ai)**  
  Production-grade, microservices-based personalization engine that tracks user behavior in real time and processes events asynchronously through Redis Streams. Architecture includes API Gateway (Node.js), Event Service, Decision Engine (FastAPI worker with rule evaluation and caching), and Notification Service. Ships with a JavaScript SDK for click tracking and a rules table for triggers like "Pricing page viewed ≥ 2× → show 15% discount." Docker Compose deployment with PostgreSQL and Redis . **Best for**: teams wanting a self-hosted, event-driven personalization skeleton with clear service boundaries.

- **[EdgePersona](https://github.com/Crynge/EdgePersona)**  
  Python real-time cross-channel personalization engine and edge CDP (MIT). Features **deterministic + DBSCAN identity resolution** (92–95% match rate), AST-based segment rule engine (<1ms evaluation), **multi-armed bandits** (Thompson Sampling + UCB1), and Bayesian A/B testing with sequential stopping. Redis-backed profile store with <5ms read latency; FastAPI server . **Best for**: edge deployments where identity resolution and bandit-based experimentation are needed together.

- **[Veyra](https://pypi.org/project/veyra-recsys/)**  
  Domain-agnostic **cold-to-warm recommendation engine** claiming **sub-30ms latency** (alpha, v0.1.x). Offline stack trains ContentVAE + TwoTower retriever + LightGBM ranker and exports ONNX models with <1e-5 drift verification. Online serving uses FastAPI + Redis + Qdrant with vectorized MMR re-ranking and epsilon-greedy exploration. Runs on a laptop with ~1.2 GB RAM for the MovieLens quickstart . **Best for**: streaming media and e-commerce recommendation where cold-start items need representation without interaction history.

- **[Contextual Bandit Offer Recommendation](https://github.com/Vishai/contextual-bandit-offer-recommendation)**  
  Real-time offer recommendation with **Bayesian Thompson Sampling** and SQL feature pipelines. Includes FastAPI service on Docker/AWS, automated retraining, offline policy evaluation (doubly robust), and backtesting against random, greedy, and UCB baselines. Reports **p99 decision latency of 5.84 ms** in-process, against a 100 ms target. Backtest on synthetic ground truth showed **+12.4% revenue per user** vs. rule-based targeting, with the bandit discovering a new offer mid-run that rules never tried . **Best for**: teams wanting a rigorously evaluated bandit implementation with production-ready monitoring patterns.

- **[Cine Rec Engine](https://pypi.org/project/cine-rec-engine/)**  
  Content-based recommendation engine for movies and series, extracted from a production self-hosted system (v0.15.2). PostgreSQL in, ranked titles out, zero external calls on the hot path. Uses a **22-feature scorer with learned weights**. Includes HTTP API (`/similar`, `/for-user`, `/page`), saga advancement, and per-user filtering . **Best for**: media catalog recommendations where content similarity (auteur signals, keywords, plot) matters more than collaborative filtering.

### Additional Strong Open-Source Options

- **SearchRec** — E-commerce recommendation engine (v0.1.0) built on item-item collaborative filtering. Tracks click sessions, computes cosine similarity over co-click matrices, and serves "you may also like" recommendations via FastAPI. Includes an admin dashboard for visualizing the model . **Caveat**: Alpha-stage, SQLite-backed; suited for small catalogs rather than enterprise scale.

**Frameworks for building custom systems**: For **event-driven personalization with rule triggers**, **PersonaFlux AI** provides a microservices skeleton with Redis Streams and a Decision Engine worker . For **identity resolution plus bandit experimentation at the edge**, **EdgePersona** combines CDP capabilities with Thompson Sampling . For **cold-start recommendation in media/e-commerce**, **Veyra**'s ContentVAE + TwoTower architecture addresses items without interaction history . For **rigorously evaluated offer selection**, the **Contextual Bandit** repository demonstrates Thompson Sampling with backtesting and monitoring patterns that most open-source projects lack . None of these match Pega's omnichannel orchestration or FICO's stateful real-time profiling—open-source gives you algorithms and service patterns, not the enterprise decisioning platform.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Open-source real-time decisioning is early-stage**: Veyra is alpha (v0.1.x, APIs may change) ; SearchRec is v0.1.0 ; PersonaFlux and EdgePersona are community projects with small maintainer teams. Evaluate maturity against your risk tolerance before production deployment.
- **Decisioning vs. recommendation vs. experimentation**: Oracle RTD and FICO are **decision engines** for regulated business rules (credit, fraud). Pega CDH is an **omnichannel next-best-action orchestrator**. Veyra and Cine Rec are **recommendation engines** for content/item similarity. EdgePersona and Contextual Bandit are **experimentation/offer selection** systems. These solve different problems and are not interchangeable.
- **Benchmark claims from open-source projects are self-reported**: Veyra's sub-30ms and Contextual Bandit's 5.84ms p99 are from project documentation and synthetic evaluations, not independent testing . Test against your workload and hardware.
- **Licensing varies**: EdgePersona is MIT . Veyra, PersonaFlux, Cine Rec, and Contextual Bandit license terms should be verified on their repositories before commercial use.

---

**Made for personalization engineers, product teams, and architects evaluating real-time decisioning and recommendation infrastructure.**  
Let's be honest about the gap between enterprise decisioning platforms and open-source building blocks.
