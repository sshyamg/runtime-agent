# AI Runtime Monitor (`runtime-agent`)

An autonomous AI monitoring and diagnostics system for Node.js applications. It continuously tracks runtime telemetry from a target Express service, detects performance anomalies, inspects the source AST with Tree-sitter, and uses an LLM agent loop (with multi-provider fallback) to produce root-cause diagnoses and fix suggestions.

## Architecture

The repository contains three services:

### 1. Target Application (`/target-app`)
An Express + WebSocket (`ws`) Node.js server acting as the monitored service on **port `3001`**, complete with an HTML **Bug Simulator** dashboard at `GET /`.

| Endpoint | Description |
| :--- | :--- |
| `GET /` | Target App Bug Simulator web UI |
| `GET /health` | Health check |
| `GET /api/healthy` | Normal baseline response |
| `GET /api/cpu-heavy` | Triggers an inefficient $O(2^n)$ recursive Fibonacci CPU spike |
| `GET /api/memory-leak` | Intentionally leaks memory per request |
| `GET /api/event-loop-block` | Blocks the Node.js event loop synchronously |
| `GET /api/unhandled-rejection` | Triggers an unhandled Promise rejection |
| `GET /api/db-degradation` | Simulates database latency/degradation |
| `GET /api/network-delay` | Simulates outbound network delay |
| `GET /api/metrics` | Live CPU, memory, event loop lag (`perf_hooks`), GC pauses, latency, and active request metrics |
| `GET /api/profile` | Runs a 3-second V8 CPU profile via `node:inspector` and returns the top hot functions |
| `GET /api/heap-snapshot` | Returns V8 heap and heap space statistics via `node:v8` |
| `WS ws://localhost:3001` | Streams live metrics payloads every 1 second |

### 2. Agent Backend (`/agent-backend`)
A **FastAPI** (`0.137.2`) Python server on **port `8000`** with SQLite persistence (`./data/runtime-monitor.db`, with automatic migration from legacy JSON data).

- **Multi-provider LLM router (`app/llm_router.py`):** Rotates across configured providers in order:
  1. Gemini Key 1 (`GEMINI_API_KEY`, default model `gemini-3.1-flash-lite`)
  2. Gemini Key 2 (`GEMINI_API_KEY_2`)
  3. NVIDIA NIM (`NVIDIA_NIM_API_KEY`, default model `deepseek-ai/deepseek-v4-flash`)
  4. OpenRouter (`OPENROUTER_API_KEY`, default model `deepseek/deepseek-v4-flash`)
- **Agent tools (`app/agent_tools.py`):** `read_source_file`, `search_function_in_codebase`, `query_recent_metrics`, `get_call_stacks`, `list_source_files`, `search_past_incidents`, and `submit_diagnosis`.
- **Tree-sitter parsing (`tree-sitter` + `tree-sitter-javascript`):** Parses target JavaScript source files to locate functions and code context.
- **Diagnosis & Fix APIs:**
  - Monitoring & telemetry: `GET /api/health`, `GET /api/status`, `GET /api/metrics`, `GET /api/metrics/current`, `GET /api/logs`, `GET /api/anomalies`, `POST /api/poll`, `POST /api/monitor/start`, `POST /api/monitor/stop`, `WS /api/ws`
  - Diagnostics & traces: `GET /api/diagnostics`, `DELETE /api/diagnostics`, `GET /api/diagnostics/{diagnostic_id}`, `POST /api/diagnose/{anomaly_id}`, `GET /api/traces`, `GET /api/traces/{trace_id}`, `GET /api/diagnostics/{diagnostic_id}/trace`
  - Chat, config & usage: `POST /api/chat`, `POST /api/chat/stream`, `GET /api/config`, `PUT /api/config`, `GET /api/providers`, `GET /api/usage`
  - Fixes: `GET /api/fixes`, `DELETE /api/fixes/{fix_id}`, `POST /api/fixes/apply`

### 3. Frontend UI (`/frontend`)
A **Next.js `16.2.9`** / **React `19.2.4`** dashboard on **port `3000`** using `echarts` (`echarts-for-react`), `framer-motion`, and `lucide-react`.

- `/` — Live metrics dashboard
- `/diagnostics` & `/diagnostics/[id]` — Anomaly history, traces, and root-cause diagnostic reports
- `/chat` — Conversational interface to interrogate the monitoring agent
- `/settings` — Runtime thresholds, provider configuration, and monitoring controls

## Quick Start

### Prerequisites
- Node.js (v20+ recommended)
- Python 3.11+
- At least one LLM API key (`GEMINI_API_KEY` recommended; optional fallbacks: `GEMINI_API_KEY_2`, `NVIDIA_NIM_API_KEY`, `OPENROUTER_API_KEY`)

### Configure Environment
Copy `agent-backend/.env.example` to `agent-backend/.env` and set your keys:
```env
GEMINI_API_KEY=your_key_here
GEMINI_MODEL=gemini-3.1-flash-lite
TARGET_APP_URL=http://localhost:3001
TARGET_APP_SOURCE_PATH=../target-app/src
DIAGNOSIS_MODE=agent_loop
```

Optional environment variables supported in `agent-backend/app/config.py` include `GEMINI_API_KEY_2`, `NVIDIA_NIM_API_KEY`, `NVIDIA_NIM_MODEL`, `OPENROUTER_API_KEY`, `OPENROUTER_MODEL`, `GITHUB_TOKEN`, `GITHUB_REPO`, and monitoring thresholds (`CPU_THRESHOLD`, `MEMORY_GROWTH_RATE_MB`, `EVENT_LOOP_LAG_THRESHOLD_MS`, `LATENCY_P99_THRESHOLD_MS`, `ERROR_RATE_THRESHOLD`, `GC_PAUSE_THRESHOLD_MS`, `ELU_THRESHOLD`, `THROUGHPUT_DROP_PERCENT`).

The frontend reads `NEXT_PUBLIC_API_URL` (defaults to `http://localhost:8000`).

### Run Manually

1. **Target App (port 3001)**
   ```bash
   cd target-app
   npm install
   npm run start
   ```

2. **Agent Backend (port 8000)**
   ```bash
   cd agent-backend
   python -m venv .venv
   # Windows: .venv\Scripts\activate
   # macOS/Linux: source .venv/bin/activate
   pip install -r requirements.txt
   uvicorn app.main:app --port 8000
   ```

3. **Frontend (port 3000)**
   ```bash
   cd frontend
   npm install
   npm run dev
   ```

### Run with Demo Scripts
- **Windows (PowerShell):** `./start_demo.ps1`
- **macOS / Linux:** `./start_demo.sh` (stop with `./stop_demo.sh`)

## Testing the Flow
1. Start all three services.
2. Open the Target App Bug Simulator at `http://localhost:3001` (or hit endpoints like `GET /api/cpu-heavy` or `GET /api/memory-leak`).
3. Watch the live charts spike at `http://localhost:3000`.
4. Open `/diagnostics` to review the agent's root-cause analysis and execution trace, or `/chat` to ask follow-up questions about the incident.

## Repository Layout
```text
runtime-agent/
├── agent-backend/   # FastAPI monitoring service, SQLite store, Tree-sitter & LLM router
├── frontend/        # Next.js 16 dashboard (ECharts, Framer Motion)
├── target-app/      # Express + WebSocket target service & Bug Simulator UI
├── start_demo.ps1
├── start_demo.sh
└── stop_demo.sh
```
