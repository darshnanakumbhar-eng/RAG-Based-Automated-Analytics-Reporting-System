# 📊 RAG-Based Automated Analytics Reporting System

> End-to-end RAG pipeline that **eliminates manual reporting** — automatically generates enterprise analytics reports from live data APIs and delivers them via Slack.

[![Python](https://img.shields.io/badge/Python-3.10+-blue)](https://python.org)
[![RAG](https://img.shields.io/badge/RAG-Production_Pipeline-purple)](https://github.com)
[![FastAPI](https://img.shields.io/badge/FastAPI-Microservices-green)](https://fastapi.tiangolo.com)
[![Slack](https://img.shields.io/badge/Slack-Automated_Delivery-orange)](https://slack.com)

---

## 🎯 Problem Statement

Enterprise analytics teams spend **hours every week** manually pulling data, writing reports, and distributing them. This system automates the full pipeline — from live data ingestion to formatted report delivery — using RAG and LLM summarisation.

---

## 🏗️ System Architecture

```
Live Data Platform APIs
         ↓
┌─────────────────────────┐
│   Data Ingestion Layer  │  Pulls fresh metrics from APIs
│   FastAPI + Async       │  on scheduled triggers
└─────────────────────────┘
         ↓
┌─────────────────────────┐
│   RAG Pipeline          │  Embeds data into Qdrant
│   Qdrant + Embeddings   │  for semantic retrieval
└─────────────────────────┘
         ↓
┌─────────────────────────┐
│   LLM Summarisation     │  GPT-4o generates human-readable
│   GPT-4o + LangChain    │  insights & narrative reports
└─────────────────────────┘
         ↓
┌─────────────────────────┐
│   Delivery Layer        │  Automated Slack delivery
│   Slack Integration     │  with formatted report blocks
└─────────────────────────┘
```

---

## ⚡ Key Impact

| Metric | Result |
|--------|--------|
| Manual reporting effort | Eliminated entirely |
| Report generation time | Hours → Minutes |
| Data freshness | Real-time (live API) |
| Delivery | Fully automated via Slack |

---

## 🛠️ Tech Stack

**RAG Pipeline:** LangChain, Qdrant, SentenceTransformers
**LLMs:** GPT-4o, OpenAI API
**Backend:** FastAPI, Async Python, Uvicorn
**Delivery:** Slack API (Block Kit formatting)
**Cloud:** Azure Cloud, Power BI Integration
**Data:** Pandas, NumPy, REST APIs

---

## 📁 Project Structure

```
rag-analytics-system/
├── ingestion/
│   └── data_fetcher.py       # Live API data ingestion
├── rag/
│   ├── embeddings.py         # Text to vector conversion
│   └── retriever.py          # Qdrant semantic search
├── llm/
│   └── summariser.py         # GPT-4o report generation
├── delivery/
│   └── slack_sender.py       # Slack API integration
├── api/
│   └── routes.py             # FastAPI trigger endpoints
└── sample_outputs/           # Example generated reports
```

---

## 🚀 Getting Started

```bash
# Clone the repo
git clone https://github.com/darshnanakumbhar-eng/rag-analytics-reporting-system.git
cd rag-analytics-reporting-system

# Create virtual environment
python -m venv venv
venv\Scripts\activate  # Windows

# Install dependencies
pip install -r requirements.txt

# Add your API keys
cp .env.example .env
# Edit .env with OPENAI_API_KEY and SLACK_BOT_TOKEN

# Run the API
uvicorn main:app --reload
```

---

## 📬 Contact

**Darshana Kumbhar** — GenAI & Agentic AI Engineer
📧 darshnanakumbhar@gmail.com
💼 [LinkedIn](https://www.linkedin.com/in/darshnanakumbhar/)
