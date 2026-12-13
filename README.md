<div align="center">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=28&duration=3000&pause=1000&color=6E40C9&center=true&vCenter=true&width=700&lines=Hi+there%2C+I'm+Ibrahim+Ahmed+%F0%9F%91%8B;AI%2FML+Engineer;Hybrid+Retrieval+%26+Voice+Agents+%F0%9F%9A%80;Python+%7C+ML+%7C+RAG+%7C+FastAPI)](https://git.io/typing-svg)

</div>

---

## 🧠 About Me

I'm **Syed Ibrahim Ahmed**, an AI/ML engineer in **Karachi, Pakistan**, finishing a **BS in Computer Science at Iqra University** (expected 02/2027).

I build AI systems in Python and measure them against baselines: hybrid retrieval, tool-calling agents, voice agents, computer vision and tabular ML. Where a result has a catch, I say so in the project's README.

- 🤖 **Building:** AgentVoice AI, a healthcare voice-agent platform (final-year project, team of 3)
- 🧭 **Early stage:** FieldPulse, an offline-first HVAC field-service platform (private repo, planning phase, no features yet)
- 🌱 **Learning:** advanced RAG evaluation, LLM agents, MLOps, vector search
- 🚀 **Looking for:** AI/ML engineering, data science and backend roles, including internships
- 🗣️ **Languages:** Urdu, English

---

## 🚀 Featured Projects

| Project | What it does and what was measured | Stack |
|--------|-------------|-------|
| 📞 **AgentVoice AI** (private team repo) | Outbound voice agents for healthcare reminders and rescheduling. I built the hybrid retrieval layer (top-1 hit rate 0.55 → 0.81 with a cross-encoder reranker), Redis sessions with identity checks, the call scheduler and the post-call QA agent. I co-designed the agents and database, and tested and debugged the voice layer built by teammates. | Python · FastAPI · CrewAI · ChromaDB · Redis · PostgreSQL · Twilio · Deepgram · ElevenLabs |
| 🚗 [Vehicle Detection, Tracking & Counting](https://github.com/syedibrahimdev/Vehicle-Detection-Tracking-Counting) | YOLOv8s fine-tuned on traffic scenes that include rickshaws: 0.734 mAP50 on 99 held-out images. Motorcycle recall rose from 0.17 to 0.72 against the COCO-pretrained model. | YOLOv8 · OpenCV · pytest |
| 🤝 [Nova, AI personal assistant](https://github.com/syedibrahimdev/nova-assistant) | An agent with 17 tools across Gmail, Calendar, Tasks, Docs, Sheets and web search, behind a Streamlit chat. 27 tests, including a lint that checks the exported n8n workflow. Webhook secured with a header token. | n8n · Gemini · Streamlit |
| 🗣️ [Urdu PDF Summarizer & Q&A (StudyBuddy)](https://github.com/syedibrahimdev/Urdu-PDF-Summarizer-Q-A-Chatbot) | Sends the whole document to Gemini up to 15,000 words, otherwise retrieves chunks with BM25. Urdu text normalization, OCR fallback for scans, 13 tests. | Gemini · Streamlit · Tesseract · rank-bm25 |
| 📉 [Customer Churn Prediction](https://github.com/syedibrahimdev/Customer-Churn-Prediction) | XGBoost on 7,043 customers: 0.845 ROC-AUC, 0.82 recall. The riskiest 10% of customers hold 27.8% of churners (2.8× lift). Fixed a train/serve encoding skew that changed 29 of 1,409 test predictions. | XGBoost · SHAP · FastAPI · Streamlit |
| ☀️ [Solarize-Karachi](https://github.com/syedibrahimdev/Solarize-Karachi) | Estimates daily solar energy for 14 towns: R² 0.85 and MAE 1.04 MJ/m² on the held-out year 2021, with 33% lower RMSE than a day-of-year baseline. Found and fixed two validation leaks. | XGBoost · LightGBM · SHAP |
| 🏡 [Dream House Price Predictor](https://github.com/syedibrahimdev/Dream-House-Price-Predictor) | Ames housing prices: R² 0.93, MAPE 8.4% on 292 held-out houses, against 34.9% for a mean-price baseline. A Lasso model comes within 0.3 points. | XGBoost · SHAP · Streamlit |
| 🎫 [AI Support Ticket Triage with RAG](https://github.com/syedibrahimdev/AI-Support-Triage-RAG) | n8n workflows (23 nodes) that classify Gmail tickets by intent, sentiment and priority, answer from a small knowledge base and escalate to a human when urgent or unsure. Accuracy evaluation not run yet. | n8n · Gemini · Supabase pgvector |

**Also:** [portfolio site](https://github.com/syedibrahimdev/portfolio) (Next.js, TypeScript, Tailwind) · [Web Scraper Toolkit](https://github.com/syedibrahimdev/web-scraper-toolkit) (three scrapers, work in progress)

---

## 🛠️ Tech Stack

Everything below is used in a project above.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![Java](https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)

**ML and data:**
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-337AB7?style=for-the-badge&logo=xgboost&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-9ACD32?style=for-the-badge)
![SHAP](https://img.shields.io/badge/SHAP-111111?style=for-the-badge)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![YOLOv8](https://img.shields.io/badge/YOLOv8-111F68?style=for-the-badge)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)

**LLMs, retrieval and agents:**
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-4285F4?style=for-the-badge&logo=google&logoColor=white)
![CrewAI](https://img.shields.io/badge/CrewAI-FF6B35?style=for-the-badge)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6B35?style=for-the-badge)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)

**Voice:**
![Twilio](https://img.shields.io/badge/Twilio-F22F46?style=for-the-badge&logo=twilio&logoColor=white)
![Deepgram](https://img.shields.io/badge/Deepgram-13EF93?style=for-the-badge&logoColor=black)
![ElevenLabs](https://img.shields.io/badge/ElevenLabs-111111?style=for-the-badge)
![WebSocket](https://img.shields.io/badge/WebSocket-010101?style=for-the-badge&logo=socketdotio&logoColor=white)

**Backend and testing:**
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker%20Compose-local%20services-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)

**Frontend:**
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)

---

## 🤝 Connect

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/syed-ibrahim-ahmed)
[![Portfolio](https://img.shields.io/badge/Portfolio-6E40C9?style=for-the-badge&logo=vercel&logoColor=white)](https://portfolio-mu-two-7wohobz1zf.vercel.app/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:syedibrahimahmed27@gmail.com)

</div>
