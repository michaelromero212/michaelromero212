# Hi, I'm Michael 👋

## AI Operations | Applied AI Analyst | AI Tooling Specialist

I bridge the gap between AI development and enterprise-grade deployment. My focus is on **AI Operations (AIOps)**—ensuring that LLMs and autonomous agents are observable, resilient, and business-integrated.

### 🛠️ Featured Work

#### [GreenScape Copilot: Grounded RAG Assistant for Small Business](https://github.com/michaelromero212/GreenScape-Copilot)
*An AI assistant that helps a small lawn-care team answer any customer question in seconds from the company's own guides, then turns that answer into a ready-to-send text or email in one click.*
- **Problem**: In small service businesses, the know-how lives in a few people's heads. When a customer calls, the front desk has to guess, put them on hold to search binders and old emails, or interrupt the owner out in the field. Customers end up getting a different answer depending on who picks up.
- **Solution**: A FastAPI + React RAG assistant (ChromaDB, Sentence Transformers, Google Gemini) that answers only from the company's service guides and policies, cites every source with a match score, and says so when the guides don't cover a question. A customer-reply drafter rewrites the grounded answer as a friendly text or email without changing the facts. It is backed by a versioned prompt library, an A/B evaluation harness, and guardrails against prompt injection and PII leaks.
- **Business Impact**: Confident, consistent answers on the first call, with no hold time and no guessing. New hires get up to speed without pulling the owner off a job. In a 22-case evaluation against the live model, it found the right guide 14/14 times, declined out-of-scope questions 4/4 times, and blocked 4/4 hijack attempts. None of its 28 customer replies invented a price or number.

#### [AI Email Assistant for Microsoft 365](https://github.com/michaelromero212/AI-Email-Assistant)
*An AI-powered inbox copilot for Outlook that prioritizes email, extracts projects, references, and deadlines, and tracks what still needs a reply.*
- **Problem**: Busy professionals lose time triaging crowded inboxes. Urgent client emails sit next to newsletters, and invoice numbers, deadlines, and unanswered threads are buried where they're easy to miss.
- **Solution**: A FastAPI + React/TypeScript app that connects to Microsoft 365 through the Graph API (MSAL delegated auth) and uses Google Gemini to score every email 1–10 with a one-line reason. It groups mail by project, extracts invoice, ticket, and PO numbers and deadlines (including relative ones like "by Friday"), and builds a reply queue that clears itself by checking Sent Items. An AI assistant answers questions about the inbox, and every insight cites its source email. A no-sign-in demo mode runs the full app on a fictional inbox.
- **Business Impact**: Turns a flat inbox into a prioritized work queue so nothing urgent or overdue slips through. Privacy is built in: email is fetched per request, analyzed in memory, and never stored; HTML is sanitized before display; and citations to emails the model wasn't given are dropped server-side. An offline pytest suite runs in GitHub Actions CI on every push.

#### [eCommerce Fraud & Risk Detection AI Platform](https://github.com/michaelromero212/eCommerce-Fraud-and-Risk-Detection-tool)
*A production-grade eCommerce Fraud & Risk Detection AI platform demonstrating advanced rules-based scoring, interactive data science visualizations, and generative AI workflow integration.*
- **Problem**: Security operations and fraud teams are overwhelmed by high volumes of transaction alerts and lack the immediate context needed to quickly distinguish legitimate high-value customers from sophisticated attacks (like Account Takeovers), leading to manual bottlenecks, alert fatigue, and revenue loss.
- **Solution**: A robust Python analytics pipeline (built with Pandas, SQLAlchemy, and Streamlit) that automates the ingestion, scoring, and visualization of transactional data. It features a multi-layered risk engine simulating Threat Intelligence (ASN scoring) and ATO detection, an interactive dashboard utilizing advanced Plotly visualizations (Choropleth maps, statistical Treemaps), and native Google Gemini AI integration to generate qualitative, plain-English explanations for flagged anomalies.
- **Business Impact**: Transforms raw, noisy eCommerce transaction logs into actionable, prioritized threat intelligence. Dramatically reduces manual investigation time for fraud analysts, accelerates incident response for critical threats, and empowers non-technical stakeholders with immediate transparency into complex risk decisions.

#### [Deepfake Data Forge: Multi-Modal MLOps Pipeline](https://github.com/michaelromero212/deepfake-data-tool)
*End-to-end dataset preparation infrastructure demonstrating advanced data engineering, multi-modal processing (audio/video/image), and strict validation contracts for AI detection models.*
- **Problem**: ML teams training deepfake detection models spend 80% of their time on unglamorous data wrangling—struggling with inconsistent file structures, corrupt media, undocumented label changes, and misaligned detection scores across hundreds of thousands of multi-modal assets.
- **Solution**: A robust Python pipeline (built with Pydantic, Polars, and OpenCV) that automates the ingestion, labeling, and preprocessing of images, video, and audio. It features a mock EfficientNet ONNX classifier for baseline scoring, strict SHA-256 versioning algorithms to separate dev/training splits, schema-enforced JSON validation reports, and automated S3 cloud storage integration.
- **Business Impact**: Transforms messy, unstructured directories of synthetic and real media into rigorously version-controlled, production-ready ML datasets. Guarantees 100% data integrity before model training begins, significantly accelerating research-to-production deployment for AI-generated media detection.

#### [GTM-AI-Workflow-Simulator](https://github.com/michaelromero212/GTM-AI-Workflow-Simulator)
*Reducing friction across the GTM customer journey with AI workflows.*
- **Problem**: Sales and CS teams lose pipeline velocity to manual lead research, inconsistent deal inspection, and reactive post-sales workflows — with no governance framework to safely deploy AI into these processes.
- **Solution**: A simulator that models AI agent deployment across the full revenue lifecycle — pipeline generation, deal execution, onboarding, and renewal — with governance guardrails, QA gates, A/B testing, and KPI tracking built in from day one.
- **Impact (Simulated)**: ~40% reduction in SDR research time, AI suggestion acceptance improved from 68% → 82% via structured prompt iteration, hallucination rate cut from 11% → 3% through pre-deployment QA.

#### [Databricks PS Knowledge Copilot](https://github.com/michaelromero212/Databricks-PS-Knowledge-Copilot)
*Enterprise RAG assistant for Professional Services teams.*
- **Problem**: Knowledge latency in high-stakes consulting environments leads to wasted search time and inconsistent answers across geographically distributed teams.
- **Solution**: A FastAPI + React knowledge assistant using Retrieval-Augmented Generation (RAG) to ingest technical documentation and provide grounded, source-cited answers. Features local LLM integration (HuggingFace), ChromaDB vector search, and AI-powered document analysis with auto-generated summaries and topic tags.
- **Business Impact**: Eliminates consultant "search time," centralizes tribal knowledge, and ensures consistent, accurate answers across the PS organization—directly enabling faster client engagements.

#### [Engagement Runbook Generator](https://github.com/michaelromero212/Databricks-PS-AI-Engagement-Runbook-Generator)
*Automating the consulting lifecycle with Databricks-native tooling.*
- **Problem**: Manual formatting of engagement artifacts from kickoff notes, Slack exports, and architecture docs is error-prone and time-intensive—taking hours per engagement.
- **Solution**: An NLP-driven automation tool using Python, FastAPI, and Databricks Workflows to ingest unstructured data and generate standardized runbooks. Features MLflow experiment tracking, Bronze-layer data validation, and automated extraction of technologies, risks, deliverables, and timelines.
- **Business Impact**: Reduces runbook creation from **hours to minutes**, enables PS teams to scale concurrent engagements without manual overhead, and guarantees standardized document formats for all customer-facing deliverables.


#### [AI SDR Performance Operations Dashboard](https://github.com/michaelromero212/AI-SDR-Performance-Operations-Dashboard)
*Production-grade AI agent lifecycle management with governance, QA, and real-time monitoring.*
- **Problem**: Managing AI sales agents at scale requires governance, quality assurance, and continuous optimization—not just LLM deployment.
- **Solution**: A complete AI Operations platform featuring automated QA (15+ test scenarios), compliance frameworks, A/B testing, conversion analytics, and real-time agent monitoring.
- **Business Impact**: Demonstrates the full AI Ops PM skill set: process optimization, governance documentation, UAT coordination, KPI tracking, and field enablement.

---

### 📂 Repository Index

| Category | Description |
| :--- | :--- |
| **AIOps & Reliability** | **[AI Pipeline Monitor](https://github.com/michaelromero212/ai-pipeline-reliability-monitor)** (Drift Detection) & **[Workflow Inspector](https://github.com/michaelromero212/Databricks-PS-AI-Workflow-Inspector)**. |
| **Data & Automation** | Log analysis, data quality guardrails, and business operations efficiency tools. |
| **Security & Audits** | **[Threat Anomaly Dashboard](https://github.com/michaelromero212/Cyber-Threat-Anomaly-Detection-Dashboard)** & Compliance Automation. |
| **[AI Innovation Labs](https://github.com/michaelromero212?q=demo)** | Experiments, evaluations, and prototype demos. |

---

### 🌐 Beyond the Code
I hold a **B.S. in Information Technology** from George Mason University and an active **DoD Secret Clearance**. My journey has taken me from automating **cybersecurity compliance and audit workflows at CACI** to engineering **high-scale AI data pipelines for deepfake detection at McAfee**. 

I am deeply passionate about **working with data**, **building interactive dashboards**, and **identifying business operations** that can be automated to drive efficiency. This GitHub profile serves as my primary project hub, where I host my work in bridging the gap between raw data and operational intelligence.

I specialize in building the "connective tissue"—the automation, observability, and data quality guardrails—that makes AI work in production.

[LinkedIn](https://www.linkedin.com/in/michaelromero219/) | [Resume (Contact for Copy)](#)
