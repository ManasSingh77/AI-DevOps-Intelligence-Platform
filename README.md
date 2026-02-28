# AI DevOps Intelligence Platform

> Automatically monitor microservice logs, detect anomalies in real time, and get LLM-powered root cause analysis with remediation steps — all in one platform.

---

## What Problem Does This Solve?

Modern software systems run dozens of microservices simultaneously. When something breaks, engineers face thousands of log lines across multiple services and have to manually figure out:

- **What** broke
- **Why** it broke
- **What** to do to fix it

This is slow, stressful, and costly. Every minute of downtime matters.

This platform automates that entire process — it watches your logs, detects anomalies the moment they occur, and uses an LLM (Large Language Model) to generate a plain-English incident report with a specific remediation action (rollback, restart, scale, etc.).

---

## How It Works

```
Microservice Simulator → Log Collector → PostgreSQL → Anomaly Detector → AI Analyzer → React Dashboard
```

1. **Microservice Simulator (Go)** — Five simulated services (auth, payments, orders, users, notifications) emit structured JSON logs continuously, including injected failure scenarios.
2. **Log Collector (Go)** — Accepts log events over HTTP and persists them to PostgreSQL.
3. **Anomaly Detector (Go)** — Runs on a timer, calculates per-service error rates using a sliding window, and creates an incident when a threshold is crossed.
4. **AI Analyzer (FastAPI + OpenAI)** — Receives incident data, constructs a structured prompt, calls the LLM, and returns a root cause hypothesis and remediation recommendation.
5. **PostgreSQL** — Central store for logs, incidents, and AI responses.
6. **React Dashboard** — Displays live error rate charts, an incident timeline, and AI-generated summaries per incident.

---

## Tech Stack

| Layer | Technology | Why |
|---|---|---|
| Backend Services | **Go** | Fast, low memory, single binary, excellent concurrency |
| AI Reasoning | **FastAPI (Python)** | Best LLM/AI ecosystem, clean async API |
| Database | **PostgreSQL** | Reliable, powerful time-range queries for sliding windows |
| Frontend | **React + Recharts** | Component-based UI with live chart updates |
| Containerization | **Docker + Compose** | Run the full stack with one command anywhere |
| AI Engine | **OpenAI API (GPT-4o-mini)** | Structured incident analysis, swappable with Ollama |

---

## Project Structure

```
AI-DevOps-Intelligence-Platform/
├── simulator/          # Go — microservice log simulator (5 services)
├── collector/          # Go — log collector HTTP service
├── detector/           # Go — anomaly detection engine
├── api/                # Go — main REST API for the dashboard
├── ai-analyzer/        # Python FastAPI — LLM incident analyzer
├── dashboard/          # React — frontend dashboard
├── db/
│   └── migrations/     # SQL schema files
├── docker-compose.yml
└── README.md
```

---

## Getting Started

### Prerequisites

- [Go 1.22+](https://go.dev/dl/)
- [Python 3.11+](https://www.python.org/)
- [Docker & Docker Compose](https://docs.docker.com/get-docker/)
- [Node.js 20+](https://nodejs.org/)
- An [OpenAI API key](https://platform.openai.com/api-keys)

### Run with Docker Compose

```bash
# 1. Clone the repo
git clone https://github.com/your-username/AI-DevOps-Intelligence-Platform.git
cd AI-DevOps-Intelligence-Platform

# 2. Set your OpenAI key
cp .env.example .env
# Edit .env and add: OPENAI_API_KEY=sk-...

# 3. Start everything
docker-compose up --build
```

| Service | URL |
|---|---|
| React Dashboard | http://localhost:3000 |
| Go REST API | http://localhost:8080 |
| FastAPI AI Analyzer | http://localhost:8000 |
| PostgreSQL | localhost:5432 |

### Run Locally (without Docker)

```bash
# Start PostgreSQL and run migrations
psql -U postgres -f db/migrations/001_create_logs.sql
psql -U postgres -f db/migrations/002_create_incidents.sql

# Start the log collector
cd collector && go run main.go

# Start the anomaly detector
cd detector && go run main.go

# Start the AI analyzer
cd ai-analyzer
pip install -r requirements.txt
uvicorn main:app --port 8000

# Start the simulator (generates logs)
cd simulator && go run main.go

# Start the dashboard
cd dashboard && npm install && npm run dev
```

---

## Log Schema

All log events follow this JSON structure:

```json
{
  "service":    "payments",
  "level":      "ERROR",
  "message":    "payment gateway timeout after 30s",
  "error_code": "ERR_GATEWAY_TIMEOUT",
  "timestamp":  "2026-02-28T14:23:01Z"
}
```

---

## Anomaly Detection Logic

The detector queries the last **60 seconds** of logs per service every **10 seconds**.

```
error_rate = (error_count / total_logs) × 100
```

If `error_rate > 20%` (configurable), an incident is created. A cooldown period of **5 minutes** per service prevents duplicate incidents.

---

## AI Analysis Example

**Input sent to LLM:**
```
Service: payments
Time window: 2026-02-28 14:20–14:23 UTC
Total logs: 180 | Errors: 54 | Error rate: 30%
Sample errors: "payment gateway timeout", "upstream connection refused"
```

**LLM Output:**
```json
{
  "root_cause": "The payments service is failing to reach the upstream payment gateway, likely due to a network partition or gateway outage following the recent deployment at 14:15 UTC.",
  "remediation": "1. Roll back the payments service to the last stable version. 2. Check gateway health endpoint. 3. Verify network security group rules haven't changed."
}
```

---

## 3-Month Build Roadmap

| Month | Focus | Milestone |
|---|---|---|
| Month 1 (Weeks 1–4) | Foundation | Logs flowing into PostgreSQL end-to-end |
| Month 2 (Weeks 5–8) | Intelligence | Anomaly detection + AI analysis working |
| Month 3 (Weeks 9–12) | Polish | Dashboard live, Docker stack, cloud deployed |

---

## Future Enhancements

- [ ] Multi-service dependency graph (blast radius detection)
- [ ] RAG pipeline — feed historical incidents to the LLM for smarter analysis
- [ ] Real-time streaming with Kafka or NATS (replace polling)
- [ ] Auto-remediation simulation (execute rollback scripts automatically)
- [ ] Slack / PagerDuty / Email alert integrations
- [ ] Swap OpenAI for a local Ollama model (zero API cost)
- [ ] Prometheus + Grafana metrics layer
- [ ] Role-based auth on the dashboard (JWT)

---

## License

MIT — free to use, modify, and deploy.
