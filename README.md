# ✈ FlightSense — AI-Powered Flight Research Pipeline

> **Turns 5 hours of manual flight research into 90 minutes.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Streamlit-FF4B4B?style=flat&logo=streamlit)](https://flightsense-ai-tool-nsu7ey3x3fgrsvhlcfplup.streamlit.app/)
[![n8n Workflow](https://img.shields.io/badge/Orchestration-n8n-EA4B71?style=flat)](https://n8n.io)
[![Built with](https://img.shields.io/badge/Built%20with-GPT--4%20%7C%20Claude%20%7C%20Cursor%20AI-412991?style=flat)](https://openai.com)

**Live demo:** [flightsense-ai-tool-nsu7ey3x3fgrsvhlcfplup.streamlit.app](https://flightsense-ai-tool-nsu7ey3x3fgrsvhlcfplup.streamlit.app/)

---

## The Problem

Manual flight research means opening 5+ tabs — Reddit threads, YouTube reviews, news articles, forum posts — cross-referencing conflicting opinions and synthesizing everything yourself. That's **3–5 hours per research session.**

FlightSense replaces that entire workflow with a single input and a structured AI report in under 90 seconds.

---

## System Architecture

```
User Input (topic + sources + time range)
          │
          ▼
┌─────────────────────────────────────────────────────────┐
│              n8n Workflow Orchestration Layer            │
│                                                         │
│  Webhook Trigger → Parse & Validate Input               │
│          │                                              |
│          ├── Fetch Reddit Posts  (GET + User-Agent)     │
│          ├── Fetch News Articles (GET + Query Auth)     │
│          ├── Fetch YouTube Videos (GET + API Key)       │
│          └── Rate Limiter (1s token bucket)             │
│                    │                                    │
│              Merge All Sources                          │
│                    │                                    │
│         Normalize & Deduplicate (Code node)             │
│         • Flattens nested schemas                       │
│         • Standardizes field names                      │
│         • Deduplicates by title similarity              │
│         • Computes summary stats                        │
│                    │                                    │
│         HTTP Request → OpenAI GPT-4 Analysis            │
│         (POST with Header Auth, retry on fail)          │
│                    │                                    │
│         Build Response → Return Response                │
└─────────────────────────────────────────────────────────┘
          │  Structured JSON response
          ▼
┌─────────────────────────────────────────────────────────┐
│              Streamlit Frontend (madison_app.py)         │
│  Topic selector · Source picker · Time range slider     │
│  Key Insights · Trends · Recommendations · Export       │
└─────────────────────────────────────────────────────────┘
```

---

## n8n Workflow

The orchestration layer runs as a live n8n workflow with a production webhook endpoint. The workflow handles all the complexity that makes multi-source aggregation production-ready:

**Key patterns implemented:**
- **OAuth / API key auth** — each source has its own credential, managed by n8n's credential store
- **Rate limiting** — token-bucket Wait node (1s) prevents hitting API thresholds
- **Retry on fail** — every HTTP Request node has max 3 retries with 1–2s wait between tries
- **JSON normalization** — Code node flattens Reddit's nested `data.children` structure, NewsAPI's `articles` array, and YouTube's `items` array into a unified flat schema
- **Deduplication** — title-based dedup filter removes cross-source duplicates before LLM processing

---

## Key Engineering Patterns

**Multi-source ingestion** — Reddit, NewsAPI, and YouTube fetched in parallel branches. Each source fails independently without killing the pipeline — if Reddit returns a 403, NewsAPI and YouTube still complete.

**JSON normalization** — three completely different API response schemas (Reddit's nested objects, NewsAPI's flat articles, YouTube's snippet structure) are normalized into a single unified model before analysis. This is what makes the LLM output consistent regardless of which sources returned data.

**LLM processing** — GPT-4 receives a structured data payload (not raw JSON) with a constrained prompt that enforces consistent output sections: Sentiment, Top Mentions, Pain Points, Best Practices, Recommendation.

**Production webhook** — the n8n workflow runs at a permanent production URL. The Streamlit app calls the webhook and receives a structured response — clean separation between orchestration and presentation layers.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Streamlit | 
| Orchestration | n8n (self-hosted workflow, production webhook) |
| Data sources | Reddit API, NewsAPI, YouTube Data API v3 |
| Auth | OAuth2, HTTP Header Auth, Query Auth |
| LLM | OpenAI GPT-4 |
| AI dev tools | Cursor AI, Claude (Anthropic), GPT-4 |
| Deployment | Streamlit Cloud |

---

## Getting Started

### 1. Get API keys

| Service | Signup | Notes |
|---|---|---|
| NewsAPI | [newsapi.org](https://newsapi.org) | Free, 100 req/day |
| YouTube | [console.cloud.google.com](https://console.cloud.google.com) | Enable YouTube Data API v3 |
| OpenAI | [platform.openai.com](https://platform.openai.com) | GPT-4o-mini ~$0.001/run |

### 2. Clone and install

```bash
git clone https://github.com/saatwika-matta/flightsense-ai-tool.git
cd flightsense-ai-tool
pip install -r requirements.txt
```

### 3. Configure secrets

Create `.streamlit/secrets.toml`:
```toml
N8N_WEBHOOK_URL = "your_n8n_production_webhook_url"
NEWS_API_KEY = "your_newsapi_key"
OPENAI_API_KEY = "your_openai_key"
```

### 4. Run locally

```bash
streamlit run madison_app.py
```

---

## Result

Reduces flight research time by **70%** — from 5 hours (manual multi-tab research across Reddit, YouTube, and news sites) to ~90 minutes (AI report review + decision).

Built independently from a loosely defined problem spec in 3 weeks using AI-native development tools (Cursor AI, Claude, GPT-4) throughout the build process.

---

## About

Built by [Saatwika Matta](https://saatwika-ai-portfolio.vercel.app)

[![Portfolio](https://img.shields.io/badge/Portfolio-saatwika--ai--portfolio.vercel.app-0052CC?style=flat)](https://saatwika-ai-portfolio.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-saatwikamatta-0077B5?style=flat&logo=linkedin)](https://linkedin.com/in/saatwikamatta)
