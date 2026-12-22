<div align="center">

<a href="https://dkumar-ai.github.io/PORTFOLIO-V2/">
  <img src="https://readme-typing-svg.demolab.com?font=Cinzel+Decorative&weight=900&size=52&duration=3000&pause=99999&color=D4A843&center=true&vCenter=true&width=800&height=90&lines=Devesh+Kumar" alt="Devesh Kumar" />
</a>

<img src="https://readme-typing-svg.demolab.com?font=Cinzel&weight=400&size=16&duration=99999&pause=99999&color=888888&center=true&vCenter=true&width=600&height=30&lines=Applied+AI+%26+GenAI+Engineer" />

<br/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=15&duration=2800&pause=900&color=D4A843&center=true&vCenter=true&width=700&lines=Building+Production+AI+Systems;Multi-Agent+Systems+%7C+RAG+%7C+LLM+Evaluation;From+LLM+Prototypes+to+Production;Open+to+GenAI+Engineering+Opportunities)](https://git.io/typing-svg)

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0d0d0d?style=for-the-badge&logo=linkedin&logoColor=D4A843)](https://www.linkedin.com/in/dkumar-ai/)
[![Portfolio](https://img.shields.io/badge/Portfolio-0d0d0d?style=for-the-badge&logo=firefoxbrowser&logoColor=D4A843)](https://dkumar-ai.github.io/PORTFOLIO-V2/)
[![GitHub](https://img.shields.io/badge/GitHub-0d0d0d?style=for-the-badge&logo=github&logoColor=D4A843)](https://github.com/dkumar-ai)
[![Email](https://img.shields.io/badge/Email-0d0d0d?style=for-the-badge&logo=gmail&logoColor=D4A843)](mailto:devesh47ak@gmail.com)

<br/>

![Profile Views](https://komarev.com/ghpvc/?username=dkumar-ai&color=8B6914&style=for-the-badge&label=PROFILE+VIEWS)

</div>

---

## DOSSIER

```python
class DeveshKumar:

    institute = "Chandigarh University"
    degree = "B.E. — Computer Science & Engineering (AI & ML)"
    graduation = 2026
    location = "Bikaner, Rajasthan, India"
    role = "Applied AI / GenAI Engineer"

    experience = {
        "Banao Technologies": "Jr. Applied AI Developer (May–Nov 2026)",
    }

    shipped = {
        "Vidya AI": "Real-Time Voice AI Interview Platform",
        "CacheGuard": "Semantic Cache Safety Benchmark",
        "Brok": "Deterministic AI Architecture Reviewer",
        "diffprompt": "LLM Prompt Evaluation CLI",
        "Cascade AI": "Multi-Agent LLM Orchestration",
    }

    stack = {
        "LLM": [
            "Gemini API", "Groq API", "LiteLLM",
            "LangChain", "RAG", "MCP", "AI Agents"
        ],
        "Backend": [
            "Python", "FastAPI", "Flask",
            "WebSockets", "SQL"
        ],
        "Databases": [
            "Pinecone", "Qdrant", "Firestore"
        ],
        "Infrastructure": [
            "Docker", "AWS ECS", "AWS EC2",
            "Firebase", "OpenTelemetry", "Git"
        ],
    }

    philosophy = "Building AI is not enough. It has to work reliably in production."

    seeking = "GenAI Engineer / Applied AI Engineer Opportunities"

    def ship(self, idea):
        prototype = self.build(idea)
        tested = self.validate(prototype)
        deployed = self.deploy(tested)
        return deployed  # Production-ready, not just a prototype.
```

---

## PROJECTS

### CASCADE AI — Multi-Agent LLM Orchestration

![Python](https://img.shields.io/badge/Python-2d2d2d?style=flat-square&logo=python)
![Groq](https://img.shields.io/badge/Groq_API-2d2d2d?style=flat-square)
![Firestore](https://img.shields.io/badge/Firestore-2d2d2d?style=flat-square&logo=firebase)

Multi-agent LLM orchestration system built with Python, Groq API and Firestore.

- Implemented intent-based routing to coordinate multiple agents.
- Built fallback paths to handle agent and workflow failures.
- Added persistent, per-user conversational memory using Firestore.
- Designed workflows for coordinated multi-step execution.

**Not just an LLM wrapper. A system designed to coordinate intelligent workflows.**

---

### CACHEGUARD — Semantic Cache Safety Benchmark

![Python](https://img.shields.io/badge/Python-2d2d2d?style=flat-square&logo=python)
![LiteLLM](https://img.shields.io/badge/LiteLLM-2d2d2d?style=flat-square)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-2d2d2d?style=flat-square)

An independent benchmark focused on improving the reliability of semantic caching in LLM applications.

- Reduced incorrect cached answers by **61.2%** while retaining 86.9% of legitimate hits.
- Implemented a local-judge LiteLLM hook.
- Measured a 10.5% false-hit rate on QQP at a 0.80 similarity threshold.
- Traced cache decisions using OpenTelemetry.

---

### BROK — Deterministic AI Architecture Reviewer

![Python](https://img.shields.io/badge/Python-2d2d2d?style=flat-square&logo=python)
![MCP](https://img.shields.io/badge/MCP-2d2d2d?style=flat-square)

A deterministic architecture-review system that produces auditable capacity estimates without relying on LLM arithmetic.

- Applied Little's Law for capacity estimation.
- Built a 53-entry cited knowledge base.
- Implemented a five-rule anti-pattern linter.
- Designed abstention behavior for unsupported architecture decisions.

---

### DIFFPROMPT — LLM Prompt Evaluation CLI

![Python](https://img.shields.io/badge/Python-2d2d2d?style=flat-square&logo=python)
![Groq](https://img.shields.io/badge/Groq_API-2d2d2d?style=flat-square)

A command-line tool for comparing and evaluating LLM prompt outputs.

- Runs reproducible evaluations using temperature-zero generation.
- Uses line-level similarity scoring to compare outputs.
- Reduces manual prompt-output review time from minutes to seconds.
- Built using Python, Groq API, difflib, Click and Rich.

---

## EXPERIENCE

### Banao Technologies (ATGWORLD Networks)

**Jr. Applied AI Developer | May 2026 – November 2026**

- Built a real-time voice AI interview system for the Vidya learning platform using FastAPI, WebSockets and Gemini Live API.
- Integrated Pinecone-backed session state and deployed on AWS ECS Fargate.
- Resolved duplicate turn events and mid-sentence voice interruptions through buffer handling and silence-threshold tuning.
- Engineered an LLM evaluator that converts interview transcripts into readiness scores, skill breakdowns and timestamped coaching moments.
- Debugged lost evaluation fields by tracing data through LLM output, schema validation and backend payloads.
- Architected a four-stage course-generation pipeline with validated structured handoffs.
- Delivered automated Flask project briefs and contributed to product video generation workflows.

---

## ARSENAL

<div align="center">

**LANGUAGES**

![Python](https://img.shields.io/badge/Python-1a1a1a?style=for-the-badge&logo=python&logoColor=D4A843)
![SQL](https://img.shields.io/badge/SQL-1a1a1a?style=for-the-badge&logo=postgresql&logoColor=D4A843)

**MACHINE LEARNING / DEEP LEARNING**

![PyTorch](https://img.shields.io/badge/PyTorch-1a1a1a?style=for-the-badge&logo=pytorch&logoColor=D4A843)
![TensorFlow](https://img.shields.io/badge/TensorFlow-1a1a1a?style=for-the-badge&logo=tensorflow&logoColor=D4A843)
![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-1a1a1a?style=for-the-badge&logo=scikitlearn&logoColor=D4A843)
![LightGBM](https://img.shields.io/badge/LightGBM-1a1a1a?style=for-the-badge)
![CatBoost](https://img.shields.io/badge/CatBoost-1a1a1a?style=for-the-badge)
![SHAP](https://img.shields.io/badge/SHAP-1a1a1a?style=for-the-badge)
![Pandas](https://img.shields.io/badge/Pandas-1a1a1a?style=for-the-badge&logo=pandas&logoColor=D4A843)
![NumPy](https://img.shields.io/badge/NumPy-1a1a1a?style=for-the-badge&logo=numpy&logoColor=D4A843)

**LLM & GENERATIVE AI**

![LangChain](https://img.shields.io/badge/LangChain-1a1a1a?style=for-the-badge)
![OpenAI](https://img.shields.io/badge/OpenAI-1a1a1a?style=for-the-badge&logo=openai&logoColor=D4A843)
![HuggingFace](https://img.shields.io/badge/HuggingFace-1a1a1a?style=for-the-badge&logo=huggingface&logoColor=D4A843)
![RAG](https://img.shields.io/badge/RAG-1a1a1a?style=for-the-badge)
![Ollama](https://img.shields.io/badge/Ollama-1a1a1a?style=for-the-badge)
![LiteLLM](https://img.shields.io/badge/LiteLLM-1a1a1a?style=for-the-badge)
![MCP](https://img.shields.io/badge/MCP-1a1a1a?style=for-the-badge)

**BACKEND & INFRASTRUCTURE**

![FastAPI](https://img.shields.io/badge/FastAPI-1a1a1a?style=for-the-badge&logo=fastapi&logoColor=D4A843)
![Docker](https://img.shields.io/badge/Docker-1a1a1a?style=for-the-badge&logo=docker&logoColor=D4A843)
![AWS](https://img.shields.io/badge/AWS-1a1a1a?style=for-the-badge&logo=amazonaws&logoColor=D4A843)
![Firebase](https://img.shields.io/badge/Firebase-1a1a1a?style=for-the-badge&logo=firebase&logoColor=D4A843)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-1a1a1a?style=for-the-badge&logo=githubactions&logoColor=D4A843)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-1a1a1a?style=for-the-badge)

**DATABASES**

![Pinecone](https://img.shields.io/badge/Pinecone-1a1a1a?style=for-the-badge)
![Qdrant](https://img.shields.io/badge/Qdrant-1a1a1a?style=for-the-badge)
![Firestore](https://img.shields.io/badge/Firestore-1a1a1a?style=for-the-badge&logo=firebase&logoColor=D4A843)

</div>

---

## CERTIFICATIONS

- Oracle Generative AI Certified Professional — Oracle University
- Microsoft Certified: AI & ML Engineering
- IBM Professional Certificate in AI Analyst & Computer Vision

---

## GITHUB STATISTICS

<div align="center">

<img height="180em" src="https://github-readme-stats.vercel.app/api?username=dkumar-ai&show_icons=true&include_all_commits=true&hide_border=true&bg_color=0d0d0d&title_color=D4A843&icon_color=8B6914&text_color=e0e0e0&ring_color=D4A843"/>

<img height="180em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=dkumar-ai&layout=compact&hide_border=true&bg_color=0d0d0d&title_color=D4A843&text_color=e0e0e0&langs_count=8"/>

<br/>

[![GitHub Streak](https://streak-stats.demolab.com?user=dkumar-ai&hide_border=true&background=0d0d0d&ring=D4A843&fire=F0DEB4&currStreakLabel=D4A843&sideLabels=e0e0e0&dates=888888&stroke=2d2d2d&currStreakNum=F0DEB4&sideNums=e0e0e0)](https://github.com/dkumar-ai)

<br/>

[![Activity Graph](https://github-readme-activity-graph.vercel.app/graph?username=dkumar-ai&bg_color=0d0d0d&color=D4A843&line=8B6914&point=F0DEB4&area=true&hide_border=true&radius=4)](https://github.com/dkumar-ai)

</div>

---

## CODING ACTIVITY

<div align="center">

![WakaTime](https://img.shields.io/badge/WakaTime-Live_Coding_Statistics-0d0d0d?style=for-the-badge&logo=wakatime&logoColor=D4A843)

</div>

> Coding metrics powered by WakaTime and GitHub Actions.
> Automatically updated daily.

<!--START_SECTION:waka-->
<!--END_SECTION:waka-->

---

## LET'S BUILD SOMETHING

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Cinzel&weight=600&size=17&duration=99999&pause=99999&color=D4A843&center=true&vCenter=true&width=700&height=35&lines=Open+to+GenAI+%26+Applied+AI+Engineering+Opportunities" />

<br/>

[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-D4A843?style=for-the-badge&logo=linkedin&logoColor=0d0d0d)](https://www.linkedin.com/in/dkumar-ai/)
[![Email](https://img.shields.io/badge/Contact_Me-D4A843?style=for-the-badge&logo=gmail&logoColor=0d0d0d)](mailto:devesh47ak@gmail.com)

<br/><br/>

*"A model that runs only on your laptop is not a product."*

</div>
