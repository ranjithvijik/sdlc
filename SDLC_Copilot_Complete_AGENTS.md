# SDLC Copilot — AGENTS.md

> **Agentic AI Foundation Standard v1.0**
> Compatible with: Cursor, GitHub Copilot, Windsurf, Zed, OpenAI Codex, Google Jules, Amp, Factory
> **Claude Code Users:** Copy this file to `CLAUDE.md` in your project root

---

## 🤖 Agent Deployment Instructions

This file serves as the **Single Source of Truth** for the SDLC Copilot project. For future deployments or regeneration:

1. **Context Loading**: Provide this entire file to your AI agent.
2. **Execution**: Instruct the agent to "Initialize the project according to AGENTS.md".
3. **Synchronization**: After making updates to the code, ensure this file is updated to reflect the latest stable versions of all project files.

---

## Project Overview

**Name:** SDLC Copilot

**Description:** An AI-powered Software Development Life Cycle (SDLC) multi-agent platform using LangGraph to automate and assist in writing requirements, design documents, code, security reviews, test cases, and deployment steps with real-time WebSocket updates and Prometheus monitoring.

**Core Problem:** Traditional software development lifecycles are slow and require massive manual handoffs between product, design, engineering, QA, and security teams.

**Target Users:**
- **Product Managers:** To generate agile user stories and functional specs.
- **Software Engineers:** To scaffold frontend/backend code and architecture.
- **QA / SecOps:** To generate test cases, run QA simulations, and review security vulnerabilities.

**Core Features:**
1. LangGraph state-machine workflow orchestrating specialized LLM agents
2. Multi-model support (Gemini 2.0 Flash, Groq Qwen-2.5-32b, Anthropic Claude 3.5 Sonnet)
3. Human-in-the-loop approval and feedback system at every node
4. FastAPI backend with Redis for session and state management
5. **WebSocket support for real-time workflow updates**
6. **Prometheus metrics for comprehensive monitoring**

**Monetization:** Freemium SaaS model with usage-based pricing for API calls and premium features.

### Success Criteria
- [ ] User can submit project requirements and receive generated user stories
- [ ] User can review and provide feedback at each SDLC stage
- [ ] Complete workflow from requirements → deployment steps works end-to-end
- [ ] Human-in-the-loop approval gates function correctly
- [ ] Redis session management persists state across requests
- [ ] WebSocket connections deliver real-time updates
- [ ] Prometheus metrics are exposed and scrapeable

---

## Tech Stack

| Layer | Technology | Version | Purpose |
|-------|------------|---------|---------|
| Backend | Python FastAPI | 0.109+ | REST API & WebSocket Server |
| Workflow Engine | LangGraph | 0.2+ | Multi-agent orchestration |
| LLM - Primary | Google Gemini | 2.0 Flash | User stories, test cases, QA |
| LLM - Documents | Groq Qwen | 2.5-32b | Functional/Technical docs |
| LLM - Code | Anthropic Claude | 3.5 Sonnet | Frontend/Backend code generation |
| Session Store | Redis | 7.x | State, session & pub/sub |
| Monitoring | Prometheus | 2.x | Metrics collection |
| Visualization | Grafana | 10.x | Metrics dashboards |
| Observability | LangSmith | Latest | LLM tracing & debugging |
| Frontend | React + Vite | 18.x + 5.x | Web UI with WebSocket |
| Styling | Tailwind CSS | 3.x | Utility-first CSS |
| Container | Docker | Latest | Deployment |

---

## Project Structure

```
sdlc-copilot/
├── AGENTS.md                           # This file (Single Source of Truth)
├── CLAUDE.md                           # Symlink to AGENTS.md for Claude Code
├── README.md                           # Human documentation
├── docker-compose.yml                  # Container orchestration
├── prometheus.yml                      # Prometheus configuration
├── .env.example                        # Environment template
├── .gitignore                          # Git ignore rules
│
├── backend/
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── app.py                          # FastAPI application entry
│   ├── websocket_manager.py            # WebSocket connection manager
│   ├── metrics.py                      # Prometheus metrics
│   │
│   └── src/
│       └── sdlccopilot/
│           ├── __init__.py
│           ├── logger.py               # Logging configuration
│           │
│           ├── graph/
│           │   ├── __init__.py
│           │   └── sdlc_graph.py       # LangGraph workflow builder
│           │
│           ├── states/
│           │   ├── __init__.py
│           │   ├── sdlc.py             # Main SDLC state
│           │   ├── story.py            # User story models
│           │   ├── security.py         # Security review models
│           │   ├── testcase.py         # Test case models
│           │   └── qa.py               # QA testing models
│           │
│           ├── nodes/
│           │   ├── __init__.py
│           │   ├── user_story_nodes.py
│           │   ├── functional_document_nodes.py
│           │   ├── technical_document_nodes.py
│           │   ├── development_nodes.py
│           │   ├── security_review_nodes.py
│           │   ├── test_cases_nodes.py
│           │   ├── qa_testing_nodes.py
│           │   └── deployment_nodes.py
│           │
│           ├── helpers/
│           │   ├── __init__.py
│           │   ├── user_story.py
│           │   ├── document.py
│           │   ├── code.py
│           │   ├── security_review.py
│           │   ├── test_case.py
│           │   ├── qa_testing.py
│           │   └── deployment.py
│           │
│           ├── llms/
│           │   ├── __init__.py
│           │   ├── gemini.py
│           │   ├── groq.py
│           │   └── anthropic.py
│           │
│           ├── prompts/
│           │   ├── __init__.py
│           │   ├── user_story_prompts.py
│           │   ├── document_prompts.py
│           │   ├── code_prompts.py
│           │   ├── security_prompts.py
│           │   ├── test_case_prompts.py
│           │   └── deployment_prompts.py
│           │
│           ├── utils/
│           │   ├── __init__.py
│           │   └── constants.py
│           │
│           ├── requests.py
│           └── responses.py
│
├── frontend/
│   ├── Dockerfile
│   ├── package.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   ├── index.html
│   └── src/
│       ├── main.jsx
│       ├── App.jsx
│       ├── index.css
│       ├── components/
│       │   ├── Layout.jsx
│       │   ├── Navbar.jsx
│       │   ├── WorkflowStatus.jsx
│       │   ├── ReviewPanel.jsx
│       │   ├── WebSocketStatus.jsx
│       │   └── MetricsDashboard.jsx
│       ├── pages/
│       │   ├── Home.jsx
│       │   ├── ProjectSetup.jsx
│       │   ├── UserStories.jsx
│       │   ├── FunctionalDocs.jsx
│       │   ├── TechnicalDocs.jsx
│       │   ├── FrontendCode.jsx
│       │   ├── BackendCode.jsx
│       │   ├── SecurityReview.jsx
│       │   ├── TestCases.jsx
│       │   ├── QATesting.jsx
│       │   └── Deployment.jsx
│       ├── hooks/
│       │   ├── useWebSocket.js
│       │   ├── useWorkflow.js
│       │   └── useApi.js
│       └── utils/
│           └── api.js
│
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   ├── test_api.py
│   ├── test_websocket.py
│   ├── test_metrics.py
│   └── test_workflow.py
│
├── monitoring/
│   ├── prometheus.yml
│   ├── alerting_rules.yml
│   └── grafana/
│       └── dashboards/
│           └── sdlc_copilot.json
│
└── deploy/
    ├── railway.json
    ├── render.yaml
    ├── fly.toml
    └── kubernetes/
        ├── deployment.yaml
        ├── service.yaml
        ├── configmap.yaml
        └── prometheus-servicemonitor.yaml
```

---

## Architecture Diagrams

### System Architecture

```mermaid
graph TB
    subgraph Client["Client Layer"]
        UI[React Web App]
        WS_CLIENT[WebSocket Client]
    end
    
    subgraph Backend["FastAPI Backend"]
        API[REST API Server]
        WS_SERVER[WebSocket Server]
        METRICS[Prometheus Metrics]
        REDIS[(Redis)]
    end
    
    subgraph LangGraph["LangGraph Workflow Engine"]
        GRAPH[SDLC State Graph]
        MEMORY[MemorySaver Checkpointer]
    end
    
    subgraph Agents["Multi-Agent System"]
        STORY[User Story Agent]
        FUNC[Functional Doc Agent]
        TECH[Technical Doc Agent]
        FRONT[Frontend Code Agent]
        BACK[Backend Code Agent]
        SEC[Security Review Agent]
        TEST[Test Case Agent]
        QA[QA Testing Agent]
        DEPLOY[Deployment Agent]
    end
    
    subgraph LLMs["LLM Providers"]
        GEMINI[Gemini 2.0 Flash]
        GROQ[Groq Qwen-2.5-32b]
        CLAUDE[Claude 3.5 Sonnet]
    end
    
    subgraph Monitoring["Monitoring Stack"]
        PROM[Prometheus]
        GRAFANA[Grafana]
        LANGSMITH[LangSmith]
    end
    
    UI -->|REST API| API
    UI -->|WebSocket| WS_SERVER
    WS_CLIENT -->|Real-time Updates| WS_SERVER
    API --> REDIS
    WS_SERVER --> REDIS
    API --> GRAPH
    GRAPH --> MEMORY
    GRAPH --> Agents
    
    STORY --> GEMINI
    FUNC --> GROQ
    TECH --> GROQ
    FRONT --> CLAUDE
    BACK --> CLAUDE
    SEC --> GEMINI
    SEC --> CLAUDE
    TEST --> GEMINI
    QA --> GEMINI
    QA --> CLAUDE
    DEPLOY --> GROQ
    
    API --> METRICS
    METRICS --> PROM
    PROM --> GRAFANA
    Agents --> LANGSMITH
```

### SDLC Workflow State Machine

```mermaid
flowchart TD
    START((__start__)) --> A[process_project_requirements]
    A --> B[generate_user_stories]
    B --> C[review_user_stories]
    C -->|"__interrupt = before"| C
    C -->|feedback| D[revised_user_stories]
    D --> C
    C -->|approved| E[create_functional_documents]
    E --> F[review_functional_documents]
    F -->|"__interrupt = before"| F
    F -->|feedback| G[revise_functional_documents]
    G --> F
    F -->|approved| H[create_technical_documents]
    H --> I[review_technical_documents]
    I -->|"__interrupt = before"| I
    I -->|feedback| J[revise_technical_documents]
    J --> I
    I -->|approved| K[generate_frontend_code]
    K --> L[review_frontend_code]
    L -->|"__interrupt = before"| L
    L -->|feedback| M[fix_frontend_code]
    M --> L
    L -->|approved| N[generate_backend_code]
    N --> O[review_backend_code]
    O -->|"__interrupt = before"| O
    O -->|feedback| P[fix_backend_code]
    P --> O
    O -->|approved| Q[generate_security_reviews]
    Q --> R[security_review]
    R -->|"__interrupt = before"| R
    R -->|feedback| S[fix_code_after_security_review]
    S --> O
    R -->|approved| T[generate_test_cases]
    T --> U[test_cases_review]
    U -->|"__interrupt = before"| U
    U -->|feedback| V[revised_test_cases]
    V --> U
    U -->|approved| W[perform_qa_testing]
    W -->|failed| X[fix_code_after_qa_testing]
    X --> O
    W -->|passed| Y[generate_deployment_steps]
    Y --> END((__end__))
```

### WebSocket Message Flow

```mermaid
sequenceDiagram
    participant Client
    participant WebSocket
    participant FastAPI
    participant Redis
    participant LangGraph
    
    Client->>WebSocket: Connect (session_id)
    WebSocket->>Redis: Subscribe to session channel
    Redis-->>WebSocket: Subscription confirmed
    WebSocket-->>Client: Connection established
    
    loop Heartbeat
        Client->>WebSocket: ping
        WebSocket-->>Client: pong
    end
    
    Client->>FastAPI: POST /stories/review/{session_id}
    FastAPI->>LangGraph: Process feedback
    LangGraph->>Redis: Publish state update
    Redis->>WebSocket: State change event
    WebSocket-->>Client: {"type": "state_update", "data": {...}}
    
    FastAPI-->>Client: HTTP Response
```

### Prometheus Metrics Architecture

```mermaid
graph LR
    subgraph Application
        APP[FastAPI App]
        METRICS_EP[/metrics endpoint]
    end
    
    subgraph Metrics
        REQ[Request Metrics]
        WF[Workflow Metrics]
        LLM[LLM Metrics]
        WS[WebSocket Metrics]
        ERR[Error Metrics]
    end
    
    subgraph Prometheus
        PROM[Prometheus Server]
        RULES[Alerting Rules]
    end
    
    subgraph Grafana
        DASH[Dashboards]
        ALERTS[Alert Manager]
    end
    
    APP --> REQ
    APP --> WF
    APP --> LLM
    APP --> WS
    APP --> ERR
    
    REQ --> METRICS_EP
    WF --> METRICS_EP
    LLM --> METRICS_EP
    WS --> METRICS_EP
    ERR --> METRICS_EP
    
    METRICS_EP --> PROM
    PROM --> RULES
    PROM --> DASH
    RULES --> ALERTS
```

---

## File Contents

**AGENT INSTRUCTION:** Create each file below at the specified path with the exact content provided. Do not modify, truncate, or summarize.

---

### `backend/requirements.txt`

```
fastapi==0.109.0
uvicorn[standard]==0.27.0
pydantic==2.5.3
python-dotenv==1.0.0
redis==5.0.1
httpx==0.26.0
websockets==12.0
prometheus-client==0.19.0
prometheus-fastapi-instrumentator==6.1.0
langchain==0.3.14
langchain-core==0.3.28
langchain-google-genai==2.0.8
langchain-groq==0.2.2
langchain-anthropic==0.3.1
langgraph==0.2.60
langsmith==0.2.10
pytest==7.4.4
pytest-asyncio==0.23.3
pytest-websockets==0.1.0
```

---

### `backend/.env.example`

```bash
# Application
PROJECT_ENVIRONMENT=development
APP_NAME=sdlc-copilot
APP_VERSION=1.0.0

# Server
HOST=0.0.0.0
PORT=8000

# Redis Configuration
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=
REDIS_DB=0
SESSION_TTL=86400

# LLM API Keys
GROQ_API_KEY=gsk_your_groq_api_key_here
GOOGLE_API_KEY=your_google_api_key_here
ANTHROPIC_API_KEY=sk-ant-your_anthropic_api_key_here

# LangSmith Observability
LANGSMITH_API_KEY=lsv2_your_langsmith_api_key_here
LANGSMITH_PROJECT=sdlc-copilot
LANGSMITH_TRACING=true

# Prometheus Metrics
METRICS_ENABLED=true
METRICS_PREFIX=sdlc_copilot

# WebSocket
WS_HEARTBEAT_INTERVAL=30
WS_MAX_CONNECTIONS=1000
```

---

### `backend/Dockerfile`

```dockerfile
FROM python:3.11-slim

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y \
    gcc \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Copy requirements first for caching
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY . .

# Create non-root user
RUN useradd -m -u 1000 appuser && chown -R appuser:appuser /app
USER appuser

# Expose ports
EXPOSE 8000

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:8000/health || exit 1

# Run application
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

### `backend/metrics.py`

```python
"""Prometheus metrics configuration for SDLC Copilot."""

from prometheus_client import Counter, Histogram, Gauge, Info
from prometheus_fastapi_instrumentator import Instrumentator
import os

# Application info
APP_INFO = Info(
    'sdlc_copilot_app',
    'SDLC Copilot application information'
)
APP_INFO.info({
    'version': os.getenv('APP_VERSION', '1.0.0'),
    'environment': os.getenv('PROJECT_ENVIRONMENT', 'development')
})

# Request metrics
REQUEST_COUNT = Counter(
    'sdlc_copilot_requests_total',
    'Total number of requests',
    ['method', 'endpoint', 'status']
)

REQUEST_LATENCY = Histogram(
    'sdlc_copilot_request_latency_seconds',
    'Request latency in seconds',
    ['method', 'endpoint'],
    buckets=[0.1, 0.25, 0.5, 1.0, 2.5, 5.0, 10.0, 30.0, 60.0]
)

# Workflow metrics
WORKFLOW_EXECUTIONS = Counter(
    'sdlc_copilot_workflow_executions_total',
    'Total number of workflow executions',
    ['workflow_stage', 'status']
)

WORKFLOW_STAGE_DURATION = Histogram(
    'sdlc_copilot_workflow_stage_duration_seconds',
    'Duration of each workflow stage',
    ['stage'],
    buckets=[1.0, 5.0, 10.0, 30.0, 60.0, 120.0, 300.0, 600.0]
)

ACTIVE_SESSIONS = Gauge(
    'sdlc_copilot_active_sessions',
    'Number of active workflow sessions'
)

SESSIONS_BY_STAGE = Gauge(
    'sdlc_copilot_sessions_by_stage',
    'Number of sessions at each workflow stage',
    ['stage']
)

# Review metrics
REVIEWS_TOTAL = Counter(
    'sdlc_copilot_reviews_total',
    'Total number of reviews',
    ['stage', 'result']
)

REVISION_COUNT = Histogram(
    'sdlc_copilot_revision_count',
    'Number of revisions per stage',
    ['stage'],
    buckets=[1, 2, 3, 4, 5]
)

# LLM metrics
LLM_REQUESTS = Counter(
    'sdlc_copilot_llm_requests_total',
    'Total number of LLM API requests',
    ['provider', 'model', 'status']
)

LLM_LATENCY = Histogram(
    'sdlc_copilot_llm_latency_seconds',
    'LLM API request latency',
    ['provider', 'model'],
    buckets=[1.0, 2.0, 5.0, 10.0, 20.0, 30.0, 60.0, 120.0]
)

LLM_TOKENS = Counter(
    'sdlc_copilot_llm_tokens_total',
    'Total tokens used',
    ['provider', 'model', 'type']
)

# WebSocket metrics
WEBSOCKET_CONNECTIONS = Gauge(
    'sdlc_copilot_websocket_connections',
    'Current number of WebSocket connections'
)

WEBSOCKET_MESSAGES = Counter(
    'sdlc_copilot_websocket_messages_total',
    'Total WebSocket messages',
    ['direction', 'type']
)

WEBSOCKET_ERRORS = Counter(
    'sdlc_copilot_websocket_errors_total',
    'Total WebSocket errors',
    ['error_type']
)

# Error metrics
ERRORS_TOTAL = Counter(
    'sdlc_copilot_errors_total',
    'Total number of errors',
    ['error_type', 'endpoint']
)

# Redis metrics
REDIS_OPERATIONS = Counter(
    'sdlc_copilot_redis_operations_total',
    'Total Redis operations',
    ['operation', 'status']
)

REDIS_LATENCY = Histogram(
    'sdlc_copilot_redis_latency_seconds',
    'Redis operation latency',
    ['operation'],
    buckets=[0.001, 0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5]
)


def setup_metrics(app):
    """Setup Prometheus metrics instrumentation for FastAPI app."""
    instrumentator = Instrumentator(
        should_group_status_codes=False,
        should_ignore_untemplated=True,
        should_respect_env_var=True,
        should_instrument_requests_inprogress=True,
        excluded_handlers=["/metrics", "/health"],
        env_var_name="METRICS_ENABLED",
        inprogress_name="sdlc_copilot_requests_inprogress",
        inprogress_labels=True,
    )
    
    instrumentator.instrument(app).expose(app, include_in_schema=True, tags=["Monitoring"])
    
    return instrumentator


class MetricsMiddleware:
    """Middleware for tracking custom metrics."""
    
    @staticmethod
    def track_workflow_execution(stage: str, status: str, duration: float):
        """Track workflow stage execution."""
        WORKFLOW_EXECUTIONS.labels(workflow_stage=stage, status=status).inc()
        WORKFLOW_STAGE_DURATION.labels(stage=stage).observe(duration)
    
    @staticmethod
    def track_review(stage: str, result: str):
        """Track review result (approved/feedback)."""
        REVIEWS_TOTAL.labels(stage=stage, result=result).inc()
    
    @staticmethod
    def track_llm_request(provider: str, model: str, status: str, latency: float, 
                          input_tokens: int = 0, output_tokens: int = 0):
        """Track LLM API request."""
        LLM_REQUESTS.labels(provider=provider, model=model, status=status).inc()
        LLM_LATENCY.labels(provider=provider, model=model).observe(latency)
        if input_tokens > 0:
            LLM_TOKENS.labels(provider=provider, model=model, type='input').inc(input_tokens)
        if output_tokens > 0:
            LLM_TOKENS.labels(provider=provider, model=model, type='output').inc(output_tokens)
    
    @staticmethod
    def track_websocket_connection(connected: bool):
        """Track WebSocket connection change."""
        if connected:
            WEBSOCKET_CONNECTIONS.inc()
        else:
            WEBSOCKET_CONNECTIONS.dec()
    
    @staticmethod
    def track_websocket_message(direction: str, msg_type: str):
        """Track WebSocket message."""
        WEBSOCKET_MESSAGES.labels(direction=direction, type=msg_type).inc()
    
    @staticmethod
    def track_error(error_type: str, endpoint: str):
        """Track error occurrence."""
        ERRORS_TOTAL.labels(error_type=error_type, endpoint=endpoint).inc()
    
    @staticmethod
    def update_active_sessions(count: int):
        """Update active sessions gauge."""
        ACTIVE_SESSIONS.set(count)
    
    @staticmethod
    def update_sessions_by_stage(stage: str, count: int):
        """Update sessions count for a specific stage."""
        SESSIONS_BY_STAGE.labels(stage=stage).set(count)
```

---

### `backend/websocket_manager.py`

```python
"""WebSocket connection manager for real-time updates."""

import asyncio
import json
from typing import Dict, Set, Optional, Any
from fastapi import WebSocket, WebSocketDisconnect
from redis.asyncio import Redis
from datetime import datetime
import logging

from metrics import MetricsMiddleware

logger = logging.getLogger("sdlc_copilot.websocket")


class ConnectionManager:
    """Manages WebSocket connections and message broadcasting."""
    
    def __init__(self, redis_client: Optional[Redis] = None):
        """Initialize the connection manager.
        
        Args:
            redis_client: Optional Redis client for pub/sub across instances
        """
        # session_id -> set of WebSocket connections
        self.active_connections: Dict[str, Set[WebSocket]] = {}
        # WebSocket -> session_id mapping for cleanup
        self.connection_sessions: Dict[WebSocket, str] = {}
        # Redis client for distributed pub/sub
        self.redis: Optional[Redis] = redis_client
        # Pub/sub task
        self._pubsub_task: Optional[asyncio.Task] = None
        # Heartbeat interval in seconds
        self.heartbeat_interval = 30
        # Lock for thread-safe operations
        self._lock = asyncio.Lock()
    
    async def start(self):
        """Start the connection manager and Redis pub/sub listener."""
        if self.redis:
            self._pubsub_task = asyncio.create_task(self._redis_listener())
            logger.info("WebSocket manager started with Redis pub/sub")
        else:
            logger.info("WebSocket manager started (single instance mode)")
    
    async def stop(self):
        """Stop the connection manager and cleanup."""
        if self._pubsub_task:
            self._pubsub_task.cancel()
            try:
                await self._pubsub_task
            except asyncio.CancelledError:
                pass
        
        # Close all connections
        for session_id in list(self.active_connections.keys()):
            for websocket in list(self.active_connections.get(session_id, [])):
                await self.disconnect(websocket)
        
        logger.info("WebSocket manager stopped")
    
    async def connect(self, websocket: WebSocket, session_id: str) -> bool:
        """Accept a new WebSocket connection.
        
        Args:
            websocket: The WebSocket connection
            session_id: The session ID to associate with this connection
            
        Returns:
            True if connection was accepted, False otherwise
        """
        try:
            await websocket.accept()
            
            async with self._lock:
                if session_id not in self.active_connections:
                    self.active_connections[session_id] = set()
                
                self.active_connections[session_id].add(websocket)
                self.connection_sessions[websocket] = session_id
            
            MetricsMiddleware.track_websocket_connection(connected=True)
            
            # Send connection confirmation
            await self.send_personal_message(
                websocket,
                {
                    "type": "connection_established",
                    "session_id": session_id,
                    "timestamp": datetime.utcnow().isoformat()
                }
            )
            
            logger.info(f"WebSocket connected for session: {session_id}")
            return True
            
        except Exception as e:
            logger.error(f"Failed to accept WebSocket connection: {e}")
            MetricsMiddleware.track_error("websocket_connect", "websocket")
            return False
    
    async def disconnect(self, websocket: WebSocket):
        """Disconnect a WebSocket connection.
        
        Args:
            websocket: The WebSocket connection to disconnect
        """
        async with self._lock:
            session_id = self.connection_sessions.pop(websocket, None)
            
            if session_id and session_id in self.active_connections:
                self.active_connections[session_id].discard(websocket)
                
                # Clean up empty session sets
                if not self.active_connections[session_id]:
                    del self.active_connections[session_id]
        
        MetricsMiddleware.track_websocket_connection(connected=False)
        
        try:
            await websocket.close()
        except Exception:
            pass
        
        logger.info(f"WebSocket disconnected for session: {session_id}")
    
    async def send_personal_message(self, websocket: WebSocket, message: Dict[str, Any]):
        """Send a message to a specific WebSocket connection.
        
        Args:
            websocket: The target WebSocket connection
            message: The message to send
        """
        try:
            await websocket.send_json(message)
            MetricsMiddleware.track_websocket_message("outbound", message.get("type", "unknown"))
        except Exception as e:
            logger.error(f"Failed to send personal message: {e}")
            await self.disconnect(websocket)
    
    async def broadcast_to_session(self, session_id: str, message: Dict[str, Any]):
        """Broadcast a message to all connections for a session.
        
        Args:
            session_id: The session ID to broadcast to
            message: The message to broadcast
        """
        # Add timestamp if not present
        if "timestamp" not in message:
            message["timestamp"] = datetime.utcnow().isoformat()
        
        # Local broadcast
        connections = self.active_connections.get(session_id, set()).copy()
        
        for websocket in connections:
            try:
                await websocket.send_json(message)
                MetricsMiddleware.track_websocket_message("outbound", message.get("type", "unknown"))
            except Exception as e:
                logger.error(f"Failed to broadcast to connection: {e}")
                await self.disconnect(websocket)
        
        # Publish to Redis for other instances
        if self.redis:
            try:
                await self.redis.publish(
                    f"sdlc_copilot:ws:{session_id}",
                    json.dumps(message)
                )
            except Exception as e:
                logger.error(f"Failed to publish to Redis: {e}")
    
    async def broadcast_state_update(self, session_id: str, stage: str, status: str, 
                                      data: Optional[Dict[str, Any]] = None):
        """Broadcast a workflow state update.
        
        Args:
            session_id: The session ID
            stage: The current workflow stage
            status: The status of the stage
            data: Optional additional data
        """
        message = {
            "type": "state_update",
            "session_id": session_id,
            "stage": stage,
            "status": status,
            "data": data or {}
        }
        await self.broadcast_to_session(session_id, message)
    
    async def broadcast_review_required(self, session_id: str, stage: str, 
                                         artifact_type: str, content_preview: str = ""):
        """Broadcast that a review is required.
        
        Args:
            session_id: The session ID
            stage: The workflow stage requiring review
            artifact_type: Type of artifact to review
            content_preview: Preview of the content
        """
        message = {
            "type": "review_required",
            "session_id": session_id,
            "stage": stage,
            "artifact_type": artifact_type,
            "content_preview": content_preview[:500] if content_preview else ""
        }
        await self.broadcast_to_session(session_id, message)
    
    async def broadcast_error(self, session_id: str, error_type: str, 
                               error_message: str, stage: Optional[str] = None):
        """Broadcast an error message.
        
        Args:
            session_id: The session ID
            error_type: Type of error
            error_message: Error message
            stage: Optional workflow stage where error occurred
        """
        message = {
            "type": "error",
            "session_id": session_id,
            "error_type": error_type,
            "error_message": error_message,
            "stage": stage
        }
        await self.broadcast_to_session(session_id, message)
    
    async def handle_client_message(self, websocket: WebSocket, message: Dict[str, Any]):
        """Handle incoming message from client.
        
        Args:
            websocket: The WebSocket connection
            message: The received message
        """
        msg_type = message.get("type", "unknown")
        MetricsMiddleware.track_websocket_message("inbound", msg_type)
        
        if msg_type == "ping":
            await self.send_personal_message(websocket, {"type": "pong"})
        
        elif msg_type == "subscribe":
            # Client wants to subscribe to additional session
            new_session_id = message.get("session_id")
            if new_session_id:
                async with self._lock:
                    if new_session_id not in self.active_connections:
                        self.active_connections[new_session_id] = set()
                    self.active_connections[new_session_id].add(websocket)
                
                await self.send_personal_message(websocket, {
                    "type": "subscribed",
                    "session_id": new_session_id
                })
        
        elif msg_type == "unsubscribe":
            # Client wants to unsubscribe from a session
            old_session_id = message.get("session_id")
            if old_session_id:
                async with self._lock:
                    if old_session_id in self.active_connections:
                        self.active_connections[old_session_id].discard(websocket)
                
                await self.send_personal_message(websocket, {
                    "type": "unsubscribed",
                    "session_id": old_session_id
                })
    
    async def _redis_listener(self):
        """Listen for messages from Redis pub/sub."""
        if not self.redis:
            return
        
        pubsub = self.redis.pubsub()
        
        try:
            # Subscribe to pattern for all session channels
            await pubsub.psubscribe("sdlc_copilot:ws:*")
            
            async for message in pubsub.listen():
                if message["type"] == "pmessage":
                    try:
                        channel = message["channel"].decode()
                        session_id = channel.split(":")[-1]
                        data = json.loads(message["data"])
                        
                        # Broadcast to local connections only (avoid re-publishing)
                        connections = self.active_connections.get(session_id, set()).copy()
                        for websocket in connections:
                            try:
                                await websocket.send_json(data)
                            except Exception:
                                await self.disconnect(websocket)
                    
                    except Exception as e:
                        logger.error(f"Error processing Redis message: {e}")
        
        except asyncio.CancelledError:
            await pubsub.unsubscribe()
            raise
        except Exception as e:
            logger.error(f"Redis listener error: {e}")
    
    def get_connection_count(self, session_id: Optional[str] = None) -> int:
        """Get the number of active connections.
        
        Args:
            session_id: Optional session ID to get count for specific session
            
        Returns:
            Number of active connections
        """
        if session_id:
            return len(self.active_connections.get(session_id, set()))
        return sum(len(conns) for conns in self.active_connections.values())
    
    def get_active_sessions(self) -> list:
        """Get list of session IDs with active connections.
        
        Returns:
            List of session IDs
        """
        return list(self.active_connections.keys())


# Global connection manager instance
manager = ConnectionManager()


async def websocket_endpoint(websocket: WebSocket, session_id: str):
    """WebSocket endpoint handler.
    
    Args:
        websocket: The WebSocket connection
        session_id: The session ID from the URL
    """
    connected = await manager.connect(websocket, session_id)
    
    if not connected:
        return
    
    try:
        while True:
            try:
                # Wait for message with timeout for heartbeat
                data = await asyncio.wait_for(
                    websocket.receive_json(),
                    timeout=manager.heartbeat_interval * 2
                )
                await manager.handle_client_message(websocket, data)
            
            except asyncio.TimeoutError:
                # Send heartbeat ping
                try:
                    await manager.send_personal_message(websocket, {"type": "ping"})
                except Exception:
                    break
            
            except WebSocketDisconnect:
                break
            
            except json.JSONDecodeError:
                await manager.send_personal_message(websocket, {
                    "type": "error",
                    "error_message": "Invalid JSON format"
                })
    
    except Exception as e:
        logger.error(f"WebSocket error: {e}")
        MetricsMiddleware.track_error("websocket_error", "websocket")
    
    finally:
        await manager.disconnect(websocket)
```

---

### `backend/app.py`

```python
"""FastAPI application for SDLC Copilot with WebSocket and Prometheus metrics."""

from fastapi import FastAPI, HTTPException, Depends, Request, WebSocket
from fastapi.middleware.cors import CORSMiddleware
from fastapi.responses import JSONResponse
from langchain_core.messages import HumanMessage
from pydantic import BaseModel
from uuid import uuid4
from contextlib import asynccontextmanager
import asyncio
import json
import time
import os
from typing import Optional, Dict, Any
from datetime import datetime

from dotenv import load_dotenv
load_dotenv()

# Import local modules
from src.sdlccopilot.requests import ProjectRequirementsRequest, OwnerFeedbackRequest
from src.sdlccopilot.responses import (
    UserStoriesResponse, DesignDocumentsResponse, CodeResponse,
    SecurityReviewResponse, TestCasesResponse, QATestingResponse, DeploymentResponse
)
from src.sdlccopilot.graph.sdlc_graph import SDLCGraphBuilder
from src.sdlccopilot.logger import logging
from metrics import setup_metrics, MetricsMiddleware, ACTIVE_SESSIONS
from websocket_manager import manager as ws_manager, websocket_endpoint

# Redis imports
from redis.asyncio import Redis
import httpx

# Environment Variables
os.environ['PROJECT_ENVIRONMENT'] = os.getenv("PROJECT_ENVIRONMENT", "development")
os.environ['GROQ_API_KEY'] = os.getenv("GROQ_API_KEY", "")
os.environ['LANGSMITH_API_KEY'] = os.getenv("LANGSMITH_API_KEY", "")
os.environ['LANGSMITH_PROJECT'] = os.getenv("LANGSMITH_PROJECT", "sdlc-copilot")
os.environ['LANGSMITH_TRACING'] = os.getenv("LANGSMITH_TRACING", "true")
os.environ['GOOGLE_API_KEY'] = os.getenv("GOOGLE_API_KEY", "")
os.environ['ANTHROPIC_API_KEY'] = os.getenv("ANTHROPIC_API_KEY", "")

REDIS_HOST = os.getenv("REDIS_HOST", "localhost")
REDIS_PORT = int(os.getenv("REDIS_PORT", "6379"))
REDIS_PASSWORD = os.getenv("REDIS_PASSWORD", "")
REDIS_DB = int(os.getenv("REDIS_DB", "0"))
SESSION_TTL = int(os.getenv("SESSION_TTL", "86400"))  # 24 hours default


class ApplicationState:
    """Application state management for lifecycle resources."""
    
    def __init__(self):
        self.redis: Optional[Redis] = None
        self.http_client: Optional[httpx.AsyncClient] = None
        self.sdlc_workflow = None
        self.startup_time: Optional[datetime] = None

    async def initialize(self):
        """Initialize application resources."""
        self.startup_time = datetime.utcnow()
        
        # Initialize Redis
        redis_kwargs = {
            "host": REDIS_HOST,
            "port": REDIS_PORT,
            "db": REDIS_DB,
            "decode_responses": True,
        }
        if REDIS_PASSWORD:
            redis_kwargs["password"] = REDIS_PASSWORD
        
        self.redis = Redis(**redis_kwargs)
        
        # Test Redis connection
        try:
            await self.redis.ping()
            logging.info("Redis connection established")
        except Exception as e:
            logging.error(f"Redis connection failed: {e}")
            raise
        
        # Initialize HTTP client
        self.http_client = httpx.AsyncClient(timeout=60.0)
        
        # Initialize SDLC workflow
        sdlc_graph_builder = SDLCGraphBuilder()
        self.sdlc_workflow = sdlc_graph_builder.build()
        
        # Initialize WebSocket manager with Redis
        ws_manager.redis = self.redis
        await ws_manager.start()
        
        logging.info("Application state initialized successfully")

    async def shutdown(self):
        """Cleanup application resources."""
        await ws_manager.stop()
        
        if self.http_client:
            await self.http_client.aclose()
        
        if self.redis:
            await self.redis.close()
        
        logging.info("Application state shutdown complete")


@asynccontextmanager
async def lifespan(app: FastAPI):
    """Application lifespan manager."""
    app.state.app_state = ApplicationState()
    await app.state.app_state.initialize()
    yield
    await app.state.app_state.shutdown()


# Create FastAPI app
app = FastAPI(
    title="SDLC Copilot API",
    description="AI-powered SDLC automation with real-time updates and monitoring",
    version="1.0.0",
    docs_url="/docs",
    redoc_url="/redoc",
    lifespan=lifespan
)

# Setup Prometheus metrics
setup_metrics(app)

# CORS Middleware
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)


# Dependency Injection
async def get_redis() -> Redis:
    return app.state.app_state.redis


async def get_sdlc_workflow():
    return app.state.app_state.sdlc_workflow


# Helper Functions
def serialize_message(msg) -> Dict[str, Any]:
    """Serialize LangChain message to dictionary."""
    return {
        "content": msg.content,
        "type": msg.type,
        "id": msg.id
    }


async def update_session_metrics(redis: Redis):
    """Update session-related metrics."""
    try:
        keys = await redis.keys("session:*")
        ACTIVE_SESSIONS.set(len(keys))
    except Exception as e:
        logging.error(f"Failed to update session metrics: {e}")


# Response Models
class ServerStatusResponse(BaseModel):
    status: str
    message: str
    version: str
    uptime_seconds: float
    websocket_connections: int
    active_sessions: int


# Custom Exception
class SDLCException(HTTPException):
    def __init__(self, status_code: int, detail: str, stage: str = None):
        super().__init__(status_code=status_code, detail=detail)
        MetricsMiddleware.track_error(f"sdlc_error_{status_code}", stage or "unknown")
        logging.error(f"SDLC Error [{stage}]: {detail}")


# Session Validator
async def session_validator(session_id: str, redis: Redis, current_node: str) -> Dict[str, Any]:
    """Validate session state for the current workflow node."""
    session = await redis.get(f"session:{session_id}")
    if session is None:
        raise HTTPException(status_code=404, detail="Session not found")

    session_data = json.loads(session)
    
    # Validation rules for each node
    validation_rules = {
        "user_story_review": {
            "field": "user_story_status",
            "required_status": "pending_approval",
            "completed_status": "completed"
        },
        "functional_generate": {
            "field": "user_story_status",
            "required_status": "completed"
        },
        "functional_review": {
            "field": "functional_status",
            "required_status": "pending_approval",
            "completed_status": "completed"
        },
        "technical_generate": {
            "field": "functional_status",
            "required_status": "completed"
        },
        "technical_review": {
            "field": "technical_status",
            "required_status": "pending_approval",
            "completed_status": "completed"
        },
        "frontend_generate": {
            "field": "technical_status",
            "required_status": "completed"
        },
        "frontend_review": {
            "field": "frontend_status",
            "required_status": "pending_approval",
            "completed_status": "completed"
        },
        "backend_generate": {
            "field": "frontend_status",
            "required_status": "completed"
        },
        "backend_review": {
            "field": "backend_status",
            "required_status": "pending_approval",
            "completed_status": "completed"
        },
        "security_review": {
            "field": "backend_status",
            "required_status": "completed"
        },
        "test_cases_generate": {
            "field": "security_reviews_status",
            "required_status": "completed"
        },
        "test_cases_review": {
            "field": "test_cases_status",
            "required_status": "pending_approval",
            "completed_status": "completed"
        },
        "qa_testing": {
            "field": "test_cases_status",
            "required_status": "completed"
        },
        "deployment": {
            "field": "qa_testing_status",
            "required_status": ["passed", "completed"]
        }
    }
    
    if current_node in validation_rules:
        rule = validation_rules[current_node]
        field = rule["field"]
        current_status = session_data.get(field)
        required = rule["required_status"]
        
        # Check if already completed
        if "completed_status" in rule and current_status == rule["completed_status"]:
            raise HTTPException(
                status_code=400, 
                detail=f"{field.replace('_', ' ').title()} is already completed"
            )
        
        # Check if status matches required
        if isinstance(required, list):
            if current_status not in required:
                raise HTTPException(
                    status_code=400,
                    detail=f"Invalid state: {field} must be one of {required}"
                )
        elif current_status != required:
            raise HTTPException(
                status_code=400,
                detail=f"Invalid state: {field} must be {required}, got {current_status}"
            )
    
    return session_data


# ==================== HEALTH & STATUS ENDPOINTS ====================

@app.get("/health")
async def health_check():
    """Health check endpoint for container orchestration."""
    return {
        "status": "healthy",
        "timestamp": datetime.utcnow().isoformat(),
        "version": "1.0.0"
    }


@app.get("/status", response_model=ServerStatusResponse)
async def get_server_status(redis: Redis = Depends(get_redis)):
    """Get detailed server status."""
    uptime = (datetime.utcnow() - app.state.app_state.startup_time).total_seconds()
    
    # Get active session count
    keys = await redis.keys("session:*")
    
    return ServerStatusResponse(
        status="OK",
        message="Server is up and running",
        version="1.0.0",
        uptime_seconds=uptime,
        websocket_connections=ws_manager.get_connection_count(),
        active_sessions=len(keys)
    )


@app.get("/ready")
async def readiness_check(redis: Redis = Depends(get_redis)):
    """Readiness check for Kubernetes."""
    try:
        await redis.ping()
        return {"status": "ready", "redis": "connected"}
    except Exception as e:
        raise HTTPException(status_code=503, detail=f"Not ready: {str(e)}")


# ==================== WEBSOCKET ENDPOINT ====================

@app.websocket("/ws/{session_id}")
async def websocket_route(websocket: WebSocket, session_id: str):
    """WebSocket endpoint for real-time updates."""
    await websocket_endpoint(websocket, session_id)


# ==================== USER STORIES ENDPOINTS ====================

@app.post("/stories/generate", response_model=UserStoriesResponse)
async def generate_user_stories(
    request: ProjectRequirementsRequest,
    redis: Redis = Depends(get_redis),
    sdlc_workflow = Depends(get_sdlc_workflow)
):
    """Generate user stories from project requirements."""
    start_time = time.time()
    session_id = str(uuid4())
    logging.info(f"Generating user stories for project: {request.title}")
    
    try:
        project_requirements = {
            "title": request.title,
            "description": request.description,
            "requirements": request.requirements
        }

        initial_state = {
            "project_requirements": project_requirements,
            "user_stories": [],
            "user_story_messages": HumanMessage(content=f"{project_requirements}"),
            "status": "in_progress",
            "owner_feedback": "",
            "review_count": 0
        }

        # Broadcast workflow start
        await ws_manager.broadcast_state_update(
            session_id, "user_stories", "generating",
            {"project_title": request.title}
        )

        state = None
        thread = {"configurable": {"thread_id": session_id}}
        
        for event in sdlc_workflow.stream(initial_state, thread, stream_mode="values"):
            state = event

        user_story_status = "completed" if state["user_story_status"] == 'approved' else state["user_story_status"]
        user_stories = state["user_stories"]
        user_story_messages = [serialize_message(msg) for msg in state["user_story_messages"]]

        session_data = {
            "project_requirements": project_requirements,
            "user_stories": user_stories,
            "user_story_status": user_story_status,
            "user_story_messages": user_story_messages,
            "created_at": datetime.utcnow().isoformat(),
            "updated_at": datetime.utcnow().isoformat()
        }
        
        await redis.set(f"session:{session_id}", json.dumps(session_data), ex=SESSION_TTL)
        
        # Track metrics
        duration = time.time() - start_time
        MetricsMiddleware.track_workflow_execution("user_stories", "generated", duration)
        await update_session_metrics(redis)
        
        # Broadcast completion
        await ws_manager.broadcast_state_update(
            session_id, "user_stories", user_story_status,
            {"story_count": len(user_stories)}
        )
        
        if user_story_status == "pending_approval":
            await ws_manager.broadcast_review_required(
                session_id, "user_stories", "user_stories",
                f"Generated {len(user_stories)} user stories"
            )

        logging.info(f"User stories generated for session: {session_id}")

        return UserStoriesResponse(
            session_id=session_id,
            project_requirements=project_requirements,
            status=user_story_status,
            user_stories=user_stories,
            message=user_story_messages
        )

    except Exception as e:
        logging.error(f"Error generating user stories: {str(e)}")
        await ws_manager.broadcast_error(session_id, "generation_error", str(e), "user_stories")
        raise SDLCException(status_code=500, detail=str(e), stage="user_stories")


@app.post("/stories/review/{session_id}", response_model=UserStoriesResponse)
async def review_user_stories(
    session_id: str,
    request: OwnerFeedbackRequest,
    redis: Redis = Depends(get_redis),
    sdlc_workflow = Depends(get_sdlc_workflow)
):
    """Review and provide feedback on user stories."""
    start_time = time.time()
    logging.info(f"Reviewing user stories for session: {session_id}")
    
    feedback = request.feedback
    session_data = await session_validator(session_id, redis, "user_story_review")
    
    try:
        thread = {"configurable": {"thread_id": session_id}}
        sdlc_workflow.update_state(thread, {"user_story_messages": HumanMessage(content=feedback)})

        # Broadcast review in progress
        await ws_manager.broadcast_state_update(session_id, "user_stories", "reviewing")

        state = None
        for event in sdlc_workflow.stream(None, thread, stream_mode="values"):
            state = event
            
        user_story_status = "completed" if state["user_story_status"] == 'approved' else state["user_story_status"]
        user_stories = state["user_stories"]
        user_story_messages = [serialize_message(msg) for msg in state["user_story_messages"]]
        
        # Track review result
        review_result = "approved" if feedback.lower().strip() == "approved" else "feedback"
        MetricsMiddleware.track_review("user_stories", review_result)
        
        # Update session data
        updated_session = {
            **session_data,
            "user_stories": user_stories,
            "user_story_status": user_story_status,
            "user_story_messages": user_story_messages,
            "updated_at": datetime.utcnow().isoformat()
        }
        
        # If approved, include functional documents data
        if user_story_status == "completed":
            updated_session["functional_documents"] = state.get("functional_documents", "")
            updated_session["functional_status"] = state.get("functional_status", "pending")
            updated_session["functional_messages"] = [
                serialize_message(msg) for msg in state.get("functional_messages", [])
            ]
        
        await redis.set(f"session:{session_id}", json.dumps(updated_session), ex=SESSION_TTL)
        
        # Track metrics
        duration = time.time() - start_time
        MetricsMiddleware.track_workflow_execution("user_stories", "reviewed", duration)
        
        # Broadcast update
        await ws_manager.broadcast_state_update(
            session_id, "user_stories", user_story_status,
            {"review_result": review_result}
        )
        
        if user_story_status == "completed":
            await ws_manager.broadcast_state_update(
                session_id, "functional_documents", "generating"
            )

        return UserStoriesResponse(
            session_id=session_id,
            project_requirements=session_data["project_requirements"],
            status=user_story_status,
            user_stories=user_stories,
            message=user_story_messages
        )

    except Exception as e:
        logging.error(f"Error reviewing user stories: {str(e)}")
        await ws_manager.broadcast_error(session_id, "review_error", str(e), "user_stories")
        raise SDLCException(status_code=500, detail=str(e), stage="user_stories")


# ==================== FUNCTIONAL DOCUMENTS ENDPOINTS ====================

@app.post("/documents/functional/generate/{session_id}", response_model=DesignDocumentsResponse)
async def create_functional_design_documents(
    session_id: str,
    redis: Redis = Depends(get_redis)
):
    """Get generated functional design documents."""
    logging.info(f"Getting functional documents for session: {session_id}")
    session_data = await session_validator(session_id, redis, "functional_generate")
    
    try:
        return DesignDocumentsResponse(
            session_id=session_id,
            document_type="functional",
            status=session_data.get("functional_status", "pending"),
            document=session_data.get("functional_documents", ""),
            messages=session_data.get("functional_messages", [])
        )
    except Exception as e:
        logging.error(f"Error getting functional documents: {str(e)}")
        raise SDLCException(status_code=500, detail=str(e), stage="functional_documents")


@app.post("/documents/functional/review/{session_id}", response_model=DesignDocumentsResponse)
async def review_functional_design_documents(
    session_id: str,
    request: OwnerFeedbackRequest,
    redis: Redis = Depends(get_redis),
    sdlc_workflow = Depends(get_sdlc_workflow)
):
    """Review and provide feedback on functional design documents."""
    start_time = time.time()
    logging.info(f"Reviewing functional documents for session: {session_id}")
    
    feedback = request.feedback
    session_data = await session_validator(session_id, redis, "functional_review")
    
    try:
        thread = {"configurable": {"thread_id": session_id}}
        sdlc_workflow.update_state(thread, {"functional_messages": HumanMessage(content=feedback)})
        
        await ws_manager.broadcast_state_update(session_id, "functional_documents", "reviewing")
        
        state = None
        for event in sdlc_workflow.stream(None, thread, stream_mode="values"):
            state = event
            
        functional_status = "completed" if state["functional_status"] == 'approved' else state["functional_status"]
        functional_messages = [serialize_message(msg) for msg in state["functional_messages"]]
        
        review_result = "approved" if feedback.lower().strip() == "approved" else "feedback"
        MetricsMiddleware.track_review("functional_documents", review_result)
        
        updated_session = {
            **session_data,
            "functional_documents": state["functional_documents"],
            "functional_messages": functional_messages,
            "functional_status": functional_status,
            "updated_at": datetime.utcnow().isoformat()
        }
        
        if functional_status == "completed":
            updated_session["technical_documents"] = state.get("technical_documents", "")
            updated_session["technical_status"] = state.get("technical_status", "pending")
            updated_session["technical_messages"] = [
                serialize_message(msg) for msg in state.get("technical_messages", [])
            ]
        
        await redis.set(f"session:{session_id}", json.dumps(updated_session), ex=SESSION_TTL)
        
        duration = time.time() - start_time
        MetricsMiddleware.track_workflow_execution("functional_documents", "reviewed", duration)
        
        await ws_manager.broadcast_state_update(
            session_id, "functional_documents", functional_status
        )

        return DesignDocumentsResponse(
            session_id=session_id,
            document_type="functional",
            status=functional_status,
            document=state["functional_documents"],
            messages=functional_messages
        )

    except Exception as e:
        logging.error(f"Error reviewing functional documents: {str(e)}")
        await ws_manager.broadcast_error(session_id, "review_error", str(e), "functional_documents")
        raise SDLCException(status_code=500, detail=str(e), stage="functional_documents")


# ==================== TECHNICAL DOCUMENTS ENDPOINTS ====================

@app.post("/documents/technical/generate/{session_id}", response_model=DesignDocumentsResponse)
async def create_technical_design_documents(
    session_id: str,
    redis: Redis = Depends(get_redis)
):
    """Get generated technical design documents."""
    logging.info(f"Getting technical documents for session: {session_id}")
    session_data = await session_validator(session_id, redis, "technical_generate")
    
    try:
        return DesignDocumentsResponse(
            session_id=session_id,
            document_type="technical",
            status=session_data.get("technical_status", "pending"),
            document=session_data.get("technical_documents", ""),
            messages=session_data.get("technical_messages", [])
        )
    except Exception as e:
        logging.error(f"Error getting technical documents: {str(e)}")
        raise SDLCException(status_code=500, detail=str(e), stage="technical_documents")


@app.post("/documents/technical/review/{session_id}", response_model=DesignDocumentsResponse)
async def review_technical_design_documents(
    session_id: str,
    request: OwnerFeedbackRequest,
    redis: Redis = Depends(get_redis),
    sdlc_workflow = Depends(get_sdlc_workflow)
):
    """Review and provide feedback on technical design documents."""
    start_time = time.time()
    logging.info(f"Reviewing technical documents for session: {session_id}")
    
    feedback = request.feedback
    session_data = await session_validator(session_id, redis, "technical_review")
    
    try:
        thread = {"configurable": {"thread_id": session_id}}
        sdlc_workflow.update_state(thread, {"technical_messages": HumanMessage(content=feedback)})
        
        await ws_manager.broadcast_state_update(session_id, "technical_documents", "reviewing")
        
        state = None
        for event in sdlc_workflow.stream(None, thread, stream_mode="values"):
            state = event
            
        technical_status = "completed" if state["technical_status"] == 'approved' else state["technical_status"]
        technical_messages = [serialize_message(msg) for msg in state["technical_messages"]]
        
        review_result = "approved" if feedback.lower().strip() == "approved" else "feedback"
        MetricsMiddleware.track_review("technical_documents", review_result)
        
        updated_session = {
            **session_data,
            "technical_documents": state["technical_documents"],
            "technical_messages": technical_messages,
            "technical_status": technical_status,
            "updated_at": datetime.utcnow().isoformat()
        }
        
        if technical_status == "completed":
            updated_session["frontend_code"] = state.get("frontend_code", "")
            updated_session["frontend_status"] = state.get("frontend_status", "pending")
            updated_session["frontend_messages"] = [
                serialize_message(msg) for msg in state.get("frontend_messages", [])
            ]
        
        await redis.set(f"session:{session_id}", json.dumps(updated_session), ex=SESSION_TTL)
        
        duration = time.time() - start_time
        MetricsMiddleware.track_workflow_execution("technical_documents", "reviewed", duration)
        
        await ws_manager.broadcast_state_update(
            session_id, "technical_documents", technical_status
        )

        return DesignDocumentsResponse(
            session_id=session_id,
            document_type="technical",
            status=technical_status,
            document=state["technical_documents"],
            messages=technical_messages
        )

    except Exception as e:
        logging.error(f"Error reviewing technical documents: {str(e)}")
        await ws_manager.broadcast_error(session_id, "review_error", str(e), "technical_documents")
        raise SDLCException(status_code=500, detail=str(e), stage="technical_documents")


# ==================== FRONTEND CODE ENDPOINTS ====================

@app.post("/code/frontend/generate/{session_id}", response_model=CodeResponse)
async def generate_frontend_code(
    session_id: str,
    redis: Redis = Depends(get_redis)
):
    """Get generated frontend code."""
    logging.info(f"Getting frontend code for session: {session_id}")
    session_data = await session_validator(session_id, redis, "frontend_generate")
    
    try:
        return CodeResponse(
            session_id=session_id,
            code_type="frontend",
            status=session_data.get("frontend_status", "pending"),
            code=session_data.get("frontend_code", ""),
            messages=session_data.get("frontend_messages", [])
        )
    except Exception as e:
        logging.error(f"Error getting frontend code: {str(e)}")
        raise SDLCException(status_code=500, detail=str(e), stage="frontend_code")


@app.post("/code/frontend/review/{session_id}", response_model=CodeResponse)
async def review_frontend_code(
    session_id: str,
    request: OwnerFeedbackRequest,
    redis: Redis = Depends(get_redis),
    sdlc_workflow = Depends(get_sdlc_workflow)
):
    """Review and provide feedback on frontend code."""
    start_time = time.time()
    logging.info(f"Reviewing frontend code for session: {session_id}")
    
    feedback = request.feedback
    session_data = await session_validator(session_id, redis, "frontend_review")
    
    try:
        thread = {"configurable": {"thread_id": session_id}}
        sdlc_workflow.update_state(thread, {"frontend_messages": HumanMessage(content=feedback)})
        
        await ws_manager.broadcast_state_update(session_id, "frontend_code", "reviewing")
        
        state = None
        for event in sdlc_workflow.stream(None, thread, stream_mode="values"):
            state = event
            
        frontend_status = "completed" if state["frontend_status"] == 'approved' else state["frontend_status"]
        frontend_messages = [serialize_message(msg) for msg in state["frontend_messages"]]
        
        review_result = "approved" if feedback.lower().strip() == "approved" else "feedback"
        MetricsMiddleware.track_review("frontend_code", review_result)
        
        updated_session = {
            **session_data,
            "frontend_code": state["frontend_code"],
            "frontend_messages": frontend_messages,
            "frontend_status": frontend_status,
            "updated_at": datetime.utcnow().isoformat()
        }
        
        if frontend_status == "completed":
            updated_session["backend_code"] = state.get("backend_code", "")
            updated_session["backend_status"] = state.get("backend_status", "pending")
            updated_session["backend_messages"] = [
                serialize_message(msg) for msg in state.get("backend_messages", [])
            ]
        
        await redis.set(f"session:{session_id}", json.dumps(updated_session), ex=SESSION_TTL)
        
        duration = time.time() - start_time
        MetricsMiddleware.track_workflow_execution("frontend_code", "reviewed", duration)
        
        await ws_manager.broadcast_state_update(session_id, "frontend_code", frontend_status)

        return CodeResponse(
            session_id=session_id,
            code_type="frontend",
            status=frontend_status,
            code=state["frontend_code"],
            messages=frontend_messages
        )

    except Exception as e:
        logging.error(f"Error reviewing frontend code: {str(e)}")
        await ws_manager.broadcast_error(session_id, "review_error", str(e), "frontend_code")
        raise SDLCException(status_code=500, detail=str(e), stage="frontend_code")


# ==================== BACKEND CODE ENDPOINTS ====================

@app.post("/code/backend/generate/{session_id}", response_model=CodeResponse)
async def generate_backend_code(
    session_id: str,
    redis: Redis = Depends(get_redis)
):
    """Get generated backend code."""
    logging.info(f"Getting backend code for session: {session_id}")
    session_data = await session_validator(session_id, redis, "backend_generate")
    
    try:
        return CodeResponse(
            session_id=session_id,
            code_type="backend",
            status=session_data.get("backend_status", "pending"),
            code=session_data.get("backend_code", ""),
            messages=session_data.get("backend_messages", [])
        )
    except Exception as e:
        logging.error(f"Error getting backend code: {str(e)}")
        raise SDLCException(status_code=500, detail=str(e), stage="backend_code")


@app.post("/code/backend/review/{session_id}", response_model=CodeResponse)
async def review_backend_code(
    session_id: str,
    request: OwnerFeedbackRequest,
    redis: Redis = Depends(get_redis),
    sdlc_workflow = Depends(get_sdlc_workflow)
):
    """Review and provide feedback on backend code."""
    start_time = time.time()
    logging.info(f"Reviewing backend code for session: {session_id}")
    
    feedback = request.feedback
    session_data = await session_validator(session_id, redis, "backend_review")
    
    try:
        thread = {"configurable": {"thread_id": session_id}}
        sdlc_workflow.update_state(thread, {"backend_messages": HumanMessage(content=feedback)})
        
        await ws_manager.broadcast_state_update(session_id, "backend_code", "reviewing")
        
        state = None
        for event in sdlc_workflow.stream(None, thread, stream_mode="values"):
            state = event
            
        backend_status = "completed" if state["backend_status"] == 'approved' else state["backend_status"]
        backend_messages = [serialize_message(msg) for msg in state["backend_messages"]]
        
        review_result = "approved" if feedback.lower().strip() == "approved" else "feedback"
        MetricsMiddleware.track_review("backend_code", review_result)
        
        updated_session = {
            **session_data,
            "backend_code": state["backend_code"],
            "backend_messages": backend_messages,
            "backend_status": backend_status,
            "updated_at": datetime.utcnow().isoformat()
        }
        
        if backend_status == "completed":
            updated_session["security_reviews"] = state.get("security_reviews", [])
            updated_session["security_reviews_status"] = state.get("security_reviews_status", "pending")
            updated_session["security_reviews_messages"] = [
                serialize_message(msg) for msg in state.get("security_reviews_messages", [])
            ]
        
        await redis.set(f"session:{session_id}", json.dumps(updated_session), ex=SESSION_TTL)
        
        duration = time.time() - start_time
        MetricsMiddleware.track_workflow_execution("backend_code", "reviewed", duration)
        
        await ws_manager.broadcast_state_update(session_id, "backend_code", backend_status)

        return CodeResponse(
            session_id=session_id,
            code_type="backend",
            status=backend_status,
            code=state["backend_code"],
            messages=backend_messages
        )

    except Exception as e:
        logging.error(f"Error reviewing backend code: {str(e)}")
        await ws_manager.broadcast_error(session_id, "review_error", str(e), "backend_code")
        raise SDLCException(status_code=500, detail=str(e), stage="backend_code")


# ==================== SECURITY REVIEW ENDPOINTS ====================

@app.get("/security/review/get/{session_id}", response_model=SecurityReviewResponse)
async def get_security_review(
    session_id: str,
    redis: Redis = Depends(get_redis)
):
    """Get security review results."""
    logging.info(f"Getting security review for session: {session_id}")
    session_data = await session_validator(session_id, redis, "security_review")
    
    try:
        return SecurityReviewResponse(
            session_id=session_id,
            status=session_data.get("security_reviews_status", "pending"),
            reviews=session_data.get("security_reviews", []),
            messages=session_data.get("security_reviews_messages", [])
        )
    except Exception as e:
        logging.error(f"Error getting security review: {str(e)}")
        raise SDLCException(status_code=500, detail=str(e), stage="security_review")


@app.post("/security/review/review/{session_id}", response_model=SecurityReviewResponse)
async def review_security_review(
    session_id: str,
    request: OwnerFeedbackRequest,
    redis: Redis = Depends(get_redis),
    sdlc_workflow = Depends(get_sdlc_workflow)
):
    """Review and provide feedback on security review."""
    start_time = time.time()
    logging.info(f"Reviewing security review for session: {session_id}")
    
    feedback = request.feedback
    session_data = await session_validator(session_id, redis, "security_review")
    
    try:
        thread = {"configurable": {"thread_id": session_id}}
        sdlc_workflow.update_state(thread, {"security_reviews_messages": HumanMessage(content=feedback)})
        
        await ws_manager.broadcast_state_update(session_id, "security_review", "reviewing")
        
        state = None
        for event in sdlc_workflow.stream(None, thread, stream_mode="values"):
            state = event
            
        security_status = "completed" if state["security_reviews_status"] == 'approved' else state["security_reviews_status"]
        security_messages = [serialize_message(msg) for msg in state["security_reviews_messages"]]
        
        review_result = "approved" if feedback.lower().strip() == "approved" else "feedback"
        MetricsMiddleware.track_review("security_review", review_result)
        
        updated_session = {
            **session_data,
            "security_reviews": state["security_reviews"],
            "security_reviews_messages": security_messages,
            "security_reviews_status": security_status,
            "updated_at": datetime.utcnow().isoformat()
        }
        
        if security_status == "completed":
            updated_session["test_cases"] = state.get("test_cases", [])
            updated_session["test_cases_status"] = state.get("test_cases_status", "pending")
            updated_session["test_cases_messages"] = [
                serialize_message(msg) for msg in state.get("test_cases_messages", [])
            ]
        
        await redis.set(f"session:{session_id}", json.dumps(updated_session), ex=SESSION_TTL)
        
        duration = time.time() - start_time
        MetricsMiddleware.track_workflow_execution("security_review", "reviewed", duration)
        
        await ws_manager.broadcast_state_update(session_id, "security_review", security_status)

        return SecurityReviewResponse(
            session_id=session_id,
            status=security_status,
            reviews=state["security_reviews"],
            messages=security_messages
        )

    except Exception as e:
        logging.error(f"Error reviewing security review: {str(e)}")
        await ws_manager.broadcast_error(session_id, "review_error", str(e), "security_review")
        raise SDLCException(status_code=500, detail=str(e), stage="security_review")


# ==================== TEST CASES ENDPOINTS ====================

@app.get("/test/cases/get/{session_id}", response_model=TestCasesResponse)
async def get_test_cases(
    session_id: str,
    redis: Redis = Depends(get_redis)
):
    """Get generated test cases."""
    logging.info(f"Getting test cases for session: {session_id}")
    session_data = await session_validator(session_id, redis, "test_cases_generate")
    
    try:
        return TestCasesResponse(
            session_id=session_id,
            status=session_data.get("test_cases_status", "pending"),
            test_cases=session_data.get("test_cases", []),
            messages=session_data.get("test_cases_messages", [])
        )
    except Exception as e:
        logging.error(f"Error getting test cases: {str(e)}")
        raise SDLCException(status_code=500, detail=str(e), stage="test_cases")


@app.post("/test/cases/review/{session_id}", response_model=TestCasesResponse)
async def review_test_cases(
    session_id: str,
    request: OwnerFeedbackRequest,
    redis: Redis = Depends(get_redis),
    sdlc_workflow = Depends(get_sdlc_workflow)
):
    """Review and provide feedback on test cases."""
    start_time = time.time()
    logging.info(f"Reviewing test cases for session: {session_id}")
    
    feedback = request.feedback
    session_data = await session_validator(session_id, redis, "test_cases_review")
    
    try:
        thread = {"configurable": {"thread_id": session_id}}
        sdlc_workflow.update_state(thread, {"test_cases_messages": HumanMessage(content=feedback)})
        
        await ws_manager.broadcast_state_update(session_id, "test_cases", "reviewing")
        
        state = None
        for event in sdlc_workflow.stream(None, thread, stream_mode="values"):
            state = event
            
        test_cases_status = "completed" if state["test_cases_status"] == 'approved' else state["test_cases_status"]
        test_cases_messages = [serialize_message(msg) for msg in state["test_cases_messages"]]
        
        review_result = "approved" if feedback.lower().strip() == "approved" else "feedback"
        MetricsMiddleware.track_review("test_cases", review_result)
        
        updated_session = {
            **session_data,
            "test_cases": state["test_cases"],
            "test_cases_messages": test_cases_messages,
            "test_cases_status": test_cases_status,
            "updated_at": datetime.utcnow().isoformat()
        }
        
        if test_cases_status == "completed":
            updated_session["qa_testing"] = state.get("qa_testing", {})
            updated_session["qa_testing_status"] = state.get("qa_testing_status", "pending")
            updated_session["qa_testing_messages"] = [
                serialize_message(msg) for msg in state.get("qa_testing_messages", [])
            ]
            updated_session["deployment_steps"] = state.get("deployment_steps", "")
            updated_session["deployment_status"] = state.get("deployment_status", "pending")
            updated_session["deployment_messages"] = [
                serialize_message(msg) for msg in state.get("deployment_messages", [])
            ]
        
        await redis.set(f"session:{session_id}", json.dumps(updated_session), ex=SESSION_TTL)
        
        duration = time.time() - start_time
        MetricsMiddleware.track_workflow_execution("test_cases", "reviewed", duration)
        
        await ws_manager.broadcast_state_update(session_id, "test_cases", test_cases_status)

        return TestCasesResponse(
            session_id=session_id,
            status=test_cases_status,
            test_cases=state["test_cases"],
            messages=test_cases_messages
        )

    except Exception as e:
        logging.error(f"Error reviewing test cases: {str(e)}")
        await ws_manager.broadcast_error(session_id, "review_error", str(e), "test_cases")
        raise SDLCException(status_code=500, detail=str(e), stage="test_cases")


# ==================== QA TESTING ENDPOINTS ====================

@app.get("/qa/testing/get/{session_id}", response_model=QATestingResponse)
async def get_qa_testing(
    session_id: str,
    redis: Redis = Depends(get_redis)
):
    """Get QA testing results."""
    logging.info(f"Getting QA testing for session: {session_id}")
    session_data = await session_validator(session_id, redis, "qa_testing")
    
    try:
        return QATestingResponse(
            session_id=session_id,
            status=session_data.get("qa_testing_status", "pending"),
            qa_testing=session_data.get("qa_testing", {}),
            messages=session_data.get("qa_testing_messages", [])
        )
    except Exception as e:
        logging.error(f"Error getting QA testing: {str(e)}")
        raise SDLCException(status_code=500, detail=str(e), stage="qa_testing")


# ==================== DEPLOYMENT ENDPOINTS ====================

@app.get("/deployment/get/{session_id}", response_model=DeploymentResponse)
async def get_deployment(
    session_id: str,
    redis: Redis = Depends(get_redis)
):
    """Get deployment steps."""
    logging.info(f"Getting deployment for session: {session_id}")
    session_data = await session_validator(session_id, redis, "deployment")
    
    try:
        return DeploymentResponse(
            session_id=session_id,
            status=session_data.get("deployment_status", "pending"),
            deployment_steps=session_data.get("deployment_steps", ""),
            messages=session_data.get("deployment_messages", [])
        )
    except Exception as e:
        logging.error(f"Error getting deployment: {str(e)}")
        raise SDLCException(status_code=500, detail=str(e), stage="deployment")


# ==================== SESSION MANAGEMENT ENDPOINTS ====================

@app.get("/session/{session_id}")
async def get_session(
    session_id: str,
    redis: Redis = Depends(get_redis)
):
    """Get full session data."""
    session = await redis.get(f"session:{session_id}")
    if session is None:
        raise HTTPException(status_code=404, detail="Session not found")
    
    return json.loads(session)


@app.delete("/session/{session_id}")
async def delete_session(
    session_id: str,
    redis: Redis = Depends(get_redis)
):
    """Delete a session."""
    result = await redis.delete(f"session:{session_id}")
    if result == 0:
        raise HTTPException(status_code=404, detail="Session not found")
    
    await update_session_metrics(redis)
    return {"message": "Session deleted successfully"}


@app.get("/sessions")
async def list_sessions(
    redis: Redis = Depends(get_redis)
):
    """List all active sessions."""
    keys = await redis.keys("session:*")
    sessions = []
    
    for key in keys:
        session_id = key.replace("session:", "")
        session_data = await redis.get(key)
        if session_data:
            data = json.loads(session_data)
            sessions.append({
                "session_id": session_id,
                "project_title": data.get("project_requirements", {}).get("title", "Unknown"),
                "created_at": data.get("created_at"),
                "updated_at": data.get("updated_at"),
                "current_stage": _get_current_stage(data)
            })
    
    return {"sessions": sessions, "total": len(sessions)}


def _get_current_stage(session_data: Dict[str, Any]) -> str:
    """Determine the current workflow stage from session data."""
    stages = [
        ("deployment_status", "deployment"),
        ("qa_testing_status", "qa_testing"),
        ("test_cases_status", "test_cases"),
        ("security_reviews_status", "security_review"),
        ("backend_status", "backend_code"),
        ("frontend_status", "frontend_code"),
        ("technical_status", "technical_documents"),
        ("functional_status", "functional_documents"),
        ("user_story_status", "user_stories"),
    ]
    
    for status_field, stage_name in stages:
        status = session_data.get(status_field)
        if status and status not in ["pending", None]:
            return stage_name
    
    return "not_started"
```

---

### `backend/src/sdlccopilot/__init__.py`

```python
"""SDLC Copilot - AI-powered Software Development Life Cycle automation."""

__version__ = "1.0.0"
__author__ = "SDLC Copilot Team"
```

---

### `backend/src/sdlccopilot/logger.py`

```python
"""Logging configuration for SDLC Copilot."""

import logging
import os
import sys
from datetime import datetime

# Configure logging
log_level = logging.DEBUG if os.getenv("PROJECT_ENVIRONMENT") == "development" else logging.INFO

# Create formatter
formatter = logging.Formatter(
    "%(asctime)s - %(name)s - %(levelname)s - [%(filename)s:%(lineno)d] - %(message)s"
)

# Create console handler
console_handler = logging.StreamHandler(sys.stdout)
console_handler.setFormatter(formatter)

# Configure root logger
logging.basicConfig(
    level=log_level,
    handlers=[console_handler]
)

# Set third-party loggers to WARNING to reduce noise
logging.getLogger("httpx").setLevel(logging.WARNING)
logging.getLogger("httpcore").setLevel(logging.WARNING)
logging.getLogger("urllib3").setLevel(logging.WARNING)
logging.getLogger("websockets").setLevel(logging.WARNING)

# Create application logger
logger = logging.getLogger("sdlc_copilot")
```

---

### `backend/src/sdlccopilot/requests.py`

```python
"""Pydantic request models for SDLC Copilot API."""

from pydantic import BaseModel, Field, field_validator
from typing import List


class ProjectRequirementsRequest(BaseModel):
    """Request model for project requirements."""
    title: str = Field(..., description="Project title", min_length=1, max_length=200)
    description: str = Field(..., description="Project description", min_length=10, max_length=5000)
    requirements: List[str] = Field(..., description="List of project requirements", min_length=1)
    
    @field_validator('requirements')
    @classmethod
    def validate_requirements(cls, v):
        if not v:
            raise ValueError('At least one requirement is required')
        if len(v) > 50:
            raise ValueError('Maximum 50 requirements allowed')
        return [req.strip() for req in v if req.strip()]
    
    model_config = {
        "json_schema_extra": {
            "examples": [
                {
                    "title": "E-Commerce Platform",
                    "description": "A modern e-commerce platform with user authentication, product catalog, and payment processing.",
                    "requirements": [
                        "User registration and authentication",
                        "Product catalog with search and filtering",
                        "Shopping cart functionality",
                        "Secure payment processing with Stripe",
                        "Order management and tracking"
                    ]
                }
            ]
        }
    }


class OwnerFeedbackRequest(BaseModel):
    """Request model for owner feedback on SDLC artifacts."""
    feedback: str = Field(
        ..., 
        description="Feedback text or 'Approved' to approve the current artifact",
        min_length=1,
        max_length=10000
    )
    
    model_config = {
        "json_schema_extra": {
            "examples": [
                {"feedback": "Approved"},
                {"feedback": "Please add more detail to the user authentication story, including OAuth support."}
            ]
        }
    }
```

---

### `backend/src/sdlccopilot/responses.py`

```python
"""Pydantic response models for SDLC Copilot API."""

from pydantic import BaseModel, Field
from typing import List, Dict, Any, Optional


class MessageResponse(BaseModel):
    """Response model for workflow messages."""
    content: str
    type: str
    id: Optional[str] = None


class UserStoriesResponse(BaseModel):
    """Response model for user stories generation."""
    session_id: str = Field(..., description="Unique session identifier")
    project_requirements: Dict[str, Any] = Field(..., description="Original project requirements")
    status: str = Field(..., description="Current status of user stories")
    user_stories: List[Dict[str, Any]] = Field(default=[], description="Generated user stories")
    message: List[Dict[str, Any]] = Field(default=[], description="Workflow messages")


class DesignDocumentsResponse(BaseModel):
    """Response model for design documents (functional/technical)."""
    session_id: str = Field(..., description="Unique session identifier")
    document_type: str = Field(..., description="Type of document (functional/technical)")
    status: str = Field(..., description="Current status of the document")
    document: str = Field(default="", description="Generated document content")
    messages: List[Dict[str, Any]] = Field(default=[], description="Workflow messages")


class CodeResponse(BaseModel):
    """Response model for code generation (frontend/backend)."""
    session_id: str = Field(..., description="Unique session identifier")
    code_type: str = Field(..., description="Type of code (frontend/backend)")
    status: str = Field(..., description="Current status of the code")
    code: str = Field(default="", description="Generated code content")
    messages: List[Dict[str, Any]] = Field(default=[], description="Workflow messages")


class SecurityReviewResponse(BaseModel):
    """Response model for security review."""
    session_id: str = Field(..., description="Unique session identifier")
    status: str = Field(..., description="Current status of security review")
    reviews: List[Dict[str, Any]] = Field(default=[], description="Security review findings")
    messages: List[Dict[str, Any]] = Field(default=[], description="Workflow messages")


class TestCasesResponse(BaseModel):
    """Response model for test cases."""
    session_id: str = Field(..., description="Unique session identifier")
    status: str = Field(..., description="Current status of test cases")
    test_cases: List[Dict[str, Any]] = Field(default=[], description="Generated test cases")
    messages: List[Dict[str, Any]] = Field(default=[], description="Workflow messages")


class QATestingResponse(BaseModel):
    """Response model for QA testing results."""
    session_id: str = Field(..., description="Unique session identifier")
    status: str = Field(..., description="Current status of QA testing (passed/failed/pending)")
    qa_testing: Dict[str, Any] = Field(default={}, description="QA testing results")
    messages: List[Dict[str, Any]] = Field(default=[], description="Workflow messages")


class DeploymentResponse(BaseModel):
    """Response model for deployment steps."""
    session_id: str = Field(..., description="Unique session identifier")
    status: str = Field(..., description="Current status of deployment")
    deployment_steps: str = Field(default="", description="Generated deployment steps")
    messages: List[Dict[str, Any]] = Field(default=[], description="Workflow messages")
```

---

### `backend/src/sdlccopilot/states/__init__.py`

```python
"""State models for SDLC Copilot workflow."""

from .sdlc import SDLCState
from .story import UserStory, ProjectRequirements
from .security import SecurityReview
from .testcase import TestCase
from .qa import QATesting, TestSummary, TestResult

__all__ = [
    "SDLCState",
    "UserStory",
    "ProjectRequirements",
    "SecurityReview",
    "TestCase",
    "QATesting",
    "TestSummary",
    "TestResult"
]
```

---

### `backend/src/sdlccopilot/states/sdlc.py`

```python
"""Main SDLC state model for LangGraph workflow."""

from typing_extensions import Annotated, List, Literal
from src.sdlccopilot.states.story import UserStory, ProjectRequirements
from src.sdlccopilot.states.security import SecurityReview
from src.sdlccopilot.states.testcase import TestCase
from src.sdlccopilot.states.qa import QATesting, TestSummary
from langgraph.graph import add_messages
from pydantic import BaseModel, Field


class SDLCState(BaseModel):
    """Main state model for the SDLC workflow."""
    
    # Project Requirements
    project_requirements: ProjectRequirements
    revised_count: int = Field(default=0, description="Number of revisions for current stage")
    
    # User Stories
    user_stories: List[UserStory] = []
    user_story_messages: Annotated[list, add_messages] = []
    user_story_status: Literal["pending", "in_progress", "pending_approval", "feedback", "approved"] = "pending"
    
    # Functional Documents
    functional_documents: str = Field(default='', description='Functional requirements document')
    functional_messages: Annotated[list, add_messages] = []
    functional_status: Literal["pending", "in_progress", "pending_approval", "feedback", "approved"] = "pending"
    
    # Technical Documents
    technical_documents: str = Field(default='', description='Technical design document')
    technical_messages: Annotated[list, add_messages] = []
    technical_status: Literal["pending", "in_progress", "pending_approval", "feedback", "approved"] = "pending"
    
    # Frontend Code
    frontend_code: str = Field(default='', description="Generated frontend code")
    frontend_messages: Annotated[list, add_messages] = []
    frontend_status: Literal["pending", "in_progress", "pending_approval", "feedback", "approved"] = "pending"
    
    # Backend Code
    backend_code: str = Field(default='', description="Generated backend code")
    backend_messages: Annotated[list, add_messages] = []
    backend_status: Literal["pending", "in_progress", "pending_approval", "feedback", "approved"] = "pending"

    # Security Review
    security_reviews: List[SecurityReview] = []
    security_reviews_messages: Annotated[list, add_messages] = []
    security_reviews_status: Literal["pending", "in_progress", "pending_approval", "feedback", "approved"] = "pending"

    # Test Cases
    test_cases: List[TestCase] = []
    test_cases_messages: Annotated[list, add_messages] = []
    test_cases_status: Literal["pending", "in_progress", "pending_approval", "feedback", "approved"] = "pending"

    # QA Testing
    qa_testing: QATesting = Field(
        default=QATesting(
            test_results=[], 
            summary=TestSummary(total_tests=0, passed=0, failed=0, pass_percentage=0.0)
        ), 
        description="QA testing results"
    )
    qa_testing_messages: Annotated[list, add_messages] = []
    qa_testing_status: Literal["pending", "passed", "failed"] = "pending"

    # Deployment
    deployment_steps: str = Field(default='', description="Deployment instructions")
    deployment_messages: Annotated[list, add_messages] = []
    deployment_status: Literal["pending", "in_progress", "pending_approval", "feedback", "approved"] = "pending"
```

---

### `backend/src/sdlccopilot/states/story.py`

```python
"""User story and project requirements state models."""

from pydantic import BaseModel, Field
from typing import List, Optional


class UserStory(BaseModel):
    """Model for a single user story."""
    story_id: str = Field(..., description="Unique story identifier")
    title: str = Field(..., description="Story title")
    description: str = Field(..., description="Story description in user story format")
    acceptance_criteria: List[str] = Field(default=[], description="Acceptance criteria")
    priority: str = Field(default="medium", description="Priority level (low/medium/high)")
    story_points: Optional[int] = Field(None, description="Estimated story points")


class ProjectRequirements(BaseModel):
    """Model for project requirements."""
    title: str = Field(..., description="Project title")
    description: str = Field(..., description="Project description")
    requirements: List[str] = Field(default=[], description="List of requirements")
```

---

### `backend/src/sdlccopilot/states/security.py`

```python
"""Security review state models."""

from pydantic import BaseModel, Field
from typing import Optional


class SecurityReview(BaseModel):
    """Model for a security review finding."""
    review_id: str = Field(..., description="Unique review identifier")
    vulnerability: str = Field(..., description="Identified vulnerability type")
    severity: str = Field(..., description="Severity level (low/medium/high/critical)")
    description: str = Field(..., description="Detailed description")
    recommendation: str = Field(..., description="Recommended remediation")
    affected_code: Optional[str] = Field(None, description="Affected code snippet")
    cwe_id: Optional[str] = Field(None, description="CWE identifier")
    owasp_category: Optional[str] = Field(None, description="OWASP Top 10 category")
```

---

### `backend/src/sdlccopilot/states/testcase.py`

```python
"""Test case state models."""

from pydantic import BaseModel, Field
from typing import List, Optional


class TestCase(BaseModel):
    """Model for a test case."""
    test_id: str = Field(..., description="Unique test case identifier")
    description: str = Field(..., description="Test case description")
    steps: List[str] = Field(default=[], description="Test execution steps")
    expected_result: Optional[str] = Field(None, description="Expected result")
    status: str = Field(default="draft", description="Test case status")
    test_type: str = Field(default="functional", description="Test type")
    priority: str = Field(default="medium", description="Test priority")
```

---

### `backend/src/sdlccopilot/states/qa.py`

```python
"""QA testing state models."""

from pydantic import BaseModel, Field
from typing import List, Optional


class TestResult(BaseModel):
    """Model for individual test result."""
    test_id: str = Field(..., description="Test case identifier")
    status: str = Field(..., description="Test result (passed/failed)")
    execution_time: Optional[float] = Field(None, description="Execution time in seconds")
    error_message: Optional[str] = Field(None, description="Error message if failed")


class TestSummary(BaseModel):
    """Model for test execution summary."""
    total_tests: int = Field(default=0, description="Total number of tests")
    passed: int = Field(default=0, description="Number of passed tests")
    failed: int = Field(default=0, description="Number of failed tests")
    pass_percentage: float = Field(default=0.0, description="Pass percentage")


class QATesting(BaseModel):
    """Model for QA testing results."""
    test_results: List[TestResult] = Field(default=[], description="Individual test results")
    summary: TestSummary = Field(default_factory=TestSummary, description="Test execution summary")
    execution_date: Optional[str] = Field(None, description="Test execution date")
    environment: str = Field(default="development", description="Test environment")
```

---

### `backend/src/sdlccopilot/llms/__init__.py`

```python
"""LLM wrapper modules for SDLC Copilot."""

from .gemini import GeminiLLM
from .groq import GroqLLM
from .anthropic import AnthropicLLM

__all__ = ["GeminiLLM", "GroqLLM", "AnthropicLLM"]
```

---

### `backend/src/sdlccopilot/llms/gemini.py`

```python
"""Google Gemini LLM wrapper with metrics tracking."""

from langchain_google_genai import ChatGoogleGenerativeAI
import os
import time
from typing import Optional

import sys
sys.path.append(os.path.dirname(os.path.dirname(os.path.dirname(os.path.dirname(__file__)))))
from metrics import MetricsMiddleware


class GeminiLLM:
    """Wrapper for Google Gemini LLM with metrics."""
    
    def __init__(self, model_name: str = "gemini-2.0-flash"):
        self.model_name = model_name
        self.provider = "google"
        self.llm = ChatGoogleGenerativeAI(
            model=model_name,
            google_api_key=os.getenv("GOOGLE_API_KEY"),
            temperature=0.7,
            max_tokens=8192
        )
    
    def get(self):
        """Get the LLM instance."""
        return self.llm
    
    def invoke_with_metrics(self, prompt: str) -> str:
        """Invoke LLM with metrics tracking."""
        start_time = time.time()
        try:
            response = self.llm.invoke(prompt)
            latency = time.time() - start_time
            MetricsMiddleware.track_llm_request(
                self.provider, self.model_name, "success", latency
            )
            return response.content
        except Exception as e:
            latency = time.time() - start_time
            MetricsMiddleware.track_llm_request(
                self.provider, self.model_name, "error", latency
            )
            raise
```

---

### `backend/src/sdlccopilot/llms/groq.py`

```python
"""Groq LLM wrapper with metrics tracking."""

from langchain_groq import ChatGroq
import os
import time

import sys
sys.path.append(os.path.dirname(os.path.dirname(os.path.dirname(os.path.dirname(__file__)))))
from metrics import MetricsMiddleware


class GroqLLM:
    """Wrapper for Groq LLM with metrics."""
    
    def __init__(self, model_name: str = "qwen-2.5-32b"):
        self.model_name = model_name
        self.provider = "groq"
        self.llm = ChatGroq(
            model=model_name,
            api_key=os.getenv("GROQ_API_KEY"),
            temperature=0.7,
            max_tokens=8192
        )
    
    def get(self):
        """Get the LLM instance."""
        return self.llm
    
    def invoke_with_metrics(self, prompt: str) -> str:
        """Invoke LLM with metrics tracking."""
        start_time = time.time()
        try:
            response = self.llm.invoke(prompt)
            latency = time.time() - start_time
            MetricsMiddleware.track_llm_request(
                self.provider, self.model_name, "success", latency
            )
            return response.content
        except Exception as e:
            latency = time.time() - start_time
            MetricsMiddleware.track_llm_request(
                self.provider, self.model_name, "error", latency
            )
            raise
```

---

### `backend/src/sdlccopilot/llms/anthropic.py`

```python
"""Anthropic Claude LLM wrapper with metrics tracking."""

from langchain_anthropic import ChatAnthropic
import os
import time

import sys
sys.path.append(os.path.dirname(os.path.dirname(os.path.dirname(os.path.dirname(__file__)))))
from metrics import MetricsMiddleware


class AnthropicLLM:
    """Wrapper for Anthropic Claude LLM with metrics."""
    
    def __init__(self, model_name: str = "claude-3-5-sonnet-20241022"):
        self.model_name = model_name
        self.provider = "anthropic"
        self.llm = ChatAnthropic(
            model=model_name,
            api_key=os.getenv("ANTHROPIC_API_KEY"),
            temperature=0.7,
            max_tokens=8192
        )
    
    def get(self):
        """Get the LLM instance."""
        return self.llm
    
    def invoke_with_metrics(self, prompt: str) -> str:
        """Invoke LLM with metrics tracking."""
        start_time = time.time()
        try:
            response = self.llm.invoke(prompt)
            latency = time.time() - start_time
            MetricsMiddleware.track_llm_request(
                self.provider, self.model_name, "success", latency
            )
            return response.content
        except Exception as e:
            latency = time.time() - start_time
            MetricsMiddleware.track_llm_request(
                self.provider, self.model_name, "error", latency
            )
            raise
```

---

### `backend/src/sdlccopilot/graph/__init__.py`

```python
"""LangGraph workflow builders for SDLC Copilot."""

from .sdlc_graph import SDLCGraphBuilder

__all__ = ["SDLCGraphBuilder"]
```

---

### `backend/src/sdlccopilot/graph/sdlc_graph.py`

```python
"""SDLC LangGraph workflow builder."""

from langgraph.graph import StateGraph, START, END
from src.sdlccopilot.states.sdlc import SDLCState
from langgraph.checkpoint.memory import MemorySaver
from src.sdlccopilot.nodes.user_story_nodes import UserStoryNodes
from src.sdlccopilot.nodes.functional_document_nodes import FunctionalDocumentNodes
from src.sdlccopilot.nodes.technical_document_nodes import TechnicalDocumentNodes
from src.sdlccopilot.nodes.development_nodes import DevelopmentNodes
from src.sdlccopilot.nodes.test_cases_nodes import TestCaseNodes
from src.sdlccopilot.nodes.security_review_nodes import SecurityReviewNodes
from src.sdlccopilot.nodes.qa_testing_nodes import QATestingNodes
from src.sdlccopilot.nodes.deployment_nodes import DeploymentNodes
from src.sdlccopilot.llms.gemini import GeminiLLM
from src.sdlccopilot.llms.groq import GroqLLM
from src.sdlccopilot.llms.anthropic import AnthropicLLM
from src.sdlccopilot.logger import logging


class SDLCGraphBuilder:
    """Builder for the SDLC LangGraph workflow."""
    
    def __init__(self):
        """Initialize the SDLC graph builder with all required nodes."""
        # Initialize LLMs
        gemini_llm = GeminiLLM("gemini-2.0-flash").get()
        qwen_llm = GroqLLM("qwen-2.5-32b").get()
        anthropic_llm = AnthropicLLM("claude-3-5-sonnet-20241022").get()
        
        # Initialize graph builder
        self.sdlc_graph_builder = StateGraph(SDLCState)
        
        # Initialize node handlers
        self.story_node = UserStoryNodes(gemini_llm)
        self.functional_document_node = FunctionalDocumentNodes(qwen_llm)
        self.technical_document_node = TechnicalDocumentNodes(qwen_llm)
        self.development_node = DevelopmentNodes(anthropic_llm)
        self.security_review_node = SecurityReviewNodes(gemini_llm, anthropic_llm)
        self.test_case_node = TestCaseNodes(gemini_llm)
        self.qa_testing_node = QATestingNodes(gemini_llm, anthropic_llm)
        self.deployment_node = DeploymentNodes(qwen_llm)
        
    def build(self):
        """Build and compile the SDLC workflow graph."""
        logging.info("Building SDLC graph...")
        
        # Add User Story nodes
        self.sdlc_graph_builder.add_node("process_project_requirements", self.story_node.process_project_requirements)
        self.sdlc_graph_builder.add_node("generate_user_stories", self.story_node.generate_user_stories)
        self.sdlc_graph_builder.add_node("review_user_stories", self.story_node.review_user_stories)
        self.sdlc_graph_builder.add_node("revised_user_stories", self.story_node.revised_user_stories)
        
        # Add Functional Document nodes
        self.sdlc_graph_builder.add_node("create_functional_documents", self.functional_document_node.create_functional_documents)
        self.sdlc_graph_builder.add_node("review_functional_documents", self.functional_document_node.review_functional_documents)
        self.sdlc_graph_builder.add_node("revise_functional_documents", self.functional_document_node.revise_functional_documents)

        # Add Technical Document nodes
        self.sdlc_graph_builder.add_node("create_technical_documents", self.technical_document_node.create_technical_documents)
        self.sdlc_graph_builder.add_node("review_technical_documents", self.technical_document_node.review_technical_documents)
        self.sdlc_graph_builder.add_node("revise_technical_documents", self.technical_document_node.revise_technical_documents)
        
        # Add Frontend Code nodes
        self.sdlc_graph_builder.add_node("generate_frontend_code", self.development_node.generate_frontend_code)
        self.sdlc_graph_builder.add_node("review_frontend_code", self.development_node.review_frontend_code)
        self.sdlc_graph_builder.add_node("fix_frontend_code", self.development_node.fix_frontend_code)
        
        # Add Backend Code nodes
        self.sdlc_graph_builder.add_node("generate_backend_code", self.development_node.generate_backend_code)
        self.sdlc_graph_builder.add_node("review_backend_code", self.development_node.review_backend_code)
        self.sdlc_graph_builder.add_node("fix_backend_code", self.development_node.fix_backend_code)
        
        # Add Security Review nodes
        self.sdlc_graph_builder.add_node("generate_security_reviews", self.security_review_node.generate_security_reviews)
        self.sdlc_graph_builder.add_node("security_review", self.security_review_node.security_review)
        self.sdlc_graph_builder.add_node("fix_code_after_security_review", self.security_review_node.fix_code_after_security_review)
    
        # Add Test Case nodes
        self.sdlc_graph_builder.add_node("generate_test_cases", self.test_case_node.generate_test_cases)
        self.sdlc_graph_builder.add_node("test_cases_review", self.test_case_node.test_cases_review)
        self.sdlc_graph_builder.add_node("revised_test_cases", self.test_case_node.revised_test_cases)
        
        # Add QA Testing nodes
        self.sdlc_graph_builder.add_node("perform_qa_testing", self.qa_testing_node.perform_qa_testing)
        self.sdlc_graph_builder.add_node("fix_code_after_qa_testing", self.qa_testing_node.fix_code_after_qa_testing)
        
        # Add Deployment nodes
        self.sdlc_graph_builder.add_node("generate_deployment_steps", self.deployment_node.generate_deployment_steps)
        
        # Define edges - User Story flow
        self.sdlc_graph_builder.add_edge(START, "process_project_requirements")
        self.sdlc_graph_builder.add_edge("process_project_requirements", "generate_user_stories")
        self.sdlc_graph_builder.add_edge("generate_user_stories", "review_user_stories")
        self.sdlc_graph_builder.add_conditional_edges(
            "review_user_stories", 
            self.story_node.should_revise_user_stories, 
            {'approved': "create_functional_documents", 'feedback': 'revised_user_stories'}
        )
        self.sdlc_graph_builder.add_edge("revised_user_stories", "review_user_stories")
        
        # Functional documents flow
        self.sdlc_graph_builder.add_edge("create_functional_documents", "review_functional_documents")
        self.sdlc_graph_builder.add_conditional_edges(
            "review_functional_documents", 
            self.functional_document_node.should_revise_functional_documents, 
            {'approved': "create_technical_documents", 'feedback': 'revise_functional_documents'}
        )
        self.sdlc_graph_builder.add_edge("revise_functional_documents", "review_functional_documents")
        
        # Technical documents flow
        self.sdlc_graph_builder.add_edge("create_technical_documents", "review_technical_documents")
        self.sdlc_graph_builder.add_conditional_edges(
            "review_technical_documents", 
            self.technical_document_node.should_revise_technical_documents, 
            {'approved': "generate_frontend_code", 'feedback': 'revise_technical_documents'}
        )
        self.sdlc_graph_builder.add_edge("revise_technical_documents", "review_technical_documents")
        
        # Frontend code flow
        self.sdlc_graph_builder.add_edge("generate_frontend_code", "review_frontend_code")
        self.sdlc_graph_builder.add_conditional_edges(
            "review_frontend_code",
            self.development_node.should_fix_frontend_code,
            {"feedback": "fix_frontend_code", "approved": "generate_backend_code"}
        )
        self.sdlc_graph_builder.add_edge("fix_frontend_code", "review_frontend_code")

        # Backend code flow
        self.sdlc_graph_builder.add_edge("generate_backend_code", "review_backend_code")
        self.sdlc_graph_builder.add_conditional_edges(
            "review_backend_code",
            self.development_node.should_fix_backend_code,
            {"feedback": "fix_backend_code", "approved": "generate_security_reviews"}
        )
        self.sdlc_graph_builder.add_edge("fix_backend_code", "review_backend_code")
        
        # Security review flow
        self.sdlc_graph_builder.add_edge("generate_security_reviews", "security_review")
        self.sdlc_graph_builder.add_conditional_edges(
            "security_review",
            self.security_review_node.should_fix_code_after_security_review,
            {"feedback": "fix_code_after_security_review", "approved": "generate_test_cases"}
        )
        self.sdlc_graph_builder.add_edge("fix_code_after_security_review", "review_backend_code")

        # Test cases flow
        self.sdlc_graph_builder.add_edge("generate_test_cases", "test_cases_review")
        self.sdlc_graph_builder.add_conditional_edges(
            "test_cases_review",
            self.test_case_node.should_fix_test_cases,
            {"feedback": "revised_test_cases", "approved": "perform_qa_testing"}
        )
        self.sdlc_graph_builder.add_edge("revised_test_cases", "test_cases_review")
        
        # QA testing flow
        self.sdlc_graph_builder.add_conditional_edges(
            "perform_qa_testing",
            self.qa_testing_node.should_fix_code_after_qa_testing,
            {"failed": "fix_code_after_qa_testing", "passed": "generate_deployment_steps"}
        )
        self.sdlc_graph_builder.add_edge("fix_code_after_qa_testing", "review_backend_code")
        
        # Deployment flow
        self.sdlc_graph_builder.add_edge("generate_deployment_steps", END)
                
        # Compile with checkpointer and interrupts
        memory = MemorySaver()
        sdlc_workflow = self.sdlc_graph_builder.compile(
            checkpointer=memory, 
            interrupt_before=[
                'review_user_stories', 
                'review_functional_documents', 
                'review_technical_documents', 
                'review_frontend_code', 
                'review_backend_code', 
                'security_review', 
                'test_cases_review'
            ]
        )
        
        logging.info("SDLC workflow built successfully!")
        return sdlc_workflow
```

---

### `backend/src/sdlccopilot/nodes/__init__.py`

```python
"""Workflow node handlers for SDLC Copilot."""

from .user_story_nodes import UserStoryNodes
from .functional_document_nodes import FunctionalDocumentNodes
from .technical_document_nodes import TechnicalDocumentNodes
from .development_nodes import DevelopmentNodes
from .security_review_nodes import SecurityReviewNodes
from .test_cases_nodes import TestCaseNodes
from .qa_testing_nodes import QATestingNodes
from .deployment_nodes import DeploymentNodes

__all__ = [
    "UserStoryNodes",
    "FunctionalDocumentNodes",
    "TechnicalDocumentNodes",
    "DevelopmentNodes",
    "SecurityReviewNodes",
    "TestCaseNodes",
    "QATestingNodes",
    "DeploymentNodes"
]
```

---

### `backend/src/sdlccopilot/nodes/user_story_nodes.py`

```python
"""User story workflow nodes."""

from langchain_core.messages import AIMessage
from src.sdlccopilot.states.sdlc import SDLCState
from src.sdlccopilot.logger import logging
from src.sdlccopilot.helpers.user_story import UserStoryHelper
from typing_extensions import Literal
from src.sdlccopilot.utils.constants import CONSTANT_USER_STORIES, CONSTANT_REVISED_USER_STORIES
import os
import time


class UserStoryNodes:
    """Node handlers for user story generation and review."""
    
    MAX_REVISIONS = 3
    
    def __init__(self, llm):
        self.user_story_helper = UserStoryHelper(llm)

    def process_project_requirements(self, state: SDLCState) -> SDLCState:
        """Process incoming project requirements."""
        logging.info("Processing project requirements...")
        return {
            "user_story_messages": AIMessage(
                content="I've received your project requirements. Generating user stories now..."
            )
        }
        
    def generate_user_stories(self, state: SDLCState) -> SDLCState:
        """Generate user stories from project requirements."""
        logging.info("Generating user stories...")
        
        project_title = state.project_requirements.title
        project_description = state.project_requirements.description
        requirements = state.project_requirements.requirements
        
        if os.environ.get("PROJECT_ENVIRONMENT") != "development":
            user_stories = self.user_story_helper.generate_user_stories_with_llm(
                project_title, project_description, requirements
            )
        else:
            time.sleep(2)
            user_stories = CONSTANT_USER_STORIES
            
        logging.info(f"Generated {len(user_stories)} user stories")
        
        return {
            "user_story_status": 'pending_approval',
            "user_stories": user_stories,
            "user_story_messages": AIMessage(
                content=f"Generated {len(user_stories)} user stories. Please review and provide feedback or type 'Approved'."
            ),
            "revised_count": 0
        }

    def review_user_stories(self, state: SDLCState) -> SDLCState:
        """Review user stories based on feedback."""
        logging.info("Reviewing user stories...")
        
        user_review = state.user_story_messages[-1].content.lower().strip()
        
        if user_review == "approved":
            logging.info("User stories approved!")
            return {
                "user_story_messages": AIMessage(
                    content="User stories approved! Proceeding to functional documents..."
                ),
                "user_story_status": "approved",
            }
        else:
            logging.info("Feedback received for user stories")
            return {
                "user_story_messages": AIMessage(
                    content="Received your feedback. Revising user stories..."
                ),
                "user_story_status": "feedback"
            }

    def should_revise_user_stories(self, state: SDLCState) -> Literal["feedback", "approved"]:
        """Determine if user stories need revision."""
        return "approved" if state.user_story_status == "approved" else "feedback"

    def revised_user_stories(self, state: SDLCState) -> SDLCState:
        """Revise user stories based on feedback."""
        logging.info("Revising user stories...")
        
        user_review = state.user_story_messages[-2].content.lower().strip()
        
        if state.user_story_status == 'feedback':
            revised_count = state.revised_count + 1
            
            if revised_count >= self.MAX_REVISIONS:
                logging.info("Max revisions reached for user stories")
                return {
                    "user_story_messages": AIMessage(
                        content="Maximum revisions reached. Proceeding with current user stories."
                    ),
                    "user_story_status": "approved"
                }
            
            if os.environ.get("PROJECT_ENVIRONMENT") != "development":
                user_stories = self.user_story_helper.revised_user_stories_with_llm(
                    state.user_stories, user_review
                )
            else:
                time.sleep(2)
                user_stories = CONSTANT_REVISED_USER_STORIES
            
            return {
                "user_stories": user_stories,
                "user_story_messages": AIMessage(
                    content="Revised user stories based on your feedback. Please review again."
                ),
                "user_story_status": "pending_approval",
                "revised_count": revised_count
            }
```

---

### `backend/src/sdlccopilot/nodes/functional_document_nodes.py`

```python
"""Functional document workflow nodes."""

from typing_extensions import Literal
from langchain_core.messages import AIMessage
from src.sdlccopilot.logger import logging
from src.sdlccopilot.helpers.document import DocumentHelper
from src.sdlccopilot.states.sdlc import SDLCState
from src.sdlccopilot.utils.constants import CONSTANT_FUNCTIONAL_DOCUMENT, CONSTANT_REVISED_FUNCTIONAL_DOCUMENT
import os
import time


class FunctionalDocumentNodes:
    """Node handlers for functional document generation and review."""
    
    MAX_REVISIONS = 3
    
    def __init__(self, llm):
        self.document_helper = DocumentHelper(llm)
        
    def create_functional_documents(self, state: SDLCState) -> SDLCState:
        """Create functional design documents from user stories."""
        logging.info("Creating functional documents...")
        
        if os.environ.get("PROJECT_ENVIRONMENT") != "development":
            documents = self.document_helper.generate_functional_document_from_llm(state.user_stories)
        else:
            time.sleep(2)
            documents = CONSTANT_FUNCTIONAL_DOCUMENT
            
        return {
            "functional_documents": documents,
            "functional_status": 'pending_approval',
            "functional_messages": AIMessage(
                content="Functional requirements document generated. Please review."
            ),
        }
    
    def review_functional_documents(self, state: SDLCState) -> SDLCState:
        """Review functional documents based on feedback."""
        logging.info("Reviewing functional documents...")
        
        user_feedback = state.functional_messages[-1].content.lower().strip()
        approved = (user_feedback == "approved")
        
        return {
            "functional_messages": AIMessage(
                content="Functional documents approved! Proceeding to technical documents..."
                if approved else "Received feedback. Revising functional documents..."
            ),
            "functional_status": "approved" if approved else "feedback",
        }

    def should_revise_functional_documents(self, state: SDLCState) -> Literal["feedback", "approved"]:
        return "approved" if state.functional_status == "approved" else "feedback"

    def revise_functional_documents(self, state: SDLCState) -> SDLCState:
        """Revise functional documents based on feedback."""
        logging.info("Revising functional documents...")
        
        user_feedback = state.functional_messages[-2].content.lower().strip()
        revised_count = state.revised_count + 1

        if revised_count >= self.MAX_REVISIONS:
            return {
                "functional_messages": AIMessage(
                    content="Maximum revisions reached. Proceeding with current documents."
                ),
                "functional_status": "approved",
            }
        
        if os.environ.get("PROJECT_ENVIRONMENT") != "development":
            documents = self.document_helper.revised_functional_document_from_llm(
                state.functional_documents, user_feedback
            )
        else:
            time.sleep(2)
            documents = CONSTANT_REVISED_FUNCTIONAL_DOCUMENT
            
        return {
            "functional_documents": documents,
            "functional_messages": AIMessage(
                content="Revised functional documents. Please review again."
            ),
            "functional_status": "pending_approval",
            "revised_count": revised_count
        }
```

---

### `backend/src/sdlccopilot/nodes/technical_document_nodes.py`

```python
"""Technical document workflow nodes."""

from typing_extensions import Literal
from langchain_core.messages import AIMessage
from src.sdlccopilot.logger import logging
from src.sdlccopilot.helpers.document import DocumentHelper
from src.sdlccopilot.states.sdlc import SDLCState
from src.sdlccopilot.utils.constants import CONSTANT_TECHNICAL_DOCUMENT, CONSTANT_REVISED_TECHNICAL_DOCUMENT
import os
import time


class TechnicalDocumentNodes:
    """Node handlers for technical document generation and review."""
    
    MAX_REVISIONS = 3
    
    def __init__(self, llm):
        self.document_helper = DocumentHelper(llm)
        
    def create_technical_documents(self, state: SDLCState) -> SDLCState:
        """Create technical design documents."""
        logging.info("Creating technical documents...")
        
        if os.environ.get("PROJECT_ENVIRONMENT") != "development":
            documents = self.document_helper.generate_technical_document_from_llm(
                state.functional_documents, state.user_stories
            )
        else:
            time.sleep(2)
            documents = CONSTANT_TECHNICAL_DOCUMENT
            
        return {
            "technical_documents": documents,
            "technical_status": 'pending_approval',
            "technical_messages": AIMessage(
                content="Technical design document generated. Please review."
            ),
        }

    def review_technical_documents(self, state: SDLCState) -> SDLCState:
        """Review technical documents based on feedback."""
        logging.info("Reviewing technical documents...")
        
        user_feedback = state.technical_messages[-1].content.lower().strip()
        approved = (user_feedback == "approved")
        
        return {
            "technical_messages": AIMessage(
                content="Technical documents approved! Proceeding to code generation..."
                if approved else "Received feedback. Revising technical documents..."
            ),
            "technical_status": "approved" if approved else "feedback",
        }

    def should_revise_technical_documents(self, state: SDLCState) -> Literal["feedback", "approved"]:
        return "approved" if state.technical_status == "approved" else "feedback"

    def revise_technical_documents(self, state: SDLCState) -> SDLCState:
        """Revise technical documents based on feedback."""
        logging.info("Revising technical documents...")
        
        user_feedback = state.technical_messages[-2].content.lower().strip()
        revised_count = state.revised_count + 1
        
        if revised_count >= self.MAX_REVISIONS:
            return {
                "technical_messages": AIMessage(
                    content="Maximum revisions reached. Proceeding with current documents."
                ),
                "technical_status": "approved",
            }
        
        if os.environ.get("PROJECT_ENVIRONMENT") != "development":
            documents = self.document_helper.revised_technical_document_from_llm(
                state.technical_documents, user_feedback
            )
        else:
            time.sleep(2)
            documents = CONSTANT_REVISED_TECHNICAL_DOCUMENT
            
        return {
            "technical_documents": documents,
            "technical_messages": AIMessage(
                content="Revised technical documents. Please review again."
            ),
            "technical_status": "pending_approval",
            "revised_count": revised_count
        }
```

---

### `backend/src/sdlccopilot/nodes/development_nodes.py`

```python
"""Development (frontend/backend code) workflow nodes."""

from typing import Literal
from langchain_core.messages import AIMessage
from src.sdlccopilot.helpers.code import CodeHelper
from src.sdlccopilot.logger import logging
from src.sdlccopilot.states.sdlc import SDLCState
from src.sdlccopilot.utils.constants import (
    CONSTANT_FRONTEND_CODE, CONSTANT_REVISED_FRONTEND_CODE,
    CONSTANT_BACKEND_CODE, CONSTANT_REVISED_BACKEND_CODE
)
import os
import time


class DevelopmentNodes:
    """Node handlers for frontend and backend code generation."""
    
    MAX_REVISIONS = 3
    
    def __init__(self, llm):
        self.code_helper = CodeHelper(llm)
    
    def generate_frontend_code(self, state: SDLCState) -> SDLCState:
        """Generate frontend code."""
        logging.info("Generating frontend code...")
        
        if os.environ.get("PROJECT_ENVIRONMENT") != "development":
            frontend_code = self.code_helper.generate_frontend_code_from_llm(state.user_stories)
        else:
            time.sleep(2)
            frontend_code = CONSTANT_FRONTEND_CODE
            
        return {
            "frontend_code": frontend_code,
            "frontend_status": 'pending_approval',
            "frontend_messages": AIMessage(
                content="Frontend code generated. Please review."
            ),
        }

    def review_frontend_code(self, state: SDLCState) -> SDLCState:
        """Review frontend code."""
        logging.info("Reviewing frontend code...")
        
        user_feedback = state.frontend_messages[-1].content.lower().strip()
        approved = user_feedback == "approved"
        
        return {
            "frontend_messages": AIMessage(
                content="Frontend code approved! Generating backend code..."
                if approved else "Received feedback. Fixing frontend code..."
            ),
            "frontend_status": "approved" if approved else "feedback"
        }

    def should_fix_frontend_code(self, state: SDLCState) -> Literal["feedback", "approved"]:
        return "approved" if state.frontend_status == 'approved' else 'feedback'

    def fix_frontend_code(self, state: SDLCState) -> SDLCState:
        """Fix frontend code based on feedback."""
        logging.info("Fixing frontend code...")
        
        user_feedback = state.frontend_messages[-2].content.lower().strip()
        revised_count = state.revised_count + 1

        if revised_count >= self.MAX_REVISIONS:
            return {
                "frontend_messages": AIMessage(content="Maximum revisions reached."),
                "frontend_status": "approved"
            }
        
        if os.environ.get("PROJECT_ENVIRONMENT") != "development":
            revised_code = self.code_helper.revised_frontend_code_from_llm(
                state.frontend_code, user_feedback
            )
        else:
            time.sleep(2)
            revised_code = CONSTANT_REVISED_FRONTEND_CODE
            
        return {
            "frontend_code": revised_code,
            "frontend_messages": AIMessage(content="Revised frontend code. Please review."),
            "frontend_status": "pending_approval",
            "revised_count": revised_count
        }
    
    def generate_backend_code(self, state: SDLCState) -> SDLCState:
        """Generate backend code."""
        logging.info("Generating backend code...")
        
        if os.environ.get("PROJECT_ENVIRONMENT") != "development":
            backend_code = self.code_helper.generate_backend_code_from_llm(state.user_stories)
        else:
            time.sleep(2)
            backend_code = CONSTANT_BACKEND_CODE
            
        return {
            "backend_code": backend_code,
            "backend_status": 'pending_approval',
            "backend_messages": AIMessage(content="Backend code generated. Please review."),
        }

    def review_backend_code(self, state: SDLCState) -> SDLCState:
        """Review backend code."""
        logging.info("Reviewing backend code...")
        
        user_feedback = state.backend_messages[-1].content.lower().strip()
        approved = user_feedback == "approved"
        
        return {
            "backend_messages": AIMessage(
                content="Backend code approved! Running security review..."
                if approved else "Received feedback. Fixing backend code..."
            ),
            "backend_status": "approved" if approved else "feedback"
        }

    def should_fix_backend_code(self, state: SDLCState) -> Literal["feedback", "approved"]:
        return "approved" if state.backend_status == 'approved' else 'feedback'

    def fix_backend_code(self, state: SDLCState) -> SDLCState:
        """Fix backend code based on feedback."""
        logging.info("Fixing backend code...")
        
        user_feedback = state.backend_messages[-2].content.lower().strip()
        revised_count = state.revised_count + 1

        if revised_count >= self.MAX_REVISIONS:
            return {
                "backend_messages": AIMessage(content="Maximum revisions reached."),
                "backend_status": "approved"
            }
        
        if os.environ.get("PROJECT_ENVIRONMENT") != "development":
            revised_code = self.code_helper.revised_backend_code_from_llm(
                state.backend_code, user_feedback
            )
        else:
            time.sleep(2)
            revised_code = CONSTANT_REVISED_BACKEND_CODE
            
        return {
            "backend_code": revised_code,
            "backend_messages": AIMessage(content="Revised backend code. Please review."),
            "backend_status": "pending_approval",
            "revised_count": revised_count
        }
```

---

### `backend/src/sdlccopilot/nodes/security_review_nodes.py`

```python
"""Security review workflow nodes."""

from langchain_core.messages import AIMessage
from src.sdlccopilot.states.sdlc import SDLCState
from src.sdlccopilot.logger import logging
from src.sdlccopilot.helpers.security_review import SecurityReviewHelper
from typing_extensions import Literal
from src.sdlccopilot.utils.constants import CONSTANT_SECURITY_REVIEW, CONSTANT_REVISED_BACKEND_CODE
import os
import time


class SecurityReviewNodes:
    """Node handlers for security review."""
    
    MAX_REVISIONS = 3
    
    def __init__(self, gemini_llm, anthropic_llm):
        self.security_review_helper = SecurityReviewHelper(gemini_llm, anthropic_llm)
        
    def generate_security_reviews(self, state: SDLCState) -> SDLCState:
        """Generate security reviews for the codebase."""
        logging.info("Generating security reviews...")
        
        if os.environ.get("PROJECT_ENVIRONMENT") != "development":
            security_reviews = self.security_review_helper.generate_security_reviews_from_llm(
                state.backend_code
            )
        else:
            time.sleep(2)
            security_reviews = CONSTANT_SECURITY_REVIEW
            
        return {
            "security_reviews": security_reviews,
            "security_reviews_status": "pending_approval",
            "security_reviews_messages": AIMessage(
                content=f"Found {len(security_reviews)} security findings. Please review."
            ),
        }

    def security_review(self, state: SDLCState) -> SDLCState:
        """Process security review feedback."""
        logging.info("Processing security review...")
        
        user_feedback = state.security_reviews_messages[-1].content.lower().strip()
        approved = user_feedback == "approved"
        
        return {
            "security_reviews_status": "approved" if approved else "feedback",
            "security_reviews_messages": AIMessage(
                content="Security review approved! Generating test cases..."
                if approved else "Received feedback. Fixing security issues..."
            ),
        }

    def should_fix_code_after_security_review(self, state: SDLCState) -> Literal["feedback", "approved"]:
        return "approved" if state.security_reviews_status == 'approved' else 'feedback'

    def fix_code_after_security_review(self, state: SDLCState) -> SDLCState:
        """Fix code based on security review findings."""
        logging.info("Fixing code after security review...")
        
        user_feedback = state.security_reviews_messages[-2].content.lower().strip()
        revised_count = state.revised_count + 1

        if revised_count >= self.MAX_REVISIONS:
            return {
                "backend_messages": AIMessage(content="Maximum revisions reached."),
                "backend_status": "approved"
            }
        
        if os.environ.get("PROJECT_ENVIRONMENT") != "development":
            revised_code = self.security_review_helper.revised_backend_code_with_security_reviews_from_llm(
                state.backend_code, state.security_reviews, user_feedback
            )
        else:
            time.sleep(2)
            revised_code = CONSTANT_REVISED_BACKEND_CODE
            
        return {
            "backend_code": revised_code,
            "backend_messages": AIMessage(content="Fixed security issues. Please review."),
            "backend_status": "pending_approval",
            "revised_count": revised_count
        }
```

---

### `backend/src/sdlccopilot/nodes/test_cases_nodes.py`

```python
"""Test cases workflow nodes."""

from langchain_core.messages import AIMessage
from src.sdlccopilot.states.sdlc import SDLCState
from src.sdlccopilot.logger import logging
from src.sdlccopilot.helpers.test_case import TestCaseHelper
from typing_extensions import Literal
from src.sdlccopilot.utils.constants import CONSTANT_TEST_CASES, CONSTANT_REVISED_TEST_CASES
import os
import time


class TestCaseNodes:
    """Node handlers for test case generation and review."""
    
    MAX_REVISIONS = 3
    
    def __init__(self, llm):
        self.test_case_helper = TestCaseHelper(llm)

    def generate_test_cases(self, state: SDLCState) -> SDLCState:
        """Generate test cases."""
        logging.info("Generating test cases...")
        
        if os.environ.get("PROJECT_ENVIRONMENT") != "development":
            test_cases = self.test_case_helper.generate_test_cases_from_llm(
                state.functional_documents
            )
        else:
            time.sleep(2)
            test_cases = CONSTANT_TEST_CASES
            
        return {
            "test_cases": test_cases,
            "test_cases_status": "pending_approval",
            "test_cases_messages": AIMessage(
                content=f"Generated {len(test_cases)} test cases. Please review."
            ),
        }

    def test_cases_review(self, state: SDLCState) -> SDLCState:
        """Review test cases."""
        logging.info("Reviewing test cases...")
        
        user_feedback = state.test_cases_messages[-1].content.lower().strip()
        approved = user_feedback == "approved"
        
        return {
            "test_cases_status": "approved" if approved else "feedback",
            "test_cases_messages": AIMessage(
                content="Test cases approved! Running QA testing..."
                if approved else "Received feedback. Revising test cases..."
            ),
        }

    def should_fix_test_cases(self, state: SDLCState) -> Literal["feedback", "approved"]:
        return "approved" if state.test_cases_status == 'approved' else 'feedback'

    def revised_test_cases(self, state: SDLCState) -> SDLCState:
        """Revise test cases based on feedback."""
        logging.info("Revising test cases...")
        
        user_feedback = state.test_cases_messages[-2].content.lower().strip()
        revised_count = state.revised_count + 1

        if revised_count >= self.MAX_REVISIONS:
            return {
                "test_cases_messages": AIMessage(content="Maximum revisions reached."),
                "test_cases_status": "approved"
            }
        
        if os.environ.get("PROJECT_ENVIRONMENT") != "development":
            test_cases = self.test_case_helper.revised_test_cases_from_llm(
                state.test_cases, user_feedback
            )
        else:
            time.sleep(2)
            test_cases = CONSTANT_REVISED_TEST_CASES
            
        return {
            "test_cases": test_cases,
            "test_cases_messages": AIMessage(content="Revised test cases. Please review."),
            "test_cases_status": "pending_approval",
            "revised_count": revised_count
        }
```

---

### `backend/src/sdlccopilot/nodes/qa_testing_nodes.py`

```python
"""QA testing workflow nodes."""

from langchain_core.messages import AIMessage
from src.sdlccopilot.states.sdlc import SDLCState
from src.sdlccopilot.logger import logging
from src.sdlccopilot.helpers.qa_testing import QATestingHelper
from typing_extensions import Literal
from src.sdlccopilot.utils.constants import CONSTANT_QA_TESTING_RESULTS, CONSTANT_REVISED_BACKEND_CODE
import os
import time


class QATestingNodes:
    """Node handlers for QA testing execution."""
    
    MAX_REVISIONS = 3
    PASS_THRESHOLD = 50.0
    
    def __init__(self, gemini_llm, anthropic_llm):
        self.qa_testing_helper = QATestingHelper(gemini_llm, anthropic_llm)
        
    def perform_qa_testing(self, state: SDLCState) -> SDLCState:
        """Perform QA testing on the codebase."""
        logging.info("Performing QA testing...")
        
        test_cases = state.test_cases
        
        if os.environ.get("PROJECT_ENVIRONMENT") != "development":
            qa_testing = self.qa_testing_helper.perform_qa_testing_with_llm(
                test_cases, state.backend_code
            )
        else:
            time.sleep(2)
            qa_testing = CONSTANT_QA_TESTING_RESULTS
        
        pass_percentage = qa_testing.get('summary', {}).get('pass_percentage', 0)
        
        if pass_percentage >= self.PASS_THRESHOLD:
            logging.info(f"QA testing passed with {pass_percentage}%")
            return {
                "qa_testing": qa_testing,
                "qa_testing_status": "passed",
                "qa_testing_messages": AIMessage(
                    content=f"QA testing passed ({pass_percentage}%)! Generating deployment steps..."
                )
            }
        else:
            logging.info(f"QA testing failed with {pass_percentage}%")
            return {
                "qa_testing": qa_testing,
                "qa_testing_status": "failed",
                "qa_testing_messages": AIMessage(
                    content=f"QA testing failed ({pass_percentage}%). Fixing issues..."
                )
            }

    def should_fix_code_after_qa_testing(self, state: SDLCState) -> Literal["passed", "failed"]:
        return "passed" if state.qa_testing_status == 'passed' else 'failed'

    def fix_code_after_qa_testing(self, state: SDLCState) -> SDLCState:
        """Fix code based on QA testing failures."""
        logging.info("Fixing code after QA testing...")
        
        revised_count = state.revised_count + 1

        if revised_count >= self.MAX_REVISIONS:
            return {
                "backend_messages": AIMessage(content="Maximum revisions reached."),
                "backend_status": "approved"
            }
        
        failed_tests = [
            tc for tc in state.qa_testing.get('test_results', [])
            if tc.get('status') == "failed"
        ]
        
        if os.environ.get("PROJECT_ENVIRONMENT") != "development":
            revised_code = self.qa_testing_helper.revised_backend_code_with_qa_testing_from_llm(
                state.backend_code, failed_tests
            )
        else:
            time.sleep(2)
            revised_code = CONSTANT_REVISED_BACKEND_CODE
            
        return {
            "backend_code": revised_code,
            "backend_messages": AIMessage(content="Fixed QA issues. Please review."),
            "backend_status": "pending_approval",
            "revised_count": revised_count
        }
```

---

### `backend/src/sdlccopilot/nodes/deployment_nodes.py`

```python
"""Deployment workflow nodes."""

from langchain_core.messages import AIMessage
from src.sdlccopilot.states.sdlc import SDLCState
from src.sdlccopilot.logger import logging
from src.sdlccopilot.helpers.deployment import DeploymentHelper
from src.sdlccopilot.utils.constants import CONSTANT_DEPLOYMENT_STEPS
import os
import time


class DeploymentNodes:
    """Node handlers for deployment step generation."""
    
    def __init__(self, llm):
        self.deployment_helper = DeploymentHelper(llm)
        
    def generate_deployment_steps(self, state: SDLCState) -> SDLCState:
        """Generate deployment steps for the application."""
        logging.info("Generating deployment steps...")
        
        if os.environ.get("PROJECT_ENVIRONMENT") != "development":
            deployment_steps = self.deployment_helper.generate_deployment_steps_with_llm(
                state.frontend_code, state.backend_code
            )
        else:
            time.sleep(2)
            deployment_steps = CONSTANT_DEPLOYMENT_STEPS
            
        return {
            "deployment_steps": deployment_steps,
            "deployment_status": "approved",
            "deployment_messages": AIMessage(
                content="🎉 SDLC workflow complete! Deployment steps are ready."
            )
        }
```

---

### `backend/src/sdlccopilot/helpers/__init__.py`

```python
"""Helper modules for LLM interactions."""

from .user_story import UserStoryHelper
from .document import DocumentHelper
from .code import CodeHelper
from .security_review import SecurityReviewHelper
from .test_case import TestCaseHelper
from .qa_testing import QATestingHelper
from .deployment import DeploymentHelper

__all__ = [
    "UserStoryHelper",
    "DocumentHelper",
    "CodeHelper",
    "SecurityReviewHelper",
    "TestCaseHelper",
    "QATestingHelper",
    "DeploymentHelper"
]
```

---

### `backend/src/sdlccopilot/helpers/user_story.py`

```python
"""User story generation helper."""

from typing import List, Dict, Any
from src.sdlccopilot.logger import logging
import json


class UserStoryHelper:
    """Helper class for user story generation using LLM."""
    
    def __init__(self, llm):
        self.llm = llm
    
    def generate_user_stories_with_llm(
        self, project_title: str, project_description: str, requirements: List[str]
    ) -> List[Dict[str, Any]]:
        """Generate user stories from project requirements."""
        logging.info("Generating user stories with LLM...")
        
        prompt = f"""You are an expert Agile Product Owner. Generate comprehensive user stories.

Project: {project_title}
Description: {project_description}
Requirements:
{chr(10).join(f'- {req}' for req in requirements)}

Generate user stories in JSON format:
[{{"story_id": "US-001", "title": "...", "description": "As a...", "acceptance_criteria": [...], "priority": "high|medium|low", "story_points": 1-13}}]

Return ONLY valid JSON."""

        response = self.llm.invoke(prompt)
        
        try:
            content = response.content
            if "```json" in content:
                content = content.split("```json")[1].split("```")[0]
            elif "```" in content:
                content = content.split("```")[1].split("```")[0]
            return json.loads(content.strip())
        except json.JSONDecodeError as e:
            logging.error(f"Failed to parse user stories: {e}")
            return []
    
    def revised_user_stories_with_llm(
        self, current_stories: List[Dict[str, Any]], feedback: str
    ) -> List[Dict[str, Any]]:
        """Revise user stories based on feedback."""
        logging.info("Revising user stories with LLM...")
        
        prompt = f"""Revise these user stories based on feedback:

Current Stories:
{json.dumps(current_stories, indent=2)}

Feedback: {feedback}

Return revised stories in the same JSON format. Return ONLY valid JSON."""

        response = self.llm.invoke(prompt)
        
        try:
            content = response.content
            if "```json" in content:
                content = content.split("```json")[1].split("```")[0]
            elif "```" in content:
                content = content.split("```")[1].split("```")[0]
            return json.loads(content.strip())
        except json.JSONDecodeError:
            return current_stories
```

---

### `backend/src/sdlccopilot/helpers/document.py`

```python
"""Document generation helper."""

from typing import List, Dict, Any
from src.sdlccopilot.logger import logging


class DocumentHelper:
    """Helper class for document generation using LLM."""
    
    def __init__(self, llm):
        self.llm = llm
    
    def generate_functional_document_from_llm(self, user_stories: List[Dict[str, Any]]) -> str:
        """Generate functional design document."""
        logging.info("Generating functional document...")
        
        prompt = f"""Create a Functional Requirements Document (FRD) based on:

User Stories: {user_stories}

Include: Executive Summary, Scope, Functional Requirements, UI Requirements, Business Rules, Data Requirements, Integration Requirements, Non-Functional Requirements.

Format in Markdown."""

        response = self.llm.invoke(prompt)
        return response.content
    
    def revised_functional_document_from_llm(self, current_document: str, feedback: str) -> str:
        """Revise functional document."""
        logging.info("Revising functional document...")
        
        prompt = f"""Revise this Functional Requirements Document:

{current_document}

Feedback: {feedback}

Return the complete revised document in Markdown."""

        response = self.llm.invoke(prompt)
        return response.content
    
    def generate_technical_document_from_llm(
        self, functional_document: str, user_stories: List[Dict[str, Any]]
    ) -> str:
        """Generate technical design document."""
        logging.info("Generating technical document...")
        
        prompt = f"""Create a Technical Design Document (TDD) based on:

Functional Requirements: {functional_document}
User Stories: {user_stories}

Include: Architecture, Tech Stack, Database Design, API Design, Security, Scalability, Deployment.

Format in Markdown with code examples."""

        response = self.llm.invoke(prompt)
        return response.content
    
    def revised_technical_document_from_llm(self, current_document: str, feedback: str) -> str:
        """Revise technical document."""
        logging.info("Revising technical document...")
        
        prompt = f"""Revise this Technical Design Document:

{current_document}

Feedback: {feedback}

Return the complete revised document in Markdown."""

        response = self.llm.invoke(prompt)
        return response.content
```

---

### `backend/src/sdlccopilot/helpers/code.py`

```python
"""Code generation helper."""

from typing import List, Dict, Any
from src.sdlccopilot.logger import logging


class CodeHelper:
    """Helper class for code generation using LLM."""
    
    def __init__(self, llm):
        self.llm = llm
    
    def generate_frontend_code_from_llm(self, user_stories: List[Dict[str, Any]]) -> str:
        """Generate frontend code."""
        logging.info("Generating frontend code...")
        
        prompt = f"""Generate production-ready React frontend code for:

User Stories: {user_stories}

Include: Components, State management, API integration, Form handling, Error handling, Tailwind CSS styling.

Provide complete, working code files."""

        response = self.llm.invoke(prompt)
        return response.content
    
    def revised_frontend_code_from_llm(self, current_code: str, feedback: str) -> str:
        """Revise frontend code."""
        logging.info("Revising frontend code...")
        
        prompt = f"""Revise this React frontend code:

{current_code}

Feedback: {feedback}

Return the complete revised code."""

        response = self.llm.invoke(prompt)
        return response.content
    
    def generate_backend_code_from_llm(self, user_stories: List[Dict[str, Any]]) -> str:
        """Generate backend code."""
        logging.info("Generating backend code...")
        
        prompt = f"""Generate production-ready Python FastAPI backend code for:

User Stories: {user_stories}

Include: API routes, Pydantic models, Database models, Authentication, Error handling, Validation.

Provide complete, working code files."""

        response = self.llm.invoke(prompt)
        return response.content
    
    def revised_backend_code_from_llm(self, current_code: str, feedback: str) -> str:
        """Revise backend code."""
        logging.info("Revising backend code...")
        
        prompt = f"""Revise this Python FastAPI backend code:

{current_code}

Feedback: {feedback}

Return the complete revised code."""

        response = self.llm.invoke(prompt)
        return response.content
```

---

### `backend/src/sdlccopilot/helpers/security_review.py`

```python
"""Security review helper."""

from typing import List, Dict, Any
from src.sdlccopilot.logger import logging
import json


class SecurityReviewHelper:
    """Helper class for security review using LLM."""
    
    def __init__(self, gemini_llm, anthropic_llm):
        self.gemini_llm = gemini_llm
        self.anthropic_llm = anthropic_llm
    
    def generate_security_reviews_from_llm(self, backend_code: str) -> List[Dict[str, Any]]:
        """Generate security review findings."""
        logging.info("Generating security reviews...")
        
        prompt = f"""Perform a comprehensive security review of this code:

{backend_code}

Check for OWASP Top 10 vulnerabilities. Return findings in JSON:
[{{"review_id": "SEC-001", "vulnerability": "...", "severity": "critical|high|medium|low", "description": "...", "recommendation": "...", "affected_code": "...", "cwe_id": "CWE-XXX", "owasp_category": "..."}}]

Return ONLY valid JSON."""

        response = self.gemini_llm.invoke(prompt)
        
        try:
            content = response.content
            if "```json" in content:
                content = content.split("```json")[1].split("```")[0]
            elif "```" in content:
                content = content.split("```")[1].split("```")[0]
            return json.loads(content.strip())
        except json.JSONDecodeError:
            return []
    
    def revised_backend_code_with_security_reviews_from_llm(
        self, backend_code: str, security_reviews: List[Dict[str, Any]], feedback: str
    ) -> str:
        """Revise backend code to address security findings."""
        logging.info("Revising code for security...")
        
        prompt = f"""Fix security vulnerabilities in this code:

Code: {backend_code}

Security Findings: {json.dumps(security_reviews, indent=2)}

Feedback: {feedback}

Return the complete fixed code."""

        response = self.anthropic_llm.invoke(prompt)
        return response.content
```

---

### `backend/src/sdlccopilot/helpers/test_case.py`

```python
"""Test case generation helper."""

from typing import List, Dict, Any
from src.sdlccopilot.logger import logging
import json


class TestCaseHelper:
    """Helper class for test case generation using LLM."""
    
    def __init__(self, llm):
        self.llm = llm
    
    def generate_test_cases_from_llm(self, functional_documents: str) -> List[Dict[str, Any]]:
        """Generate test cases."""
        logging.info("Generating test cases...")
        
        prompt = f"""Generate comprehensive test cases for:

{functional_documents}

Include: Happy path, Edge cases, Error handling, Security tests.

Return in JSON:
[{{"test_id": "TC-001", "description": "...", "steps": [...], "expected_result": "...", "status": "draft", "test_type": "unit|integration|e2e", "priority": "high|medium|low"}}]

Return ONLY valid JSON."""

        response = self.llm.invoke(prompt)
        
        try:
            content = response.content
            if "```json" in content:
                content = content.split("```json")[1].split("```")[0]
            elif "```" in content:
                content = content.split("```")[1].split("```")[0]
            return json.loads(content.strip())
        except json.JSONDecodeError:
            return []
    
    def revised_test_cases_from_llm(
        self, current_test_cases: List[Dict[str, Any]], feedback: str
    ) -> List[Dict[str, Any]]:
        """Revise test cases."""
        logging.info("Revising test cases...")
        
        prompt = f"""Revise these test cases:

{json.dumps(current_test_cases, indent=2)}

Feedback: {feedback}

Return revised test cases in the same JSON format. Return ONLY valid JSON."""

        response = self.llm.invoke(prompt)
        
        try:
            content = response.content
            if "```json" in content:
                content = content.split("```json")[1].split("```")[0]
            elif "```" in content:
                content = content.split("```")[1].split("```")[0]
            return json.loads(content.strip())
        except json.JSONDecodeError:
            return current_test_cases
```

---

### `backend/src/sdlccopilot/helpers/qa_testing.py`

```python
"""QA testing helper."""

from typing import List, Dict, Any
from src.sdlccopilot.logger import logging
import json


class QATestingHelper:
    """Helper class for QA testing simulation using LLM."""
    
    def __init__(self, gemini_llm, anthropic_llm):
        self.gemini_llm = gemini_llm
        self.anthropic_llm = anthropic_llm
    
    def perform_qa_testing_with_llm(
        self, test_cases: List[Dict[str, Any]], backend_code: str
    ) -> Dict[str, Any]:
        """Simulate QA testing execution."""
        logging.info("Performing QA testing...")
        
        prompt = f"""Simulate executing these test cases against the code:

Test Cases: {json.dumps(test_cases, indent=2)}

Code: {backend_code}

Return results in JSON:
{{"test_results": [{{"test_id": "TC-001", "status": "passed|failed", "execution_time": 0.5, "error_message": null}}], "summary": {{"total_tests": 10, "passed": 8, "failed": 2, "pass_percentage": 80.0}}}}

Return ONLY valid JSON."""

        response = self.gemini_llm.invoke(prompt)
        
        try:
            content = response.content
            if "```json" in content:
                content = content.split("```json")[1].split("```")[0]
            elif "```" in content:
                content = content.split("```")[1].split("```")[0]
            return json.loads(content.strip())
        except json.JSONDecodeError:
            return {"test_results": [], "summary": {"total_tests": 0, "passed": 0, "failed": 0, "pass_percentage": 0.0}}
    
    def revised_backend_code_with_qa_testing_from_llm(
        self, backend_code: str, failed_test_cases: List[Dict[str, Any]]
    ) -> str:
        """Revise backend code to fix failing tests."""
        logging.info("Revising code based on QA failures...")
        
        prompt = f"""Fix this code to pass the failing tests:

Code: {backend_code}

Failed Tests: {json.dumps(failed_test_cases, indent=2)}

Return the complete fixed code."""

        response = self.anthropic_llm.invoke(prompt)
        return response.content
```

---

### `backend/src/sdlccopilot/helpers/deployment.py`

```python
"""Deployment helper."""

from src.sdlccopilot.logger import logging


class DeploymentHelper:
    """Helper class for deployment step generation using LLM."""
    
    def __init__(self, llm):
        self.llm = llm
    
    def generate_deployment_steps_with_llm(self, frontend_code: str, backend_code: str) -> str:
        """Generate deployment steps."""
        logging.info("Generating deployment steps...")
        
        prompt = f"""Generate comprehensive deployment documentation for this application.

Frontend Summary: {frontend_code[:2000]}...
Backend Summary: {backend_code[:2000]}...

Include:
1. Prerequisites
2. Local Development Setup
3. Docker Deployment
4. Cloud Deployment (AWS, GCP, Railway, Render)
5. CI/CD Pipeline (GitHub Actions)
6. Environment Variables
7. Monitoring & Logging
8. Rollback Procedures

Format in Markdown with actual commands."""

        response = self.llm.invoke(prompt)
        return response.content
```

---

### `backend/src/sdlccopilot/utils/__init__.py`

```python
"""Utility modules for SDLC Copilot."""

from .constants import *
```

---

### `backend/src/sdlccopilot/utils/constants.py`

```python
"""Development constants for testing without LLM calls."""

CONSTANT_USER_STORIES = [
    {"story_id": "US-001", "title": "User Registration", "description": "As a new user, I want to register an account.", "acceptance_criteria": ["Email validation", "Password requirements", "Confirmation email"], "priority": "high", "story_points": 5},
    {"story_id": "US-002", "title": "User Login", "description": "As a user, I want to log in to access my account.", "acceptance_criteria": ["Credential validation", "Session creation", "Error handling"], "priority": "high", "story_points": 3},
    {"story_id": "US-003", "title": "Password Reset", "description": "As a user, I want to reset my password.", "acceptance_criteria": ["Email verification", "Secure token", "Expiration"], "priority": "medium", "story_points": 3}
]

CONSTANT_REVISED_USER_STORIES = [
    {"story_id": "US-001", "title": "User Registration with OAuth", "description": "As a new user, I want to register using email or OAuth.", "acceptance_criteria": ["Email/password registration", "Google OAuth", "GitHub OAuth", "Email verification"], "priority": "high", "story_points": 8},
    {"story_id": "US-002", "title": "User Login with MFA", "description": "As a user, I want to log in with optional MFA.", "acceptance_criteria": ["Credential validation", "Optional MFA", "JWT tokens"], "priority": "high", "story_points": 5}
]

CONSTANT_FUNCTIONAL_DOCUMENT = """# Functional Requirements Document

## 1. Executive Summary
User management system with authentication and authorization.

## 2. User Registration
- Email/password registration
- OAuth integration
- Email verification

## 3. Authentication
- JWT-based authentication
- Optional MFA support
- Session management
"""

CONSTANT_REVISED_FUNCTIONAL_DOCUMENT = """# Functional Requirements Document (Revised)

## 1. Executive Summary
Comprehensive user management system with enhanced security.

## 2. User Registration
- Email/password with validation
- OAuth (Google, GitHub, Microsoft)
- Email verification within 24 hours
- CAPTCHA protection

## 3. Authentication
- JWT with refresh tokens
- Mandatory MFA for admins
- Rate limiting
"""

CONSTANT_TECHNICAL_DOCUMENT = """# Technical Design Document

## 1. Architecture
Microservices with API Gateway pattern.

## 2. Technology Stack
- Frontend: React + TypeScript
- Backend: Python FastAPI
- Database: PostgreSQL
- Cache: Redis

## 3. API Design
RESTful API with OpenAPI specification.
"""

CONSTANT_REVISED_TECHNICAL_DOCUMENT = """# Technical Design Document (Revised)

## 1. Architecture
Event-driven microservices with API Gateway.

## 2. Technology Stack
- Frontend: React 18 + TypeScript 5
- Backend: Python 3.11 FastAPI
- Database: PostgreSQL 15 with read replicas
- Cache: Redis Cluster
- Message Queue: Apache Kafka

## 3. Security
- JWT with RS256 signing
- TLS 1.3
- WAF integration
"""

CONSTANT_FRONTEND_CODE = """// React Frontend Code
import React, { useState } from 'react';

export const LoginForm = () => {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  
  const handleSubmit = async (e) => {
    e.preventDefault();
    // Login logic
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <input type="email" value={email} onChange={(e) => setEmail(e.target.value)} />
      <input type="password" value={password} onChange={(e) => setPassword(e.target.value)} />
      <button type="submit">Login</button>
    </form>
  );
};
"""

CONSTANT_REVISED_FRONTEND_CODE = """// React Frontend Code (Revised with MFA)
import React, { useState } from 'react';

export const LoginForm = () => {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [mfaCode, setMfaCode] = useState('');
  const [showMFA, setShowMFA] = useState(false);
  
  const handleSubmit = async (e) => {
    e.preventDefault();
    const result = await login(email, password);
    if (result.requiresMFA) setShowMFA(true);
  };
  
  return showMFA ? (
    <MFAInput value={mfaCode} onChange={setMfaCode} />
  ) : (
    <form onSubmit={handleSubmit}>
      <input type="email" value={email} onChange={(e) => setEmail(e.target.value)} required />
      <input type="password" value={password} onChange={(e) => setPassword(e.target.value)} required minLength={8} />
      <button type="submit">Login</button>
    </form>
  );
};
"""

CONSTANT_BACKEND_CODE = """# FastAPI Backend Code
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, EmailStr
from passlib.context import CryptContext
import jwt

app = FastAPI()
pwd_context = CryptContext(schemes=["bcrypt"])

class UserCreate(BaseModel):
    email: EmailStr
    password: str

@app.post("/api/auth/register")
async def register(user: UserCreate):
    hashed_password = pwd_context.hash(user.password)
    return {"message": "User registered successfully"}

@app.post("/api/auth/login")
async def login(user: UserCreate):
    token = jwt.encode({"email": user.email}, "secret", algorithm="HS256")
    return {"access_token": token}
"""

CONSTANT_REVISED_BACKEND_CODE = """# FastAPI Backend Code (Revised with Security)
from fastapi import FastAPI, HTTPException, status
from pydantic import BaseModel, EmailStr, validator
from passlib.context import CryptContext
from datetime import datetime, timedelta
import jwt
import secrets

app = FastAPI()
pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")
SECRET_KEY = secrets.token_urlsafe(32)

class UserCreate(BaseModel):
    email: EmailStr
    password: str
    
    @validator('password')
    def validate_password(cls, v):
        if len(v) < 8:
            raise ValueError('Password must be at least 8 characters')
        return v

def create_access_token(data: dict, expires_delta: timedelta = None):
    to_encode = data.copy()
    expire = datetime.utcnow() + (expires_delta or timedelta(minutes=15))
    to_encode.update({"exp": expire})
    return jwt.encode(to_encode, SECRET_KEY, algorithm="HS256")

@app.post("/api/auth/register", status_code=status.HTTP_201_CREATED)
async def register(user: UserCreate):
    hashed_password = pwd_context.hash(user.password)
    return {"message": "User registered successfully"}

@app.post("/api/auth/login")
async def login(user: UserCreate):
    access_token = create_access_token(data={"sub": user.email}, expires_delta=timedelta(minutes=30))
    return {"access_token": access_token, "token_type": "bearer"}
"""

CONSTANT_SECURITY_REVIEW = [
    {"review_id": "SEC-001", "vulnerability": "Hardcoded Secret Key", "severity": "critical", "description": "JWT secret key is hardcoded", "recommendation": "Use environment variables", "affected_code": 'SECRET_KEY = "secret"', "cwe_id": "CWE-798", "owasp_category": "A02:2021"},
    {"review_id": "SEC-002", "vulnerability": "Weak Password Policy", "severity": "medium", "description": "No password complexity requirements", "recommendation": "Implement password validation", "affected_code": "password: str", "cwe_id": "CWE-521", "owasp_category": "A07:2021"}
]

CONSTANT_TEST_CASES = [
    {"test_id": "TC-001", "description": "Test user registration with valid data", "steps": ["POST /api/auth/register", "Include valid email and password", "Verify 201 status"], "expected_result": "User created", "status": "draft", "test_type": "integration", "priority": "high"},
    {"test_id": "TC-002", "description": "Test user login with valid credentials", "steps": ["POST /api/auth/login", "Include valid credentials", "Verify JWT token"], "expected_result": "Token returned", "status": "draft", "test_type": "integration", "priority": "high"},
    {"test_id": "TC-003", "description": "Test login with invalid credentials", "steps": ["POST /api/auth/login", "Include invalid password", "Verify 401 status"], "expected_result": "Authentication error", "status": "draft", "test_type": "integration", "priority": "high"}
]

CONSTANT_REVISED_TEST_CASES = [
    {"test_id": "TC-001", "description": "Test user registration with valid data", "steps": ["POST /api/auth/register", "Include valid email and strong password", "Verify 201 status", "Verify user in database"], "expected_result": "User created and retrievable", "status": "ready", "test_type": "integration", "priority": "high"},
    {"test_id": "TC-002", "description": "Test registration with weak password", "steps": ["POST /api/auth/register", "Include weak password (< 8 chars)", "Verify 422 status"], "expected_result": "Validation error", "status": "ready", "test_type": "integration", "priority": "high"}
]

CONSTANT_QA_TESTING_RESULTS = {
    "test_results": [
        {"test_id": "TC-001", "status": "passed", "execution_time": 0.45, "error_message": None},
        {"test_id": "TC-002", "status": "passed", "execution_time": 0.32, "error_message": None},
        {"test_id": "TC-003", "status": "passed", "execution_time": 0.28, "error_message": None}
    ],
    "summary": {"total_tests": 3, "passed": 3, "failed": 0, "pass_percentage": 100.0}
}

CONSTANT_DEPLOYMENT_STEPS = """# Deployment Guide

## Prerequisites
- Docker and Docker Compose
- Python 3.11+
- Node.js 18+
- Redis server

## Local Development
```bash
git clone <repo-url>
cd sdlc-copilot
pip install -r requirements.txt
uvicorn app:app --reload
```

## Docker Deployment
```bash
docker-compose up --build -d
```

## Production Deployment
### Railway
1. Connect GitHub repository
2. Set environment variables
3. Deploy automatically on push

## Environment Variables
- DATABASE_URL
- REDIS_URL
- JWT_SECRET
- GOOGLE_API_KEY
- ANTHROPIC_API_KEY
"""
```

---

### `docker-compose.yml`

```yaml
version: '3.8'

services:
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    command: redis-server --appendonly yes
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    ports:
      - "8000:8000"
    environment:
      - PROJECT_ENVIRONMENT=${PROJECT_ENVIRONMENT:-development}
      - REDIS_HOST=redis
      - REDIS_PORT=6379
      - GROQ_API_KEY=${GROQ_API_KEY}
      - GOOGLE_API_KEY=${GOOGLE_API_KEY}
      - ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
      - LANGSMITH_API_KEY=${LANGSMITH_API_KEY}
      - LANGSMITH_PROJECT=${LANGSMITH_PROJECT:-sdlc-copilot}
      - LANGSMITH_TRACING=${LANGSMITH_TRACING:-true}
      - METRICS_ENABLED=true
    depends_on:
      redis:
        condition: service_healthy
    restart: unless-stopped

  prometheus:
    image: prom/prometheus:v2.47.0
    ports:
      - "9090:9090"
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml
      - ./monitoring/alerting_rules.yml:/etc/prometheus/alerting_rules.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--web.enable-lifecycle'
    depends_on:
      - backend

  grafana:
    image: grafana/grafana:10.1.0
    ports:
      - "3001:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
      - GF_USERS_ALLOW_SIGN_UP=false
    volumes:
      - grafana_data:/var/lib/grafana
      - ./monitoring/grafana/dashboards:/etc/grafana/provisioning/dashboards
    depends_on:
      - prometheus

volumes:
  redis_data:
  prometheus_data:
  grafana_data:
```

---

### `monitoring/prometheus.yml`

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

alerting:
  alertmanagers:
    - static_configs:
        - targets: []

rule_files:
  - "alerting_rules.yml"

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'sdlc-copilot'
    static_configs:
      - targets: ['backend:8000']
    metrics_path: '/metrics'
    scrape_interval: 10s
```

---

### `monitoring/alerting_rules.yml`

```yaml
groups:
  - name: sdlc_copilot_alerts
    rules:
      - alert: HighErrorRate
        expr: rate(sdlc_copilot_errors_total[5m]) > 0.1
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High error rate detected"
          description: "Error rate is {{ $value }} errors/second"

      - alert: HighLatency
        expr: histogram_quantile(0.95, rate(sdlc_copilot_request_latency_seconds_bucket[5m])) > 5
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High request latency"
          description: "95th percentile latency is {{ $value }}s"

      - alert: LLMAPIErrors
        expr: rate(sdlc_copilot_llm_requests_total{status="error"}[5m]) > 0.05
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "LLM API errors detected"
          description: "LLM error rate is {{ $value }} errors/second"

      - alert: WebSocketConnectionsDrop
        expr: delta(sdlc_copilot_websocket_connections[5m]) < -10
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "WebSocket connections dropping"
          description: "Lost {{ $value }} connections in 5 minutes"
```

---

### `README.md`

```markdown
# SDLC Copilot

AI-powered Software Development Life Cycle automation with real-time updates and monitoring.

## Features

- 🤖 Multi-Agent LangGraph Workflow
- 🔄 Human-in-the-Loop Approvals
- 📡 Real-time WebSocket Updates
- 📊 Prometheus Metrics & Grafana Dashboards
- 🔒 Security Reviews with OWASP Compliance
- 🧪 Automated QA Testing

## Quick Start

```bash
# Clone and setup
git clone <repository-url>
cd sdlc-copilot
cp backend/.env.example backend/.env
# Edit .env with your API keys

# Run with Docker
docker-compose up --build

# Access
# API: http://localhost:8000
# Docs: http://localhost:8000/docs
# Prometheus: http://localhost:9090
# Grafana: http://localhost:3001 (admin/admin)
```

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/health` | GET | Health check |
| `/ws/{session_id}` | WS | WebSocket connection |
| `/stories/generate` | POST | Generate user stories |
| `/stories/review/{id}` | POST | Review user stories |
| `/documents/functional/generate/{id}` | POST | Get functional docs |
| `/documents/functional/review/{id}` | POST | Review functional docs |
| `/documents/technical/generate/{id}` | POST | Get technical docs |
| `/documents/technical/review/{id}` | POST | Review technical docs |
| `/code/frontend/generate/{id}` | POST | Get frontend code |
| `/code/frontend/review/{id}` | POST | Review frontend code |
| `/code/backend/generate/{id}` | POST | Get backend code |
| `/code/backend/review/{id}` | POST | Review backend code |
| `/security/review/get/{id}` | GET | Get security review |
| `/security/review/review/{id}` | POST | Review security findings |
| `/test/cases/get/{id}` | GET | Get test cases |
| `/test/cases/review/{id}` | POST | Review test cases |
| `/qa/testing/get/{id}` | GET | Get QA results |
| `/deployment/get/{id}` | GET | Get deployment steps |

## License

MIT
```

---

## Testing Instructions

```bash
# Install dependencies
cd backend
pip install -r requirements.txt

# Run tests
pytest tests/ -v

# Run with coverage
pytest tests/ -v --cov=src --cov-report=html

# Integration test
docker-compose up -d
curl http://localhost:8000/health
curl http://localhost:8000/metrics
```

---

## Environment Variables

See `backend/.env.example` for all required variables.

---

## Troubleshooting

### Common Issues

**"Session not found"**
- Ensure Redis is running
- Check `REDIS_HOST` and `REDIS_PORT`

**API Rate Limits**
- Verify API keys have sufficient quota
- Check LangSmith for tracing errors

**WebSocket Connection Issues**
- Check CORS configuration
- Verify session_id is valid

### Debug Mode

```bash
export PROJECT_ENVIRONMENT=development
uvicorn app:app --reload --log-level debug
```

---

## Subdirectory Instructions

Place additional AGENTS.md files in subdirectories:
- `backend/AGENTS.md` — Backend-specific conventions
- `frontend/AGENTS.md` — Frontend-specific conventions

---

## Compatibility

| Tool | Support |
|------|---------|
| Cursor | ✅ Full |
| GitHub Copilot | ✅ Full |
| Windsurf | ✅ Full |
| Zed | ✅ Full |
| OpenAI Codex | ✅ Full |
| Google Jules | ✅ Full |
| Claude Code | ⚠️ Copy to CLAUDE.md |

**Claude Code Users:**
```bash
cp AGENTS.md CLAUDE.md
```
