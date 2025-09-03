# Assistant Live-Bridge v1: API + DB Integrated Summarizer & Cognitive Agent

A single, live-ready pipeline that merges Seeya’s SmartBrief (summarization, intent/urgency) with Sankalp’s Cognitive Agent (task creation, scheduling, prioritization). It exposes a clean REST API, provides a Streamlit demo dashboard, and supports MongoDB/PostgreSQL or demo (in-memory) persistence.


## What this project does (in one glance)
- Ingest a raw message (email/WhatsApp/Slack/Teams/etc.)
- Summarize it with context, determine intent and urgency
- Convert the summary into a structured task with schedule/priority and recommendations
- Persist messages, summaries, and tasks in a DB (or demo memory)
- Provide endpoints and a dashboard for demos, testing, and operations


## Key capabilities
- Context-aware summarization (SmartBrief v3, with conversation history)
- Intent and urgency detection (deterministic patterns + context signals)
- Task creation (ContextFlow): classification, scheduling (dateparser), priority, recommendations
- REST API: /summarize, /process_summary, /feedback (+ /health, /stats, /metrics)
- Dashboards:
  - Streamlit (live API, simulated fallback)
  - Static offline snapshot (for firewall-restricted demos)
- Database support: MongoDB/PostgreSQL (or demo mode)
- Security and ops features: API key (optional), configurable CORS, lightweight JSON metrics


## Architecture
```
Assistant Live-Bridge
├── FastAPI app (main.py)
│   ├── POST /summarize         # Message → Summary (intent, urgency)
│   ├── POST /process_summary   # Summary → Task (schedule, priority, recommendations)
│   ├── POST /feedback          # Upvote/downvote to improve summarization
│   ├── GET  /users/{id}/tasks  # Retrieve tasks per user
│   ├── GET  /health, /stats    # Health & stats
│   └── GET  /metrics           # Lightweight JSON metrics
├── Summarizer (smart_summarizer_v3.py + smart_summarizer_api.py)
├── Context handling (context_loader.py + context_tracker.py)
├── Cognitive Agent & Flow (cognitive_agent.py + flow_handler.py + cognitive_agent_api.py)
└── Database layer (database_config.py) with MongoDB/PostgreSQL + demo mode
```

Data flow:
1) POST /summarize → stores message → runs SmartBrief → stores summary → returns summary JSON
2) POST /process_summary → runs ContextFlow → stores task → returns task JSON
3) Optional: POST /feedback → logs feedback for future improvements


## Folder overview (consolidated)
This README belongs to the consolidated folder:
```
Assistant Live-Bridge/
├── main.py                   # FastAPI entrypoint
├── smart_summarizer_v3.py    # Summarizer engine (context-aware)
├── smart_summarizer_api.py   # API wrapper for summarizer
├── context_loader.py         # Conversation history and user context
├── context_tracker.py        # Context summaries, scoring, insights
├── cognitive_agent.py        # Agent (RL stubs + heuristics)
├── flow_handler.py           # Task creation: type, schedule, priority, recs
├── cognitive_agent_api.py    # API wrapper for task creation
├── database_config.py        # DB layer (Mongo/Postgres/Demo)
├── demo_streamlit_app.py     # Streamlit demo dashboard
├── test_integration.py       # End-to-end pipeline test
├── schema.md                 # DB schema documentation
├── requirements.txt          # Dependencies
├── .env.example              # Configuration template
├── user_contexts/            # (runtime) per-user context files
├── task_queue.json           # (runtime) file-backed queue (legacy/dashboard)
├── dashboard_logs.json       # (runtime) dashboard log stream
├── summarizer_learning.json  # (runtime) summarizer learning trace
├── agent_memory.json         # (runtime) cognitive agent memory
└── static_dashboard/         # Offline, static dashboard snapshot
```


## Quick start (Windows PowerShell)
Prerequisites:
- Python 3.9+ and pip
- Optional: MongoDB or PostgreSQL (otherwise use demo mode)

Install dependencies:
```
cd "c:\Users\sankalp pingalwad\OneDrive\Desktop\assistant\Daily-Cognitive-Agent-main\Assistant Live-Bridge"
pip install -r requirements.txt
```

Create config from template:
```
copy .env.example .env
# For demos: keep DATABASE_TYPE=demo (no DB required)
```

Run the API (loopback and fresh imports):
```
# Always run from the Assistant Live-Bridge folder
$env:API_HOST="127.0.0.1"; $env:API_PORT="8000"; python -B main.py
```
- Why -B: avoids stale bytecode and guarantees updated code loads.
- On startup the API ensures user_contexts exists and uses absolute paths, preventing file-not-found errors.

Run the Streamlit dashboard:
```
# New PowerShell window
cd "c:\Users\sankalp pingalwad\OneDrive\Desktop\assistant\Daily-Cognitive-Agent-main\Assistant Live-Bridge"
streamlit run demo_streamlit_app.py --server.address 127.0.0.1 --server.port 8506
```
Open: http://127.0.0.1:8506

Static offline dashboard (no server needed):
```
Assistant Live-Bridge\static_dashboard\index.html
```


## How to use the API
Allowed platforms: email, whatsapp, instagram, telegram, slack, teams

Summarize a message:
```
curl -X POST http://127.0.0.1:8000/summarize \
  -H "Content-Type: application/json" \
  -d '{
    "user_id":"alice_work",
    "platform":"email",
    "message_text":"Please schedule a review meeting next Tuesday at 3 PM.",
    "timestamp":"2025-09-02T10:00:00Z",
    "message_id":"manual_test_001"
  }'
```
Response (example):
```
{
  "success": true,
  "summary_id": "sum_...",
  "summary": "Schedule review meeting next Tuesday at 3 PM",
  "intent": "meeting",
  "urgency": "medium",
  "confidence": 0.8,
  "reasoning": [...]
}
```

Create a task from a summary:
```
curl -X POST http://127.0.0.1:8000/process_summary \
  -H "Content-Type: application/json" \
  -d '{
    "summary_id": "sum_...",
    "user_id": "alice_work",
    "platform": "email",
    "summary": "Schedule review meeting next Tuesday at 3 PM",
    "intent": "meeting",
    "urgency": "medium",
    "original_message": "Please schedule a review meeting next Tuesday at 3 PM."
  }'
```
Response (example):
```
{
  "success": true,
  "task_id": "task_...",
  "task_summary": "Schedule review meeting next Tuesday",
  "priority": "medium",
  "status": "pending",
  "scheduled_for": "2025-09-09T15:00:00Z",
  "recommendations": [ ... ]
}
```

Full pipeline (one call):
```
curl -X POST http://127.0.0.1:8000/pipeline \
  -H "Content-Type: application/json" \
  -d '{
    "user_id":"alice_work",
    "platform":"email",
    "message_text":"Please schedule a review meeting next Tuesday at 3 PM.",
    "timestamp":"2025-09-02T10:00:00Z",
    "message_id":"manual_pipe_001"
  }'
```

Other endpoints:
- GET /health, GET /stats, GET /metrics
- GET /users/{user_id}/tasks
- PUT /tasks/{task_id}/status?new_status=completed
- Versioned routes are also available under /v1/...

Security (optional):
- Set in API shell: `$env:API_REQUIRE_KEY="true"; $env:API_KEY="demo-key"`
- Client must send header `x-api-key: demo-key`
- Streamlit sends x-api-key automatically if API_KEY is set in its shell.


## Task creation details
- Scheduling: uses dateparser (e.g., “in 2 hours”, “tomorrow 9am”, “next Friday at 4pm”) with message timestamp as RELATIVE_BASE.
- Priority: derived from urgency and keywords (urgent/asap/etc.).
- Recommendations: sorted actions like calendar_block, send_confirmation, reminders.
- Status updates: DB-backed via DatabaseManager.update_task_status; endpoint PUT /tasks/{id}/status.


## Database
Three entities, whether MongoDB or PostgreSQL:
- messages: user_id, platform, message_text, timestamp, message_id, metadata
- summaries: summary_id, message_id, user_id, platform, summary, intent, urgency, confidence, reasoning
- tasks: task_id, summary_id, user_id, platform, task_summary, task_type, scheduled_for, status, priority, recommendations

Demo mode (default):
- Set `DATABASE_TYPE=demo` in .env (no DB server required)

MongoDB example .env:
```
DATABASE_TYPE=mongodb
MONGODB_URI=mongodb://localhost:27017/
MONGODB_DATABASE=smartbrief_cognitive_agent
```

PostgreSQL example .env:
```
DATABASE_TYPE=postgresql
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_DB=smartbrief_cognitive_agent
POSTGRES_USER=postgres
POSTGRES_PASSWORD=your_password
```


## Streamlit dashboard (live demo)
- Start API, then:
```
streamlit run demo_streamlit_app.py --server.address 127.0.0.1 --server.port 8506
```
- Features:
  - Load Demo Messages → Summarize / Full Pipeline
  - Summaries tab → reasoning, intent, urgency
  - Tasks tab → priorities, schedules, recommendations
  - API Testing tab → live endpoint testing
- If API is offline or blocked, the dashboard automatically falls back to Simulated Mode.

Static dashboard (offline):
```
Assistant Live-Bridge\static_dashboard\index.html
```


## Integration test (prove the pipeline)
```
python test_integration.py
```
- Verifies:
  - /health
  - /summarize → returns summary JSON
  - /process_summary → returns task JSON and persists task
  - /users/{id}/tasks includes the created task
  - /feedback works


## Troubleshooting
- “API Offline” in Streamlit:
  - Ensure API is running from Assistant Live-Bridge folder
  - Use 127.0.0.1 (not localhost)
  - Check http://127.0.0.1:8000/health
- HTTP 400: Platform must be one of …
  - Use one of: email, whatsapp, instagram, telegram, slack, teams
- HTTP 400: timestamp invalid
  - Use ISO 8601 with Z, e.g., "2025-09-02T10:00:00Z"
- FileNotFoundError user_contexts/…
  - Always run API from Assistant Live-Bridge; it now forces BASE_DIR and creates user_contexts
  - If needed, create an empty file: `{}` in user_contexts/<user>_context.json
- API key enabled but requests failing
  - Set API_KEY in both API and client shells; Streamlit sends x-api-key automatically
- Stale code behavior
  - Stop processes, delete __pycache__, run API with `python -B main.py`


## Deployment (basic)
- Production process:
```
pip install -r requirements.txt
# Configure DB and security in .env
$env:API_DEBUG="false"; $env:DATABASE_TYPE="mongodb"  # or postgresql
python -B main.py  # or gunicorn/uvicorn workers
```
- Docker (base image example):
```
FROM python:3.10-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["python", "main.py"]
```


## Roadmap
- Recommendation scoring and sorting improvements
- CI with DB matrix (Mongo/Postgres) + negative-path tests
- Prometheus/OpenTelemetry metrics
- Authentication/authorization for non-dev
- docker-compose for one-command API+DB+dashboard spin-up

---

With Assistant Live-Bridge, managers and engineers can go from raw messages to actionable tasks in minutes, with a live API, dashboards, and clear operational guidance. This README serves as a complete, self-contained guide to run demos, tests, and production pilots without additional support.