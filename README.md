<!-- ==================== HEADER ==================== -->

<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:112D32,100:14B8A6&height=200&section=header&text=Kanalpreet%20Kaur&fontSize=48&fontColor=FFFFFF&fontAlignY=38&desc=AI%20Engineer%20%E2%80%A2%20LLM%20Systems%20%E2%80%A2%20Agentic%20AI%20%E2%80%A2%20Voice%20AI&descSize=17&descAlignY=60&animation=fadeIn" alt="Kanalpreet Kaur — AI Engineer" />

### Building AI systems that retrieve, reason, converse, and verify.

Final-year B.Tech CSE (AI & ML) student at I.K. Gujral Punjab Technical University  
Class of 2027

<br/>

<a href="https://www.linkedin.com/in/kanalpreet-kaur-479079327">
  <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" height="26" alt="LinkedIn"/>
</a>
&nbsp;
<a href="mailto:kanalpreetk@gmail.com">
  <img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" height="26" alt="Email"/>
</a>
&nbsp;
<a href="https://github.com/Kanalpreet">
  <img src="https://img.shields.io/badge/GitHub-24292F?style=flat-square&logo=github&logoColor=white" height="26" alt="GitHub"/>
</a>

<br/><br/>

<img src="https://img.shields.io/badge/Open%20to-Internships%20%26%20Entry--Level%20Roles-14B8A6?style=flat-square&labelColor=1B2533" height="24" alt="Open to internships and entry-level roles"/>

<br/><br/>

[About](#about-me) &nbsp; · &nbsp;
[Projects](#selected-projects) &nbsp; · &nbsp;
[Tech Stack](#technical-skills) &nbsp; · &nbsp;
[Experience](#experience--training) &nbsp; · &nbsp;
[Activity](#github-activity)

</div>

<br/>

<!-- ==================== ABOUT ==================== -->

## About Me

I build Python backends for AI applications, with a focus on **LLM systems, multi-agent workflows, retrieval and real-time voice AI**.

One question guides my work across projects.

> **What should the model decide, and what should the code verify?**

In BimaCheck, I check model-proposed actions against the original conversation.
In EcoHealth, Python calculates the risk score and the model explains it.
In RegMind, I validate citations against retrieved evidence.

I'm particularly interested in how AI systems handle incomplete information, conflicting evidence and uncertain model outputs.

<br/>

<!-- ==================== PROJECTS ==================== -->

## Selected Projects

Three projects exploring different challenges in applied AI engineering.

<table>
<tr>
<td valign="top">

### 01 &nbsp; [EcoHealth](https://github.com/Kanalpreet/ecohealth)

**Multi-Agent AI · Personalized Climate-Health Intelligence**

<img src="https://img.shields.io/badge/LangGraph-0F766E?style=flat-square" alt="LangGraph"/>
<img src="https://img.shields.io/badge/Multi--Agent_Systems-0F766E?style=flat-square" alt="Multi-Agent Systems"/>
<img src="https://img.shields.io/badge/Hybrid_RAG-0F766E?style=flat-square" alt="Hybrid RAG"/>

Two people in the same household can have different risk estimates for the same weather. EcoHealth helps families understand those differences and compare time windows for daily routines and travel.

**What I built**

- Developed the backend and AI workflows using FastAPI and LangGraph.
- Designed a supervisor that routes tasks across four specialist agents covering environment, activity, research and travel.
- Separated deterministic risk calculations from LLM-generated explanations.
- Integrated retrieval over 53 locally authored knowledge cards, with verification, up to two revisions and a template fallback.

<sub>The scoring model has not been clinically validated.</sub>

<br/><br/>

`Python` `FastAPI` `LangGraph` `ChromaDB` `BM25` `PostgreSQL`

<br/>

<a href="https://github.com/Kanalpreet/ecohealth">
  <img src="https://img.shields.io/badge/View_Repository-0D1117?style=flat-square&logo=github&logoColor=white" height="24" alt="View EcoHealth repository"/>
</a>

</td>
</tr>
</table>

<table>
<tr>
<td valign="top">

### 02 &nbsp; [RegMind AI](https://github.com/Kanalpreet/regmind-ai)

**Hybrid RAG · Regulatory Compliance Intelligence**

<img src="https://img.shields.io/badge/Hybrid_Search-1D4ED8?style=flat-square" alt="Hybrid Search"/>
<img src="https://img.shields.io/badge/Rank_Fusion-1D4ED8?style=flat-square" alt="Rank Fusion"/>
<img src="https://img.shields.io/badge/Citation_Validation-1D4ED8?style=flat-square" alt="Citation Validation"/>

A regulatory compliance copilot that helps reviewers ask questions, inspect cited passages and compare internal policy clauses against regulatory requirements.

**What I built**

- Combined BM25 keyword search and Pinecone vector search using Reciprocal Rank Fusion for question answering.
- Indexed 329 regulatory chunks and 117 internal-policy chunks.
- Implemented separate vector retrieval for policy clause comparison.
- Added source ID and quotation validation, with four comparison outcomes — Conflict, Stricter, Aligned and Unclear.

<br/>

`Python` `FastAPI` `Pinecone` `FastEmbed` `BM25` `Groq` `React`

<br/>

<a href="https://github.com/Kanalpreet/regmind-ai">
  <img src="https://img.shields.io/badge/View_Repository-0D1117?style=flat-square&logo=github&logoColor=white" height="24" alt="View RegMind AI repository"/>
</a>

</td>
</tr>
</table>

<table>
<tr>
<td valign="top">

### 03 &nbsp; [BimaCheck AI](https://github.com/vanshbhutani1405/BimaCheck-AI)

**Real-Time Voice AI · Conversational Insurance Verification**

<img src="https://img.shields.io/badge/Voice_AI-7C3AED?style=flat-square" alt="Voice AI"/>
<img src="https://img.shields.io/badge/Real--Time_Audio-7C3AED?style=flat-square" alt="Real-Time Audio"/>
<img src="https://img.shields.io/badge/Hindi_%26_Hinglish-7C3AED?style=flat-square" alt="Hindi and Hinglish"/>

A conversational voice agent that asks customers to explain an insurance policy in their own words and checks their understanding of seven policy details.

**My contribution**

- Co-built the real-time voice workflow using LiveKit, Gnani and Gemini.
- Defined the Green, Amber and Red verdict rules.
- Implemented transcript-based verification of model-proposed actions against policy data.
- Handled answers spread across speech segments by allowing brief continuations before evaluation.

<br/>

`LiveKit` `Gnani Prisma` `Gnani Timbre` `Gemini` `Python` `TypeScript`

<br/>

<a href="https://github.com/vanshbhutani1405/BimaCheck-AI">
  <img src="https://img.shields.io/badge/View_Repository-0D1117?style=flat-square&logo=github&logoColor=white" height="24" alt="View BimaCheck AI repository"/>
</a>

</td>
</tr>
</table>

<br/>

<!-- ==================== OTHER PROJECTS ==================== -->

<details>
<summary><strong>View more machine learning projects</strong></summary>

<br/>

| Project | Description | Technologies |
| :--- | :--- | :--- |
| [Student Performance Prediction](https://github.com/Kanalpreet/mlproject) | Trained and tuned a regression model with cross-validation and served predictions through Flask. | CatBoost, Flask, scikit-learn |
| [FarmCulture](https://github.com/vanshbhutani1405/FarmCulture) | Crop recommendations using soil and weather inputs. Presented at NIT Hamirpur. | Random Forest, Gemini |
| [Book Recommendation System](https://github.com/Kanalpreet/recommendationSystem) | Collaborative filtering using cosine similarity. | Python, pandas, scikit-learn |

</details>

<br/>

<!-- ==================== TECH STACK ==================== -->

## Technical Skills

<div align="center">

<img src="https://skillicons.dev/icons?i=python,fastapi,postgres,supabase,sklearn,flask,git,github,vscode&theme=dark&perline=9" alt="Python, FastAPI, PostgreSQL, Supabase, scikit-learn, Flask, Git, GitHub and VS Code"/>

<br/><br/>

</div>

| Domain | Technologies & Concepts |
| :--- | :--- |
| **LLM Engineering** | LangChain · LangGraph · Tool Calling · Structured Outputs · Prompt Engineering |
| **Agentic AI** | Multi-Agent Orchestration · Supervisor Workflows · State Management · Verification |
| **RAG & Search** | Pinecone · ChromaDB · BM25 · Embeddings · Hybrid Search · Reciprocal Rank Fusion |
| **Voice AI** | LiveKit · Gnani · Speech-to-Text · Text-to-Speech · Turn Handling · Multilingual Number Parsing |
| **Backend** | Python · FastAPI · Pydantic · SQLAlchemy · Alembic · REST APIs |
| **Databases** | SQL · PostgreSQL · Supabase |
| **Machine Learning** | scikit-learn · CatBoost · Random Forest · NumPy · pandas · Cross-Validation · Hyperparameter Tuning |
| **Evaluation & Testing** | Retrieval Evaluation · Citation Validation · pytest · Hypothesis |
| **Developer Tools** | Git · GitHub · VS Code · Render |

<br/>

<!-- ==================== EXPERIENCE ==================== -->

## Experience & Training

### AI Backend Engineering Intern

**FlyRank AI** &nbsp; · &nbsp; July 2026 – August 2026

- Built backend APIs for scheduling and publishing campaigns.
- Implemented idempotent retries and recovery mechanisms for failed or stalled publishing jobs.

`Python` `Backend Development` `REST APIs` `Job Recovery`

<br/>

### Python & Data Science Trainee

**CBA Infotech** &nbsp; · &nbsp; June 2025 – July 2025

- Cleaned, transformed and explored datasets using Python, NumPy and pandas.

`Python` `NumPy` `pandas` `Data Analysis`

<br/>

<!-- ==================== GITHUB ACTIVITY ==================== -->

## GitHub Activity

<div align="center">

<img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=Kanalpreet&bg_color=0D1117&color=94A3B8&line=14B8A6&point=5EEAD4&area=true&area_color=134E4A&hide_border=true&hide_title=true&radius=8" alt="Kanalpreet's GitHub contribution activity"/>

</div>

<br/>

<!-- ==================== CONTACT ==================== -->

<div align="center">

### Let's Connect

I'm open to AI engineering internships and entry-level opportunities in  
**LLM Systems, Agentic AI, Voice AI and Python Backend Engineering.**

<br/>

<a href="https://www.linkedin.com/in/kanalpreet-kaur-479079327">
  <img src="https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Connect on LinkedIn"/>
</a>
&nbsp;
<a href="mailto:kanalpreetk@gmail.com">
  <img src="https://img.shields.io/badge/Get_in_Touch-0F766E?style=for-the-badge&logo=gmail&logoColor=white" alt="Get in touch by email"/>
</a>

<br/><br/>

<sub>kanalpreetk@gmail.com</sub>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:112D32,100:14B8A6&height=100&section=footer" alt=""/>

</div>
