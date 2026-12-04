# Parth Tyagi

**AI Engineer** · Agentic systems, real-time voice agents, and production RAG

B.Tech in Mathematics & Computing, Central University of Karnataka (2023–2027)
Seeking full-time AI / ML engineering roles · Open to remote

[Email](mailto:parthtyagi3389@gmail.com) · [LinkedIn](https://www.linkedin.com/in/tyagiParth) · [Portfolio](https://parthtyagi-tech.github.io/portfolio/) · [Quora](https://www.quora.com/profile/Parth-Tyagi-139)

---

## About

I build and ship AI systems that hold up in production: multi-agent workflows with deterministic guardrails, low-latency voice pipelines, and retrieval systems that are evaluated rather than assumed to work. My mathematics background shows up in how I approach modelling, evaluation, and optimization.

**Currently focused on**
- Agentic AI with Model Context Protocol (MCP) and LangGraph
- Real-time voice agents over WebRTC
- RAG pipelines with measurable quality (LLM-as-judge evals, benchmarks)
- Event-driven, stateless services on Google Cloud

---

## Experience

**AI Engineer Intern, Intellexia Tech Pvt. Ltd.** · May 2026 – Jul 2026

- Deployed Transpera's AI video dubbing platform. Designed a webhook-driven, asynchronous job pipeline on **GCP Cloud Tasks** for HeyGen API jobs, **cutting timeout failures by 85%** across concurrent jobs.
- Migrated backend storage from local disk to **Google Cloud Storage**, removing stateful bottlenecks and enabling stateless horizontal scaling on **Cloud Run** across 10+ container instances.
- Built a real-time multilingual **voice agent** using a **LangGraph** state machine and **Vertex AI RAG**, reaching **<850 ms latency** with context retention across conversational turns.

---

## Featured Projects

### Dynamic Pricing Intelligence Platform
*Autonomous multi-agent system for competitive repricing* · [Repository](https://github.com/parthTyagi-tech/dynamic-pricing-intelligence-platform)

Goal-driven agents (Supervisor, Scrapers, Reasoning, Approver) run continuous Plan → Act → Observe → Adapt loops to extract, verify, and reprice products across **14 marketplaces**.

- **MCP server:** SSE-based FastMCP server deployed on Render, exposing **7 agentic tools and 4 catalog resources** to external AI hosts (Cursor, Claude Desktop) with Bearer auth and atomic compare-and-swap rollback safety.
- **Self-healing CI/CD:** DeepSeek-powered agent harness reads failing test logs and PR diffs, proposes patches, and re-runs tests in a bounded retry loop. It **auto-resolved 7 of 10 failing commits**, with human approval gating every merge.
- **Safety:** human-in-the-loop approval before price changes are published.

`Python` `FastAPI` `FastMCP` `SSE` `Docker` `Render` `CI/CD`

### MediAssist
*Clinical RAG agent with multilingual voice* · [Repository](https://github.com/parthTyagi-tech/medibot)

- **Lean clinical engine:** RAG agent on Flask, Groq, and Pinecone running in **<50 MB RAM**, with a sub-millisecond intent router.
- **Voice:** 7-language WebRTC voice agent (LiveKit + Deepgram) with **<3000 ms** response latency.
- **Async reliability:** memory, summarization, and evals decoupled via **Redis Streams** with SHA-256 deduplication and dead-letter-queue routing.
- **Evaluation:** 11-metric LLM-as-judge pipeline combining an offline **30-case clinical benchmark** with **20% online shadow evals** in LangSmith, plus Brevo alerting.

`Python` `Flask` `Groq` `Pinecone` `LiveKit` `Deepgram` `Redis Streams` `LangSmith`

### AI-Driven Fitness Intelligence System
*Body-composition prediction from anthropometric data* · [Repository](https://github.com/parthTyagi-tech/AI-Driven-Fitness-Intelligence-System)

- **Data work:** analyzed 5K biometric records; leak-free IQR and 3σ preprocessing plus clinical ratio features **reduced MAE by 66% (0.21% → 0.071%)**.
- **Modelling:** compared Linear Regression and Gradient Boosting with 5-fold CV; tuned `XGBRegressor` with RandomizedSearchCV for **R² = 0.997**.
- **Serving:** Joblib pipeline behind FastAPI on Render with PostgreSQL and OAuth 2.0, with real-time inference in **<50 ms**.

`Python` `XGBoost` `Scikit-Learn` `FastAPI` `PostgreSQL` `OAuth 2.0`

---

## Technical Skills

| Area | Tools |
|---|---|
| **Languages** | Python, SQL, C++, JavaScript, MATLAB |
| **AI / Agents** | Model Context Protocol (MCP), FastMCP, LangGraph, LangChain, LangSmith, Groq, Vertex AI, RAG, LLM-as-judge evaluation |
| **Backend & Realtime** | FastAPI, Flask, REST APIs, Server-Sent Events, WebRTC (LiveKit), Asyncio |
| **Data & Storage** | PostgreSQL, SQLAlchemy, Redis (Streams), Pinecone |
| **ML** | Scikit-Learn, XGBoost, PyTorch, NumPy |
| **Cloud & DevOps** | Google Cloud (Cloud Run, Cloud Tasks, Cloud Build, GCS), Docker, Render, Vercel, CI/CD, Linux, Git |

---

## More Projects

| Project | What it is |
|---|---|
| [AIJobSkillGapAnalyzer](https://github.com/parthTyagi-tech/AIJobSkillGapAnalyzer) | NLP tool that compares candidate profiles with job requirements to surface skill gaps |
| [AI-Fitness-API](https://github.com/parthTyagi-tech/AI-Fitness-API) | REST API serving body-composition predictions from serialized model artifacts |
| [Crowd-Counting](https://github.com/parthTyagi-tech/Crowd-Counting) | Density-estimation model for crowd analysis (PyTorch, OpenCV) |
| [Movie-Recommend-System](https://github.com/parthTyagi-tech/Movie-Recommend-System) | Content-based recommender using NLP and cosine similarity |
| [HeartDiseaseprediction](https://github.com/parthTyagi-tech/HeartDiseaseprediction) | Classification pipeline for cardiovascular risk from patient biomarkers |
| [women-cloth-reviews-prediction](https://github.com/parthTyagi-tech/women-cloth-reviews-prediction) | Sentiment analysis and text classification on consumer reviews |

**ML from scratch (NumPy):** [Multi-Linear Regression](https://github.com/parthTyagi-tech/Multi-Linear-Regression-from-Scratch-) · [Simple Linear Regression](https://github.com/parthTyagi-tech/simple-linear-regression-from-scratch) · [Logistic Regression](https://github.com/parthTyagi-tech/Logistic-Regression) · [Perceptron vs Scikit-Learn Logistic Regression](https://github.com/parthTyagi-tech/Perceptron-Model-VS-Scikit-Logistic-Regression)

---

## Education and Certifications

**B.Tech, Mathematics & Computing**, Central University of Karnataka (2023–2027)
Coursework: Probability & Statistics, Linear Algebra, Numerical Optimization, Data Structures & Algorithms, Distributed Computing, DBMS, Operating Systems

- NPTEL Elite + Silver Medal: Deep Learning (IIT Ropar)
- NPTEL Elite: Essential Mathematics for Machine Learning (IIT Roorkee)
- AI/ML Intern, YBI Foundation (end-to-end predictive pipelines)
- Job simulations: Deloitte Data Analytics, TATA GenAI Analytics

---

## Contact

Open to full-time roles and collaborations on agentic AI, voice systems, and applied ML.

📧 [parthtyagi3389@gmail.com](mailto:parthtyagi3389@gmail.com) · 💼 [LinkedIn](https://www.linkedin.com/in/tyagiParth) · 🌐 [Portfolio](https://parthtyagi-tech.github.io/portfolio/)
