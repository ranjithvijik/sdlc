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

**Description:** An AI-powered Software Development Life Cycle (SDLC) multi-agent platform using LangGraph to automate and assist in writing requirements, design documents, code, security reviews, test cases, and deployment steps.

**Core Problem:** Traditional software development lifecycles are slow and require massive manual handoffs between product, design, engineering, QA, and security teams.

**Target Users:**
- **Product Managers:** To generate agile user stories and functional specs.
- **Software Engineers:** To scaffold frontend/backend code and architecture.
- **QA / SecOps:** To generate test cases, run QA simulations, and review security vulnerabilities.

**Core Features:**
1. LangGraph state-machine workflow orchestrating specialized LLM agents.
2. Multi-model support (Gemini 2.0 Flash, Groq Qwen-2.5-32b, Anthropic Claude 3.5 Sonnet).
3. Human-in-the-loop approval and feedback system at every node.
4. FastAPI backend with Redis for session and state management.

**Monetization:** Freemium SaaS model with usage-based pricing for API calls and premium features.

### Success Criteria
- [ ] User can submit project requirements and receive generated user stories
- [ ] User can review and provide feedback at each SDLC stage
- [ ] Complete workflow from requirements → deployment steps works end-to-end
- [ ] Human-in-the-loop approval gates function correctly
- [ ] Redis session management persists state across requests

---

## Tech Stack

| Layer | Technology | Version | Purpose |
|-------|------------|---------|---------|
| Backend | Python FastAPI | 0.109+ | REST API Server |
| Workflow Engine | LangGraph | 0.2+ | Multi-agent orchestration |
| LLM - Primary | Google Gemini | 2.0 Flash | User stories, test cases, QA |
| LLM - Documents | Groq Qwen | 2.5-32b | Functional/Technical docs |
| LLM - Code | Anthropic Claude | 3.5 Sonnet | Frontend/Backend code generation |
| Session Store | Redis | 7.x | State & session management |
| Observability | LangSmith | Latest | LLM tracing & debugging |
| Container | Docker | Latest | Deployment |
| Validation | Pydantic | 2.5+ | Request/Response schemas |

---

## Project Structure

```
sdlc-copilot/
├── AGENTS.md                           # This file
├── README.md                           # Human documentation
├── docker-compose.yml                  # Container orchestration
├── Dockerfile                          # Backend container
├── .env.example                        # Environment template
├── .gitignore                          # Git ignore rules
├── requirements.txt                    # Python dependencies
├── app.py                              # FastAPI application entry
│
├── src/
│   └── sdlccopilot/
│       ├── __init__.py
│       ├── main.py                     # Application bootstrap
│       ├── logger.py                   # Logging configuration
│       │
│       ├── graph/
│       │   ├── __init__.py
│       │   └── sdlc_graph.py           # LangGraph workflow builder
│       │
│       ├── states/
│       │   ├── __init__.py
│       │   ├── sdlc.py                 # Main SDLC state
│       │   ├── story.py                # User story models
│       │   ├── security.py             # Security review models
│       │   ├── testcase.py             # Test case models
│       │   └── qa.py                   # QA testing models
│       │
│       ├── nodes/
│       │   ├── __init__.py
│       │   ├── user_story_nodes.py     # User story generation
│       │   ├── functional_document_nodes.py
│       │   ├── technical_document_nodes.py
│       │   ├── development_nodes.py    # Frontend/Backend code
│       │   ├── security_review_nodes.py
│       │   ├── test_cases_nodes.py
│       │   ├── qa_testing_nodes.py
│       │   └── deployment_nodes.py
│       │
│       ├── helpers/
│       │   ├── __init__.py
│       │   ├── user_story.py           # User story LLM helpers
│       │   ├── document.py             # Document generation helpers
│       │   ├── code.py                 # Code generation helpers
│       │   ├── security_review.py      # Security review helpers
│       │   ├── test_case.py            # Test case helpers
│       │   ├── qa_testing.py           # QA testing helpers
│       │   └── deployment.py           # Deployment helpers
│       │
│       ├── llms/
│       │   ├── __init__.py
│       │   ├── gemini.py               # Google Gemini wrapper
│       │   ├── groq.py                 # Groq wrapper
│       │   └── anthropic.py            # Anthropic wrapper
│       │
│       ├── utils/
│       │   ├── __init__.py
│       │   └── constants.py            # Development constants
│       │
│       ├── requests.py                 # Pydantic request models
│       └── responses.py                # Pydantic response models
│
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   ├── test_api.py
│   └── test_workflow.py
│
└── deploy/
    ├── railway.json
    ├── render.yaml
    └── fly.toml
```

---

## Architecture Diagrams

### System Architecture

```mermaid
graph TB
    subgraph Client
        UI[Web Client / API Consumer]
    end
    
    subgraph Backend["FastAPI Backend"]
        API[FastAPI Server]
        REDIS[(Redis Session Store)]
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
    
    subgraph Observability
        LANGSMITH[LangSmith Tracing]
    end
    
    UI -->|REST API| API
    API --> REDIS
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
    
    Agents --> LANGSMITH
```

### SDLC Workflow State Machine

```mermaid
flowchart TD
    START((Start)) --> A[process_project_requirements]
    A --> B[generate_user_stories]
    B --> C[review_user_stories]
    C -->|__interrupt = before| C
    C -->|feedback| D[revised_user_stories]
    D --> C
    C -->|approved| E[create_functional_documents]
    E --> F[review_functional_documents]
    F -->|__interrupt = before| F
    F -->|feedback| G[revised_functional_documents]
    G --> F
    F -->|approved| H[create_technical_documents]
    H --> I[review_technical_documents]
    I -->|__interrupt = before| I
    I -->|feedback| J[revised_technical_documents]
    J --> I
    I -->|approved| K[generate_frontend_code]
    K --> L[review_frontend_code]
    L -->|__interrupt = before| L
    L -->|feedback| M[fix_frontend_code]
    M --> L
    L -->|approved| N[generate_backend_code]
    N --> O[review_backend_code]
    O -->|__interrupt = before| O
    O -->|feedback| P[fix_backend_code]
    P --> O
    O -->|approved| Q[generate_security_reviews]
    Q --> R[security_review]
    R -->|__interrupt = before| R
    R -->|feedback| S[fix_code_after_security_review]
    S --> O
    R -->|approved| T[generate_test_cases]
    T --> U[test_cases_review]
    U -->|__interrupt = before| U
    U -->|feedback| V[revised_test_cases]
    V --> U
    U -->|approved| W[perform_qa_testing]
    W -->|failed| X[fix_code_after_qa_testing]
    X --> O
    W -->|passed| Y[generate_deployment_steps]
    Y --> END((End))
```

### Database ERD (Session State)

```mermaid
erDiagram
    SESSION ||--|| SDLC_STATE : contains
    SESSION {
        string session_id PK
        json state_data
        datetime created_at
        datetime updated_at
        int ttl
    }
    SDLC_STATE ||--o{ USER_STORY : has
    SDLC_STATE ||--o| FUNCTIONAL_DOC : has
    SDLC_STATE ||--o| TECHNICAL_DOC : has
    SDLC_STATE ||--o| FRONTEND_CODE : has
    SDLC_STATE ||--o| BACKEND_CODE : has
    SDLC_STATE ||--o{ SECURITY_REVIEW : has
    SDLC_STATE ||--o{ TEST_CASE : has
    SDLC_STATE ||--o| QA_TESTING : has
    SDLC_STATE ||--o| DEPLOYMENT : has
    
    SDLC_STATE {
        json project_requirements
        int revised_count
        string user_story_status
        string functional_status
        string technical_status
        string frontend_status
        string backend_status
        string security_reviews_status
        string test_cases_status
        string qa_testing_status
        string deployment_status
    }
    
    USER_STORY {
        string story_id
        string title
        string description
        string acceptance_criteria
        string priority
    }
    
    SECURITY_REVIEW {
        string review_id
        string vulnerability
        string severity
        string recommendation
    }
    
    TEST_CASE {
        string test_id
        string description
        json steps
        string status
    }
```

### API Flow Sequence

```mermaid
sequenceDiagram
    participant Client
    participant FastAPI
    participant Redis
    participant LangGraph
    participant LLM
    
    Client->>FastAPI: POST /stories/generate
    FastAPI->>LangGraph: Initialize workflow
    LangGraph->>LLM: Generate user stories
    LLM-->>LangGraph: User stories response
    LangGraph-->>FastAPI: State with stories
    FastAPI->>Redis: Store session
    FastAPI-->>Client: UserStoriesResponse
    
    Note over Client,LLM: Human reviews stories
    
    Client->>FastAPI: POST /stories/review/{session_id}
    FastAPI->>Redis: Get session
    FastAPI->>LangGraph: Update state with feedback
    alt Approved
        LangGraph->>LLM: Generate functional docs
        LLM-->>LangGraph: Functional docs
    else Feedback
        LangGraph->>LLM: Revise user stories
        LLM-->>LangGraph: Revised stories
    end
    LangGraph-->>FastAPI: Updated state
    FastAPI->>Redis: Update session
    FastAPI-->>Client: Updated response
```

---

## Development Environment

### Prerequisites
- Python 3.11+
- Redis 7.x
- Docker & Docker Compose (optional)

### Local Setup

```bash
# Clone repository
git clone <repository-url>
cd sdlc-copilot

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Linux/Mac
# or
.\venv\Scripts\activate  # Windows

# Install dependencies
pip install -r requirements.txt

# Copy environment template
cp .env.example .env

# Edit .env with your API keys
nano .env

# Start Redis (if not using Docker)
redis-server

# Run the application
uvicorn app:app --reload --host 0.0.0.0 --port 8000
```

### Docker Setup

```bash
# Build and run with Docker Compose
docker-compose up --build

# Or build individually
docker build -t sdlc-copilot .
docker run -p 8000:8000 --env-file .env sdlc-copilot
```

---

## File Contents

**AGENT INSTRUCTION:** Create each file below at the specified path with the exact content provided. Do not modify, truncate, or summarize.

---

### `requirements.txt`

```
fastapi==0.109.0
uvicorn[standard]==0.27.0
pydantic==2.5.3
python-dotenv==1.0.0
redis==5.0.1
httpx==0.26.0
langchain==0.3.14
langchain-core==0.3.28
langchain-google-genai==2.0.8
langchain-groq==0.2.2
langchain-anthropic==0.3.1
langgraph==0.2.60
langsmith==0.2.10
pytest==7.4.4
pytest-asyncio==0.23.3
```

---

### `.env.example`

```bash
# Application
PROJECT_ENVIRONMENT=development

# Redis Configuration
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=

# LLM API Keys
GROQ_API_KEY=gsk_your_groq_api_key_here
GOOGLE_API_KEY=your_google_api_key_here
ANTHROPIC_API_KEY=sk-ant-your_anthropic_api_key_here

# LangSmith Observability
LANGSMITH_API_KEY=lsv2_your_langsmith_api_key_here
LANGSMITH_PROJECT=sdlc-copilot
LANGSMITH_TRACING=true
```

---

### `.gitignore`

```
# Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
venv/
ENV/
.venv/

# Environment
.env
.env.local

# IDE
.idea/
.vscode/
*.swp
*.swo

# Testing
.pytest_cache/
.coverage
htmlcov/

# Docker
*.log

# OS
.DS_Store
Thumbs.db
```

---

### `Dockerfile`

```dockerfile
FROM python:3.11-slim

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y \
    gcc \
    && rm -rf /var/lib/apt/lists/*

# Copy requirements first for caching
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY . .

# Expose port
EXPOSE 8000

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:8000/health || exit 1

# Run application
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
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
      context: .
      dockerfile: Dockerfile
    ports:
      - "8000:8000"
    environment:
      - PROJECT_ENVIRONMENT=${PROJECT_ENVIRONMENT:-development}
      - REDIS_HOST=redis
      - REDIS_PORT=6379
      - REDIS_PASSWORD=
      - GROQ_API_KEY=${GROQ_API_KEY}
      - GOOGLE_API_KEY=${GOOGLE_API_KEY}
      - ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
      - LANGSMITH_API_KEY=${LANGSMITH_API_KEY}
      - LANGSMITH_PROJECT=${LANGSMITH_PROJECT:-sdlc-copilot}
      - LANGSMITH_TRACING=${LANGSMITH_TRACING:-true}
    depends_on:
      redis:
        condition: service_healthy
    volumes:
      - .:/app
    restart: unless-stopped

volumes:
  redis_data:
```

---

### `app.py`

```python
from fastapi import FastAPI, HTTPException, Depends, Request
from fastapi.middleware.cors import CORSMiddleware
from langchain_core.messages import HumanMessage
from pydantic import BaseModel
from uuid import uuid4
from src.sdlccopilot.requests import ProjectRequirementsRequest, OwnerFeedbackRequest
from src.sdlccopilot.responses import (
    UserStoriesResponse, 
    DesignDocumentsResponse, 
    CodeResponse, 
    SecurityReviewResponse, 
    TestCasesResponse, 
    QATestingResponse, 
    DeploymentResponse
)
from src.sdlccopilot.graph.sdlc_graph import SDLCGraphBuilder
from src.sdlccopilot.logger import logging
from redis import Redis
import os
import httpx
import json
from typing import Optional, Dict, Any
from contextlib import asynccontextmanager
from fastapi.responses import JSONResponse
import time

from dotenv import load_dotenv
load_dotenv()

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


class ApplicationState:
    """Application state management for lifecycle resources."""
    
    def __init__(self):
        self.redis: Optional[Redis] = None
        self.http_client: Optional[httpx.AsyncClient] = None
        self.sdlc_workflow = None

    async def initialize(self):
        """Initialize application resources."""
        redis_kwargs = {
            "host": REDIS_HOST,
            "port": REDIS_PORT,
            "decode_responses": True,
        }
        if REDIS_PASSWORD:
            redis_kwargs["password"] = REDIS_PASSWORD
            redis_kwargs["username"] = "default"
        
        self.redis = Redis(**redis_kwargs)
        self.http_client = httpx.AsyncClient()
        sdlc_graph_builder = SDLCGraphBuilder()
        self.sdlc_workflow = sdlc_graph_builder.build()
        logging.info("Application state initialized successfully")

    async def shutdown(self):
        """Cleanup application resources."""
        if self.http_client:
            await self.http_client.aclose()
        if self.redis:
            self.redis.close()
        logging.info("Application state shutdown complete")


app = FastAPI(
    title="SDLC Copilot API",
    description="API for managing the Software Development Life Cycle process with AI-powered multi-agent automation",
    version="1.0.0",
    docs_url="/docs",
    redoc_url="/redoc"
)


@app.on_event("startup")
async def startup_event():
    """Initialize application on startup."""
    app.state.app_state = ApplicationState()
    await app.state.app_state.initialize()


@app.on_event("shutdown")
async def shutdown_event():
    """Cleanup on shutdown."""
    await app.state.app_state.shutdown()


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


async def get_http_client() -> httpx.AsyncClient:
    return app.state.app_state.http_client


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


# Response Models
class ServerStatusResponse(BaseModel):
    status: str
    message: str


# Custom Exception
class SDLCException(HTTPException):
    def __init__(self, status_code: int, detail: str):
        super().__init__(status_code=status_code, detail=detail)
        logging.error(f"SDLC Error: {detail}")


# Session Validator
def session_validator(session_id: str, redis: Redis, current_node: str):
    """Validate session state for the current workflow node."""
    session = redis.get(session_id)
    if session is None:
        raise HTTPException(status_code=404, detail="Session not found")

    session_data = json.loads(session)
    
    validation_rules = {
        "user_story_review": {
            "check": lambda d: d.get("user_story_status") != "completed" and d.get("user_story_status") == "pending_approval",
            "error_completed": "User stories are already completed",
            "error_not_ready": "User stories are not pending approval"
        },
        "functional_generate": {
            "check": lambda d: d.get("user_story_status") == "completed",
            "error_not_ready": "User stories are not completed"
        },
        "functional_review": {
            "check": lambda d: d.get("functional_status") != "completed" and d.get("functional_status") == "pending_approval",
            "error_completed": "Functional documents are already completed",
            "error_not_ready": "Functional documents are not pending approval"
        },
        "technical_generate": {
            "check": lambda d: d.get("functional_status") == "completed",
            "error_not_ready": "Functional documents are not completed"
        },
        "technical_review": {
            "check": lambda d: d.get("technical_status") != "completed" and d.get("technical_status") == "pending_approval",
            "error_completed": "Technical documents are already completed",
            "error_not_ready": "Technical documents are not pending approval"
        },
        "frontend_generate": {
            "check": lambda d: d.get("technical_status") == "completed",
            "error_not_ready": "Technical documents are not completed"
        },
        "frontend_review": {
            "check": lambda d: d.get("frontend_status") != "completed" and d.get("frontend_status") == "pending_approval",
            "error_completed": "Frontend code is already completed",
            "error_not_ready": "Frontend code is not pending approval"
        },
        "backend_generate": {
            "check": lambda d: d.get("frontend_status") == "completed",
            "error_not_ready": "Frontend code is not completed"
        },
        "backend_review": {
            "check": lambda d: d.get("backend_status") != "completed" and d.get("backend_status") == "pending_approval",
            "error_completed": "Backend code is already completed",
            "error_not_ready": "Backend code is not pending approval"
        },
        "security_review": {
            "check": lambda d: d.get("backend_status") == "completed",
            "error_not_ready": "Backend code is not completed"
        },
        "test_cases_generate": {
            "check": lambda d: d.get("backend_status") == "completed",
            "error_not_ready": "Backend code is not completed"
        },
        "test_cases_review": {
            "check": lambda d: d.get("test_cases_status") != "completed",
            "error_completed": "Test cases are already completed"
        },
        "qa_testing": {
            "check": lambda d: d.get("test_cases_status") == "completed",
            "error_not_ready": "Test cases are not completed"
        },
        "deployment": {
            "check": lambda d: d.get("qa_testing_status") in ["passed", "completed"],
            "error_not_ready": "QA testing is not completed"
        }
    }
    
    if current_node in validation_rules:
        rule = validation_rules[current_node]
        if not rule["check"](session_data):
            error_msg = rule.get("error_not_ready", "Invalid state for this operation")
            raise HTTPException(status_code=400, detail=error_msg)
    
    return session_data


# Health Check Endpoints
@app.get("/health")
async def health_check():
    """Health check endpoint."""
    return {
        "status": "healthy",
        "timestamp": time.time(),
        "version": "1.0.0"
    }


@app.get("/status", response_model=ServerStatusResponse)
async def get_server_status():
    """Get server status."""
    return ServerStatusResponse(
        status="OK",
        message="Server is up and running..."
    )


# User Stories Endpoints
@app.post("/stories/generate", response_model=UserStoriesResponse)
async def generate_user_stories(
    request: ProjectRequirementsRequest,
    redis: Redis = Depends(get_redis),
    sdlc_workflow = Depends(get_sdlc_workflow)
):
    """Generate user stories from project requirements."""
    logging.info(f"Generating user stories for project: {request.title}")
    session_id = str(uuid4())
    
    try:
        project_requirements = {
            "title": request.title,
            "description": request.description,
            "requirements": request.requirements
        }

        initial_story_state = {
            "project_requirements": project_requirements,
            "user_stories": [],
            "user_story_messages": HumanMessage(content=f"{project_requirements}"),
            "status": "in_progress",
            "owner_feedback": "",
            "review_count": 0
        }

        state = None
        thread = {"configurable": {"thread_id": session_id}}
        for event in sdlc_workflow.stream(initial_story_state, thread, stream_mode="values"):
            state = event

        user_story_status = "completed" if state["user_story_status"] == 'approved' else state["user_story_status"]
        user_story = state["user_stories"]
        user_story_messages = [serialize_message(msg) for msg in state["user_story_messages"]]

        session_data = {
            "project_requirements": project_requirements,
            "user_stories": user_story,
            "user_story_status": user_story_status,
            "user_story_messages": user_story_messages
        }
                
        redis.set(session_id, json.dumps(session_data))
        logging.info(f"User stories generated successfully for session: {session_id}")

        return UserStoriesResponse(
            session_id=session_id,
            project_requirements=project_requirements,
            status=user_story_status,
            user_stories=user_story,
            message=user_story_messages
        )

    except Exception as e:
        logging.error(f"Error generating user stories: {str(e)}")
        raise SDLCException(status_code=500, detail=str(e))


@app.post("/stories/review/{session_id}", response_model=UserStoriesResponse)
async def review_user_stories(
    session_id: str,
    request: OwnerFeedbackRequest,
    redis: Redis = Depends(get_redis),
    sdlc_workflow = Depends(get_sdlc_workflow)
):
    """Review and provide feedback on user stories."""
    logging.info(f"Reviewing user stories for session: {session_id}")
    feedback = request.feedback
    session_data = session_validator(session_id, redis, "user_story_review")
    
    try:
        thread = {"configurable": {"thread_id": session_id}}
        sdlc_state = sdlc_workflow.get_state(thread)
        logging.debug(f"Next node to call: {sdlc_state.next}")

        sdlc_workflow.update_state(thread, {"user_story_messages": HumanMessage(content=feedback)})

        sdlc_state = None
        for event in sdlc_workflow.stream(None, thread, stream_mode="values"):
            sdlc_state = event
            
        logging.debug(f"Updated state: {sdlc_state}")
        user_story_status = "completed" if sdlc_state["user_story_status"] == 'approved' else sdlc_state["user_story_status"]
        user_story = sdlc_state["user_stories"]
        user_story_messages = [serialize_message(msg) for msg in sdlc_state["user_story_messages"]]
        
        logging.debug(f"User story status: {user_story_status}")
        
        if user_story_status == "completed":
            functional_documents = sdlc_state["functional_documents"]
            functional_status = sdlc_state["functional_status"]
            functional_messages = [serialize_message(msg) for msg in sdlc_state["functional_messages"]]

        session_data = {
            **session_data,
            "user_stories": user_story,
            "user_story_status": user_story_status,
            "user_story_messages": user_story_messages,
            "functional_documents": functional_documents if user_story_status == "completed" else None,
            "functional_status": functional_status if user_story_status == "completed" else None,
            "functional_messages": functional_messages if user_story_status == "completed" else None
        }
        
        redis.set(session_id, json.dumps(session_data))
        logging.info(f"User stories reviewed successfully for session: {session_id}")

        return UserStoriesResponse(
            session_id=session_id,
            project_requirements=session_data["project_requirements"],
            status=user_story_status,
            user_stories=user_story,
            message=user_story_messages
        )

    except Exception as e:
        logging.error(f"Error reviewing user stories: {str(e)}")
        raise SDLCException(status_code=500, detail=str(e))


# Functional Documents Endpoints
@app.post("/documents/functional/generate/{session_id}", response_model=DesignDocumentsResponse)
async def create_functional_design_documents(
    session_id: str,
    redis: Redis = Depends(get_redis)
):
    """Get generated functional design documents."""
    logging.info(f"Generating functional design documents for session: {session_id}")
    session_data = session_validator(session_id, redis, "functional_generate")
    
    try:
        functional_status = session_data["functional_status"]
        functional_documents = session_data["functional_documents"]
        functional_messages = session_data["functional_messages"]

        logging.info(f"Functional documents generated successfully for session: {session_id}")

        return DesignDocumentsResponse.model_construct(
            session_id=session_id,
            document_type="functional",
            status=functional_status,
            document=functional_documents,
            messages=functional_messages
        )

    except Exception as e:
        logging.error(f"Error generating functional documents: {str(e)}")
        raise SDLCException(status_code=500, detail=str(e))


@app.post("/documents/functional/review/{session_id}", response_model=DesignDocumentsResponse)
async def review_functional_design_documents(
    session_id: str,
    request: OwnerFeedbackRequest,
    redis: Redis = Depends(get_redis),
    sdlc_workflow = Depends(get_sdlc_workflow)
):
    """Review and provide feedback on functional design documents."""
    logging.info(f"Reviewing functional design documents for session: {session_id}")
    feedback = request.feedback
    session_data = session_validator(session_id, redis, "functional_review")
    
    try:
        thread = {"configurable": {"thread_id": session_id}}
        sdlc_state = sdlc_workflow.get_state(thread)
        logging.debug(f"Next node to call: {sdlc_state.next}")
        
        sdlc_workflow.update_state(thread, {"functional_messages": HumanMessage(content=feedback)})
        sdlc_state = None
        for event in sdlc_workflow.stream(None, thread, stream_mode="values"):
            sdlc_state = event
            
        logging.debug(f"Functional document state: {sdlc_state}")
        
        functional_status = "completed" if sdlc_state["functional_status"] == 'approved' else sdlc_state["functional_status"]
        functional_messages = [serialize_message(msg) for msg in sdlc_state["functional_messages"]]

        if functional_status == "completed":
            technical_documents = sdlc_state["technical_documents"]
            technical_status = sdlc_state["technical_status"]
            technical_messages = [serialize_message(msg) for msg in sdlc_state["technical_messages"]]
            
        session_data = {
            **session_data,
            "functional_documents": sdlc_state["functional_documents"],
            "functional_messages": functional_messages,
            "functional_status": functional_status,
            "technical_documents": technical_documents if functional_status == "completed" else None,
            "technical_messages": technical_messages if functional_status == "completed" else None,
            "technical_status": technical_status if functional_status == "completed" else None,
        }
        
        redis.set(session_id, json.dumps(session_data))
        logging.info(f"Functional documents reviewed successfully for session: {session_id}")

        return DesignDocumentsResponse.model_construct(
            session_id=session_id,
            document_type="functional",
            status=functional_status,
            document=sdlc_state["functional_documents"],
            messages=functional_messages
        )

    except Exception as e:
        logging.error(f"Error reviewing functional documents: {str(e)}")
        raise SDLCException(status_code=500, detail=str(e))


# Technical Documents Endpoints
@app.post("/documents/technical/generate/{session_id}", response_model=DesignDocumentsResponse)
async def create_technical_design_documents(
    session_id: str,
    redis: Redis = Depends(get_redis)
):
    """Get generated technical design documents."""
    logging.info(f"Generating technical design documents for session: {session_id}")
    session_data = session_validator(session_id, redis, "technical_generate")
    
    try:
        technical_status = session_data["technical_status"]
        technical_documents = session_data["technical_documents"]
        technical_messages = session_data["technical_messages"]
        
        logging.info(f"Technical documents generated successfully for session: {session_id}")
        
        return DesignDocumentsResponse.model_construct(
            session_id=session_id,
            document_type="technical",
            status=technical_status,
            document=technical_documents,
            messages=technical_messages
        )

    except Exception as e:
        logging.error(f"Error generating technical documents: {str(e)}")
        raise SDLCException(status_code=500, detail=str(e))


@app.post("/documents/technical/review/{session_id}", response_model=DesignDocumentsResponse)
async def review_technical_design_documents(
    session_id: str,
    request: OwnerFeedbackRequest,
    redis: Redis = Depends(get_redis),
    sdlc_workflow = Depends(get_sdlc_workflow)
):
    """Review and provide feedback on technical design documents."""
    logging.info(f"Reviewing technical design documents for session: {session_id}")
    feedback = request.feedback
    session_data = session_validator(session_id, redis, "technical_review")
    
    try:
        thread = {"configurable": {"thread_id": session_id}}
        sdlc_state = sdlc_workflow.get_state(thread)
        logging.debug(f"Next node to call: {sdlc_state.next}")

        sdlc_workflow.update_state(thread, {"technical_messages": HumanMessage(content=feedback)})

        sdlc_state = None
        for event in sdlc_workflow.stream(None, thread, stream_mode="values"):
            sdlc_state = event
            
        logging.debug(f"Technical document state: {sdlc_state}")
                
        technical_status = "completed" if sdlc_state["technical_status"] == 'approved' else sdlc_state["technical_status"]
        technical_messages = [serialize_message(msg) for msg in sdlc_state["technical_messages"]]
        
        if technical_status == "completed":
            frontend_documents = sdlc_state["frontend_code"]
            frontend_status = sdlc_state["frontend_status"]
            frontend_messages = [serialize_message(msg) for msg in sdlc_state["frontend_messages"]]

        session_data = {
            **session_data,
            "technical_documents": sdlc_state["technical_documents"],
            "technical_messages": technical_messages,
            "technical_status": technical_status,
            "frontend_code": frontend_documents if technical_status == "completed" else None,
            "frontend_messages": frontend_messages if technical_status == "completed" else None,
            "frontend_status": frontend_status if technical_status == "completed" else None,
        }
        
        redis.set(session_id, json.dumps(session_data))
        logging.info(f"Technical documents reviewed successfully for session: {session_id}")

        return DesignDocumentsResponse.model_construct(
            session_id=session_id,
            document_type="technical",
            status=technical_status,
            document=sdlc_state["technical_documents"],
            messages=technical_messages
        )

    except Exception as e:
        logging.error(f"Error reviewing technical documents: {str(e)}")
        raise SDLCException(status_code=500, detail=str(e))


# Frontend Code Endpoints
@app.post("/code/frontend/generate/{session_id}", response_model=CodeResponse)
async def generate_frontend_code(
    session_id: str,
    redis: Redis = Depends(get_redis)
):
    """Get generated frontend code."""
    logging.info(f"Generating frontend code for session: {session_id}")
    session_data = session_validator(session_id, redis, "frontend_generate")
    
    try:
        frontend_status = session_data["frontend_status"]
        frontend_code = session_data["frontend_code"]
        frontend_messages = session_data["frontend_messages"]
        
        logging.info(f"Frontend code generated successfully for session: {session_id}")

        return CodeResponse.model_construct(
            session_id=session_id,
            code_type="frontend",
            status=frontend_status,
            code=frontend_code,
            messages=frontend_messages,
        )
    
    except Exception as e:
        logging.error(f"Error generating frontend code: {str(e)}")
        raise SDLCException(status_code=500, detail=str(e))


@app.post("/code/frontend/review/{session_id}", response_model=CodeResponse)
async def review_frontend_code(
    session_id: str,
    request: OwnerFeedbackRequest,
    redis: Redis = Depends(get_redis),
    sdlc_workflow = Depends(get_sdlc_workflow)
):
    """Review and provide feedback on frontend code."""
    logging.info(f"Reviewing frontend code for session: {session_id}")
    feedback = request.feedback
    session_data = session_validator(session_id, redis, "frontend_review")
    
    try:
        thread = {"configurable": {"thread_id": session_id}}
        sdlc_state = sdlc_workflow.get_state(thread)
        logging.debug(f"Next node to call: {sdlc_state.next}")

        sdlc_workflow.update_state(thread, {"frontend_messages": HumanMessage(content=feedback)})

        sdlc_state = None
        for event in sdlc_workflow.stream(None, thread, stream_mode="values"):
            sdlc_state = event
            
        logging.debug(f"Frontend code state: {sdlc_state}")
        
        frontend_status = "completed" if sdlc_state["frontend_status"] == 'approved' else sdlc_state["frontend_status"]
        frontend_messages = [serialize_message(msg) for msg in sdlc_state["frontend_messages"]]
        
        if frontend_status == "completed":
            backend_code = sdlc_state["backend_code"]
            backend_status = sdlc_state["backend_status"]
            backend_messages = [serialize_message(msg) for msg in sdlc_state["backend_messages"]]
        
        session_data = {
            **session_data,
            "frontend_code": sdlc_state["frontend_code"],
            "frontend_messages": frontend_messages,
            "frontend_status": frontend_status,
            "backend_code": backend_code if frontend_status == "completed" else None,
            "backend_messages": backend_messages if frontend_status == "completed" else None,
            "backend_status": backend_status if frontend_status == "completed" else None,
        }
        
        redis.set(session_id, json.dumps(session_data))
        logging.info(f"Frontend code reviewed successfully for session: {session_id}")
        
        return CodeResponse.model_construct(
            session_id=session_id,
            code_type="frontend",
            status=frontend_status,
            code=sdlc_state["frontend_code"],
            messages=frontend_messages,
        )

    except Exception as e:
        logging.error(f"Error reviewing frontend code: {str(e)}")
        raise SDLCException(status_code=500, detail=str(e))


# Backend Code Endpoints
@app.post("/code/backend/generate/{session_id}", response_model=CodeResponse)
async def generate_backend_code(
    session_id: str,
    redis: Redis = Depends(get_redis)
):
    """Get generated backend code."""
    logging.info(f"Generating backend code for session: {session_id}")
    session_data = session_validator(session_id, redis, "backend_generate")
    
    try:
        backend_status = session_data["backend_status"]
        backend_code = session_data["backend_code"]
        backend_messages = session_data["backend_messages"]
        logging.info(f"Backend code generated successfully for session: {session_id}")
        return CodeResponse.model_construct(
            session_id=session_id,
            code_type="backend",
            status=backend_status,
            code=backend_code,
            messages=backend_messages,
        )
    
    except Exception as e:
        logging.error(f"Error generating backend code: {str(e)}")
        raise SDLCException(status_code=500, detail=str(e))


@app.post("/code/backend/review/{session_id}", response_model=CodeResponse)
async def review_backend_code(
    session_id: str,
    request: OwnerFeedbackRequest,
    redis: Redis = Depends(get_redis),
    sdlc_workflow = Depends(get_sdlc_workflow)
):
    """Review and provide feedback on backend code."""
    logging.info(f"Reviewing backend code for session: {session_id}")
    feedback = request.feedback
    session_data = session_validator(session_id, redis, "backend_review")
    
    try:
        thread = {"configurable": {"thread_id": session_id}}
        document_state = sdlc_workflow.get_state(thread)
        logging.debug(f"Next node to call: {document_state.next}")
        
        sdlc_workflow.update_state(thread, {"backend_messages": HumanMessage(content=feedback)})

        state = None
        for event in sdlc_workflow.stream(None, thread, stream_mode="values"):
            state = event
        
        logging.debug(f"Updated state: {state}")
        status = "completed" if state["backend_status"] == 'approved' else state["backend_status"]
        
        backend_messages = [serialize_message(msg) for msg in state["backend_messages"]]
        if status == "completed":
            security_reviews = state["security_reviews"]
            security_reviews_status = state["security_reviews_status"]
            security_reviews_messages = [serialize_message(msg) for msg in state["security_reviews_messages"]]
            
        session_data = {
            **session_data,
            "backend_code": state["backend_code"],
            "backend_messages": backend_messages,
            "backend_status": status,
            "security_reviews": security_reviews if status == "completed" else None,
            "security_reviews_messages": security_reviews_messages if status == "completed" else None,
            "security_reviews_status": security_reviews_status if status == "completed" else None,
        }
        
        redis.set(session_id, json.dumps(session_data))
        logging.info(f"Backend code reviewed successfully for session: {session_id}")
        
        return CodeResponse.model_construct(
            session_id=session_id,
            code_type="backend",
            status=status,
            code=state["backend_code"],
            messages=backend_messages,
        )

    except Exception as e:
        logging.error(f"Error reviewing backend code: {str(e)}")
        raise SDLCException(status_code=500, detail=str(e))


# Security Review Endpoints
@app.get("/security/review/get/{session_id}", response_model=SecurityReviewResponse)
async def get_security_review(
    session_id: str,
    redis: Redis = Depends(get_redis),
):
    """Get security review results."""
    logging.info(f"Getting security review for session: {session_id}")
    session_data = session_validator(session_id, redis, "security_review")
    try:
        reviews = session_data["security_reviews"]
        status = session_data["security_reviews_status"]
        messages = session_data["security_reviews_messages"]
        logging.info(f"Security review retrieved successfully for session: {session_id}")
        
        return SecurityReviewResponse.model_construct(
            session_id=session_id,
            status=status,
            reviews=reviews,
            messages=messages
        )
        
    except Exception as e:
        logging.error(f"Error getting security review: {str(e)}")
        raise SDLCException(status_code=500, detail=str(e))


@app.post("/security/review/review/{session_id}", response_model=SecurityReviewResponse)
async def review_security_review(
    session_id: str,
    request: OwnerFeedbackRequest,
    redis: Redis = Depends(get_redis),
    sdlc_workflow = Depends(get_sdlc_workflow)
):
    """Review and provide feedback on security review."""
    logging.info(f"Reviewing security review for session: {session_id}")
    feedback = request.feedback
    session_data = session_validator(session_id, redis, "security_review")
    
    try:
        thread = {"configurable": {"thread_id": session_id}}
        state = sdlc_workflow.get_state(thread)
        logging.debug(f"Next node to call: {state.next}")
        
        sdlc_workflow.update_state(thread, {"security_reviews_messages": HumanMessage(content=feedback)})

        state = None
        for event in sdlc_workflow.stream(None, thread, stream_mode="values"):
            state = event
        
        logging.debug(f"Updated state: {state}")
        status = "completed" if state["security_reviews_status"] == 'approved' else state["security_reviews_status"]
        security_reviews_messages = [serialize_message(msg) for msg in state["security_reviews_messages"]]
        if status == "completed":
            test_cases = state["test_cases"]
            test_cases_status = state["test_cases_status"]
            test_cases_messages = [serialize_message(msg) for msg in state["test_cases_messages"]]
            
        session_data = {
            **session_data,
            "security_reviews": state["security_reviews"],
            "security_reviews_messages": security_reviews_messages,
            "security_reviews_status": status,
            "test_cases": test_cases if status == "completed" else None,
            "test_cases_messages": test_cases_messages if status == "completed" else None,
            "test_cases_status": test_cases_status if status == "completed" else None,
        }
        
        redis.set(session_id, json.dumps(session_data))
        logging.info(f"Security review reviewed successfully for session: {session_id}")

        return SecurityReviewResponse.model_construct(
            session_id=session_id,
            status=status,
            reviews=state["security_reviews"],
            messages=security_reviews_messages
        )

    except Exception as e:
        logging.error(f"Error reviewing security review: {str(e)}")
        raise SDLCException(status_code=500, detail=str(e))


# Test Cases Endpoints
@app.get("/test/cases/get/{session_id}", response_model=TestCasesResponse)
async def get_test_cases(
    session_id: str,
    redis: Redis = Depends(get_redis)
):
    """Get generated test cases."""
    logging.info(f"Getting test cases for session: {session_id}")
    session_data = session_validator(session_id, redis, "test_cases_generate")
    
    try:
        test_cases = session_data["test_cases"]
        status = session_data["test_cases_status"]
        messages = session_data["test_cases_messages"]
        logging.info(f"Test cases retrieved successfully for session: {session_id}")
        return TestCasesResponse.model_construct(
            session_id=session_id,
            status=status,
            test_cases=test_cases,
            messages=messages
        )
        
    except Exception as e:
        logging.error(f"Error getting test cases: {str(e)}")
        raise SDLCException(status_code=500, detail=str(e))


@app.post("/test/cases/review/{session_id}", response_model=TestCasesResponse)
async def review_test_cases(
    session_id: str,
    request: OwnerFeedbackRequest,
    redis: Redis = Depends(get_redis),
    sdlc_workflow = Depends(get_sdlc_workflow)
):
    """Review and provide feedback on test cases."""
    logging.info(f"Reviewing test cases for session: {session_id}")
    feedback = request.feedback
    session_data = session_validator(session_id, redis, "test_cases_review")
    
    try:
        thread = {"configurable": {"thread_id": session_id}}
        state = sdlc_workflow.get_state(thread)
        logging.debug(f"Next node to call: {state.next}")
        
        sdlc_workflow.update_state(thread, {"test_cases_messages": HumanMessage(content=feedback)})

        state = None
        for event in sdlc_workflow.stream(None, thread, stream_mode="values"):
            state = event
        
        logging.debug(f"Updated state: {state}")
        status = "completed" if state["test_cases_status"] == 'approved' else state["test_cases_status"]
        test_cases_messages = [serialize_message(msg) for msg in state["test_cases_messages"]]
        if status == "completed":
            qa_testing = state["qa_testing"]
            qa_testing_status = state["qa_testing_status"]
            qa_testing_messages = [serialize_message(msg) for msg in state["qa_testing_messages"]]
            
            deployment_steps = state["deployment_steps"]
            deployment_status = state["deployment_status"]
            deployment_status = "completed" if state["deployment_status"] == 'approved' else state["deployment_status"]
            deployment_messages = [serialize_message(msg) for msg in state["deployment_messages"]]
            
        session_data = {
            **session_data,
            "test_cases": state["test_cases"],
            "test_cases_messages": test_cases_messages,
            "test_cases_status": status,
            "qa_testing": qa_testing if status == "completed" else None,
            "qa_testing_messages": qa_testing_messages if status == "completed" else None,
            "qa_testing_status": qa_testing_status if status == "completed" else None,
            "deployment_steps": deployment_steps if status == "completed" else None,
            "deployment_status": deployment_status if status == "completed" else None,
            "deployment_messages": deployment_messages if status == "completed" else None,
        }
        
        redis.set(session_id, json.dumps(session_data))
        logging.info(f"Test cases reviewed successfully for session: {session_id}")

        return TestCasesResponse.model_construct(
            session_id=session_id,
            status=status,
            test_cases=state["test_cases"],
            messages=test_cases_messages
        )

    except Exception as e:
        logging.error(f"Error reviewing test cases: {str(e)}")
        raise SDLCException(status_code=500, detail=str(e))


# QA Testing Endpoints
@app.get("/qa/testing/get/{session_id}", response_model=QATestingResponse)
async def get_qa_testing(
    session_id: str,
    redis: Redis = Depends(get_redis)
):
    """Get QA testing results."""
    logging.info(f"Getting QA testing report for session: {session_id}")
    session_data = session_validator(session_id, redis, "qa_testing")
    
    try:
        qa_testing = session_data["qa_testing"]
        status = session_data["qa_testing_status"]
        messages = session_data["qa_testing_messages"]
        logging.info(f"QA testing results retrieved successfully for session: {session_id}")
        return QATestingResponse.model_construct(
            session_id=session_id,
            status=status,
            qa_testing=qa_testing,
            messages=messages
        )
        
    except Exception as e:
        logging.error(f"Error getting QA testing results: {str(e)}")
        raise SDLCException(status_code=500, detail=str(e))


# Deployment Endpoints
@app.get("/deployment/get/{session_id}", response_model=DeploymentResponse)
async def get_deployment(
    session_id: str,
    redis: Redis = Depends(get_redis)
):
    """Get deployment steps."""
    logging.info(f"Getting deployment steps for session: {session_id}")
    session_data = session_validator(session_id, redis, "deployment")
    
    try:
        deployment_steps = session_data["deployment_steps"]
        status = session_data["deployment_status"]
        messages = session_data["deployment_messages"]
        logging.info(f"Deployment steps retrieved successfully for session: {session_id}")
        return DeploymentResponse.model_construct(
            session_id=session_id,
            status=status,
            deployment_steps=deployment_steps,
            messages=messages
        )
        
    except Exception as e:
        logging.error(f"Error getting deployment steps: {str(e)}")
        raise SDLCException(status_code=500, detail=str(e))
```

---

### `src/sdlccopilot/__init__.py`

```python
"""SDLC Copilot - AI-powered Software Development Life Cycle automation."""

__version__ = "1.0.0"
```

---

### `src/sdlccopilot/logger.py`

```python
"""Logging configuration for SDLC Copilot."""

import logging
import os
import sys

# Configure logging
log_level = logging.DEBUG if os.getenv("PROJECT_ENVIRONMENT") == "development" else logging.INFO

logging.basicConfig(
    level=log_level,
    format="%(asctime)s - %(name)s - %(levelname)s - %(message)s",
    handlers=[
        logging.StreamHandler(sys.stdout)
    ]
)

# Set third-party loggers to WARNING to reduce noise
logging.getLogger("httpx").setLevel(logging.WARNING)
logging.getLogger("httpcore").setLevel(logging.WARNING)
logging.getLogger("urllib3").setLevel(logging.WARNING)

logger = logging.getLogger("sdlc_copilot")
```

---

### `src/sdlccopilot/requests.py`

```python
"""Pydantic request models for SDLC Copilot API."""

from pydantic import BaseModel, Field
from typing import List, Optional


class ProjectRequirementsRequest(BaseModel):
    """Request model for project requirements."""
    title: str = Field(..., description="Project title", min_length=1, max_length=200)
    description: str = Field(..., description="Project description", min_length=10)
    requirements: List[str] = Field(..., description="List of project requirements", min_length=1)
    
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
        min_length=1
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

### `src/sdlccopilot/responses.py`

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


class SecurityReview(BaseModel):
    """Model for individual security review item."""
    review_id: str = Field(..., description="Unique review identifier")
    vulnerability: str = Field(..., description="Identified vulnerability")
    severity: str = Field(..., description="Severity level (low/medium/high/critical)")
    recommendation: str = Field(..., description="Recommended fix")
    affected_code: Optional[str] = Field(None, description="Affected code snippet")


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

### `src/sdlccopilot/states/__init__.py`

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

### `src/sdlccopilot/states/story.py`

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
    
    model_config = {
        "json_schema_extra": {
            "examples": [
                {
                    "story_id": "US-001",
                    "title": "User Registration",
                    "description": "As a new user, I want to register an account so that I can access the platform.",
                    "acceptance_criteria": [
                        "User can enter email and password",
                        "Email validation is performed",
                        "Password meets security requirements",
                        "Confirmation email is sent"
                    ],
                    "priority": "high",
                    "story_points": 5
                }
            ]
        }
    }


class ProjectRequirements(BaseModel):
    """Model for project requirements."""
    title: str = Field(..., description="Project title")
    description: str = Field(..., description="Project description")
    requirements: List[str] = Field(default=[], description="List of requirements")
```

---

### `src/sdlccopilot/states/security.py`

```python
"""Security review state models."""

from pydantic import BaseModel, Field
from typing import Optional


class SecurityReview(BaseModel):
    """Model for a security review finding."""
    review_id: str = Field(..., description="Unique review identifier")
    vulnerability: str = Field(..., description="Identified vulnerability type")
    severity: str = Field(..., description="Severity level (low/medium/high/critical)")
    description: str = Field(..., description="Detailed description of the vulnerability")
    recommendation: str = Field(..., description="Recommended remediation")
    affected_code: Optional[str] = Field(None, description="Affected code snippet or location")
    cwe_id: Optional[str] = Field(None, description="CWE identifier if applicable")
    
    model_config = {
        "json_schema_extra": {
            "examples": [
                {
                    "review_id": "SEC-001",
                    "vulnerability": "SQL Injection",
                    "severity": "critical",
                    "description": "User input is directly concatenated into SQL query without sanitization.",
                    "recommendation": "Use parameterized queries or ORM methods to prevent SQL injection.",
                    "affected_code": "query = f\"SELECT * FROM users WHERE id = {user_id}\"",
                    "cwe_id": "CWE-89"
                }
            ]
        }
    }
```

---

### `src/sdlccopilot/states/testcase.py`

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
    status: str = Field(default="draft", description="Test case status (draft/ready/executed)")
    test_type: str = Field(default="functional", description="Test type (unit/integration/e2e/functional)")
    
    model_config = {
        "json_schema_extra": {
            "examples": [
                {
                    "test_id": "TC-001",
                    "description": "Verify user can register with valid credentials",
                    "steps": [
                        "Navigate to registration page",
                        "Enter valid email address",
                        "Enter password meeting requirements",
                        "Click submit button",
                        "Verify success message displayed"
                    ],
                    "expected_result": "User account is created and confirmation email is sent",
                    "status": "ready",
                    "test_type": "e2e"
                }
            ]
        }
    }
```

---

### `src/sdlccopilot/states/qa.py`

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
    screenshot: Optional[str] = Field(None, description="Screenshot path if applicable")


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

### `src/sdlccopilot/states/sdlc.py`

```python
"""Main SDLC state model for LangGraph workflow."""

from typing_extensions import Annotated, List, Literal
from src.sdlccopilot.states.story import UserStory, ProjectRequirements
from src.sdlccopilot.states.security import SecurityReview
from src.sdlccopilot.states.testcase import TestCase
from src.sdlccopilot.states.qa import QATesting, TestSummary
from langgraph.graph import add_messages
from pydantic import BaseModel, Field
from langgraph.graph.message import add_messages


class SDLCState(BaseModel):
    """Main state model for the SDLC workflow."""
    
    # Project Requirements
    project_requirements: ProjectRequirements
    revised_count: int = Field(default=0, description="The number of times the artifact has been revised")
    
    # User Stories
    user_stories: List[UserStory] = []
    user_story_messages: Annotated[list, add_messages] = []
    user_story_status: Literal["pending", "in_progress", "pending_approval", "feedback", "approved"] = "pending"
    
    # Functional Documents
    functional_documents: str = Field(default='', description='The functional documents')
    functional_messages: Annotated[list, add_messages] = []
    functional_status: Literal["pending", "in_progress", "pending_approval", "feedback", "approved"] = "pending"
    
    # Technical Documents
    technical_documents: str = Field(default='', description='The technical documents')
    technical_messages: Annotated[list, add_messages] = []
    technical_status: Literal["pending", "in_progress", "pending_approval", "feedback", "approved"] = "pending"
    
    # Frontend Code
    frontend_code: str = Field(default='', description="The frontend code")
    frontend_messages: Annotated[list, add_messages] = []
    frontend_status: Literal["pending", "in_progress", "pending_approval", "feedback", "approved"] = "pending"
    
    # Backend Code
    backend_code: str = Field(default='', description="The backend code")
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
        description="The QA testing results"
    )
    qa_testing_messages: Annotated[list, add_messages] = []
    qa_testing_status: Literal["pending", "passed", "failed"] = "pending"

    # Deployment
    deployment_steps: str = Field(default='', description="The code deployment steps")
    deployment_messages: Annotated[list, add_messages] = []
    deployment_status: Literal["pending", "in_progress", "pending_approval", "feedback", "approved"] = "pending"
```

---

### `src/sdlccopilot/llms/__init__.py`

```python
"""LLM wrapper modules for SDLC Copilot."""

from .gemini import GeminiLLM
from .groq import GroqLLM
from .anthropic import AnthropicLLM

__all__ = ["GeminiLLM", "GroqLLM", "AnthropicLLM"]
```

---

### `src/sdlccopilot/llms/gemini.py`

```python
"""Google Gemini LLM wrapper."""

from langchain_google_genai import ChatGoogleGenerativeAI
import os


class GeminiLLM:
    """Wrapper for Google Gemini LLM."""
    
    def __init__(self, model_name: str = "gemini-2.0-flash"):
        """Initialize Gemini LLM.
        
        Args:
            model_name: The Gemini model to use.
        """
        self.model_name = model_name
        self.llm = ChatGoogleGenerativeAI(
            model=model_name,
            google_api_key=os.getenv("GOOGLE_API_KEY"),
            temperature=0.7,
            max_tokens=8192
        )
    
    def get(self):
        """Get the LLM instance."""
        return self.llm
```

---

### `src/sdlccopilot/llms/groq.py`

```python
"""Groq LLM wrapper."""

from langchain_groq import ChatGroq
import os


class GroqLLM:
    """Wrapper for Groq LLM."""
    
    def __init__(self, model_name: str = "qwen-2.5-32b"):
        """Initialize Groq LLM.
        
        Args:
            model_name: The Groq model to use.
        """
        self.model_name = model_name
        self.llm = ChatGroq(
            model=model_name,
            api_key=os.getenv("GROQ_API_KEY"),
            temperature=0.7,
            max_tokens=8192
        )
    
    def get(self):
        """Get the LLM instance."""
        return self.llm
```

---

### `src/sdlccopilot/llms/anthropic.py`

```python
"""Anthropic Claude LLM wrapper."""

from langchain_anthropic import ChatAnthropic
import os


class AnthropicLLM:
    """Wrapper for Anthropic Claude LLM."""
    
    def __init__(self, model_name: str = "claude-3-5-sonnet-20241022"):
        """Initialize Anthropic LLM.
        
        Args:
            model_name: The Anthropic model to use.
        """
        self.model_name = model_name
        self.llm = ChatAnthropic(
            model=model_name,
            api_key=os.getenv("ANTHROPIC_API_KEY"),
            temperature=0.7,
            max_tokens=8192
        )
    
    def get(self):
        """Get the LLM instance."""
        return self.llm
```

---

### `src/sdlccopilot/graph/__init__.py`

```python
"""LangGraph workflow builders for SDLC Copilot."""

from .sdlc_graph import SDLCGraphBuilder

__all__ = ["SDLCGraphBuilder"]
```

---

### `src/sdlccopilot/graph/sdlc_graph.py`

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
        """Build and compile the SDLC workflow graph.
        
        Returns:
            Compiled LangGraph workflow with checkpointing and interrupts.
        """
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
            {
                "feedback": "fix_frontend_code",
                "approved": "generate_backend_code"
            }
        )
        self.sdlc_graph_builder.add_edge("fix_frontend_code", "review_frontend_code")

        # Backend code flow
        self.sdlc_graph_builder.add_edge("generate_backend_code", "review_backend_code")
        self.sdlc_graph_builder.add_conditional_edges(
            "review_backend_code",
            self.development_node.should_fix_backend_code,
            {
                "feedback": "fix_backend_code",
                "approved": "generate_security_reviews"
            }
        )
        self.sdlc_graph_builder.add_edge("fix_backend_code", "review_backend_code")
        
        # Security review flow
        self.sdlc_graph_builder.add_edge("generate_security_reviews", "security_review")
        self.sdlc_graph_builder.add_conditional_edges(
            "security_review",
            self.security_review_node.should_fix_code_after_security_review,
            {
                "feedback": "fix_code_after_security_review",
                "approved": "generate_test_cases"
            }
        )
        self.sdlc_graph_builder.add_edge("fix_code_after_security_review", "review_backend_code")

        # Test cases flow
        self.sdlc_graph_builder.add_edge("generate_test_cases", "test_cases_review")
        self.sdlc_graph_builder.add_conditional_edges(
            "test_cases_review",
            self.test_case_node.should_fix_test_cases,
            {
                "feedback": "revised_test_cases",
                "approved": "perform_qa_testing"
            }
        )
        self.sdlc_graph_builder.add_edge("revised_test_cases", "test_cases_review")
        
        # QA testing flow
        self.sdlc_graph_builder.add_conditional_edges(
            "perform_qa_testing",
            self.qa_testing_node.should_fix_code_after_qa_testing,
            {
                "failed": "fix_code_after_qa_testing",
                "passed": "generate_deployment_steps"
            }
        )
        self.sdlc_graph_builder.add_edge("fix_code_after_qa_testing", "review_backend_code")
        
        # Deployment flow
        self.sdlc_graph_builder.add_edge("generate_deployment_steps", END)
                
        # Compile with checkpointer and interrupts for human-in-the-loop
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

### `src/sdlccopilot/nodes/__init__.py`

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

### `src/sdlccopilot/nodes/user_story_nodes.py`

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
    
    def __init__(self, llm):
        """Initialize with LLM instance."""
        self.user_story_helper = UserStoryHelper(llm)

    def process_project_requirements(self, state: SDLCState) -> SDLCState:
        """Process incoming project requirements."""
        logging.info("In process_project_requirements...")
        return {
            "user_story_messages": AIMessage(
                content="I've received your project requirements. I'll now generate user stories based on these requirements."
            )
        }
        
    def generate_user_stories(self, state: SDLCState) -> SDLCState:
        """Generate user stories from project requirements."""
        logging.info("In generate_user_stories...")
        project_title = state.project_requirements.title
        project_description = state.project_requirements.description
        requirements = state.project_requirements.requirements
        
        user_stories = None
        if os.environ.get("PROJECT_ENVIRONMENT") != "development":
            user_stories = self.user_story_helper.generate_user_stories_with_llm(
                project_title, project_description, requirements
            )
        else:
            time.sleep(2)  # Simulate processing time in dev mode
            user_stories = CONSTANT_USER_STORIES
            
        logging.info("User stories generated successfully!")
        return {
            "user_story_status": 'pending_approval',
            "user_stories": user_stories,
            "user_story_messages": AIMessage(
                content=f"Based on your requirements, I've generated {len(user_stories)} user stories. Please review these user stories and provide feedback or type 'Approved' if you're satisfied."
            ),
            "revised_count": 0
        }

    def review_user_stories(self, state: SDLCState) -> SDLCState:
        """Review user stories based on feedback."""
        logging.info("In review_user_stories...")
        user_review = state.user_story_messages[-1].content
        user_review = user_review.lower().strip()
        logging.info(f"user_feedback: {user_review}")
        
        if user_review == "approved":
            logging.info("User stories approved!")
            return {
                "user_story_messages": AIMessage(
                    content="Great! Your user stories have been finalized. You can now proceed with your design process."
                ),
                "user_story_status": "approved",
            }
        else:
            logging.info("User stories feedback received!")
            return {
                "user_story_messages": AIMessage(
                    content="I've received your feedback. I'll revise the user stories accordingly."
                ),
                "user_story_status": "feedback"
            }

    def should_revise_user_stories(self, state: SDLCState) -> Literal["feedback", "approved"]:
        """Determine if user stories need revision."""
        return "approved" if state.user_story_status == "approved" else "feedback"

    def revised_user_stories(self, state: SDLCState) -> SDLCState:
        """Revise user stories based on feedback."""
        logging.info("In revised_user_stories...")
        user_review = state.user_story_messages[-2].content
        user_review = user_review.lower().strip()
        
        if state.user_story_status == 'feedback':
            revised_count = state.revised_count + 1
            logging.info(f"revised_count: {revised_count}")
            
            if revised_count == 3:
                logging.info("User stories revision maxed out!")
                return {
                    "user_story_messages": AIMessage(
                        content="User stories have been revision maxed out. Please review the user stories and continue with the next step."
                    ),
                    "user_story_status": "approved"
                }
            
            user_stories = None
            if os.environ.get("PROJECT_ENVIRONMENT") != "development":
                user_stories = self.user_story_helper.revised_user_stories_with_llm(
                    state.user_stories, user_review
                )
            else:
                time.sleep(2)
                user_stories = CONSTANT_REVISED_USER_STORIES
            
            logging.info("User stories revised successfully!")
            
            return {
                "user_stories": user_stories,
                "user_story_messages": AIMessage(
                    content="I've revised the user stories based on your feedback.\n\nPlease review these updated user stories and provide additional feedback or type 'Approved' if you're satisfied."
                ),
                "user_story_status": "pending_approval",
                "revised_count": revised_count
            }
```

---

### `src/sdlccopilot/nodes/functional_document_nodes.py`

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
    
    def __init__(self, llm):
        """Initialize with LLM instance."""
        self.document_helper = DocumentHelper(llm)
        
    def create_functional_documents(self, state: SDLCState) -> SDLCState:
        """Create functional design documents from user stories."""
        logging.info("In create_functional_documents...")
        doc_type = "functional"
        user_stories = state.user_stories
        
        documents = None
        if os.environ.get("PROJECT_ENVIRONMENT") != "development":
            documents = self.document_helper.generate_functional_document_from_llm(user_stories)
        else:
            time.sleep(2)
            documents = CONSTANT_FUNCTIONAL_DOCUMENT
            
        logging.info("Functional document generated successfully!")
        return {
            f"{doc_type}_documents": documents,
            f"{doc_type}_status": 'pending_approval',
            f"{doc_type}_messages": AIMessage(
                content=f"Please review {doc_type} document and provide feedback or type 'Approved' if you're satisfied."
            ),
        }
    
    def review_functional_documents(self, state: SDLCState) -> SDLCState:
        """Review functional documents based on feedback."""
        logging.info("In review_functional_documents...")
        doc_type = "functional"
        user_feedback = state.functional_messages[-1].content.lower().strip()
        logging.info(f"user feedback: {user_feedback}")
        approved = (user_feedback == "approved")
        
        return {
            f"{doc_type}_messages": AIMessage(
                content="Great! Your functional documents have been finalized. You can now proceed with your next step."
                if approved else
                "I've received your feedback. I'll revise the functional documents accordingly."
            ),
            f"{doc_type}_status": "approved" if approved else "feedback",
        }

    def should_revise_functional_documents(self, state: SDLCState) -> Literal["feedback", "approved"]:
        """Determine if functional documents need revision."""
        return "approved" if state.functional_status == "approved" else "feedback"

    def revise_functional_documents(self, state: SDLCState) -> SDLCState:
        """Revise functional documents based on feedback."""
        logging.info("In revise_functional_documents...")
        doc_type = "functional"
        user_feedback = state.functional_messages[-2].content.lower().strip()
        logging.info(f"user_feedback: {user_feedback}")
        revised_count = state.revised_count + 1
        logging.info(f"revised_count: {revised_count}")

        if revised_count == 3:
            return {
                f"{doc_type}_messages": AIMessage(
                    content="Functional documents have been revision maxed out. Please review these documents and continue with the next step."
                ),
                f"{doc_type}_status": "approved",
            }
        
        documents = None
        if os.environ.get("PROJECT_ENVIRONMENT") != "development":
            documents = self.document_helper.revised_functional_document_from_llm(
                state.functional_documents, user_feedback
            )
        else:
            time.sleep(2)
            documents = CONSTANT_REVISED_FUNCTIONAL_DOCUMENT
            
        return {
            f"{doc_type}_documents": documents,
            f"{doc_type}_messages": AIMessage(
                content=f"Please review revised {doc_type} documents and provide additional feedback or type 'Approved' if you're satisfied."
            ),
            f"{doc_type}_status": "pending_approval",
            "revised_count": revised_count
        }
```

---

### `src/sdlccopilot/nodes/technical_document_nodes.py`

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
    
    def __init__(self, llm):
        """Initialize with LLM instance."""
        self.document_helper = DocumentHelper(llm)
        
    def create_technical_documents(self, state: SDLCState) -> SDLCState:
        """Create technical design documents."""
        logging.info("In create_technical_documents...")
        doc_type = "technical"
        user_stories = state.user_stories
        functional_document = state.functional_documents
        
        if os.environ.get("PROJECT_ENVIRONMENT") != "development":
            documents = self.document_helper.generate_technical_document_from_llm(
                functional_document, user_stories
            )
        else:
            time.sleep(2)
            documents = CONSTANT_TECHNICAL_DOCUMENT
            
        logging.info("Technical document generated successfully!")
        return {
            f"{doc_type}_documents": documents,
            f"{doc_type}_status": 'pending_approval',
            f"{doc_type}_messages": AIMessage(
                content=f"Please review {doc_type} document and provide feedback or type 'Approved' if you're satisfied."
            ),
        }

    def review_technical_documents(self, state: SDLCState) -> SDLCState:
        """Review technical documents based on feedback."""
        logging.info("In review_technical_documents...")
        doc_type = "technical"
        user_feedback = state.technical_messages[-1].content.lower().strip()
        logging.info(f"user feedback: {user_feedback}")
        approved = (user_feedback == "approved")
        
        return {
            f"{doc_type}_messages": AIMessage(
                content="Great! Your technical documents have been finalized. You can now proceed with your next step."
                if approved else
                "I've received your feedback. I'll revise the technical documents accordingly."
            ),
            f"{doc_type}_status": "approved" if approved else "feedback",
        }

    def should_revise_technical_documents(self, state: SDLCState) -> Literal["feedback", "approved"]:
        """Determine if technical documents need revision."""
        return "approved" if state.technical_status == "approved" else "feedback"

    def revise_technical_documents(self, state: SDLCState) -> SDLCState:
        """Revise technical documents based on feedback."""
        logging.info("In revise_technical_documents...")
        doc_type = "technical"
        user_feedback = state.technical_messages[-2].content.lower().strip()
        logging.info(f"user_feedback: {user_feedback}")
        revised_count = state.revised_count + 1
        logging.info(f"revised_count: {revised_count}")
        
        if revised_count == 3:
            return {
                f"{doc_type}_messages": AIMessage(
                    content="Technical documents have been revision maxed out. Please review these documents and continue with the next step."
                ),
                f"{doc_type}_status": "approved",
            }
        
        if os.environ.get("PROJECT_ENVIRONMENT") != "development":
            documents = self.document_helper.revised_technical_document_from_llm(
                state.technical_documents, user_feedback
            )
        else:
            time.sleep(2)
            documents = CONSTANT_REVISED_TECHNICAL_DOCUMENT
            
        logging.info("Technical document revised successfully!")
        return {
            f"{doc_type}_documents": documents,
            f"{doc_type}_messages": AIMessage(
                content=f"Please review revised {doc_type} documents and provide additional feedback or type 'Approved' if you're satisfied."
            ),
            f"{doc_type}_status": "pending_approval",
            "revised_count": revised_count
        }
```

---

### `src/sdlccopilot/nodes/development_nodes.py`

```python
"""Development (frontend/backend code) workflow nodes."""

from typing import Literal
from langchain_core.messages import AIMessage
from src.sdlccopilot.helpers.code import CodeHelper
from src.sdlccopilot.logger import logging
from src.sdlccopilot.states.sdlc import SDLCState
from src.sdlccopilot.utils.constants import (
    CONSTANT_FRONTEND_CODE, 
    CONSTANT_REVISED_FRONTEND_CODE, 
    CONSTANT_BACKEND_CODE, 
    CONSTANT_REVISED_BACKEND_CODE
)
import os
import time


class DevelopmentNodes:
    """Node handlers for frontend and backend code generation."""
    
    def __init__(self, llm):
        """Initialize with LLM instance."""
        self.code_helper = CodeHelper(llm)
    
    # Frontend Code Methods
    def generate_frontend_code(self, state: SDLCState) -> SDLCState:
        """Generate frontend code from technical documents."""
        logging.info("In generate_frontend_code...")
        
        frontend_code = None
        if os.environ.get("PROJECT_ENVIRONMENT") != "development":
            frontend_code = self.code_helper.generate_frontend_code_from_llm(state.user_stories)
        else:
            time.sleep(2)
            frontend_code = CONSTANT_FRONTEND_CODE
            
        code_type = "frontend"
        logging.info("Generated frontend code")
        return {
            f"{code_type}_code": frontend_code,
            f"{code_type}_status": 'pending_approval',
            f"{code_type}_messages": AIMessage(
                content=f"Please review {code_type} code and provide feedback or type 'Approved' if you're satisfied."
            ),
        }

    def review_frontend_code(self, state: SDLCState) -> SDLCState:
        """Review frontend code based on feedback."""
        logging.info("In review_frontend_code")
        user_feedback = state.frontend_messages[-1].content.lower().strip()
        logging.info(f"User feedback: {user_feedback}")
        approved = user_feedback == "approved"
        code_type = "frontend"
        
        return {
            f"{code_type}_messages": AIMessage(
                content="Great! Code has been finalized. You can now proceed with next steps."
                if approved else
                "I've received your feedback. I'll revise the code accordingly."
            ),
            f"{code_type}_status": "approved" if approved else "feedback"
        }

    def should_fix_frontend_code(self, state: SDLCState) -> Literal["feedback", "approved"]:
        """Determine if frontend code needs fixes."""
        return "approved" if state.frontend_status == 'approved' else 'feedback'

    def fix_frontend_code(self, state: SDLCState) -> SDLCState:
        """Fix frontend code based on feedback."""
        logging.info("In fix_frontend_code...")
        code_type = "frontend"
        user_feedback = state.frontend_messages[-2].content.lower().strip()
        revised_count = state.revised_count + 1
        logging.info(f"revised_count: {revised_count}")

        if revised_count == 3:
            return {
                f"{code_type}_messages": AIMessage(
                    content="Code has been revision maxed out. Please review the code and continue with the next step."
                ),
                f"{code_type}_status": "approved"
            }
        
        revised_code = None
        if os.environ.get("PROJECT_ENVIRONMENT") != "development":
            revised_code = self.code_helper.revised_frontend_code_from_llm(
                state.frontend_code, user_feedback
            )
        else:
            time.sleep(2)
            revised_code = CONSTANT_REVISED_FRONTEND_CODE
            
        return {
            f"{code_type}_code": revised_code,
            f"{code_type}_messages": AIMessage(
                content=f"Please review revised {code_type} code and provide additional feedback or type 'Approved' if you're satisfied."
            ),
            f"{code_type}_status": "pending_approval",
            "revised_count": revised_count
        }
    
    # Backend Code Methods
    def generate_backend_code(self, state: SDLCState) -> SDLCState:
        """Generate backend code from technical documents."""
        logging.info("In generate_backend_code...")
        
        backend_code = None
        if os.environ.get("PROJECT_ENVIRONMENT") != "development":
            backend_code = self.code_helper.generate_backend_code_from_llm(state.user_stories)
        else:
            time.sleep(2)
            backend_code = CONSTANT_BACKEND_CODE
            
        code_type = "backend"
        logging.info("Generated backend code")
        return {
            f"{code_type}_code": backend_code,
            f"{code_type}_status": 'pending_approval',
            f"{code_type}_messages": AIMessage(
                content=f"Please review {code_type} code and provide feedback or type 'Approved' if you're satisfied."
            ),
        }

    def review_backend_code(self, state: SDLCState) -> SDLCState:
        """Review backend code based on feedback."""
        logging.info("In review_backend_code")
        user_feedback = state.backend_messages[-1].content.lower().strip()
        logging.info(f"User feedback: {user_feedback}")
        approved = user_feedback == "approved"
        code_type = "backend"
        
        return {
            f"{code_type}_messages": AIMessage(
                content="Great! Code has been finalized. You can now proceed with next steps."
                if approved else
                "I've received your feedback. I'll revise the code accordingly."
            ),
            f"{code_type}_status": "approved" if approved else "feedback"
        }

    def should_fix_backend_code(self, state: SDLCState) -> Literal["feedback", "approved"]:
        """Determine if backend code needs fixes."""
        return "approved" if state.backend_status == 'approved' else 'feedback'

    def fix_backend_code(self, state: SDLCState) -> SDLCState:
        """Fix backend code based on feedback."""
        logging.info("In fix_backend_code...")
        code_type = "backend"
        user_feedback = state.backend_messages[-2].content.lower().strip()
        revised_count = state.revised_count + 1
        logging.info(f"revised_count: {revised_count}")

        if revised_count == 3:
            return {
                f"{code_type}_messages": AIMessage(
                    content="Code has been revision maxed out. Please review the code and continue with the next step."
                ),
                f"{code_type}_status": "approved"
            }
        
        revised_code = None
        if os.environ.get("PROJECT_ENVIRONMENT") != "development":
            revised_code = self.code_helper.revised_backend_code_from_llm(
                state.backend_code, user_feedback
            )
        else:
            time.sleep(2)
            revised_code = CONSTANT_REVISED_BACKEND_CODE
            
        return {
            f"{code_type}_code": revised_code,
            f"{code_type}_messages": AIMessage(
                content=f"Please review revised {code_type} code and provide additional feedback or type 'Approved' if you're satisfied."
            ),
            f"{code_type}_status": "pending_approval",
            "revised_count": revised_count
        }
```

---

### `src/sdlccopilot/nodes/security_review_nodes.py`

```python
"""Security review workflow nodes."""

from langchain_core.messages import AIMessage
from src.sdlccopilot.states.sdlc import SDLCState
from src.sdlccopilot.logger import logging
from src.sdlccopilot.helpers.security_review import SecurityReviewHelper
from typing_extensions import Literal
import os
from src.sdlccopilot.utils.constants import CONSTANT_SECURITY_REVIEW, CONSTANT_REVISED_BACKEND_CODE
import time


class SecurityReviewNodes:
    """Node handlers for security review generation and processing."""
    
    def __init__(self, gemini_llm, anthropic_llm):
        """Initialize with LLM instances."""
        self.security_review_helper = SecurityReviewHelper(gemini_llm, anthropic_llm)
        
    def generate_security_reviews(self, state: SDLCState) -> SDLCState:
        """Generate security reviews for the codebase."""
        logging.info("In generate_security_reviews...")
        
        security_reviews = None
        if os.environ.get("PROJECT_ENVIRONMENT") != "development":
            security_reviews = self.security_review_helper.generate_security_reviews_from_llm(
                state.backend_code
            )
        else:
            time.sleep(2)
            security_reviews = CONSTANT_SECURITY_REVIEW
            
        logging.info("Security reviews generated successfully!")
        return {
            "security_reviews": security_reviews,
            "security_reviews_status": "pending_approval",
            "security_reviews_messages": AIMessage(
                content="Please review security findings and provide feedback or type 'Approved' if you're satisfied."
            ),
        }

    def security_review(self, state: SDLCState) -> SDLCState:
        """Process security review feedback."""
        logging.info("In security_review...")
        user_feedback = state.security_reviews_messages[-1].content.lower().strip()
        logging.info(f"user feedback: {user_feedback}")
        approved = user_feedback == "approved"
        
        return {
            "security_reviews_status": "approved" if approved else "feedback",
            "security_reviews_messages": AIMessage(
                content="Great! Security reviews have been finalized. You can now proceed with next steps."
                if approved else
                "I've received your feedback. I'll revise the code to address security concerns."
            ),
        }

    def should_fix_code_after_security_review(self, state: SDLCState) -> Literal["feedback", "approved"]:
        """Determine if code needs fixes after security review."""
        return "approved" if state.security_reviews_status == 'approved' else 'feedback'

    def fix_code_after_security_review(self, state: SDLCState) -> SDLCState:
        """Fix code based on security review findings."""
        logging.info("In fix_code_after_security_review...")
        code_type = "backend"
        user_feedback = state.security_reviews_messages[-2].content.lower().strip()
        revised_count = state.revised_count + 1
        logging.info(f"revised_count: {revised_count}")

        if revised_count == 3:
            return {
                f"{code_type}_messages": AIMessage(
                    content="Code has been revision maxed out. Please review the code and continue with the next step."
                ),
                f"{code_type}_status": "approved"
            }
        
        revised_code = None
        if os.environ.get("PROJECT_ENVIRONMENT") != "development":
            revised_code = self.security_review_helper.revised_backend_code_with_security_reviews_from_llm(
                state.backend_code, state.security_reviews, user_feedback
            )
        else:
            time.sleep(2)
            revised_code = CONSTANT_REVISED_BACKEND_CODE
            
        logging.info("Backend code revised according to security reviews!")
        return {
            f"{code_type}_code": revised_code,
            f"{code_type}_messages": AIMessage(
                content=f"Please review revised {code_type} code and provide additional feedback or type 'Approved' if you're satisfied."
            ),
            f"{code_type}_status": "pending_approval",
            "revised_count": revised_count
        }
```

---

### `src/sdlccopilot/nodes/test_cases_nodes.py`

```python
"""Test cases workflow nodes."""

from langchain_core.messages import AIMessage
from src.sdlccopilot.states.sdlc import SDLCState
from src.sdlccopilot.logger import logging
from src.sdlccopilot.helpers.test_case import TestCaseHelper
from typing_extensions import Literal
import os
from src.sdlccopilot.utils.constants import CONSTANT_TEST_CASES, CONSTANT_REVISED_TEST_CASES
import time


class TestCaseNodes:
    """Node handlers for test case generation and review."""
    
    def __init__(self, llm):
        """Initialize with LLM instance."""
        self.test_case_helper = TestCaseHelper(llm)

    def generate_test_cases(self, state: SDLCState) -> SDLCState:
        """Generate test cases from functional documents."""
        logging.info("In generate_test_cases...")
        
        test_cases = None
        if os.environ.get("PROJECT_ENVIRONMENT") != "development":
            test_cases = self.test_case_helper.generate_test_cases_from_llm(
                state.functional_documents
            )
        else:
            time.sleep(2)
            test_cases = CONSTANT_TEST_CASES
            
        logging.info("Test cases generated successfully!")
        return {
            "test_cases": test_cases,
            "test_cases_status": "pending_approval",
            "test_cases_messages": AIMessage(
                content="Please review test cases and provide feedback or type 'Approved' if you're satisfied."
            ),
        }

    def test_cases_review(self, state: SDLCState) -> SDLCState:
        """Review test cases based on feedback."""
        logging.info("In test_cases_review...")
        user_feedback = state.test_cases_messages[-1].content.lower().strip()
        logging.info(f"user feedback: {user_feedback}")
        approved = user_feedback == "approved"
        
        return {
            "test_cases_status": "approved" if approved else "feedback",
            "test_cases_messages": AIMessage(
                content="Great! Test cases have been finalized. You can now proceed with next steps."
                if approved else
                "I've received your feedback. I'll revise the test cases accordingly."
            ),
        }

    def should_fix_test_cases(self, state: SDLCState) -> Literal["feedback", "approved"]:
        """Determine if test cases need revision."""
        return "approved" if state.test_cases_status == 'approved' else 'feedback'

    def revised_test_cases(self, state: SDLCState) -> SDLCState:
        """Revise test cases based on feedback."""
        logging.info("In revised_test_cases...")
        user_feedback = state.test_cases_messages[-2].content.lower().strip()
        revised_count = state.revised_count + 1
        logging.info(f"revised_count: {revised_count}")

        if revised_count == 3:
            return {
                "test_cases_messages": AIMessage(
                    content="Test cases have been revision maxed out. Please review the test cases and continue with the next step."
                ),
                "test_cases_status": "approved"
            }
        
        test_cases = None
        if os.environ.get("PROJECT_ENVIRONMENT") != "development":
            test_cases = self.test_case_helper.revised_test_cases_from_llm(
                state.test_cases, user_feedback
            )
        else:
            time.sleep(2)
            test_cases = CONSTANT_REVISED_TEST_CASES
            
        return {
            "test_cases": test_cases,
            "test_cases_messages": AIMessage(
                content="Please review revised test cases and provide additional feedback or type 'Approved' if you're satisfied."
            ),
            "test_cases_status": "pending_approval",
            "revised_count": revised_count
        }
```

---

### `src/sdlccopilot/nodes/qa_testing_nodes.py`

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
    
    def __init__(self, gemini_llm, anthropic_llm):
        """Initialize with LLM instances."""
        self.qa_testing_helper = QATestingHelper(gemini_llm, anthropic_llm)
        
    def perform_qa_testing(self, state: SDLCState) -> SDLCState:
        """Perform QA testing on the codebase."""
        logging.info("In perform_qa_testing...")
        test_cases = state.test_cases
        
        qa_testing = None
        if os.environ.get("PROJECT_ENVIRONMENT") != "development":
            qa_testing = self.qa_testing_helper.perform_qa_testing_with_llm(
                test_cases, state.backend_code
            )
        else:
            time.sleep(2)
            qa_testing = CONSTANT_QA_TESTING_RESULTS
        
        if qa_testing['summary']['pass_percentage'] > 50:
            logging.info("QA testing passed.")
            return {
                "qa_testing": qa_testing,
                "qa_testing_status": "passed",
                "qa_testing_messages": AIMessage(
                    content="Great! QA testing has been completed successfully. You can now proceed with deployment."
                )
            }
        else:
            logging.info("QA testing failed.")
            return {
                "qa_testing": qa_testing,
                "qa_testing_status": "failed",
                "qa_testing_messages": AIMessage(
                    content="QA testing has failed. I'll revise the code according to the QA testing results."
                )
            }

    def should_fix_code_after_qa_testing(self, state: SDLCState) -> Literal["passed", "failed"]:
        """Determine if code needs fixes after QA testing."""
        return "passed" if state.qa_testing_status == 'passed' else 'failed'

    def fix_code_after_qa_testing(self, state: SDLCState) -> SDLCState:
        """Fix code based on QA testing failures."""
        logging.info("In fix_code_after_qa_testing...")
        code_type = "backend"
        revised_count = state.revised_count + 1
        logging.info(f"revised_count: {revised_count}")

        if revised_count == 3:
            return {
                f"{code_type}_messages": AIMessage(
                    content="Code has been revision maxed out. Please review the code and continue with the next step."
                ),
                f"{code_type}_status": "approved"
            }
        
        failed_test_cases = [
            tc for tc in state.qa_testing.get('test_results', []) 
            if tc.get('status') == "failed"
        ]
        
        revised_code = None
        if os.environ.get("PROJECT_ENVIRONMENT") != "development":
            revised_code = self.qa_testing_helper.revised_backend_code_with_qa_testing_from_llm(
                state.backend_code, failed_test_cases
            )
        else:
            time.sleep(2)
            revised_code = CONSTANT_REVISED_BACKEND_CODE
            
        logging.info("Fixed code after QA testing completed!")
        return {
            f"{code_type}_code": revised_code,
            f"{code_type}_messages": AIMessage(
                content=f"Please review revised {code_type} code and provide additional feedback or type 'Approved' if you're satisfied."
            ),
            f"{code_type}_status": "pending_approval",
            "revised_count": revised_count
        }
```

---

### `src/sdlccopilot/nodes/deployment_nodes.py`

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
        """Initialize with LLM instance."""
        self.deployment_helper = DeploymentHelper(llm)
        
    def generate_deployment_steps(self, state: SDLCState) -> SDLCState:
        """Generate deployment steps for the application."""
        logging.info("In generate_deployment_steps...")
        frontend_code = state.frontend_code
        backend_code = state.backend_code
        
        deployment_steps = None
        if os.environ.get("PROJECT_ENVIRONMENT") != "development":
            deployment_steps = self.deployment_helper.generate_deployment_steps_with_llm(
                frontend_code, backend_code
            )
        else:
            time.sleep(2)
            deployment_steps = CONSTANT_DEPLOYMENT_STEPS
            
        logging.info("Deployment steps generated successfully!")
        return {
            "deployment_steps": deployment_steps,
            "deployment_status": "approved",
            "deployment_messages": AIMessage(
                content="Please follow these steps to deploy the application. Congratulations on completing the SDLC process!"
            )
        }
```

---

### `src/sdlccopilot/helpers/__init__.py`

```python
"""Helper modules for LLM interactions in SDLC Copilot."""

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

### `src/sdlccopilot/helpers/user_story.py`

```python
"""User story generation helper with LLM integration."""

from typing import List, Dict, Any
from src.sdlccopilot.logger import logging
import json


class UserStoryHelper:
    """Helper class for user story generation using LLM."""
    
    def __init__(self, llm):
        """Initialize with LLM instance."""
        self.llm = llm
    
    def generate_user_stories_with_llm(
        self, 
        project_title: str, 
        project_description: str, 
        requirements: List[str]
    ) -> List[Dict[str, Any]]:
        """Generate user stories from project requirements using LLM.
        
        Args:
            project_title: Title of the project
            project_description: Description of the project
            requirements: List of project requirements
            
        Returns:
            List of user story dictionaries
        """
        logging.info("Generating user stories with LLM...")
        
        prompt = f"""You are an expert Agile Product Owner. Generate comprehensive user stories for the following project.

Project Title: {project_title}
Project Description: {project_description}

Requirements:
{chr(10).join(f'- {req}' for req in requirements)}

Generate user stories in the following JSON format:
[
    {{
        "story_id": "US-001",
        "title": "Brief title",
        "description": "As a [user type], I want to [action] so that [benefit]",
        "acceptance_criteria": ["Criterion 1", "Criterion 2"],
        "priority": "high|medium|low",
        "story_points": 1-13
    }}
]

Generate at least 5-10 user stories covering all requirements. Return ONLY valid JSON."""

        response = self.llm.invoke(prompt)
        
        try:
            # Extract JSON from response
            content = response.content
            if "```json" in content:
                content = content.split("```json")[1].split("```")[0]
            elif "```" in content:
                content = content.split("```")[1].split("```")[0]
            
            user_stories = json.loads(content.strip())
            logging.info(f"Generated {len(user_stories)} user stories")
            return user_stories
        except json.JSONDecodeError as e:
            logging.error(f"Failed to parse user stories JSON: {e}")
            return []
    
    def revised_user_stories_with_llm(
        self, 
        current_stories: List[Dict[str, Any]], 
        feedback: str
    ) -> List[Dict[str, Any]]:
        """Revise user stories based on feedback.
        
        Args:
            current_stories: Current list of user stories
            feedback: User feedback for revision
            
        Returns:
            Revised list of user story dictionaries
        """
        logging.info("Revising user stories with LLM...")
        
        prompt = f"""You are an expert Agile Product Owner. Revise the following user stories based on the feedback provided.

Current User Stories:
{json.dumps(current_stories, indent=2)}

Feedback:
{feedback}

Revise the user stories to address the feedback. Maintain the same JSON format:
[
    {{
        "story_id": "US-001",
        "title": "Brief title",
        "description": "As a [user type], I want to [action] so that [benefit]",
        "acceptance_criteria": ["Criterion 1", "Criterion 2"],
        "priority": "high|medium|low",
        "story_points": 1-13
    }}
]

Return ONLY valid JSON."""

        response = self.llm.invoke(prompt)
        
        try:
            content = response.content
            if "```json" in content:
                content = content.split("```json")[1].split("```")[0]
            elif "```" in content:
                content = content.split("```")[1].split("```")[0]
            
            revised_stories = json.loads(content.strip())
            logging.info(f"Revised to {len(revised_stories)} user stories")
            return revised_stories
        except json.JSONDecodeError as e:
            logging.error(f"Failed to parse revised user stories JSON: {e}")
            return current_stories
```

---

### `src/sdlccopilot/helpers/document.py`

```python
"""Document generation helper with LLM integration."""

from typing import List, Dict, Any
from src.sdlccopilot.logger import logging


class DocumentHelper:
    """Helper class for document generation using LLM."""
    
    def __init__(self, llm):
        """Initialize with LLM instance."""
        self.llm = llm
    
    def generate_functional_document_from_llm(
        self, 
        user_stories: List[Dict[str, Any]]
    ) -> str:
        """Generate functional design document from user stories.
        
        Args:
            user_stories: List of user story dictionaries
            
        Returns:
            Functional design document as markdown string
        """
        logging.info("Generating functional document with LLM...")
        
        prompt = f"""You are an expert Business Analyst. Create a comprehensive Functional Requirements Document (FRD) based on the following user stories.

User Stories:
{user_stories}

Generate a detailed FRD in Markdown format including:
1. Executive Summary
2. Project Scope
3. Functional Requirements (mapped to user stories)
4. User Interface Requirements
5. Business Rules
6. Data Requirements
7. Integration Requirements
8. Non-Functional Requirements
9. Assumptions and Dependencies
10. Glossary

Be thorough and professional."""

        response = self.llm.invoke(prompt)
        logging.info("Functional document generated")
        return response.content
    
    def revised_functional_document_from_llm(
        self, 
        current_document: str, 
        feedback: str
    ) -> str:
        """Revise functional document based on feedback.
        
        Args:
            current_document: Current functional document
            feedback: User feedback for revision
            
        Returns:
            Revised functional document as markdown string
        """
        logging.info("Revising functional document with LLM...")
        
        prompt = f"""You are an expert Business Analyst. Revise the following Functional Requirements Document based on the feedback provided.

Current Document:
{current_document}

Feedback:
{feedback}

Revise the document to address the feedback while maintaining professional quality and completeness. Return the full revised document in Markdown format."""

        response = self.llm.invoke(prompt)
        logging.info("Functional document revised")
        return response.content
    
    def generate_technical_document_from_llm(
        self, 
        functional_document: str, 
        user_stories: List[Dict[str, Any]]
    ) -> str:
        """Generate technical design document.
        
        Args:
            functional_document: Functional requirements document
            user_stories: List of user story dictionaries
            
        Returns:
            Technical design document as markdown string
        """
        logging.info("Generating technical document with LLM...")
        
        prompt = f"""You are an expert Software Architect. Create a comprehensive Technical Design Document (TDD) based on the following functional requirements and user stories.

Functional Requirements:
{functional_document}

User Stories:
{user_stories}

Generate a detailed TDD in Markdown format including:
1. System Overview
2. Architecture Design (with component diagrams described)
3. Technology Stack Recommendations
4. Database Design (with ERD described)
5. API Design (RESTful endpoints)
6. Security Architecture
7. Scalability Considerations
8. Error Handling Strategy
9. Deployment Architecture
10. Development Guidelines

Be thorough and include code examples where appropriate."""

        response = self.llm.invoke(prompt)
        logging.info("Technical document generated")
        return response.content
    
    def revised_technical_document_from_llm(
        self, 
        current_document: str, 
        feedback: str
    ) -> str:
        """Revise technical document based on feedback.
        
        Args:
            current_document: Current technical document
            feedback: User feedback for revision
            
        Returns:
            Revised technical document as markdown string
        """
        logging.info("Revising technical document with LLM...")
        
        prompt = f"""You are an expert Software Architect. Revise the following Technical Design Document based on the feedback provided.

Current Document:
{current_document}

Feedback:
{feedback}

Revise the document to address the feedback while maintaining technical accuracy and completeness. Return the full revised document in Markdown format."""

        response = self.llm.invoke(prompt)
        logging.info("Technical document revised")
        return response.content
```

---

### `src/sdlccopilot/helpers/code.py`

```python
"""Code generation helper with LLM integration."""

from typing import List, Dict, Any
from src.sdlccopilot.logger import logging


class CodeHelper:
    """Helper class for code generation using LLM."""
    
    def __init__(self, llm):
        """Initialize with LLM instance."""
        self.llm = llm
    
    def generate_frontend_code_from_llm(
        self, 
        user_stories: List[Dict[str, Any]]
    ) -> str:
        """Generate frontend code from user stories.
        
        Args:
            user_stories: List of user story dictionaries
            
        Returns:
            Frontend code as string
        """
        logging.info("Generating frontend code with LLM...")
        
        prompt = f"""You are an expert Frontend Developer. Generate production-ready React frontend code based on the following user stories.

User Stories:
{user_stories}

Generate complete React code including:
1. Component structure with proper file organization
2. State management (React hooks or Context)
3. API integration layer
4. Form handling with validation
5. Error handling and loading states
6. Responsive design with Tailwind CSS
7. TypeScript types/interfaces

Provide complete, working code files with proper imports and exports. Use modern React patterns and best practices."""

        response = self.llm.invoke(prompt)
        logging.info("Frontend code generated")
        return response.content
    
    def revised_frontend_code_from_llm(
        self, 
        current_code: str, 
        feedback: str
    ) -> str:
        """Revise frontend code based on feedback.
        
        Args:
            current_code: Current frontend code
            feedback: User feedback for revision
            
        Returns:
            Revised frontend code as string
        """
        logging.info("Revising frontend code with LLM...")
        
        prompt = f"""You are an expert Frontend Developer. Revise the following React frontend code based on the feedback provided.

Current Code:
{current_code}

Feedback:
{feedback}

Revise the code to address the feedback while maintaining code quality and best practices. Return the complete revised code."""

        response = self.llm.invoke(prompt)
        logging.info("Frontend code revised")
        return response.content
    
    def generate_backend_code_from_llm(
        self, 
        user_stories: List[Dict[str, Any]]
    ) -> str:
        """Generate backend code from user stories.
        
        Args:
            user_stories: List of user story dictionaries
            
        Returns:
            Backend code as string
        """
        logging.info("Generating backend code with LLM...")
        
        prompt = f"""You are an expert Backend Developer. Generate production-ready Python FastAPI backend code based on the following user stories.

User Stories:
{user_stories}

Generate complete FastAPI code including:
1. API routes with proper HTTP methods
2. Pydantic models for request/response validation
3. Database models (SQLAlchemy)
4. Authentication/Authorization middleware
5. Error handling with proper HTTP status codes
6. Input validation and sanitization
7. Logging and monitoring hooks
8. Unit test stubs

Provide complete, working code files with proper imports. Follow Python best practices and PEP 8 guidelines."""

        response = self.llm.invoke(prompt)
        logging.info("Backend code generated")
        return response.content
    
    def revised_backend_code_from_llm(
        self, 
        current_code: str, 
        feedback: str
    ) -> str:
        """Revise backend code based on feedback.
        
        Args:
            current_code: Current backend code
            feedback: User feedback for revision
            
        Returns:
            Revised backend code as string
        """
        logging.info("Revising backend code with LLM...")
        
        prompt = f"""You are an expert Backend Developer. Revise the following Python FastAPI backend code based on the feedback provided.

Current Code:
{current_code}

Feedback:
{feedback}

Revise the code to address the feedback while maintaining code quality and best practices. Return the complete revised code."""

        response = self.llm.invoke(prompt)
        logging.info("Backend code revised")
        return response.content
```

---

### `src/sdlccopilot/helpers/security_review.py`

```python
"""Security review helper with LLM integration."""

from typing import List, Dict, Any
from src.sdlccopilot.logger import logging
import json


class SecurityReviewHelper:
    """Helper class for security review using LLM."""
    
    def __init__(self, gemini_llm, anthropic_llm):
        """Initialize with LLM instances."""
        self.gemini_llm = gemini_llm
        self.anthropic_llm = anthropic_llm
    
    def generate_security_reviews_from_llm(
        self, 
        backend_code: str
    ) -> List[Dict[str, Any]]:
        """Generate security review findings for backend code.
        
        Args:
            backend_code: Backend code to review
            
        Returns:
            List of security review findings
        """
        logging.info("Generating security reviews with LLM...")
        
        prompt = f"""You are an expert Security Engineer. Perform a comprehensive security review of the following backend code.

Code:
{backend_code}

Identify security vulnerabilities and provide findings in the following JSON format:
[
    {{
        "review_id": "SEC-001",
        "vulnerability": "Vulnerability type (e.g., SQL Injection, XSS)",
        "severity": "critical|high|medium|low",
        "description": "Detailed description of the vulnerability",
        "recommendation": "How to fix the vulnerability",
        "affected_code": "Code snippet that is vulnerable",
        "cwe_id": "CWE-XXX if applicable"
    }}
]

Be thorough and check for:
- Injection vulnerabilities (SQL, NoSQL, Command)
- Authentication/Authorization issues
- Sensitive data exposure
- Security misconfiguration
- Cross-Site Scripting (XSS)
- Insecure deserialization
- Using components with known vulnerabilities
- Insufficient logging and monitoring

Return ONLY valid JSON."""

        response = self.gemini_llm.invoke(prompt)
        
        try:
            content = response.content
            if "```json" in content:
                content = content.split("```json")[1].split("```")[0]
            elif "```" in content:
                content = content.split("```")[1].split("```")[0]
            
            security_reviews = json.loads(content.strip())
            logging.info(f"Generated {len(security_reviews)} security findings")
            return security_reviews
        except json.JSONDecodeError as e:
            logging.error(f"Failed to parse security reviews JSON: {e}")
            return []
    
    def revised_backend_code_with_security_reviews_from_llm(
        self, 
        backend_code: str, 
        security_reviews: List[Dict[str, Any]], 
        feedback: str
    ) -> str:
        """Revise backend code to address security findings.
        
        Args:
            backend_code: Current backend code
            security_reviews: List of security findings
            feedback: Additional user feedback
            
        Returns:
            Revised backend code as string
        """
        logging.info("Revising backend code for security with LLM...")
        
        prompt = f"""You are an expert Security Engineer and Backend Developer. Revise the following backend code to address the security vulnerabilities identified.

Current Code:
{backend_code}

Security Findings:
{json.dumps(security_reviews, indent=2)}

Additional Feedback:
{feedback}

Fix all identified security vulnerabilities while maintaining functionality. Return the complete revised code with security improvements."""

        response = self.anthropic_llm.invoke(prompt)
        logging.info("Backend code revised for security")
        return response.content
```

---

### `src/sdlccopilot/helpers/test_case.py`

```python
"""Test case generation helper with LLM integration."""

from typing import List, Dict, Any
from src.sdlccopilot.logger import logging
import json


class TestCaseHelper:
    """Helper class for test case generation using LLM."""
    
    def __init__(self, llm):
        """Initialize with LLM instance."""
        self.llm = llm
    
    def generate_test_cases_from_llm(
        self, 
        functional_documents: str
    ) -> List[Dict[str, Any]]:
        """Generate test cases from functional documents.
        
        Args:
            functional_documents: Functional requirements document
            
        Returns:
            List of test case dictionaries
        """
        logging.info("Generating test cases with LLM...")
        
        prompt = f"""You are an expert QA Engineer. Generate comprehensive test cases based on the following functional requirements.

Functional Requirements:
{functional_documents}

Generate test cases in the following JSON format:
[
    {{
        "test_id": "TC-001",
        "description": "Test case description",
        "steps": ["Step 1", "Step 2", "Step 3"],
        "expected_result": "Expected outcome",
        "status": "draft",
        "test_type": "unit|integration|e2e|functional"
    }}
]

Generate comprehensive test cases covering:
- Happy path scenarios
- Edge cases
- Error handling
- Boundary conditions
- Security testing
- Performance considerations

Return ONLY valid JSON."""

        response = self.llm.invoke(prompt)
        
        try:
            content = response.content
            if "```json" in content:
                content = content.split("```json")[1].split("```")[0]
            elif "```" in content:
                content = content.split("```")[1].split("```")[0]
            
            test_cases = json.loads(content.strip())
            logging.info(f"Generated {len(test_cases)} test cases")
            return test_cases
        except json.JSONDecodeError as e:
            logging.error(f"Failed to parse test cases JSON: {e}")
            return []
    
    def revised_test_cases_from_llm(
        self, 
        current_test_cases: List[Dict[str, Any]], 
        feedback: str
    ) -> List[Dict[str, Any]]:
        """Revise test cases based on feedback.
        
        Args:
            current_test_cases: Current list of test cases
            feedback: User feedback for revision
            
        Returns:
            Revised list of test case dictionaries
        """
        logging.info("Revising test cases with LLM...")
        
        prompt = f"""You are an expert QA Engineer. Revise the following test cases based on the feedback provided.

Current Test Cases:
{json.dumps(current_test_cases, indent=2)}

Feedback:
{feedback}

Revise the test cases to address the feedback. Maintain the same JSON format:
[
    {{
        "test_id": "TC-001",
        "description": "Test case description",
        "steps": ["Step 1", "Step 2", "Step 3"],
        "expected_result": "Expected outcome",
        "status": "draft",
        "test_type": "unit|integration|e2e|functional"
    }}
]

Return ONLY valid JSON."""

        response = self.llm.invoke(prompt)
        
        try:
            content = response.content
            if "```json" in content:
                content = content.split("```json")[1].split("```")[0]
            elif "```" in content:
                content = content.split("```")[1].split("```")[0]
            
            revised_test_cases = json.loads(content.strip())
            logging.info(f"Revised to {len(revised_test_cases)} test cases")
            return revised_test_cases
        except json.JSONDecodeError as e:
            logging.error(f"Failed to parse revised test cases JSON: {e}")
            return current_test_cases
```

---

### `src/sdlccopilot/helpers/qa_testing.py`

```python
"""QA testing helper with LLM integration."""

from typing import List, Dict, Any
from src.sdlccopilot.logger import logging
import json


class QATestingHelper:
    """Helper class for QA testing simulation using LLM."""
    
    def __init__(self, gemini_llm, anthropic_llm):
        """Initialize with LLM instances."""
        self.gemini_llm = gemini_llm
        self.anthropic_llm = anthropic_llm
    
    def perform_qa_testing_with_llm(
        self, 
        test_cases: List[Dict[str, Any]], 
        backend_code: str
    ) -> Dict[str, Any]:
        """Simulate QA testing execution.
        
        Args:
            test_cases: List of test cases to execute
            backend_code: Backend code to test against
            
        Returns:
            QA testing results dictionary
        """
        logging.info("Performing QA testing with LLM...")
        
        prompt = f"""You are an expert QA Engineer. Simulate executing the following test cases against the provided code and generate realistic test results.

Test Cases:
{json.dumps(test_cases, indent=2)}

Code Under Test:
{backend_code}

Simulate test execution and return results in the following JSON format:
{{
    "test_results": [
        {{
            "test_id": "TC-001",
            "status": "passed|failed",
            "execution_time": 0.5,
            "error_message": "Error message if failed, null if passed"
        }}
    ],
    "summary": {{
        "total_tests": 10,
        "passed": 8,
        "failed": 2,
        "pass_percentage": 80.0
    }}
}}

Be realistic - some tests may fail based on code quality. Return ONLY valid JSON."""

        response = self.gemini_llm.invoke(prompt)
        
        try:
            content = response.content
            if "```json" in content:
                content = content.split("```json")[1].split("```")[0]
            elif "```" in content:
                content = content.split("```")[1].split("```")[0]
            
            qa_results = json.loads(content.strip())
            logging.info(f"QA testing completed: {qa_results['summary']['pass_percentage']}% passed")
            return qa_results
        except json.JSONDecodeError as e:
            logging.error(f"Failed to parse QA results JSON: {e}")
            return {
                "test_results": [],
                "summary": {
                    "total_tests": 0,
                    "passed": 0,
                    "failed": 0,
                    "pass_percentage": 0.0
                }
            }
    
    def revised_backend_code_with_qa_testing_from_llm(
        self, 
        backend_code: str, 
        failed_test_cases: List[Dict[str, Any]]
    ) -> str:
        """Revise backend code to fix failing tests.
        
        Args:
            backend_code: Current backend code
            failed_test_cases: List of failed test cases
            
        Returns:
            Revised backend code as string
        """
        logging.info("Revising backend code based on QA failures with LLM...")
        
        prompt = f"""You are an expert Backend Developer. Revise the following backend code to fix the failing test cases.

Current Code:
{backend_code}

Failed Test Cases:
{json.dumps(failed_test_cases, indent=2)}

Fix the code to make all failing tests pass while maintaining existing functionality. Return the complete revised code."""

        response = self.anthropic_llm.invoke(prompt)
        logging.info("Backend code revised based on QA failures")
        return response.content
```

---

### `src/sdlccopilot/helpers/deployment.py`

```python
"""Deployment helper with LLM integration."""

from src.sdlccopilot.logger import logging


class DeploymentHelper:
    """Helper class for deployment step generation using LLM."""
    
    def __init__(self, llm):
        """Initialize with LLM instance."""
        self.llm = llm
    
    def generate_deployment_steps_with_llm(
        self, 
        frontend_code: str, 
        backend_code: str
    ) -> str:
        """Generate deployment steps for the application.
        
        Args:
            frontend_code: Frontend code to deploy
            backend_code: Backend code to deploy
            
        Returns:
            Deployment steps as markdown string
        """
        logging.info("Generating deployment steps with LLM...")
        
        prompt = f"""You are an expert DevOps Engineer. Generate comprehensive deployment steps for the following application.

Frontend Code Summary:
{frontend_code[:2000]}...

Backend Code Summary:
{backend_code[:2000]}...

Generate detailed deployment documentation in Markdown format including:

1. **Prerequisites**
   - Required tools and versions
   - Environment setup

2. **Local Development Setup**
   - Clone repository
   - Install dependencies
   - Environment configuration
   - Run locally

3. **Docker Deployment**
   - Dockerfile configuration
   - Docker Compose setup
   - Build and run commands

4. **Cloud Deployment Options**
   - AWS deployment steps
   - Google Cloud deployment steps
   - Railway/Render deployment steps

5. **CI/CD Pipeline**
   - GitHub Actions workflow
   - Automated testing
   - Deployment triggers

6. **Environment Variables**
   - Required variables
   - Secrets management

7. **Monitoring & Logging**
   - Health checks
   - Log aggregation
   - Alerting setup

8. **Rollback Procedures**
   - How to rollback
   - Database migrations

Be thorough and provide actual commands and configurations."""

        response = self.llm.invoke(prompt)
        logging.info("Deployment steps generated")
        return response.content
```

---

### `src/sdlccopilot/utils/__init__.py`

```python
"""Utility modules for SDLC Copilot."""

from .constants import *
```

---

### `src/sdlccopilot/utils/constants.py`

```python
"""Development constants for testing without LLM calls."""

# Sample User Stories for Development Mode
CONSTANT_USER_STORIES = [
    {
        "story_id": "US-001",
        "title": "User Registration",
        "description": "As a new user, I want to register an account so that I can access the platform.",
        "acceptance_criteria": [
            "User can enter email and password",
            "Email validation is performed",
            "Password meets security requirements (8+ chars, uppercase, number)",
            "Confirmation email is sent"
        ],
        "priority": "high",
        "story_points": 5
    },
    {
        "story_id": "US-002",
        "title": "User Login",
        "description": "As a registered user, I want to log in so that I can access my account.",
        "acceptance_criteria": [
            "User can enter credentials",
            "Invalid credentials show error message",
            "Successful login redirects to dashboard",
            "Session is created securely"
        ],
        "priority": "high",
        "story_points": 3
    },
    {
        "story_id": "US-003",
        "title": "Password Reset",
        "description": "As a user, I want to reset my password so that I can regain access if I forget it.",
        "acceptance_criteria": [
            "User can request password reset via email",
            "Reset link expires after 24 hours",
            "New password must meet security requirements"
        ],
        "priority": "medium",
        "story_points": 3
    }
]

CONSTANT_REVISED_USER_STORIES = [
    {
        "story_id": "US-001",
        "title": "User Registration with OAuth",
        "description": "As a new user, I want to register an account using email or OAuth so that I can access the platform quickly.",
        "acceptance_criteria": [
            "User can register with email/password",
            "User can register with Google OAuth",
            "User can register with GitHub OAuth",
            "Email validation is performed",
            "Password meets security requirements",
            "Confirmation email is sent for email registration"
        ],
        "priority": "high",
        "story_points": 8
    },
    {
        "story_id": "US-002",
        "title": "User Login with MFA",
        "description": "As a registered user, I want to log in with optional MFA so that my account is secure.",
        "acceptance_criteria": [
            "User can enter credentials",
            "Optional MFA via authenticator app",
            "Invalid credentials show error message",
            "Successful login redirects to dashboard",
            "Session is created securely with JWT"
        ],
        "priority": "high",
        "story_points": 5
    }
]

# Sample Functional Document
CONSTANT_FUNCTIONAL_DOCUMENT = """# Functional Requirements Document

## 1. Executive Summary
This document outlines the functional requirements for the user management system.

## 2. User Registration
- Users can register with email and password
- OAuth integration for Google and GitHub
- Email verification required

## 3. Authentication
- JWT-based authentication
- Optional MFA support
- Session management

## 4. User Profile
- View and edit profile information
- Change password functionality
- Account deletion option
"""

CONSTANT_REVISED_FUNCTIONAL_DOCUMENT = """# Functional Requirements Document (Revised)

## 1. Executive Summary
This document outlines the comprehensive functional requirements for the user management system with enhanced security features.

## 2. User Registration
- Users can register with email and password
- OAuth integration for Google, GitHub, and Microsoft
- Email verification required within 24 hours
- CAPTCHA protection against bots

## 3. Authentication
- JWT-based authentication with refresh tokens
- Mandatory MFA for admin users
- Optional MFA for regular users
- Session management with automatic timeout
- Rate limiting on login attempts

## 4. User Profile
- View and edit profile information
- Change password with current password verification
- Account deletion with 30-day grace period
- Activity log viewing
"""

# Sample Technical Document
CONSTANT_TECHNICAL_DOCUMENT = """# Technical Design Document

## 1. Architecture Overview
Microservices architecture with API Gateway pattern.

## 2. Technology Stack
- Frontend: React with TypeScript
- Backend: Python FastAPI
- Database: PostgreSQL
- Cache: Redis
- Message Queue: RabbitMQ

## 3. API Design
RESTful API with OpenAPI specification.

## 4. Security
- JWT tokens with RS256 signing
- HTTPS only
- Input validation and sanitization
"""

CONSTANT_REVISED_TECHNICAL_DOCUMENT = """# Technical Design Document (Revised)

## 1. Architecture Overview
Microservices architecture with API Gateway pattern and event-driven communication.

## 2. Technology Stack
- Frontend: React 18 with TypeScript 5
- Backend: Python 3.11 FastAPI
- Database: PostgreSQL 15 with read replicas
- Cache: Redis Cluster
- Message Queue: Apache Kafka
- Container: Docker with Kubernetes

## 3. API Design
RESTful API with OpenAPI 3.0 specification.
GraphQL endpoint for complex queries.

## 4. Security
- JWT tokens with RS256 signing and rotation
- HTTPS only with TLS 1.3
- Input validation and sanitization
- WAF integration
- DDoS protection
"""

# Sample Frontend Code
CONSTANT_FRONTEND_CODE = """// React Frontend Code
import React, { useState } from 'react';
import { useAuth } from './hooks/useAuth';

export const LoginForm: React.FC = () => {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const { login, loading, error } = useAuth();

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    await login(email, password);
  };

  return (
    <form onSubmit={handleSubmit} className="space-y-4">
      <input
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        placeholder="Email"
        className="w-full p-2 border rounded"
      />
      <input
        type="password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
        placeholder="Password"
        className="w-full p-2 border rounded"
      />
      {error && <p className="text-red-500">{error}</p>}
      <button
        type="submit"
        disabled={loading}
        className="w-full p-2 bg-blue-500 text-white rounded"
      >
        {loading ? 'Loading...' : 'Login'}
      </button>
    </form>
  );
};
"""

CONSTANT_REVISED_FRONTEND_CODE = """// React Frontend Code (Revised with MFA)
import React, { useState } from 'react';
import { useAuth } from './hooks/useAuth';
import { MFAInput } from './components/MFAInput';

export const LoginForm: React.FC = () => {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [mfaCode, setMfaCode] = useState('');
  const [showMFA, setShowMFA] = useState(false);
  const { login, verifyMFA, loading, error } = useAuth();

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    const result = await login(email, password);
    if (result.requiresMFA) {
      setShowMFA(true);
    }
  };

  const handleMFASubmit = async () => {
    await verifyMFA(mfaCode);
  };

  if (showMFA) {
    return (
      <MFAInput
        value={mfaCode}
        onChange={setMfaCode}
        onSubmit={handleMFASubmit}
        loading={loading}
        error={error}
      />
    );
  }

  return (
    <form onSubmit={handleSubmit} className="space-y-4">
      <input
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        placeholder="Email"
        className="w-full p-2 border rounded"
        required
      />
      <input
        type="password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
        placeholder="Password"
        className="w-full p-2 border rounded"
        required
        minLength={8}
      />
      {error && <p className="text-red-500">{error}</p>}
      <button
        type="submit"
        disabled={loading}
        className="w-full p-2 bg-blue-500 text-white rounded hover:bg-blue-600 disabled:opacity-50"
      >
        {loading ? 'Loading...' : 'Login'}
      </button>
    </form>
  );
};
"""

# Sample Backend Code
CONSTANT_BACKEND_CODE = """# FastAPI Backend Code
from fastapi import FastAPI, HTTPException, Depends
from pydantic import BaseModel, EmailStr
from passlib.context import CryptContext
import jwt

app = FastAPI()
pwd_context = CryptContext(schemes=["bcrypt"])

class UserCreate(BaseModel):
    email: EmailStr
    password: str

class UserLogin(BaseModel):
    email: EmailStr
    password: str

@app.post("/api/auth/register")
async def register(user: UserCreate):
    hashed_password = pwd_context.hash(user.password)
    # Save to database
    return {"message": "User registered successfully"}

@app.post("/api/auth/login")
async def login(user: UserLogin):
    # Verify credentials
    token = jwt.encode({"email": user.email}, "secret", algorithm="HS256")
    return {"access_token": token}
"""

CONSTANT_REVISED_BACKEND_CODE = """# FastAPI Backend Code (Revised with Security)
from fastapi import FastAPI, HTTPException, Depends, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from pydantic import BaseModel, EmailStr, validator
from passlib.context import CryptContext
from datetime import datetime, timedelta
import jwt
import secrets

app = FastAPI()
security = HTTPBearer()
pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

SECRET_KEY = secrets.token_urlsafe(32)
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 30

class UserCreate(BaseModel):
    email: EmailStr
    password: str
    
    @validator('password')
    def validate_password(cls, v):
        if len(v) < 8:
            raise ValueError('Password must be at least 8 characters')
        if not any(c.isupper() for c in v):
            raise ValueError('Password must contain uppercase letter')
        if not any(c.isdigit() for c in v):
            raise ValueError('Password must contain a digit')
        return v

class UserLogin(BaseModel):
    email: EmailStr
    password: str

def create_access_token(data: dict, expires_delta: timedelta = None):
    to_encode = data.copy()
    expire = datetime.utcnow() + (expires_delta or timedelta(minutes=15))
    to_encode.update({"exp": expire})
    return jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)

@app.post("/api/auth/register", status_code=status.HTTP_201_CREATED)
async def register(user: UserCreate):
    hashed_password = pwd_context.hash(user.password)
    # Save to database with parameterized query
    return {"message": "User registered successfully"}

@app.post("/api/auth/login")
async def login(user: UserLogin):
    # Verify credentials with constant-time comparison
    access_token = create_access_token(
        data={"sub": user.email},
        expires_delta=timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)
    )
    return {"access_token": access_token, "token_type": "bearer"}
"""

# Sample Security Review
CONSTANT_SECURITY_REVIEW = [
    {
        "review_id": "SEC-001",
        "vulnerability": "Hardcoded Secret Key",
        "severity": "critical",
        "description": "JWT secret key is hardcoded in the source code",
        "recommendation": "Use environment variables for secret keys",
        "affected_code": 'SECRET_KEY = "secret"',
        "cwe_id": "CWE-798"
    },
    {
        "review_id": "SEC-002",
        "vulnerability": "Weak Password Policy",
        "severity": "medium",
        "description": "No password complexity requirements enforced",
        "recommendation": "Implement password validation with complexity rules",
        "affected_code": "password: str",
        "cwe_id": "CWE-521"
    }
]

# Sample Test Cases
CONSTANT_TEST_CASES = [
    {
        "test_id": "TC-001",
        "description": "Test user registration with valid data",
        "steps": [
            "Send POST request to /api/auth/register",
            "Include valid email and password in body",
            "Verify response status is 201"
        ],
        "expected_result": "User is created successfully",
        "status": "draft",
        "test_type": "integration"
    },
    {
        "test_id": "TC-002",
        "description": "Test user login with valid credentials",
        "steps": [
            "Send POST request to /api/auth/login",
            "Include valid credentials",
            "Verify JWT token is returned"
        ],
        "expected_result": "Access token is returned",
        "status": "draft",
        "test_type": "integration"
    },
    {
        "test_id": "TC-003",
        "description": "Test login with invalid credentials",
        "steps": [
            "Send POST request to /api/auth/login",
            "Include invalid password",
            "Verify 401 status is returned"
        ],
        "expected_result": "Authentication error is returned",
        "status": "draft",
        "test_type": "integration"
    }
]

CONSTANT_REVISED_TEST_CASES = [
    {
        "test_id": "TC-001",
        "description": "Test user registration with valid data",
        "steps": [
            "Send POST request to /api/auth/register",
            "Include valid email and strong password",
            "Verify response status is 201",
            "Verify user exists in database"
        ],
        "expected_result": "User is created and can be retrieved",
        "status": "ready",
        "test_type": "integration"
    },
    {
        "test_id": "TC-002",
        "description": "Test user registration with weak password",
        "steps": [
            "Send POST request to /api/auth/register",
            "Include valid email and weak password (< 8 chars)",
            "Verify response status is 422"
        ],
        "expected_result": "Validation error for password",
        "status": "ready",
        "test_type": "integration"
    }
]

# Sample QA Testing Results
CONSTANT_QA_TESTING_RESULTS = {
    "test_results": [
        {
            "test_id": "TC-001",
            "status": "passed",
            "execution_time": 0.45,
            "error_message": None
        },
        {
            "test_id": "TC-002",
            "status": "passed",
            "execution_time": 0.32,
            "error_message": None
        },
        {
            "test_id": "TC-003",
            "status": "passed",
            "execution_time": 0.28,
            "error_message": None
        }
    ],
    "summary": {
        "total_tests": 3,
        "passed": 3,
        "failed": 0,
        "pass_percentage": 100.0
    }
}

# Sample Deployment Steps
CONSTANT_DEPLOYMENT_STEPS = """# Deployment Guide

## Prerequisites
- Docker and Docker Compose installed
- Python 3.11+
- Node.js 18+
- Redis server

## Local Development

```bash
# Clone repository
git clone <repo-url>
cd sdlc-copilot

# Backend setup
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn app:app --reload

# Frontend setup (new terminal)
cd frontend
npm install
npm run dev
```

## Docker Deployment

```bash
# Build and run
docker-compose up --build -d

# View logs
docker-compose logs -f
```

## Production Deployment

### Railway
1. Connect GitHub repository
2. Set environment variables
3. Deploy automatically on push

### Environment Variables
- `DATABASE_URL`: PostgreSQL connection string
- `REDIS_URL`: Redis connection string
- `JWT_SECRET`: Secret key for JWT signing
- `GOOGLE_API_KEY`: Google Gemini API key
- `ANTHROPIC_API_KEY`: Anthropic API key
"""
```

---

### `src/sdlccopilot/main.py`

```python
"""Main entry point for SDLC Copilot (for standalone testing)."""

from src.sdlccopilot.graph.sdlc_graph import SDLCGraphBuilder
from src.sdlccopilot.logger import logging


def main():
    """Main function for testing the SDLC workflow."""
    logging.info("Initializing SDLC Copilot...")
    
    # Build the workflow
    builder = SDLCGraphBuilder()
    workflow = builder.build()
    
    logging.info("SDLC Copilot workflow initialized successfully!")
    logging.info("Use the FastAPI server (app.py) for full functionality.")
    
    return workflow


if __name__ == "__main__":
    main()
```

---

### `tests/__init__.py`

```python
"""Test suite for SDLC Copilot."""
```

---

### `tests/conftest.py`

```python
"""Pytest configuration and fixtures."""

import pytest
from fastapi.testclient import TestClient
import os

# Set test environment
os.environ["PROJECT_ENVIRONMENT"] = "development"
os.environ["REDIS_HOST"] = "localhost"
os.environ["REDIS_PORT"] = "6379"


@pytest.fixture
def client():
    """Create test client."""
    from app import app
    return TestClient(app)


@pytest.fixture
def sample_project_requirements():
    """Sample project requirements for testing."""
    return {
        "title": "Test Project",
        "description": "A test project for unit testing the SDLC Copilot",
        "requirements": [
            "User authentication",
            "Data management",
            "Reporting dashboard"
        ]
    }
```

---

### `tests/test_api.py`

```python
"""API endpoint tests for SDLC Copilot."""

import pytest


def test_health_check(client):
    """Test health check endpoint."""
    response = client.get("/health")
    assert response.status_code == 200
    data = response.json()
    assert data["status"] == "healthy"
    assert "timestamp" in data
    assert data["version"] == "1.0.0"


def test_server_status(client):
    """Test server status endpoint."""
    response = client.get("/status")
    assert response.status_code == 200
    data = response.json()
    assert data["status"] == "OK"
    assert "running" in data["message"].lower()


def test_generate_user_stories(client, sample_project_requirements):
    """Test user story generation endpoint."""
    response = client.post(
        "/stories/generate",
        json=sample_project_requirements
    )
    assert response.status_code == 200
    data = response.json()
    assert "session_id" in data
    assert "user_stories" in data
    assert data["status"] in ["pending_approval", "completed"]


def test_generate_user_stories_invalid_input(client):
    """Test user story generation with invalid input."""
    response = client.post(
        "/stories/generate",
        json={"title": "", "description": "short", "requirements": []}
    )
    assert response.status_code == 422  # Validation error
```

---

### `tests/test_workflow.py`

```python
"""Workflow tests for SDLC Copilot."""

import pytest
from src.sdlccopilot.graph.sdlc_graph import SDLCGraphBuilder


def test_workflow_builds_successfully():
    """Test that the SDLC workflow builds without errors."""
    builder = SDLCGraphBuilder()
    workflow = builder.build()
    assert workflow is not None


def test_workflow_has_required_nodes():
    """Test that workflow contains all required nodes."""
    builder = SDLCGraphBuilder()
    workflow = builder.build()
    
    # Get the graph structure
    graph = workflow.get_graph()
    nodes = list(graph.nodes.keys())
    
    required_nodes = [
        "process_project_requirements",
        "generate_user_stories",
        "review_user_stories",
        "create_functional_documents",
        "create_technical_documents",
        "generate_frontend_code",
        "generate_backend_code",
        "generate_security_reviews",
        "generate_test_cases",
        "perform_qa_testing",
        "generate_deployment_steps"
    ]
    
    for node in required_nodes:
        assert node in nodes, f"Missing required node: {node}"
```

---

### `deploy/railway.json`

```json
{
  "$schema": "https://railway.app/railway.schema.json",
  "build": {
    "builder": "DOCKERFILE",
    "dockerfilePath": "Dockerfile"
  },
  "deploy": {
    "startCommand": "uvicorn app:app --host 0.0.0.0 --port $PORT",
    "healthcheckPath": "/health",
    "healthcheckTimeout": 30,
    "restartPolicyType": "ON_FAILURE",
    "restartPolicyMaxRetries": 3
  }
}
```

---

### `deploy/render.yaml`

```yaml
services:
  - type: web
    name: sdlc-copilot-api
    env: python
    buildCommand: pip install -r requirements.txt
    startCommand: uvicorn app:app --host 0.0.0.0 --port $PORT
    healthCheckPath: /health
    envVars:
      - key: PROJECT_ENVIRONMENT
        value: production
      - key: REDIS_HOST
        fromService:
          type: redis
          name: sdlc-copilot-redis
          property: host
      - key: REDIS_PORT
        fromService:
          type: redis
          name: sdlc-copilot-redis
          property: port
      - key: GROQ_API_KEY
        sync: false
      - key: GOOGLE_API_KEY
        sync: false
      - key: ANTHROPIC_API_KEY
        sync: false

  - type: redis
    name: sdlc-copilot-redis
    plan: free
```

---

### `deploy/fly.toml`

```toml
app = "sdlc-copilot"
primary_region = "iad"

[build]
  dockerfile = "Dockerfile"

[http_service]
  internal_port = 8000
  force_https = true
  auto_stop_machines = true
  auto_start_machines = true
  min_machines_running = 0

[[services]]
  protocol = "tcp"
  internal_port = 8000

  [[services.ports]]
    port = 80
    handlers = ["http"]

  [[services.ports]]
    port = 443
    handlers = ["tls", "http"]

  [[services.http_checks]]
    interval = "10s"
    timeout = "2s"
    grace_period = "5s"
    method = "GET"
    path = "/health"

[env]
  PROJECT_ENVIRONMENT = "production"
```

---

### `README.md`

```markdown
# SDLC Copilot

An AI-powered Software Development Life Cycle (SDLC) multi-agent platform using LangGraph to automate and assist in writing requirements, design documents, code, security reviews, test cases, and deployment steps.

## Features

- 🤖 **Multi-Agent Orchestration**: LangGraph state-machine workflow with specialized LLM agents
- 🔄 **Human-in-the-Loop**: Approval and feedback system at every stage
- 📝 **Complete SDLC Coverage**: From requirements to deployment
- 🔒 **Security Reviews**: Automated vulnerability detection
- 🧪 **QA Testing**: Simulated test execution
- 🚀 **Multi-Model Support**: Gemini, Groq, and Anthropic Claude

## Quick Start

### Prerequisites

- Python 3.11+
- Redis 7.x
- API keys for Gemini, Groq, and Anthropic

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd sdlc-copilot

# Create virtual environment
python -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Copy environment template
cp .env.example .env

# Edit .env with your API keys
nano .env

# Start Redis
redis-server

# Run the application
uvicorn app:app --reload
```

### Docker

```bash
docker-compose up --build
```

## API Documentation

Once running, visit:
- Swagger UI: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc

## Workflow

1. **Submit Requirements** → Generate User Stories
2. **Review & Approve** → Generate Functional Documents
3. **Review & Approve** → Generate Technical Documents
4. **Review & Approve** → Generate Frontend Code
5. **Review & Approve** → Generate Backend Code
6. **Review & Approve** → Security Review
7. **Review & Approve** → Generate Test Cases
8. **Review & Approve** → QA Testing
9. **Auto-proceed** → Deployment Steps

## License

MIT License
```

---

## Testing Instructions

**AGENT INSTRUCTION:** Run these commands to verify the build. Fix any failures before completing.

### Backend Tests

```bash
# Install dependencies
pip install -r requirements.txt

# Run tests
pytest tests/ -v --tb=short

# Run with coverage
pytest tests/ -v --cov=src --cov-report=html
```

### Integration Test

```bash
# Start services
docker-compose up -d

# Wait for services to be ready
sleep 10

# Test health endpoint
curl http://localhost:8000/health

# Test status endpoint
curl http://localhost:8000/status

# Test user story generation
curl -X POST http://localhost:8000/stories/generate \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Test Project",
    "description": "A test project for validation",
    "requirements": ["User authentication", "Data management"]
  }'
```

### Expected Test Results

- All pytest tests pass
- Health endpoint returns 200 with status "healthy"
- Status endpoint returns 200 with status "OK"
- User story generation returns session_id and user_stories

---

## Environment Variables

### `.env.example`

```bash
# Application
PROJECT_ENVIRONMENT=development

# Redis Configuration
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=

# LLM API Keys
GROQ_API_KEY=gsk_your_groq_api_key_here
GOOGLE_API_KEY=your_google_api_key_here
ANTHROPIC_API_KEY=sk-ant-your_anthropic_api_key_here

# LangSmith Observability (Optional)
LANGSMITH_API_KEY=lsv2_your_langsmith_api_key_here
LANGSMITH_PROJECT=sdlc-copilot
LANGSMITH_TRACING=true
```

### Setup Guide

1. **GROQ_API_KEY**: Get from https://console.groq.com/keys
2. **GOOGLE_API_KEY**: Get from https://makersuite.google.com/app/apikey
3. **ANTHROPIC_API_KEY**: Get from https://console.anthropic.com/settings/keys
4. **LANGSMITH_API_KEY**: Get from https://smith.langchain.com/settings

---

## Troubleshooting

### Common Issues

**"Session not found" or State Errors**
- Ensure Redis is running and accessible (`REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD` in `.env`)
- Verify that the `session_id` being passed to endpoints is active

**API Rate Limits / Authentication Errors**
- Ensure `GROQ_API_KEY`, `GOOGLE_API_KEY`, and `ANTHROPIC_API_KEY` are valid and have sufficient quota
- For LangSmith tracing errors, ensure `LANGSMITH_API_KEY` is configured correctly

**LangGraph Workflow Errors**
- Check that all node handlers are properly initialized
- Verify state schema matches expected types

### Debug Mode

Enable debug logging for FastAPI:

```bash
export PROJECT_ENVIRONMENT=development
uvicorn app:app --reload --log-level debug
```

### Redis Connection Issues

```bash
# Test Redis connection
redis-cli ping

# If using Docker
docker exec -it sdlc-copilot-redis-1 redis-cli ping
```

---

## Launch Checklist

### Pre-Launch

- [ ] All API keys configured and tested
- [ ] Redis connection verified
- [ ] Health endpoint returns 200
- [ ] User story generation works end-to-end
- [ ] All workflow stages tested manually
- [ ] Docker build succeeds
- [ ] Environment variables documented

### Launch Day

- [ ] Deploy to production environment
- [ ] Verify health checks pass
- [ ] Test one complete workflow
- [ ] Monitor error logs
- [ ] Set up alerting

### Post-Launch

- [ ] Monitor LangSmith traces for errors
- [ ] Review API response times
- [ ] Collect user feedback
- [ ] Plan iteration improvements

---

## Subdirectory Instructions

Place additional AGENTS.md files in subdirectories for package-specific instructions:

- `backend/AGENTS.md` — Backend-specific conventions (FastAPI, LangGraph setup)
- `frontend/AGENTS.md` — Frontend-specific conventions (React, Tailwind)

The nearest AGENTS.md to the edited file takes precedence.

---

## Compatibility Notes

### Multi-Agent Support

| Tool | Support | Notes |
|------|---------|-------|
| Cursor | ✅ Full | Native AGENTS.md support |
| GitHub Copilot | ✅ Full | Reads AGENTS.md automatically |
| Windsurf | ✅ Full | Native support |
| Zed | ✅ Full | Native support |
| OpenAI Codex | ✅ Full | Follows instructions |
| Google Jules | ✅ Full | Native support |
| Amp | ✅ Full | Native support |
| Factory | ✅ Full | Native support |
| Claude Code | ⚠️ Partial | Copy to CLAUDE.md for full support |

### Claude Code Compatibility

For Claude Code users, copy this file to `CLAUDE.md` in your project root:

```bash
cp AGENTS.md CLAUDE.md
```
