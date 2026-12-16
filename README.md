<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1e3a8a,100:2563eb&height=190&section=header&text=Nitin%20Goyal&fontSize=58&fontColor=ffffff&fontAlignY=36&desc=AI%20Engineer%20%7C%20LLM%20Agents%20%C2%B7%20RAG%20%C2%B7%20Document%20AI%20%C2%B7%20Evals&descAlignY=58&descSize=18" width="100%"/>

<a href="https://github.com/nitin3150"><img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=2800&pause=900&color=60A5FA&center=true&vCenter=true&width=720&lines=Shipping+document+AI+for+healthcare+revenue+cycle;Building+the+guardrails+layer+for+LLM+agents;LangGraph+%C2%B7+DSPy+%C2%B7+MCP+%C2%B7+Gemini+%C2%B7+RAGAS;Prototype+%E2%86%92+production%2C+with+evals+in+the+loop" alt="Typing SVG"/></a>

<a href="https://www.linkedin.com/in/nitin-k-g"><img src="https://img.shields.io/badge/LinkedIn-nitin--k--g-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="https://nitin3150.github.io"><img src="https://img.shields.io/badge/Portfolio-nitin3150.github.io-111827?style=for-the-badge&logo=githubpages&logoColor=white"/></a>
<a href="https://x.com/_nitin_goyal"><img src="https://img.shields.io/badge/X-@__nitin__goyal-000000?style=for-the-badge&logo=x&logoColor=white"/></a>
<a href="mailto:nitingoyal3150@gmail.com"><img src="https://img.shields.io/badge/Email-nitingoyal3150@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/></a>

<a href="https://pypi.org/project/agentsentinel-ai/"><img src="https://img.shields.io/pypi/v/agentsentinel-ai?style=flat-square&label=agentsentinel-ai&color=2563eb"/></a>
<a href="https://pepy.tech/project/agentsentinel-ai"><img src="https://static.pepy.tech/badge/agentsentinel-ai/month"/></a>
<img src="https://img.shields.io/badge/Hackathon-Best%20Use%20of%20CoreWeave-f59e0b?style=flat-square"/>
<img src="https://img.shields.io/badge/MS%20AI-Northeastern%20(3.95%20GPA)-c8102e?style=flat-square"/>

</div>

---

### `$ whoami`

```yaml
name:      Nitin Goyal
role:      AI Engineer @ CognitiveHealth Technologies (iCAN ONE, agentic healthcare revenue cycle)
based_in:  Boston, MA
builds:    [LLM agents, RAG, document AI, LLM evals, guardrails, data pipelines]
shipped:   [production Gemini doc pipeline, AgentSentinel on PyPI, Saddle (hackathon winner)]
education: MS Artificial Intelligence, Northeastern University
open_to:   AI Engineer · Applied AI · LLM Engineer · Forward Deployed Engineer
work_auth: US (F-1 OPT, STEM OPT eligible)
```

### What I'm building now

**AI Engineer, CognitiveHealth Technologies** · Aug 2026 to present *(company code is private, so here is the short version)*

- Production **8-stage Gemini document pipeline** that reads scanned EOBs, remittances and denial letters (80+ page files), classifies them into **93 document types**, extracts claim and line-level data, and outputs balanced **X12 835 EDI**.
- Profiled **507 model calls** (extraction = **72%** of run time) and presented the cost and latency plan: right-sized page images (est. 30-50% fewer image tokens), Batch API (~50% cheaper async runs) and prompt caching.
- Production hardening: checkpointed resume, idempotent batches, 429/5xx retries, an 835 balancing gate and an SLA-prioritized human-in-the-loop exception queue.
- Designing the **Ontology Engine**: an LLM proposes field and code mappings, people approve them, and approved mappings compile to versioned MySQL tables behind a golden regression suite.

### Featured open source

<table>
<tr>
<td width="50%" valign="top">

#### [AgentSentinel](https://github.com/nitin3150/agentsentinel)
Inspect, optimize and stress-test LLM agents **before** they ship.

```bash
pip install agentsentinel-ai
agentsentinel audit agent.py --compliance hipaa,soc2,owasp,pii
```

- 7 risk analyzers: prompt injection, tool quality, memory leakage, persona drift, hallucination risk
- Red-teaming across 10 attack categories; guardrails cut attack success **80% → 40%**
- HIPAA, SOC 2, OWASP LLM Top 10 and PII checks from YAML rules + your policy PDFs
- Provider-agnostic via LiteLLM; demos for LangChain, LangGraph, CrewAI, ADK, LlamaIndex

`LangGraph` `DSPy` `LiteLLM` `Pydantic` `Click`

</td>
<td width="50%" valign="top">

#### [Saddle](https://github.com/rudybxn/saddle)
**Best Use of CoreWeave** · Multi-Agent Orchestration Hackathon, Boston Tech Week (AGI House x Sundai x W&B, 80+ teams)

A self-improving harness that diagnoses coordination failures in a multi-agent team and rewires its topology, with no human config changes.

- Answer correctness **0.65 → 0.92** across 4 generations
- 5 Weave-instrumented coordination scorers, one change per generation
- Built by a 2-person team in one day

`LangGraph` `W&B Weave` `DSPy` `CoreWeave`

</td>
</tr>
</table>

### More builds

| Project | What it does | Stack |
|---|---|---|
| [animind_ai](https://github.com/nitin3150/animind_ai) | Natural language to Manim animations via a multi-agent pipeline (JSON spec, code generation, validation, self-correction) with sandboxed E2B execution | Python · LLM agents · E2B |
| [visaIntel](https://github.com/nitin3150/visaIntel) | RAG chatbot grounded in scraped USCIS pages for visa and immigration questions | Python · RAG · embeddings |
| [plant-disease](https://github.com/nitin3150/plant-disease) | Leaf-image classifier for 38 diseases across 14 crops (97% test accuracy) with Grad-CAM explanations | PyTorch · EfficientNet-B3 |
| [NYC-Traffic-Accident-Prediction](https://github.com/nitin3150/NYC-Traffic-Accident-Prediction) | PySpark ETL over 2M+ traffic records; Random Forest vs XGBoost for high-risk zones | PySpark · XGBoost |
| [SmartBag backend](https://github.com/nitin3150/backend) | Team project: real-time quick-commerce API with WebSockets, Redis caching and JWT auth | FastAPI · PostgreSQL · Redis |

### Experience

| | Role | Highlights |
|---|---|---|
| **2026 to now** | AI Engineer, CognitiveHealth Technologies | Gemini document pipeline, 93 doc types, X12 835, Ontology Engine |
| **2025** | AI Engineer Intern, CognitiveHealth Technologies | LangGraph + OCR + RAG: review time **48h → 6h**, **80%** autonomous, **-40%** hallucinations (RAGAS, LLM-as-a-Judge) |
| **2021-2024** | Software Engineer, Open Access Technologies | ML forecasting on **1M+** smart-meter records/day (+25% accuracy), Spark Streaming anomaly detection (-40% failures), Airflow ETL (-30% runtime) |

### Toolbox

<p>
<img src="https://skillicons.dev/icons?i=python,fastapi,pytorch,sklearn,aws,docker,kubernetes,postgres,mysql,redis,mongodb,git,githubactions,linux&perline=14" />
</p>

<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangGraph"/> <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain"/> <img src="https://img.shields.io/badge/DSPy-6A0DAD?style=for-the-badge&logoColor=white" alt="DSPy"/> <img src="https://img.shields.io/badge/MCP-111827?style=for-the-badge&logo=anthropic&logoColor=white" alt="MCP"/> <img src="https://img.shields.io/badge/LiteLLM-FF6B6B?style=for-the-badge&logoColor=white" alt="LiteLLM"/> <img src="https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini"/> <img src="https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI"/> <img src="https://img.shields.io/badge/Anthropic-D97757?style=for-the-badge&logo=anthropic&logoColor=white" alt="Anthropic"/>
<img src="https://img.shields.io/badge/RAGAS-00A67E?style=for-the-badge&logoColor=white" alt="RAGAS"/> <img src="https://img.shields.io/badge/LangSmith-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangSmith"/> <img src="https://img.shields.io/badge/Langfuse-7C3AED?style=for-the-badge&logoColor=white" alt="Langfuse"/> <img src="https://img.shields.io/badge/W%26B%20Weave-FFBE00?style=for-the-badge&logo=weightsandbiases&logoColor=black" alt="W&B Weave"/> <img src="https://img.shields.io/badge/Apache%20Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white" alt="Apache Spark"/> <img src="https://img.shields.io/badge/Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white" alt="Airflow"/> <img src="https://img.shields.io/badge/XGBoost-2E7D32?style=for-the-badge&logoColor=white" alt="XGBoost"/> <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face"/>

---

<div align="center">

**Working on agents, RAG or document AI that has to hold up in production? Let's talk.**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2563eb,50:1e3a8a,100:0f172a&height=100&section=footer" width="100%"/>

</div>
