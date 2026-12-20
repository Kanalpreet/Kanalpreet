<img src="./header.svg" width="100%" alt="Kanalpreet Kaur — AI Engineer · LLM Systems · Agentic AI · Voice AI">
<p align="center">
  <a href="https://www.linkedin.com/in/kanalpreet-kaur-479079327"><img height="22" src="https://img.shields.io/badge/LinkedIn-17569A?style=flat-square" alt="LinkedIn"></a>
  &nbsp;
  <a href="mailto:kanalpreetk@gmail.com"><img height="22" src="https://img.shields.io/badge/Email-11665E?style=flat-square" alt="Email Kanalpreet"></a>
</p>
<p align="center"><sub>🟢 Open to AI Engineering internships and entry-level roles</sub></p>
About Me
I build AI systems that connect language models with data, tools and real-world workflows. My work spans retrieval-augmented generation, multi-agent systems and conversational AI, with a particular interest in reliability and evaluation.
🎓 B.Tech CSE (AI & ML) at I.K. Gujral Punjab Technical University · Class of 2027.
I’ve built voice workflows at Triniva and backend APIs at FlyRank AI.
I’m developing EcoHealth to help families plan daily routines and travel around changing environmental conditions.
I’m exploring LLM evaluation and agent orchestration, especially when evidence is incomplete.
Experience & Training
<table>
<tr><td>
<strong>Voice AI Developer</strong> · Triniva Pvt. Ltd. · <code>Oct–Dec 2026</code><br>
Built and tested <strong>LiveKit</strong> workflows for Hindi driver intake using Gemini Live and Sarvam AI. Connected streaming transcription, turn handling and spoken confirmations to form updates over RPC.
</td></tr>
<tr><td>
<strong>AI Backend Engineering Intern</strong> · FlyRank AI · <code>2026</code><br>
Built campaign scheduling APIs with <strong>FastAPI and PostgreSQL</strong>. Added idempotent retries so interrupted publishing jobs could resume without duplicating posts.
</td></tr>
<tr><td>
<strong>Python &amp; Data Science Trainee</strong> · CBA Infotech · <code>Jun–Jul 2025</code><br>
Used <strong>NumPy and pandas</strong> to clean, transform and explore raw datasets.
</td></tr>
</table>
Featured Projects
<table>
<tr><td>
<strong><a href="https://github.com/Kanalpreet/ecohealth">EcoHealth ↗</a></strong> · Multi-agent AI · Climate health
<p>I built the backend and AI workflows that help families compare personalized weather and air quality risks, understand what drives each estimate and choose times for routines and travel.</p>
<code>Python</code> <code>FastAPI</code> <code>LangGraph</code> <code>ChromaDB</code> <code>BM25</code> <code>PostgreSQL</code>
</td></tr>
</table>
<table>
<tr><td>
<strong><a href="https://github.com/Kanalpreet/regmind-ai">RegMind AI ↗</a></strong> · Hybrid RAG · Regulatory intelligence
<p>I built a compliance copilot that lets reviewers ask regulatory questions, inspect cited passages and compare internal clauses with requirements to distinguish stricter policies from conflicts.</p>
<code>FastAPI</code> <code>Pinecone</code> <code>FastEmbed</code> <code>BM25</code> <code>Groq</code> <code>React</code>
</td></tr>
</table>
<table>
<tr><td>
<strong><a href="https://github.com/vanshbhutani1405/BimaCheck-AI">BimaCheck AI ↗</a></strong> · Real-time voice AI · Insurance
<p>I co-built a Hindi and Hinglish voice agent that asks customers to explain their insurance policy in their own words and checks their understanding of seven policy details.</p>
<code>LiveKit</code> <code>Gnani Prisma</code> <code>Gnani Timbre</code> <code>Gemini</code> <code>Python</code> <code>TypeScript</code>
</td></tr>
</table>
<details>
<summary><strong>More machine learning projects</strong></summary>
Student Performance Prediction — Trained and tuned a CatBoost regression model with cross-validation and served predictions through Flask.
FarmCulture — Crop recommendations using soil and weather inputs, Random Forest and Gemini. Presented at NIT Hamirpur.
Book Recommendation System — Collaborative filtering with cosine similarity.
</details>
Behind the Engineering
<details>
<summary><strong>How can an AI agent explain a risk score without changing it?</strong></summary>
Python calculates the risk score before any model runs. A LangGraph supervisor routes questions to environment, activity, research and travel specialists. The writer draws on 53 knowledge cards. Rule-based and model checks review the guidance, with template fallback after two unsuccessful revisions. The score has not been clinically validated.
Explore EcoHealth ↗
</details>
<details>
<summary><strong>How can a user verify that an LLM answer is supported by its sources?</strong></summary>
For Q&A, Reciprocal Rank Fusion combines BM25 keyword results with Pinecone vector matches. I check source IDs and quoted text against retrieved passages so reviewers can inspect the original wording. A matching quote still needs context. Clause comparison uses separate vector retrieval and can return Unclear when evidence is insufficient.
Explore RegMind AI ↗
</details>
<details>
<summary><strong>How should a voice agent handle an unfinished answer?</strong></summary>
A customer might say the premium, pause, then give the payment term. The agent briefly waits for a continuation and normalizes Hindi and Hinglish numbers. Gemini proposes an action. Python checks the original transcript against policy data before applying the deterministic Green, Amber and Red rules I defined.
Explore BimaCheck AI ↗
</details>
Tech Stack
AI & Machine Learning
<img height="20" align="middle" alt="NumPy" src="https://img.shields.io/badge/NumPy-304D83?style=flat-square&amp;logo=numpy&amp;logoColor=white"> `pandas` `scikit-learn` `CatBoost` `Random Forest`<br>
<sub>Cross-validation · Hyperparameter tuning</sub>
LLMs & Agentic Systems
<img height="20" align="middle" alt="LangChain" src="https://img.shields.io/badge/LangChain-193C3A?style=flat-square&amp;logo=langchain&amp;logoColor=white"> `LangGraph` `Gemini` `Groq`<br>
<sub>Tool calling · Structured outputs · Prompt engineering · Multi-agent orchestration · State management</sub>
Voice AI & Retrieval
<img height="20" align="middle" alt="LiveKit" src="https://img.shields.io/badge/LiveKit-242944?style=flat-square&amp;logo=livekit&amp;logoColor=white"> `Gemini Live` `Gnani Prisma` `Gnani Timbre` `Sarvam AI` `Pinecone` `ChromaDB` `FastEmbed` `BM25`<br>
<sub>Speech recognition and synthesis · Turn handling · Multilingual number parsing · Embeddings · Hybrid search · Reciprocal Rank Fusion · Citation validation</sub>
Backend & Databases
<img height="20" align="middle" alt="Python" src="https://img.shields.io/badge/Python-316894?style=flat-square&amp;logo=python&amp;logoColor=white"> `FastAPI` `Flask` `SQL` `PostgreSQL` `Supabase` `SQLAlchemy` `Alembic` `Pydantic` `TypeScript` `React`<br>
<sub>REST APIs · Job recovery</sub>
Developer Tools
<img height="20" align="middle" alt="Git" src="https://img.shields.io/badge/Git-BB402A?style=flat-square&amp;logo=git&amp;logoColor=white"> `GitHub` `VS Code` `Render` `pytest` `Hypothesis`<br>
<sub>Unit testing · Property-based testing · Retrieval evaluation</sub>
