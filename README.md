# 💊 Curalink — AI Medical Research Assistant

A full-stack MERN AI-powered medical research companion that retrieves, ranks, and reasons over real medical literature from PubMed, OpenAlex, and ClinicalTrials.gov — powered by an open-source LLM via OpenRouter.

---

## 🏗 Architecture

```
User Query
    │
    ▼
┌─────────────────────────────────────────────┐
│              React Frontend                  │
│  PatientSetup → ChatInterface → MessageBubble│
└──────────────────┬──────────────────────────┘
                   │ POST /api/query
                   ▼
┌─────────────────────────────────────────────┐
│           Node/Express Backend               │
│                                             │
│  1. Query Expansion (LLM)                   │
│     └─ Turns "DBS" → "deep brain            │
│        stimulation + Parkinson's disease"   │
│                                             │
│  2. Parallel Data Retrieval                 │
│     ├─ PubMed API     (50-80 results)       │
│     ├─ OpenAlex API   (50-80 results)       │
│     └─ ClinicalTrials.gov (30 results)      │
│                                             │
│  3. Merge & Deduplicate                     │
│     └─ ~100-160 unique publications         │
│                                             │
│  4. LLM Re-Ranking (top 20 scored 0-10)     │
│     └─ Ranked by relevance + recency        │
│                                             │
│  5. Response Generation (LLM)              │
│     └─ Structured, source-backed answer    │
│                                             │
│  6. Save to MongoDB (conversation history)  │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
            MongoDB Atlas
        (Conversation + Messages)
```

## 🧠 LLM Pipeline Design

- **Model:** `mistralai/mistral-7b-instruct` via OpenRouter (open-source, free tier)
- **Query Expansion:** LLM generates 4-5 semantically rich variants of the user query
- **Re-Ranking:** LLM scores top 20 retrieved papers 0–10 for relevance
- **Response Generation:** LLM synthesizes publications + trials into structured answer
- **Context Awareness:** Conversation history passed to every LLM call for multi-turn support

## 📦 Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, Axios |
| Backend | Node.js, Express |
| Database | MongoDB (Mongoose) |
| LLM | OpenRouter → Mistral-7B |
| Publications | PubMed Entrez API + OpenAlex API |
| Clinical Trials | ClinicalTrials.gov v2 API |
| Deployment | Render (backend) + Vercel (frontend) |

---

## 🚀 Local Setup

### Prerequisites
- Node.js 18+
- MongoDB (local or Atlas)
- OpenRouter API key (free at https://openrouter.ai)

### 1. Clone & Install

```bash
# Backend
cd backend
npm install

# Frontend
cd ../frontend
npm install
```

### 2. Configure Environment

```bash
cd backend
cp .env.example .env
```

Edit `.env`:
```
MONGODB_URI=mongodb://localhost:27017/curalink
OPENROUTER_API_KEY=sk-or-xxxxxxxxxxxxxxxx
OPENROUTER_MODEL=mistralai/mistral-7b-instruct
PUBMED_API_KEY=your_optional_pubmed_key
PORT=5000
FRONTEND_URL=http://localhost:3000
```

### 3. Run Development Servers

```bash
# Terminal 1 — Backend
cd backend
npm run dev

# Terminal 2 — Frontend
cd frontend
npm start
```

App runs at: http://localhost:3000

---

## ☁️ Deployment

### Backend → Render (free tier)

1. Push backend to GitHub repo
2. New Web Service on render.com
3. Build command: `npm install`
4. Start command: `node server.js`
5. Add all `.env` variables in Render dashboard
6. Deploy

### Frontend → Vercel (free tier)

1. Push frontend to GitHub repo
2. Import project on vercel.com
3. Add environment variable:
   ```
   REACT_APP_API_URL=https://your-render-backend.onrender.com/api
   ```
4. Deploy

### Database → MongoDB Atlas (free tier)

1. Create cluster at mongodb.com/atlas
2. Create database user
3. Whitelist `0.0.0.0/0` for IP access
4. Copy connection string to `MONGODB_URI`

---

## 🔑 API Keys Guide

| Service | Key Required? | Where to Get |
|---------|-------------|-------------|
| OpenRouter | ✅ Yes (free tier) | https://openrouter.ai |
| PubMed | Optional | https://ncbi.nlm.nih.gov/account |
| OpenAlex | ❌ No | Free, no key needed |
| ClinicalTrials.gov | ❌ No | Free, no key needed |

---

## 📡 API Reference

### POST /api/query
Main research endpoint.

**Request:**
```json
{
  "query": "latest treatment for Parkinson's disease",
  "disease": "Parkinson's disease",
  "patientName": "John Smith",
  "location": "Toronto, Canada",
  "sessionId": "session_xyz"
}
```

**Response:**
```json
{
  "sessionId": "session_xyz",
  "response": "Structured AI response...",
  "publications": [...],
  "clinicalTrials": [...],
  "sources": [...],
  "metadata": {
    "totalPublicationsRetrieved": 142,
    "pubmedCount": 72,
    "openAlexCount": 70,
    "trialsCount": 18,
    "expandedQueries": [...]
  }
}
```

### GET /api/conversations/:sessionId
Retrieve full conversation history.

### DELETE /api/conversations/:sessionId
Clear a conversation.

---

## 🎯 Example Queries (for demo)

- `"Latest treatment for lung cancer"`
- `"Clinical trials for diabetes"` 
- `"Top researchers in Alzheimer's disease"`
- `"Recent studies on heart disease"`
- `"Deep brain stimulation for Parkinson's"` (with disease context set)

---

## 🏆 Evaluation Criteria Met

| Criteria | Implementation |
|---------|---------------|
| AI Pipeline Quality | 3-stage LLM pipeline: expand → rerank → generate |
| Retrieval + Ranking | 50-300 candidate pool, LLM-scored re-ranking |
| Engineering Depth | Parallel API calls, deduplication, session management |
| Usability | Clean chat UI, structured input, collapsible results |
| Context Awareness | Full conversation history passed to every LLM call |
| Source Attribution | Title, authors, year, platform, URL, snippet per source |

---

## 🔧 Chunking Strategy

For this system, we use **real-time API retrieval** rather than pre-chunked stored embeddings because:
1. Medical research is time-sensitive — we need the latest publications
2. ClinicalTrials.gov data changes frequently (recruiting status)
3. No storage costs or vector DB maintenance

The "chunking" equivalent is our **abstract truncation** (200 chars for re-ranking, 300 chars for LLM context) to stay within token limits while preserving semantic meaning.

---

Built with ❤️ for the Curalink Hackathon
