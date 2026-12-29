<h1 align="center">Pulkit Srivastava</h1>

<p align="center">
  <b>Software developer with a data engineer's toolkit.</b><br>
  I'm on my way to building systems that millions of people rely on without ever knowing my name.<br>
  Data Engineer at AWS, EC2 Core Data · Seattle, WA
</p>

<p align="center">
  <a href="https://linkedin.com/in/pulkit-srivastava-in"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge"></a>
  <a href="mailto:pulkit.s.connect@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-C5221F?style=for-the-badge"></a>
  <a href="https://www.npmjs.com/package/changelui"><img alt="ChangelUI on npm" src="https://img.shields.io/npm/v/changelui?style=for-the-badge&label=changelui&color=257DE0"></a>
</p>

<p align="center">
  <a href="#the-impact">Impact</a> ·
  <a href="#what-i-work-with">Skills</a> ·
  <a href="#things-ive-built">Projects</a> ·
  <a href="#the-climb-so-far">Experience</a> ·
  <a href="#where-im-headed">Goals</a>
</p>

---

## The impact

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/impact-dark.svg">
  <img alt="Bar chart of reductions. Monitoring lag at AWS: 80%. Response time at Accenture: 75%. API calls at Accenture: 30%." src="assets/impact-light.svg" width="100%">
</picture>

## What I work with

```mermaid
flowchart LR
  ME(("Pulkit")) --> DEV["Software development"]
  ME --> DATA["Data engineering"]
  ME --> AI["AI and ML"]
  DEV --> D1["TypeScript, Java, Python"]
  DEV --> D2["React, Next.js, FastAPI"]
  DEV --> D3["AWS, Docker, Supabase"]
  DATA --> E1["SQL, Spark, dbt"]
  DATA --> E2["Airflow, Snowflake, Redshift"]
  AI --> A1["LangChain, OpenAI, Vertex AI"]
  AI --> A2["PyTorch, scikit-learn, Pinecone"]
```

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/languages-dark.svg">
  <img alt="Bar chart of code across 12 public projects. TypeScript: 1,376 KB. Python: 388 KB. JavaScript: 175 KB. SQL: 65 KB." src="assets/languages-light.svg" width="100%">
</picture>

## Things I've built

Click a project to open it.

<details open>
<summary><b>OfferWing</b>: AI job-search agents that draft everything and send nothing without you</summary>

<br>

Every AI request is checked, then runs in the background, so the page responds right away.

```mermaid
sequenceDiagram
  actor U as You
  participant W as Next.js app
  participant D as Postgres
  participant M as AI model
  U->>W: Score this job
  W->>W: Check input and limits
  W->>D: Save run as "running"
  W-->>U: Page responds right away
  W->>M: Ask for a structured answer
  M-->>W: Result that fits the schema
  W->>D: Save as "complete"
  D-->>U: Draft ready to review
```

**Built with:** TypeScript, Next.js, Supabase, Anthropic, OpenAI and Gemini<br>
**[Code](https://github.com/PULKIT1707/OfferWing)** · **[Site](https://offer-wing.vercel.app)** · early build

</details>

<details>
<summary><b>Stock forecasting pipeline</b>: daily market data in, a 7-day forecast out</summary>

<br>

```mermaid
flowchart LR
  Y["Yahoo Finance"] --> A["Airflow, daily"]
  A --> S[("Snowflake")]
  S --> F["ARIMA 7-day forecast"]
  S --> B["dbt: moving average, RSI"]
  B --> T["Tests and snapshots"]
```

**Built with:** Python, Airflow, Snowflake, dbt<br>
**[Code](https://github.com/PULKIT1707/airflow)**

</details>

<details>
<summary><b>ChangelUI</b>: accessible React components and motion effects, published on npm</summary>

<br>

541 components, effects and hooks. Import only the ones you use.

```sh
npm install changelui motion react react-dom
```

**Built with:** TypeScript, React, Tailwind, Motion<br>
**[Code](https://github.com/PULKIT1707/ChangelUI)** · **[Live demo](https://www.changelui.com)** · **[npm](https://www.npmjs.com/package/changelui)**

</details>

<details>
<summary><b>seo-guard</b>: fails the build before a deploy wipes out your search traffic</summary>

<br>

```mermaid
flowchart LR
  P["Pull request"] --> C{"seo-guard check"}
  C -->|"Matches baseline"| D["Safe to deploy"]
  C -->|"Page hidden from search, broken canonical, lost data"| X["Build fails"]
```

**Built with:** TypeScript, GitHub Actions<br>
**[Code](https://github.com/PULKIT1707/seo-guard)** · **[npm](https://www.npmjs.com/package/seo-guard)**

</details>

<details>
<summary><b>More projects</b>: pixel art, prompts, system design, health and research data</summary>

<br>

| Project | What it does | Built with |
|---|---|---|
| **[Pixlog](https://github.com/PULKIT1707/Pixlog)** · [site](https://pixlog-umber.vercel.app) | Draws pixel art on your GitHub contribution graph | Next.js, Supabase |
| **[Prompt Mentor](https://github.com/PULKIT1707/prompt-mentor)** · [site](https://prompt-mentor.vercel.app) | Builds, scores and repairs prompts for different AI models | Next.js, Supabase |
| **[SysDesign Mentor](https://github.com/PULKIT1707/SysDesign-Mentor)** | Teaches system design across 93 topics, with AI-written lessons and quizzes | React, TypeScript, Claude |
| **[MIDUS Digital Twin](https://github.com/PULKIT1707/midus-predictive-digital-twin)** | Predicts later-life cognition from 2,735 people's health histories | Python, Random Forest, SHAP |
| **[NIH PI Finder](https://github.com/PULKIT1707/nih-reporter-pi)** | Turns noisy federal grant data into a clean list of researchers | FastAPI, React |

</details>

## The climb so far

```mermaid
flowchart LR
  A["<b>Accenture</b><br>2019 to 2022<br>Two promotions"] --> B["<b>AB InBev</b><br>2022 to 2024<br>Led 18 people"]
  B --> C["<b>San Jose State</b><br>2024 to 2026<br>Master's, AWS internship"]
  C --> D["<b>AWS</b><br>2026 to now<br>EC2 Core Data"]
```

<details>
<summary><b>What I did in each role</b></summary>

<br>

- **Data Engineer, AWS EC2 Core Data:** I own data services end to end, from design and code review to 24/7 on-call. They process billions of records a day. I interned with the team first, then came back full time.
- **Principal Analyst, AB InBev:** I led an 18-person engineering and analytics team, mentored 9 interns, and shipped React apps, Spark pipelines and machine learning models that improved forecast accuracy by 15%.
- **Application Development Senior Analyst, Accenture:** I built enterprise web apps and Java modules for SAP, with automated tests, and made them faster.
- **President, Indian Students Organization, San Jose State University:** I led the team behind large campus events.

</details>

<details>
<summary><b>Certifications and awards</b></summary>

<br>

- AWS Certified Generative AI Developer – Professional
- AWS Certified Cloud Practitioner
- SAP Certified Development Associate (SAP Fiori)
- NASSCOM Certified Associate Business Analyst
- Kaggle Human Protein Atlas: top 30%

</details>

## Where I'm headed

```mermaid
flowchart LR
  subgraph TODAY["Today"]
    direction TB
    A1["EC2 data services, billions of records a day"]
    B1["ChangelUI on npm, with a live demo"]
    C1["OfferWing early build"]
    D1["Batch and near real-time pipelines"]
  end
  subgraph NEXT["Next"]
    direction TB
    A2["Lead the design of a major system"]
    B2["First outside teams using it"]
    C2["Open to its first job seekers"]
    D2["Go deep on Kafka"]
  end
  subgraph SUMMIT["Summit"]
    direction TB
    A3["Principal Engineer"]
    B3["Inside 10,000 production apps"]
    C3["100,000 people in jobs they love"]
    D3["A streaming engine others build on"]
  end
  A1 --> A2 --> A3
  B1 --> B2 --> B3
  C1 --> C2 --> C3
  D1 --> D2 --> D3
```

> **House rule:** when I reach a summit, it joins "The climb so far" and a higher one takes its place.

---

<p align="center">
  <b>Working on something that sounds slightly impossible?</b><br>
  <a href="https://linkedin.com/in/pulkit-srivastava-in">Tell me about it.</a>
</p>
