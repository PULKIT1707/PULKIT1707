<h1 align="center">Pulkit Srivastava</h1>

<p align="center">
  <b>Software Development Engineer with data engineering depth</b><br>
  Distributed Systems · AWS Infrastructure · Data Pipelines · Production AI
</p>

<p align="center">
  6+ years building high-throughput AWS backends, the data pipelines behind them, and authenticated AI systems.<br>
  SDE @ Amazon Web Services (EC2 Core Data) · Seattle, WA
</p>

<p align="center">
  <a href="https://linkedin.com/in/pulkit-srivastava-in"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge"></a>
  <a href="mailto:pulkit.s.connect@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-C5221F?style=for-the-badge"></a>
  <a href="https://www.npmjs.com/package/changelui"><img alt="ChangelUI on npm" src="https://img.shields.io/npm/v/changelui?style=for-the-badge&label=changelui&color=257DE0"></a>
</p>

<p align="center">
  <a href="#production-impact">Impact</a> ·
  <a href="#system-design--architecture">Architecture</a> ·
  <a href="#selected-projects">Projects</a> ·
  <a href="#experience">Experience</a> ·
  <a href="#core-stack">Stack</a> ·
  <a href="#whats-next">What's next</a>
</p>

## Production Impact

```mermaid
%%{init: {"themeVariables": {"xyChart": {"backgroundColor": "transparent", "titleColor": "#768390", "xAxisLabelColor": "#768390", "xAxisTitleColor": "#768390", "xAxisTickColor": "#768390", "xAxisLineColor": "#768390", "yAxisLabelColor": "#768390", "yAxisTitleColor": "#768390", "yAxisTickColor": "#768390", "yAxisLineColor": "#768390", "plotColorPalette": "#2F81F7"}}}}%%
xychart-beta horizontal
  title "Measured improvements (%)"
  x-axis ["Monitoring lag cut, AWS (80%)", "Response time cut, Accenture (75%)", "Throughput gain, AWS (60%)", "API calls cut, Accenture (30%)", "Report time cut, AB InBev (30%)", "Forecast accuracy gain, AB InBev (15%)"]
  y-axis "Improvement (%)" 0 --> 100
  bar [80, 75, 60, 30, 30, 15]
```

| Scale | What it covers |
|---|---|
| **Billions of records/day** | IAM-scoped AWS backends processing EC2 data |
| **Idempotent weekly ETL** | `S3 → RDS PostgreSQL`, safe to re-run |
| **10K+ queries load-tested** | NL-to-SQL behind JWT auth and a read-only database role |
| **18 engineers & analysts led** | Finance, HR, and Marketing delivery at AB InBev |

## System Design & Architecture

An end-to-end AWS pattern I build with: authenticated at the edge, serverless compute, and pipelines that are safe to re-run.

```mermaid
flowchart LR
  subgraph consumers["Consumers"]
    direction TB
    ui["React/TS App"]
    ops["On-Call & Leadership"]
    ops --> ui
  end
  subgraph edge["Edge & Auth"]
    direction TB
    dns["Route53 + ACM"]
    gw["API Gateway"]
    auth["IAM / JWT / OAuth 2.0"]
    dns --> gw --> auth
  end
  subgraph compute["Compute"]
    api["Python Lambda API"]
    jobs["Airflow DAGs & Glue Jobs"]
  end
  subgraph storage["Storage"]
    rds[("RDS PostgreSQL<br>Idempotent ETL")]
    ddb[("DynamoDB")]
    s3[("S3 Data Lake")]
    snow[("Snowflake")]
  end
  consumers --> edge --> api
  api --> rds
  api --> ddb
  jobs --> s3
  s3 -->|"Weekly load"| rds
  jobs --> snow
```

## Selected Projects

<details open>
<summary><b>Agentic SQL Assistant</b> (featured): multi-user natural language to SQL, secured at every layer</summary>

<br>

- **Secure by design:** JWT-authenticated FastAPI gateway, per-user query scoping, and read-only PostgreSQL roles
- **Grounded in the schema:** LangChain and OpenAI semantic retrieval supply the relevant context
- **Proven under load:** tested on 10K+ queries

```mermaid
sequenceDiagram
  actor U as User
  participant G as FastAPI Gateway
  participant A as LangChain Agent
  participant R as Semantic Retrieval
  participant M as OpenAI
  participant D as PostgreSQL (read-only)
  U->>G: Question + JWT
  G->>G: Verify token, apply user scope
  G->>A: Scoped request
  A->>R: Find relevant schema
  R-->>A: Matching context
  A->>M: Question + context
  M-->>A: Generated SQL
  A->>D: Run with read-only role
  D-->>A: Rows
  A-->>G: Answer + SQL
  G-->>U: Response
```

**Stack:** Python, FastAPI, PostgreSQL, LangChain, OpenAI

</details>

<details open>
<summary><b>OfferWing</b>: async AI job-search agents that wait for human approval</summary>

<br>

- **Reliable output:** every agent response is validated against a schema
- **Controlled execution:** rate limits, with background runs tracked in Postgres
- **Human in the loop:** nothing moves forward without the user's approval

```mermaid
sequenceDiagram
  actor U as User
  participant API as Next.js API
  participant DB as Supabase Postgres
  participant W as Background Agent
  participant L as LLM Provider
  U->>API: Start agent run
  API->>API: Check rate limit
  API->>DB: Create run record
  API-->>U: Run ID
  API->>W: Start in background
  W->>L: Prompt + output schema
  L-->>W: Structured output
  W->>W: Validate schema
  W->>DB: Save draft, awaiting approval
  U->>API: Review and approve
  API->>DB: Mark approved
```

**Stack:** TypeScript, Next.js, Supabase, Anthropic, OpenAI, Gemini<br>
**[Code](https://github.com/PULKIT1707/OfferWing)** · **[Live app](https://offer-wing.vercel.app)**

</details>

<details>
<summary><b>ChangelUI</b>: tree-shakeable React component and motion library on npm</summary>

<br>

541 exports. Import only the ones you use.

```sh
npm install changelui motion react react-dom
```

**[Code](https://github.com/PULKIT1707/ChangelUI)** · **[Live demo](https://www.changelui.com)** · **[npm](https://www.npmjs.com/package/changelui)**

</details>

<details>
<summary><b>seo-guard</b>: CI/CD quality gate that blocks SEO regressions before deploy</summary>

<br>

```mermaid
flowchart LR
  pr["Pull request"] --> check{"seo-guard check"}
  check -->|"Matches baseline"| ship["Safe to deploy"]
  check -->|"Noindex leak, broken canonical, lost data"| fail["Build fails"]
```

```sh
npx seo-guard --help
```

**Stack:** TypeScript, GitHub Actions, npm<br>
**[Code](https://github.com/PULKIT1707/seo-guard)** · **[npm](https://www.npmjs.com/package/seo-guard)**

</details>

<details>
<summary><b>Stock Forecasting Pipeline</b>: daily ingestion through to a 7-day forecast</summary>

<br>

- **Orchestration:** daily Airflow ingestion into Snowflake
- **Transformation:** dbt models for moving averages and RSI, with tests and snapshots
- **Forecasting:** 7-day ARIMA forecast

**Stack:** Python, Airflow, Snowflake, dbt<br>
**[Code](https://github.com/PULKIT1707/airflow)**

</details>

<details>
<summary><b>More public projects</b></summary>

<br>

| Project | What it does | Stack |
|---|---|---|
| [SysDesign Mentor](https://github.com/PULKIT1707/SysDesign-Mentor) | Teaches system design across 93 topics with AI lessons and quizzes | React, TypeScript, Claude |
| [Prompt Mentor](https://github.com/PULKIT1707/prompt-mentor) · [Live](https://prompt-mentor.vercel.app) | Builds, scores, and repairs prompts | Next.js, Supabase |
| [Pixlog](https://github.com/PULKIT1707/Pixlog) · [Live](https://pixlog-umber.vercel.app) | Turns the GitHub contribution graph into pixel art | Next.js, Supabase |
| [MIDUS Digital Twin](https://github.com/PULKIT1707/midus-predictive-digital-twin) | Predicts later-life cognition across 2,735 histories | Python, Random Forest, SHAP |
| [NIH PI Finder](https://github.com/PULKIT1707/nih-reporter-pi) | Cleans and indexes federal grant data | FastAPI, React |

</details>

## Experience

```mermaid
flowchart LR
  acc["<b>Accenture</b><br>2019–2022<br>2 promotions"] --> abi["<b>AB InBev</b><br>2022–2024<br>Led 18 people"]
  abi --> sjsu["<b>SJSU, MS Data Analytics</b><br>2024–2026 · 3.8 GPA<br>AWS Intern 2025"]
  sjsu --> aws["<b>AWS EC2 Core Data</b><br>2026–Present<br>Full-Time"]
```

### Amazon Web Services (EC2 Core Data)

**Software Development Engineer** · Jun 2026–Present

- Built an end-to-end EC2 capacity-utilization platform used by AWS leadership, with `React/TypeScript`, `Python Lambda`, and `AWS CDK` across multiple accounts.
- Designed an idempotent `S3 → RDS PostgreSQL` ETL pipeline from a written spec, and shipped regional utilization `Glue` jobs and `Airflow` DAGs.
- Migrated `psycopg2` to pure-Python `pg8000` across service and CDK packages, removing a native-binary Lambda layer.
- Root-caused a stuck cross-account production deployment: missing NS delegation was blocking ACM validation and orphaning CloudFormation resources.

**Intern, Data Engineering** · May–Aug 2025

- Built an IAM-scoped backend (`S3`, `DynamoDB`, `API Gateway`) processing billions of EC2 records/day, **cutting monitoring lag 80%** and **improving ETL throughput 60%**.

### AB InBev

**Sr. SDE** (official title: Principal Analyst) · Jun 2022–Jul 2024

- Led an 18-person engineering and analytics team across Finance, HR, and Marketing, and mentored 9 interns.
- Built Random Forest and K-Means models that raised **forecast accuracy 15%** and **segmentation ROI 12%**.
- Delivered React and Tableau apps that **cut report generation time 30%**.

### Accenture

**SDE** (official title: Application Development Senior Analyst) · Jun 2019–Jun 2022 · Two promotions

- Built enterprise web apps and Java modules for SAP, with automated tests.
- **Cut API calls 30%** and **response time 75%**.
- Built automated debugging and monitoring tools.

### Education & Leadership

- **MS Data Analytics, San José State University** · GPA 3.8/4.0. President of the Indian Students Organization (50+ member team) and Adobe Campus Ambassador.
- **BE Computer Science & Engineering**, JSSATE Bengaluru

## Core Stack

```mermaid
%%{init: {"themeVariables": {"xyChart": {"backgroundColor": "transparent", "titleColor": "#768390", "xAxisLabelColor": "#768390", "xAxisTitleColor": "#768390", "xAxisTickColor": "#768390", "xAxisLineColor": "#768390", "yAxisLabelColor": "#768390", "yAxisTitleColor": "#768390", "yAxisTickColor": "#768390", "yAxisLineColor": "#768390", "plotColorPalette": "#2F81F7"}}}}%%
xychart-beta horizontal
  title "Engineering Focus (Production & Architecture)"
  x-axis ["AWS & Cloud Infra", "Backend & APIs", "Data & ETL Systems", "AI Agents & Security", "Full-Stack / UI"]
  y-axis "Self-rated focus (0-100)" 0 --> 100
  bar [95, 90, 88, 78, 50]
```

| Area | Technologies |
|---|---|
| **Backend & Distributed Systems** | Python, Java, TypeScript, SQL · FastAPI, REST API Design, Idempotent Pipelines, Async Execution |
| **AWS & Cloud Infrastructure** | Lambda, API Gateway, DynamoDB, RDS (PostgreSQL), S3, Glue, IAM, CDK, CloudFormation, Route53, ACM, CloudWatch, Multi-Account Deployments, Docker, GitHub Actions |
| **Data & Analytics Engineering** | Apache Spark, Apache Airflow, Snowflake, Redshift, dbt, ETL/ELT Architecture, Data Modeling |
| **Security & Auth** | IAM Least-Privilege Policies, JWT Authentication, OAuth 2.0 / OIDC, RBAC, Read-Only DB Isolation |
| **AI & LLM Systems** | LLM Agents, LangChain, OpenAI API, Anthropic, Vertex AI, Pinecone, Schema-Validated Structured Outputs |
| **Frontend (Supporting)** | React, Next.js (internal platforms, dashboards, and developer tooling) |

**Certifications & recognition**

- AWS Certified Generative AI Developer – Professional
- AWS Certified Cloud Practitioner
- SAP Certified Development Associate (SAP Fiori)
- NASSCOM Certified Associate Business Analyst
- Kaggle Human Protein Atlas (Top 30%)

## What's Next

```mermaid
mindmap
  root((Goals))
    Systems Scale
      Lead multi-team architecture
      Deepen Kafka and streaming
      Principal Engineer track
    Open Source
      ChangelUI adoption
      10,000+ production apps
    Applied AI
      OfferWing public beta
      Production-safe agent patterns
```

<p align="center">
  <b>Hiring an SDE who knows data engineering?</b><br>
  <a href="https://linkedin.com/in/pulkit-srivastava-in">Let's talk on LinkedIn</a>
</p>
