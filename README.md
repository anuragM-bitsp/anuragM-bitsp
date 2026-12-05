<!--
  PLACEHOLDERS TO REPLACE BEFORE PUBLISHING (search for "YOUR_"):
  - YOUR_GITHUB_USERNAME  -> your GitHub username
  - YOUR_LINKEDIN_SLUG    -> your LinkedIn profile slug
  - Repo / demo links in the project sections are commented out; uncomment once verified.
-->

<div align="center">

# ANURAG MOHAPATRA

### Applied AI Engineer | AI Systems Builder

Building intelligent systems through agentic AI, LLM infrastructure, and applied machine learning.

[Portfolio](https://portfoliooproject-main-2.vercel.app/portfolio) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/YOUR_LINKEDIN_SLUG) &nbsp;·&nbsp; [GitHub](https://github.com/YOUR_GITHUB_USERNAME) &nbsp;·&nbsp; [Email](mailto:anuragmohapatra2907@gmail.com)

</div>

<br>

## About

I build applied AI systems across agentic workflows, retrieval, LLM observability, and multi-model orchestration. My focus is the engineering around the model: agent orchestration with LangGraph, citation-grounded retrieval, tracing and evaluation, and FastAPI, PostgreSQL, and Redis backends that make these systems inspectable and dependable.

I come from chemistry and chemical engineering (M.Sc. Chemistry and B.E. Chemical Engineering, BITS Pilani), and my research applies machine learning, LLMs, and vision-language models to scientific problems: nanoparticle synthesis prediction, engineering diagram understanding, and molecular probe design. I am interested in the point where research methods become deployable engineering.

**Open to:** Applied AI Engineer and AI Engineer roles.

<br>

## Technical Expertise

| Area | Technologies |
| :-- | :-- |
| **Programming Languages** | Python, TypeScript |
| **AI and Machine Learning** | PyTorch, Hugging Face Transformers, LoRA / QLoRA, Visual Prompt Tuning, XGBoost, Gaussian process regression, Bayesian optimization |
| **LLM Frameworks and Agentic Systems** | LangGraph, LangChain, DeepAgents, multi-agent orchestration, tool use; OpenAI, Claude, Gemini, Llama, and Mistral model integrations |
| **Backend Engineering** | FastAPI, Pydantic, REST APIs, Server-Sent Events streaming, Next.js, React, Tailwind CSS |
| **Databases and Retrieval Infrastructure** | PostgreSQL, pgvector, Pinecone, Redis, Supabase |
| **Cloud and DevOps** | AWS (ECS, EC2), Docker, GitHub Actions, OpenTelemetry |
| **Multimodal AI and Research** | Vision-language models (Moondream2), Grounding DINO, SAM2, AutoDock Vina, GROMACS, LAMMPS |

<br>

## Featured Engineering Projects

### Advanta
**An agentic AI marketing automation platform.**

- **Problem:** End-to-end campaign work (product research, competitor analysis, audience targeting, creative production) is slow and manual.
- **What it does:** Acts as an AI co-founder that learns a product, researches its market, and automates campaign creation from strategy through finished creative.
- **Core engineering:** Multi-agent orchestration, product and market research, competitor analysis, audience targeting, campaign strategy and creative generation, workflow management.
- **Architecture:** Next.js client, FastAPI service layer, LangGraph / DeepAgents agent graph calling OpenAI models and external creative-generation APIs, with PostgreSQL and Redis for state, deployed on AWS.
- **Stack:** Python, FastAPI, Next.js, LangGraph, DeepAgents, LangChain, OpenAI, Pydantic, Dynavec, Higgsfield API, PostgreSQL, Redis, AWS
<!-- Repository: https://github.com/YOUR_GITHUB_USERNAME/REPO_NAME -->
<!-- Demo: https://... -->

### DocuMind
**An enterprise document intelligence and RAG platform.**

- **Problem:** Enterprise teams need semantic search across thousands of internal documents with precise citations, multi-document synthesis, and low hallucination rates.
- **Core engineering:** Semantic retrieval and vector search over large document sets, citation-grounded answers, multi-document question answering.
- **Architecture:** FastAPI service on AWS ECS; OpenAI embeddings indexed in Pinecone for retrieval, PostgreSQL for application data, LangChain for the retrieval and generation chain.
- **Stack:** Python, FastAPI, LangChain, OpenAI Embeddings, Pinecone, PostgreSQL, AWS ECS
<!-- Repository: https://github.com/YOUR_GITHUB_USERNAME/REPO_NAME -->
<!-- Demo: https://... -->

### TraceMind
**An LLM observability and evaluation platform.**

- **Problem:** Production LLM applications and agents behave like black boxes: teams cannot see which prompts were sent, which tools were called, where latency and tokens go, or why quality regresses.
- **Core engineering:** Execution tracing for LLM and agent runs, prompt and response monitoring, token and latency tracking, evaluation and debugging workflows.
- **Architecture:** Next.js dashboard over a FastAPI backend, with traces emitted via OpenTelemetry and stored in PostgreSQL, Redis in the pipeline, packaged with Docker.
- **Stack:** Python, FastAPI, Next.js, PostgreSQL, Redis, OpenTelemetry, Docker, LangChain
<!-- Repository: https://github.com/YOUR_GITHUB_USERNAME/REPO_NAME -->
<!-- Demo: https://... -->

### ModelMesh
**A multi-model orchestration platform.**

- **Problem:** Teams working across several LLM providers need one workspace with standardized inference, intelligent model selection, and cost-aware routing, without rewriting application logic per provider.
- **Core engineering:** Unified provider abstraction, model routing, streaming responses over SSE, LangGraph-based orchestration.
- **Architecture:** Next.js / TypeScript client, FastAPI inference layer that streams over SSE, LangGraph for routing logic, PostgreSQL and Redis for persistence and state, packaged with Docker.
- **Stack:** Python, FastAPI, Next.js, TypeScript, LangGraph, PostgreSQL, Redis, SSE, Docker
<!-- Repository: https://github.com/YOUR_GITHUB_USERNAME/REPO_NAME -->
<!-- Demo: https://... -->

<br>

## Research and Applied AI

### LLM-guided nanoparticle discovery (forward and inverse LSPR prediction)
*In progress. BITS Pilani, with the Departments of Chemistry and Computer Science.*

- **Problem:** Predict how gold nanoparticle synthesis choices map to localized surface plasmon resonance (forward), and recommend conditions for a target response (inverse), starting from data locked inside published papers.
- **Methodology:** Extract structured synthesis records from the literature with LLMs and RAG-based retrieval, validate extraction against manually annotated ground truth, build a structured dataset, then compare classical ML models (XGBoost, Gaussian process regression, KNN) against LLMs used through in-context learning. Bayesian optimization is the planned layer for recommending the next experiment.
- **Direction:** A closed loop in which experimental results feed back into the model. Results are not reported here because the work is ongoing.

### Vision-language models for engineering diagram understanding
*BITS Pilani, Department of Computer Science.*

- **Problem:** Convert engineering diagrams into machine-readable structured representations (JSON schemas and executable Python / JSON).
- **Methodology:** A hybrid parameter-efficient fine-tuning strategy that combines Visual Prompt Tuning at the vision encoder with LoRA / QLoRA on the language side, compared against vision-only adaptation.
- **Direction:** Bridging visual engineering information and downstream programmatic processing.

### AI-assisted computational chemistry and molecular probe design
*BITS Pilani, Department of Chemistry.*

- **Problem:** Early, low-cost detection of kidney damage through a fluorescent probe that turns on when it binds Human Serum Albumin.
- **Methodology:** Probe design around a TPE core with a boronic-acid recognition arm; computational screening with AutoDock Vina docking and GROMACS / LAMMPS molecular dynamics before synthesis; a three-step synthesis of the lead candidate; and an image-analysis layer using Grounding DINO and SAM2 to detect and segment regions of interest in microscopy images.

<br>

## System Layers

How the pieces above typically fit together across my projects:

```mermaid
flowchart LR
    A["Client<br/>Next.js · React · TypeScript"] --> B["API<br/>FastAPI · REST · SSE"]
    B --> C["Orchestration<br/>LangGraph · LangChain"]
    C --> D["Models<br/>OpenAI · Claude · Gemini · open-source"]
    C --> E[("Data<br/>PostgreSQL · pgvector · Pinecone · Redis")]
    B --> F["Infrastructure<br/>AWS · Docker · GitHub Actions"]
```

<br>

## Achievements and Experience

- **Meta Hacker Cup AI Track:** World Rank #45, Round 1.
- **BITS Pilani, Pilani Campus:** M.Sc. Chemistry and B.E. Chemical Engineering.

| Role | Organization | Work |
| :-- | :-- | :-- |
| Software Engineering Intern, 2025 | AlgoUniversity | Backend work on an online coding judge platform: submission handling, test-case evaluation, execution management, and reliability design. |
| Software Engineering Intern, 2025 | Bid Alert | Python crawler that automates collection of procurement documents from the Government e-Marketplace (GeM) portal. |

<br>

<!--
## GitHub Activity (optional)
Enable only after replacing YOUR_GITHUB_USERNAME. These third-party services are occasionally rate-limited,
so check that the images render before keeping them.

<p align="center">
  <img height="160" alt="GitHub stats" src="https://github-readme-stats.vercel.app/api?username=YOUR_GITHUB_USERNAME&show_icons=true&theme=transparent&title_color=818cf8&icon_color=6366f1&text_color=c9d1d9&hide_border=true" />
  <img height="160" alt="Top languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=YOUR_GITHUB_USERNAME&layout=compact&theme=transparent&title_color=818cf8&text_color=c9d1d9&hide_border=true" />
</p>
-->

## Contact

- **Portfolio:** [portfoliooproject-main-2.vercel.app/portfolio](https://portfoliooproject-main-2.vercel.app/portfolio)
- **LinkedIn:** [linkedin.com/in/YOUR_LINKEDIN_SLUG](https://www.linkedin.com/in/YOUR_LINKEDIN_SLUG)
- **GitHub:** [github.com/YOUR_GITHUB_USERNAME](https://github.com/YOUR_GITHUB_USERNAME)
- **Email:** [anuragmohapatra2907@gmail.com](mailto:anuragmohapatra2907@gmail.com)
