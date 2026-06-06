# Sweta Sharma — AI Persona (Scaler AI Engineer Screening)

> A fully autonomous AI persona that can be **called**, **chatted with**, and used to **book interviews** — no human in the loop.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                    SWETA AI PERSONA                     │
├──────────────────────┬──────────────────────────────────┤
│   Part A: Voice      │   Part B: Chat Interface         │
│                      │                                   │
│  Twilio (Phone #)    │  React Frontend (Vercel)          │
│       ↓              │       ↓                           │
│  ElevenLabs STT/TTS  │  FastAPI Backend (Railway/Render) │
│       ↓              │       ↓                           │
│  FastAPI Agent       │  RAG Pipeline (LangChain)         │
│       ↓              │       ↓                           │
│  RAG Pipeline ───────┴───── ChromaDB Vector Store        │
│       ↓                          ↓                       │
│  Claude / GPT-4o           Resume + GitHub Docs          │
│       ↓                                                  │
│  Cal.com API (Calendar Booking)                          │
└─────────────────────────────────────────────────────────┘
```

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Voice (STT) | ElevenLabs Turbo v2.5 |
| Voice (TTS) | ElevenLabs — custom cloned voice |
| Telephony | Twilio (inbound/outbound calls) |
| Backend | FastAPI (Python 3.11) |
| LLM | Claude 3.5 Sonnet (primary) |
| RAG | LangChain + ChromaDB |
| Embeddings | OpenAI text-embedding-3-small |
| Calendar | Cal.com API |
| Chat UI | React + Vite (TypeScript) |
| Deployment | Railway (backend) + Vercel (frontend) |

## Cost Breakdown

| Service | Cost |
|---------|------|
| ElevenLabs (voice) | ~$0.003 / min (Turbo STT+TTS) |
| Twilio (telephony) | ~$0.005 / min + $1/mo phone number |
| Claude 3.5 Sonnet | ~$0.002 / call (avg 1000 tokens) |
| Cal.com | Free tier |
| Railway (backend) | ~$5/mo |
| Vercel (frontend) | Free |
| **Per call (est.)** | **~$0.01–0.02 / call** |
| **Per chat session** | **~$0.001–0.005 / session** |

## Setup Instructions

### 1. Clone & Install

```bash
git clone https://github.com/swetasharma/ai-persona
cd sweta-ai-persona

# Backend
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt

# Frontend
cd ../frontend
npm install
```

### 2. Environment Variables

```bash
cp .env.example .env
# Fill in all keys (see .env.example)
```

### 3. Ingest Resume + GitHub Data

```bash
cd backend
python -m rag.ingest
```

### 4. Run Locally

```bash
# Backend
cd backend && uvicorn main:app --reload --port 8000

# Frontend (new terminal)
cd frontend && npm run dev
```

### 5. Configure Twilio Webhook

Set your Twilio phone number's voice webhook to:
```
https://your-backend-url.railway.app/voice/incoming
```

### 6. Configure Cal.com

1. Go to Cal.com → Settings → API Keys → Generate key
2. Create an event type called "Interview with Sweta's AI"
3. Paste the event type ID into `.env`

## Live URLs

- 📞 Phone: *(set after Twilio provisioning)*
- 💬 Chat: *(set after Vercel deploy)*
- 🐙 GitHub: https://github.com/swetasharma/ai-persona

---

*Built for Scaler AI Engineer Screening Assignment*
