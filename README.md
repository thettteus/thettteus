<p align="center">
  <a href="#work">Work</a> &nbsp; · &nbsp;
  <a href="#experience">Experience</a> &nbsp; · &nbsp;
  <a href="#stack">Stack</a> &nbsp; · &nbsp;
  <a href="#about">About</a>
</p>

<a href="https://mattbuilds.io">
  <img src="assets/profile_pic.avif" alt="Portrait of Mateus" width="144">
</a>

<p>
  <a href="https://mattbuilds.io"><kbd>&nbsp;mattbuilds.io ↗&nbsp;</kbd></a>
  <a href="https://linkedin.com/in/mateuspdasilva"><kbd>&nbsp;LinkedIn ↗&nbsp;</kbd></a>
  <a href="mailto:mateuspdasilva369@gmail.com"><kbd>&nbsp;Ask me anything ✉&nbsp;</kbd></a>
</p>

<h1>Hi, I’m Mateus. <img src="assets/verified.svg" alt="Verified" width="22" height="22"></h1>

<p><b>Senior Product Engineer</b> · Full stack · Applied AI · Design engineering · Vancouver, BC</p>

<p>
  5+ years taking products from a CEO’s first brief to production.
  I ship AI agents, data pipelines and the interfaces people use every day,
  and I stick around when things break.
</p>

<br>

<h2><a id="work"></a>Selected work.</h2>

<p><sub>Expand a project to see the details. Select its preview to visit it.</sub></p>

<details open>
  <summary><b>&nbsp;Yesward</b>&nbsp;&nbsp;<sub>01 · product engineer &amp; designer · current work</sub></summary>
  <br>
  <a href="https://yesward.vercel.app/en">
    <img src="assets/yesward.avif" alt="Yesward: an interactive funnel and a revenue calculator for service businesses" width="100%">
  </a>
  <p>The design problem: explain why a campaign can get clicks but few enquiries, without a sales pitch. An <b>interactive funnel</b> shows how many people remain at each step, from ad click to form submission. A <b>revenue calculator</b> changes one conversion rate while traffic, close rate and customer value stay fixed. Built in <b>eight languages</b>.</p>
  <p><a href="https://yesward.vercel.app/en"><kbd>&nbsp;Visit Yesward ↗&nbsp;</kbd></a> &nbsp;<sub>Example figures on the site are illustrative.</sub></p>
</details>

<details>
  <summary><b>&nbsp;WEE</b>&nbsp;&nbsp;<sub>02 · creator · open source</sub></summary>
  <br>
  <a href="https://github.com/thettteus/workflow-execution-engine">
    <img src="assets/wee.avif" alt="Workflow Execution Engine: a Go runtime for AI workflows you can audit" width="100%">
  </a>
  <p>A Go runtime for AI workflows that stay inspectable and under control. I validated a <b>21-step workflow</b>: 7 model workers and 14 deterministic steps that review code, propose and verify fixes, run tests and open a reviewable PR. One proof compares models across <b>19 real pull requests</b>.</p>
  <p>Budgets for tokens, cost and time · replay · schema-checked outputs · hash-chained event log · human approval before sensitive changes · React Flow editor, CLI and Go SDK in a single static binary.</p>
  <p><a href="https://github.com/thettteus/workflow-execution-engine"><kbd>&nbsp;GitHub ↗&nbsp;</kbd></a></p>
</details>

<details>
  <summary><b>&nbsp;Plan Patagonia</b>&nbsp;&nbsp;<sub>03 · co-founder · live</sub></summary>
  <br>
  <a href="https://planpatagonia.com">
    <img src="assets/plan_patagonia.avif" alt="Plan Patagonia: plan your trip to Patagonia" width="100%">
  </a>
  <p>Travel planning built from zero to one. Its weather engine turns <b>~35 years of ERA5 data</b> into honest odds, like seeing Fitz Roy clear at sunrise, with backtesting and calibration checks. I own the UX, architecture, code and infrastructure. Itinerary planning with LLMs is still in development.</p>
  <p><a href="https://planpatagonia.com"><kbd>&nbsp;Visit Plan Patagonia ↗&nbsp;</kbd></a></p>
</details>

<details>
  <summary><b>&nbsp;go-kafka-sdk</b>&nbsp;&nbsp;<sub>04 · creator · open source</sub></summary>
  <br>
  <a href="https://github.com/thettteus/go-kafka-sdk">
    <img src="assets/go-kafka-sdk.png" alt="go-kafka-sdk: one shared SDK for Kafka producers and consumers in Go" width="100%">
  </a>
  <p>A small Go wrapper around <code>confluent-kafka-go</code>, so services stop rewriting producer and consumer setup. Batching, a consumer pool, race-tested, CI against real Kafka. MIT, tagged pre-1.0 releases.</p>
  <p><a href="https://github.com/thettteus/go-kafka-sdk"><kbd>&nbsp;GitHub ↗&nbsp;</kbd></a></p>
</details>

<br>

<h2><a id="experience"></a>Impact at VE3.</h2>

<p>I joined VE3 as an intern and grew into a Senior Product Engineer role. I work directly with planners, customer teams and the CEO to improve the platform planners use to manage supply chains.</p>

<h3>Less waiting for planners.</h3>
<p>I optimized PostgreSQL queries on the platform’s busiest screen. It loads faster for planners and costs less to run.</p>

<h3>Clearer pricing decisions.</h3>
<p>I built spreadsheet-style planning screens where teams can set rules for which price takes priority when several apply.</p>

<h3>AI answers checked against customer data.</h3>
<p>I built checks that compare the analytics assistant’s calculations with source data. Before each release, we replay customer questions to catch errors and track response time and cost.</p>

<h3>Forecasts for planning teams.</h3>
<p>I built the service that runs forecasting models and mapped SAP data into the tools teams use for sales and operations planning.</p>

<h3>Reliable access to the platform.</h3>
<p>I set up alerts for critical processes and handled releases and incident response. That work helped keep the platform running for years without unplanned downtime.</p>

<p><sub>Before VE3, I built web apps, APIs and databases that replaced manual work for small businesses.</sub></p>

<br>

<h2><a id="stack"></a>What I build with.</h2>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stack_dark.png">
  <img src="assets/stack_light.png" alt="Stack diagram: interface, API, AI and data layers, with tests, observability and infrastructure underneath. Filled boxes are daily drivers." width="100%">
</picture>

<details>
  <summary><b>Full stack list</b></summary>
  <br>
  <table>
    <tr><td valign="top"><sub>Languages</sub></td><td>Go, TypeScript, Python, JavaScript, SQL, PHP</td></tr>
    <tr><td valign="top"><sub>Frontend</sub></td><td>React, Next.js, Server Components, Vite, React Flow, Tailwind CSS, shadcn/ui, Recharts, MapLibre, next-intl</td></tr>
    <tr><td valign="top"><sub>Backend</sub></td><td>Node.js, FastAPI, Flask, REST, microservices, workers, serverless, SDKs, workflow orchestration</td></tr>
    <tr><td valign="top"><sub>Data</sub></td><td>PostgreSQL, MySQL, Redis, Prisma, Neon, pgvector, DuckDB, Parquet, Polars, Kafka, SQS</td></tr>
    <tr><td valign="top"><sub>AI</sub></td><td>LangGraph, LangChain, LangSmith, OpenAI and Anthropic APIs, RAG, embeddings, tool calling, text-to-SQL, structured outputs, MCP, code agents, MLX</td></tr>
    <tr><td valign="top"><sub>Evaluation</sub></td><td>Pydantic, JSON Schema, sqlglot, tiktoken, numerical grounding, replay, scripted evals, per-role model comparison</td></tr>
    <tr><td valign="top"><sub>Cloud</sub></td><td>AWS (Lambda, ECS, S3, RDS, SQS, API Gateway), Docker, Kubernetes, Terraform, Vercel, Cloudflare, Linux, CI/CD</td></tr>
    <tr><td valign="top"><sub>Observability</sub></td><td>Prometheus, PromQL, Grafana, Node Exporter, CloudWatch, Sentry</td></tr>
    <tr><td valign="top"><sub>Testing</sub></td><td>go test, pytest, Jest, Vitest, React Testing Library, Playwright, Selenium</td></tr>
    <tr><td valign="top"><sub>Security</sub></td><td>Keycloak, JWT/OIDC, better-auth, secrets management, pentest remediation, threat modeling</td></tr>
    <tr><td valign="top"><sub>Design</sub></td><td>Interaction design, visual hierarchy, multilingual interfaces, UX writing, funnel visualization</td></tr>
    <tr><td valign="top"><sub>Statistics</sub></td><td>ERA5 reanalysis, backtesting, Brier scores, reliability curves, bootstrap and Wilson intervals</td></tr>
  </table>
</details>

<br>

<h2><a id="about"></a>How I work.</h2>

<table>
  <tr>
    <td width="50%" valign="top">
      <ul>
        <li>Start from the user or operational problem</li>
        <li>Make it observable before making it clever</li>
        <li>Measure real behavior, not demos</li>
        <li>Treat cost, latency and failure as product concerns</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <ul>
        <li>Keep recovery paths explicit</li>
        <li>Build interfaces that make complex systems clear</li>
        <li>Leave enough evidence to explain what happened</li>
        <li>Respect the spreadsheet users already built</li>
      </ul>
    </td>
  </tr>
</table>

<p>From southern Brazil, based in Vancouver. Portuguese, English and some Spanish. Usually thinking about mountains, travel, or how to make an overcomplicated product simpler.</p>

<hr>

<p>
  <a href="https://calendly.com/mateuspdasilva369/1-1-meeting"><kbd>&nbsp;Book a call ↗&nbsp;</kbd></a>
  &nbsp;<sub>Designed like mattbuilds.io · Set in Helvetica Neue</sub>
</p>
