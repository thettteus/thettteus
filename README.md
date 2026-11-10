# Hi, I'm Mateus.

**Senior Product Engineer · AI Systems · Distributed Systems**

I build products and the systems behind them, from the first messy requirements to production.

[Portfolio](https://mattbuilds.io) · [LinkedIn](https://linkedin.com/in/mateuspdasilva) · [GitHub](https://github.com/thettteus) · [Email](mailto:mateuspdasilva369@gmail.com)

---

I'm a software engineer with **5+ years of experience** across product, frontend, backend, data, and infrastructure. I like owning the full problem: understanding what users need, making the technical trade-offs, shipping, and staying around when something breaks.

Lately, much of my work has been on **production AI systems**, **data-heavy B2B software**, and **developer tooling**. I care about the details that don't fit into a demo: query performance, recovery paths, observability, model evaluation, and interfaces people actually want to use.

## At VE3.

I'm a **Senior Product Engineer** at VE3, where I help build a multi-tenant supply-chain and data platform serving **30+ enterprise customers**. I joined as an intern and grew into a senior role through three promotions, working directly with leadership, stakeholders, and users.

A few things I've worked on:

- **Production AI analytics:** Built and operate a multi-tenant commercial analytics assistant with **LangGraph**, **7 domain-specialist agents**, and ~25 tools. It combines **pgvector RAG**, guarded text-to-SQL, human clarification, and code-based calculations over enterprise data.
- **AI reliability:** Added structured validation, targeted agent retries, numerical grounding against source data, **LangSmith** tracing, real-data A/B comparisons, conversation replay, and **459 automated offline tests with mocked LLM calls**.
- **Performance:** Improved a high-traffic customer workflow by **75%** through PostgreSQL optimization. Separately, reduced query cost by approximately **50×** in a heavily used dashboard.
- **Data systems:** Built infrastructure executing **25+ forecasting models** over millions of records, along with Go/Python services and Polars-based planning pipelines.
- **Product UX:** Brought spreadsheet-style interactions into complex planning screens because users needed the speed and familiarity of Excel.
- **Operations:** Built monitoring and alerting with **Prometheus, Grafana, and CloudWatch**, and helped operate the platform through roughly **three years without unplanned production downtime**.

## Selected work.

### [Plan Patagonia](https://planpatagonia.com)

**A travel-planning product I co-founded and built from zero to one. Live in production.**

I own the digital product's UX, architecture, full-stack implementation, and infrastructure. It includes a multilingual destination and operator directory, admin tools, partner attribution, and lead infrastructure.

One of my favorite parts is the **weather-probability engine**: it uses roughly **35 years of ERA5 historical weather data** to show transparent, goal-specific odds for experiences such as seeing Fitz Roy clearly at sunrise. I built its ingestion pipeline and evaluation harness, including pre-registered backtesting, calibration checks, and uncertainty intervals. It's designed to communicate historical probabilities, not promise accurate forecasts.

`TypeScript` · `Next.js 16 (RSC / Server Actions)` · `React 19` · `Prisma 7` · `Neon Postgres` · `Vercel` · `Cloudflare R2` · `Sentry` · `better-auth` · `next-intl` · `MapLibre` · `Zod` · `ERA5`

*Available in English, Spanish, and Portuguese. LLM-assisted itinerary planning is still in development.*

---

### [Workflow Execution Engine (WEE)](https://github.com/thettteus/workflow-execution-engine)

**A Go runtime for workflows where AI does some of the work, but the engine stays in control.**

WEE turns engineering processes into versioned, inspectable workflows. It has dependency-driven DAG scheduling, schema-enforced model outputs, explicit context policies, retries, persistent execution state, replay, content-addressed artifacts, cost budgets, and approval checkpoints for sensitive operations.

I also built a **React Flow editor**, live execution UI, CLI, and Go SDK around the same workflow model. One example defines a **21-node code-review/autofix workflow** with 7 model workers and 14 deterministic tool nodes.

`Go` · `TypeScript` · `React` · `React Flow` · `JSON Schema` · `HTTP/WebSocket` · `OpenAI API` · `Anthropic API` · `Docker`

*Status: working local/self-hosted project under active development; no tagged public release yet.*

---

### [Kafka Go SDK](https://github.com/thettteus/go-kafka-sdk)

**A small, opinionated Go wrapper around `confluent-kafka-go`.**

I built it to cut repetitive producer/consumer setup in event-driven services. It provides a shared message type, configurable Kafka settings, context-aware consumption, batching, an asynchronous delivery-report handler, and a goroutine consumer pool. The repository includes race-enabled tests and CI integration tests against Kafka.

`Go` · `Apache Kafka` · `confluent-kafka-go` · `librdkafka / CGO` · `Docker Compose` · `GitHub Actions` · `golangci-lint`

*Open source, MIT-licensed, with tagged pre-1.0 releases.*

## Across the stack.

My core is **Go, TypeScript, Python, React, PostgreSQL, and AWS**. I work across the rest of this stack depending on the product, system, or infrastructure problem.

<details>
<summary>Explore the full stack</summary>

- **Languages:** Go, TypeScript, Python, JavaScript, SQL, PHP
- **Frontend & product UI:** React, Next.js, React Server Components, Server Actions, Vite, React Flow, Tailwind CSS, shadcn/ui, Recharts, MapLibre, next-intl
- **Backend & APIs:** Node.js, FastAPI, Flask, REST APIs, microservices, background workers, serverless functions, SDKs, workflow orchestration
- **Databases & data engineering:** PostgreSQL, MySQL, Redis, Prisma, Neon Postgres, pgvector, DuckDB, Parquet, Polars, SQL query optimization, data modeling and pipelines
- **Distributed systems & messaging:** Apache Kafka, confluent-kafka-go / librdkafka, AWS SQS, event-driven architectures, Go concurrency, DAG scheduling, HTTP/WebSocket, asynchronous processing
- **Applied AI & agents:** LangGraph, LangChain, OpenAI API, Anthropic / Claude API, multi-agent orchestration, RAG, embeddings, tool calling, guarded text-to-SQL, structured outputs, contextual memory, human-in-the-loop workflows, MCP
- **AI reliability & evaluation:** LangSmith, Pydantic, JSON Schema, sqlglot, tiktoken, numerical grounding, real-data A/B comparisons, conversation replay, token/cost tracking, latency tracing
- **Cloud & infrastructure:** AWS (Lambda, ECS, S3, RDS, SQS, API Gateway), Docker, Docker Compose, Kubernetes, Terraform, Vercel, Cloudflare / R2, Linux, Bash, CI/CD, GitHub Actions
- **Observability & operations:** Prometheus, PromQL, Grafana, Node Exporter, CloudWatch, Sentry, custom instrumentation, alerting, incident response
- **Testing & quality:** go test, Go race detector, pytest, Jest, Vitest, React Testing Library, Playwright, Selenium, integration testing, automated regression testing
- **Security & authentication:** Keycloak, JWT / OIDC, better-auth, access and secrets management, pentest remediation, application hardening, threat modeling
- **Statistical & weather data:** ECMWF ERA5 reanalysis, climatology, backtesting, Brier scores, reliability curves, bootstrap and Wilson intervals

</details>

## Beyond the keyboard.

I'm from southern Brazil and currently based in Vancouver. Away from the keyboard, I'm usually thinking about mountains, travel, or how to make an overcomplicated product simpler.
