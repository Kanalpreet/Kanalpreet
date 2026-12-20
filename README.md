# Kanalpreet Kaur

**AI Engineer · LLM Systems, Agentic AI & Voice AI**

I build Python backends for AI applications. One question guides my work across projects — **what should the model decide, and what should the code verify?** In a voice agent, I check answers against the original transcript. In EcoHealth, Python calculates the score and the model explains it.

Final-year B.Tech CSE (AI & ML) student at I.K. Gujral Punjab Technical University · Class of 2027

**Open to AI engineering internships and entry-level roles** · [LinkedIn](https://www.linkedin.com/in/kanalpreet-kaur-479079327) · [kanalpreetk@gmail.com](mailto:kanalpreetk@gmail.com)

## Selected projects

### [EcoHealth](https://github.com/Kanalpreet/ecohealth) · Multi-agent systems

Two people in the same household can have different risk estimates for the same weather. EcoHealth shows which environmental factors drive each estimate and helps families compare time windows for daily routines and travel.

- **My role** — I built the backend and AI workflows. A LangGraph supervisor routes tasks to four specialists across environment, activity, research and travel.
- **Reliability** — The guidance pipeline retrieves evidence from 53 locally authored knowledge cards. If a draft still fails review after two revisions, the system can fall back to template guidance. The scoring model has not been clinically validated.

`Python` `FastAPI` `LangGraph` `ChromaDB` `BM25` `PostgreSQL`

### [RegMind AI](https://github.com/Kanalpreet/regmind-ai) · Hybrid RAG

Reviewers can ask regulatory questions, inspect cited passages and compare an internal policy clause with the underlying requirements.

- **Retrieval** — I combined BM25 keyword search and Pinecone vector search using Reciprocal Rank Fusion for Q&A. A separate vector search retrieves provisions for clause comparison.
- **Verification** — I added checks for source IDs and quoted text. The comparison distinguishes a stricter policy from a conflict and can return *Unclear* when evidence is insufficient.

`FastAPI` `Pinecone` `FastEmbed` `BM25` `Groq` `React`

### [BimaCheck AI](https://github.com/vanshbhutani1405/BimaCheck-AI) · Real-time voice AI

A Hindi and Hinglish voice agent asks customers to explain an insurance policy in their own words and checks seven policy details.

- **My role** — I co-built the voice workflow and defined the Green, Amber and Red verdict rules.
- **Conversation handling** — A customer may give the premium and payment term across separate speech segments. The agent waits briefly for a continuation before evaluating the answer. Gemini proposes actions and Python checks the transcript against policy data.

`LiveKit` `Gnani Prisma` `Gnani Timbre` `Gemini` `Python` `TypeScript`

## Experience & training

| Role | Work |
| --- | --- |
| **AI Backend Engineering Intern** · FlyRank AI · 2026 | Built APIs for scheduling and publishing campaigns. Implemented idempotent retries and recovery for failed or stalled publishing jobs. |
| **Python & Data Science Trainee** · CBA Infotech · Jun–Jul 2025 | Cleaned, transformed and explored datasets using Python, NumPy and pandas. |

## Technical skills

| Area | Tools and methods |
| --- | --- |
| LLM applications | LangGraph, LangChain, tool calling, structured outputs, retrieval-augmented generation (RAG) |
| Search & evaluation | Embeddings, hybrid search, rank fusion, citation validation, retrieval evaluation |
| Voice AI | LiveKit, speech recognition and synthesis, multilingual number parsing, turn handling |
| Backend & data | Python, SQL, FastAPI, PostgreSQL, Supabase, SQLAlchemy, Alembic, Pydantic |
| Machine learning | scikit-learn, CatBoost, Random Forest, cross-validation, hyperparameter tuning |
| Testing & delivery | pytest, Hypothesis, Git, GitHub, Render |

<details>
<summary><strong>More machine learning projects</strong></summary>

- [Student Performance Prediction](https://github.com/Kanalpreet/mlproject) — Trained and tuned a CatBoost regression model with cross-validation and served predictions through Flask.
- [FarmCulture](https://github.com/vanshbhutani1405/FarmCulture) — Crop recommendations using soil and weather inputs, Random Forest and Gemini. Presented at NIT Hamirpur.
- [Book Recommendation System](https://github.com/Kanalpreet/recommendationSystem) — Collaborative filtering with cosine similarity.

</details>
