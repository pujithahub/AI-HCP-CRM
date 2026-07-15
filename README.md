# AI-First HCP CRM — Log Interaction Screen

An AI-first Customer Relationship Management module for pharmaceutical field
representatives to log interactions with Healthcare Professionals (HCPs) —
either through a **structured form** or a **conversational chat interface**
powered by a LangGraph agent and Groq LLM.

## What this project does

Field reps meet with doctors and need to log details of every visit: who they
met, what was discussed, samples/materials shared, the doctor's sentiment, and
follow-up actions. This screen lets them do that two ways:

1. **Structured Form** — fill in fields directly (HCP name, date, topics,
   sentiment, etc.)
2. **Conversational Chat** — just type what happened in plain English (e.g.
   *"Met Dr. Sharma, discussed OncoBoost efficacy, positive sentiment, shared
   brochure"*) and an AI agent extracts the structured data automatically.

## Tech Stack

| Layer            | Technology                                   |
|-------------------|-----------------------------------------------|
| Frontend          | React + Redux (Vite)                          |
| Backend            | Python, FastAPI                               |
| AI Agent Framework | LangGraph                                     |
| LLM                | Groq — `gemma2-9b-it` (fallback: `llama-3.3-70b-versatile`) |
| Database           | MySQL / PostgreSQL (SQLAlchemy ORM)           |
| Font               | Google Inter                                  |

## The LangGraph Agent

The agent sits behind the chat panel on the right side of the screen. When a
rep types a free-text message, the agent:

1. **Classifies intent** — an LLM call decides which of the 5 tools the
   message is asking for
2. **Runs the matching tool** against the database
3. **Generates a short reply** confirming what was logged/changed

### The 5 tools

| Tool | Purpose |
|------|---------|
| **`log_interaction`** *(mandatory)* | Parses free text into structured fields — HCP name, interaction type, topics, sentiment, outcomes, materials/samples — using the Groq LLM, then creates a new interaction record. |
| **`edit_interaction`** *(mandatory)* | Takes an existing interaction ID + a natural-language instruction ("change sentiment to positive"), asks the LLM which fields should change, and applies only that patch. |
| **`schedule_followup`** | Creates a follow-up task/reminder tied to a logged interaction. |
| **`fetch_hcp_history`** | Retrieves past logged interactions for a named HCP, giving the rep/agent context on prior visits. |
| **`suggest_materials`** | Given the topics discussed, the LLM recommends relevant materials/samples from a catalog. |

See `backend/app/agent/graph.py` for the LangGraph `StateGraph` wiring, and
`backend/app/agent/tools.py` for each tool's implementation.

## Project Structure

```
AI-HCP-CRM/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── LogInteractionScreen.jsx   Main UI: form + chat panel
│   │   │   └── LogInteractionScreen.css
│   │   ├── App.jsx
│   │   └── main.jsx
│   └── package.json
│
├── backend/
│   ├── app/
│   │   ├── main.py            FastAPI routes
│   │   ├── database.py         DB engine/session
│   │   ├── models.py           HCP, Interaction, FollowUp, Material tables
│   │   ├── schemas.py          Pydantic request/response models
│   │   └── agent/
│   │       ├── llm.py          Groq client + extraction/edit prompts
│   │       ├── tools.py        The 5 LangGraph tools
│   │       └── graph.py        LangGraph StateGraph (classify → tool → reply)
│   ├── requirements.txt
│   └── .env.example
│
└── README.md   (this file)
```

## How to Run

### 1. Database
Install MySQL or PostgreSQL, then create the database:
```sql
CREATE DATABASE hcp_crm;
```

### 2. Backend
```bash
cd backend
python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # Mac/Linux
pip install -r requirements.txt
copy .env.example .env         # Windows
# cp .env.example .env         # Mac/Linux
```
Edit `.env`:
- `GROQ_API_KEY` — create one at https://console.groq.com/keys
- `DATABASE_URL` — your MySQL or Postgres connection string

Run the server:
```bash
uvicorn app.main:app --reload --port 8000
```
API docs: `http://localhost:8000/docs`

### 3. Frontend
```bash
cd frontend
npm install
npm run dev
```
App runs at `http://localhost:5173`

## Key API Endpoints

| Method | Path                | Purpose                                    |
|--------|----------------------|----------------------------------------------|
| POST   | `/interactions`      | Create interaction from the structured form  |
| GET    | `/interactions`      | List all interactions                          |
| PUT    | `/interactions/{id}` | Update via structured form edits              |
| POST   | `/agent/chat`        | Send free text — runs the LangGraph agent, invokes one of the 5 tools |
| POST   | `/followups`         | Create a follow-up task                        |

## What I understood from this task

The task asked us to design an AI-first CRM screen where structured data entry
and natural-language interaction aren't separate features — they both write to
the same underlying record, with the LangGraph agent acting as the translator
between free-form field-rep language and the structured schema a CRM needs for
reporting and compliance. The 5-tool design keeps each LLM call scoped to one
clear responsibility (extract, edit, schedule, retrieve, suggest) rather than
one big prompt trying to do everything at once, which keeps the agent's
behavior predictable and easy to debug.
