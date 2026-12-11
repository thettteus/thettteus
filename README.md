# Hi, I'm Mateus.

**Senior Software Engineer · Product Engineering · AI Systems**

I build products and the systems behind them, especially the parts that become
important after the AI demo works: reliability, evaluation, observability,
performance, recovery, and product UX.

I work across product, frontend, backend, data, and infrastructure. I like
owning the full problem: understanding what users need, making the technical
trade-offs, shipping, and staying around when something breaks.

Lately, much of my work has focused on **production AI systems**, **data-heavy
B2B software**, and **developer tooling**. My current side project, WEE, is an
attempt to make AI-powered engineering workflows easier to run, inspect,
evaluate, and trust.

[Portfolio](https://mattbuilds.io) ·
[LinkedIn](https://linkedin.com/in/mateuspdasilva) ·
[Email](mailto:mateuspdasilva369@gmail.com)

---

## At VE3.

I'm a Senior Product Engineer at VE3, where I help build a multi-tenant
supply-chain and data platform used by enterprise customers.

I joined as an intern and grew into a senior role through three promotions,
working directly with leadership, stakeholders, and users. My work spans product
engineering, AI systems, data infrastructure, performance, and operations.

A few things I've worked on:

- **Production AI analytics:** Helped build a commercial analytics assistant
  using LangGraph, domain-specialist agents, and internal tools. It combines
  pgvector RAG, guarded text-to-SQL over Parquet and DuckDB, and human
  clarification. I own much of its reliability, evaluation, and data layer.

- **AI reliability:** Built structured validation, targeted agent retries,
  numerical grounding against source data, conversation replay, model tracing,
  and extensive automated regression coverage for LLM-powered features.

- **Deterministic grounding:** Moved numbers, tables, series, and fixed-rule
  calculations out of the LLM and into code. Every figure in an answer is
  checked against source data, and business and period constraints are validated
  before a query runs.

- **Evaluation and releases:** Built the evaluation workflow behind AI
  releases. It runs repeatable customer scenarios with expected outcomes,
  compares versions and models by agent role, tracks cost and latency, and
  produces reviewable reports and versioned changelogs.

- **AI data layer:** Diagnosed memory and query-performance problems in
  serverless data workflows and designed aggregated views and access patterns
  that made analytical queries substantially cheaper and faster.

- **Performance:** Improved high-traffic customer workflows through PostgreSQL
  optimization and query redesign.

- **Data systems:** Built infrastructure for forecasting workflows over large
  datasets, together with Go and Python services and Polars-based planning
  pipelines.

- **Product UX:** Introduced spreadsheet-style interactions into complex
  planning screens because users needed the speed and familiarity of Excel.

- **Operations:** Built monitoring and alerting with Prometheus, Grafana, and
  CloudWatch, and helped operate production systems through their full
  lifecycle.

## Selected work.

### [Workflow Execution Engine (WEE)](https://github.com/thettteus/workflow-execution-engine)

**A Go runtime for engineering workflows where AI does some of the work, but
the system keeps execution inspectable and under control.**

I started WEE to explore what production-grade AI workflows need beyond a model
call. It combines AI Workers with deterministic tools in versioned workflows
that can be run, inspected, replayed, and evaluated.

The engine currently supports:

- dependency-driven DAG execution with parallel branches, conditional edges,
  retries, cancellation, and resume;
- local and hosted model providers through a common interface;
- token, cost, duration, and retry budgets;
- structured output validation and explicit context policies;
- content-addressed artifacts and a hash-chained event log;
- replayable executions for audit and debugging;
- human approval checkpoints before sensitive mutations;
- counterfactual model evaluation on the same recorded inputs;
- a React Flow editor, live execution UI, CLI, and Go SDK.

One proof compares candidate models against a reference model across **19 real
pull requests**, recording agreement, contract validity, cost, latency, and
independent human labels.

The project is deliberately focused on the layer between:

> “The model returned an answer.”

and:

> “We can safely use this result in an engineering process.”

`Go` · `TypeScript` · `React` · `React Flow` · `JSON Schema` ·
`HTTP/WebSocket` · `OpenAI API` · `Anthropic API` · `Docker`

*Status: active local/self-hosted project under development; no tagged public
release yet.*

---

### [Plan Patagonia](https://planpatagonia.com)

**A travel-planning product I co-founded and built from zero to one. Live in
production.**

I own the product UX, architecture, full-stack implementation, and
infrastructure. It includes a multilingual destination and operator directory,
admin tools, partner attribution, and lead-generation infrastructure.

One of my favorite parts is the **weather-probability engine**. It uses roughly
**35 years of ERA5 historical weather data** to show transparent,
goal-specific probabilities for experiences such as seeing Fitz Roy clearly at
sunrise.

I built its ingestion pipeline and evaluation harness with pre-registered
backtesting, calibration checks, and uncertainty intervals. It is designed to
communicate historical probabilities, not pretend to produce perfect forecasts.

`TypeScript` · `Next.js 16` · `React 19` · `Prisma 7` · `Neon Postgres` ·
`Vercel` · `Cloudflare R2` · `Sentry` · `better-auth` · `next-intl` ·
`MapLibre` · `Zod` · `ERA5`

*Available in English, Spanish, and Portuguese. LLM-assisted itinerary
planning is still in development.*

---

### [Kafka Go SDK](https://github.com/thettteus/go-kafka-sdk)

**A small, opinionated Go wrapper around `confluent-kafka-go`.**

I built it to reduce repetitive producer and consumer setup in event-driven
services.

It provides:

- a shared message type;
- configurable Kafka settings;
- context-aware consumption;
- batching;
- asynchronous delivery-report handling;
- a goroutine-based consumer pool;
- race-enabled tests;
- CI integration tests against Kafka.

`Go` · `Apache Kafka` · `confluent-kafka-go` · `librdkafka / CGO` ·
`Docker Compose` · `GitHub Actions` · `golangci-lint`

*Open source, MIT-licensed, with tagged pre-1.0 releases.*

## How I tend to work.

I care about the space between a technically interesting idea and a product
that people can actually use.

That usually means:

- starting from the user or operational problem;
- making the system observable before making it clever;
- measuring real behavior instead of relying only on demos;
- treating cost, latency, and failure modes as product concerns;
- keeping recovery paths explicit;
- building interfaces that make complex systems understandable;
- leaving enough evidence behind to explain what happened later.

I enjoy systems with real constraints: messy data, ambiguous requirements,
expensive operations, multiple stakeholders, unreliable dependencies, and users
who have already invented their own workaround in a spreadsheet.

## Across the stack.

My core is **Go, TypeScript, Python, React, PostgreSQL, and AWS**.

I work across product engineering, distributed systems, data platforms, applied
AI, evaluation, observability, and developer tooling.

<details>
<summary>Explore the full stack</summary>

### Languages

Go, TypeScript, Python, JavaScript, SQL, PHP

### Frontend and product UI

React, Next.js, React Server Components, Server Actions, Vite, React Flow,
Tailwind CSS, shadcn/ui, Recharts, MapLibre, next-intl

### Backend and APIs

Node.js, FastAPI, Flask, REST APIs, microservices, background workers,
serverless functions, SDKs, workflow orchestration

### Databases and data engineering

PostgreSQL, MySQL, Redis, Prisma, Neon Postgres, pgvector, DuckDB, Parquet,
Polars, SQL query optimization, data modeling, data pipelines

### Distributed systems and messaging

Apache Kafka, confluent-kafka-go, librdkafka, AWS SQS, event-driven
architectures, Go concurrency, DAG scheduling, HTTP/WebSocket, asynchronous
processing

### Applied AI and agents

LangGraph, LangChain, OpenAI API, Anthropic API, multi-agent orchestration,
RAG, embeddings, tool calling, guarded text-to-SQL, structured outputs,
contextual memory, human-in-the-loop workflows, MCP

### AI reliability and evaluation

LangSmith, Pydantic, JSON Schema, sqlglot, tiktoken, numerical grounding,
real-data comparisons, conversation replay, scripted evals with answer keys,
per-role model comparison, token and cost tracking, latency tracing

### Cloud and infrastructure

AWS Lambda, ECS, S3, RDS, SQS, API Gateway, Docker, Docker Compose,
Kubernetes, Terraform, Vercel, Cloudflare R2, Linux, Bash, CI/CD, GitHub Actions

### Observability and operations

Prometheus, PromQL, Grafana, Node Exporter, CloudWatch, Sentry, custom
instrumentation, alerting, incident response

### Testing and quality

go test, Go race detector, pytest, Jest, Vitest, React Testing Library,
Playwright, Selenium, integration testing, automated regression testing

### Security and authentication

Keycloak, JWT/OIDC, better-auth, access and secrets management, penetration
test remediation, application hardening, threat modeling

### Statistical and weather data

ECMWF ERA5 reanalysis, climatology, backtesting, Brier scores, reliability
curves, bootstrap intervals, Wilson intervals

</details>

## Beyond the keyboard.

I'm from southern Brazil and currently based in Vancouver.

Away from the keyboard, I'm usually thinking about mountains, travel, or how
to make an overcomplicated product simpler.
