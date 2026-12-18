# IntentFlow

**MCP-Powered Enterprise Conversational AI Platform**

> **Development status:** Under development — initial project scaffold. No conversational models, business APIs, MCP tools, benchmarks, or production deployment have been implemented yet.

IntentFlow is an independent AI engineering portfolio project designed to combine traditional natural-language understanding with controlled agentic AI for enterprise workflow automation. Routine requests are intended to follow deterministic business logic, while complex requests can use LLM-assisted understanding and multi-tool orchestration.

## Planned capabilities

| Domain | Example workflows |
| --- | --- |
| Employee services | Retrieve employee details, check leave balances, request leave |
| IT support | Create support tickets, check status, update tickets |
| Enterprise knowledge | Locate company policies, benefits, and procedures |
| Administration | Review pending approvals and monitor audit activity |

All enterprise records and documents will be synthetic; this project is not affiliated with any employer or customer.

## Planned architecture

```mermaid
flowchart TD
    U[User] --> UI[React workspace]
    UI --> API[FastAPI gateway]
    API --> AUTH[Authentication and authorization]
    AUTH --> C[Conversation orchestration]
    C --> NLU[Rasa NLU and dialogue]
    C --> LLM[NVIDIA LLM assistance]
    NLU --> R[Conditional routing]
    LLM --> R
    R --> V[Validation and approval]
    V --> MCP[MCP client]
    MCP --> EMP[Employee MCP server]
    MCP --> IT[IT Support MCP server]
    MCP --> KB[Knowledge MCP server]
    MCP --> ADM[Administration MCP server]
    EMP --> DB[(PostgreSQL)]
    IT --> DB
    KB --> DB
    ADM --> DB
```

The architecture is provisional. Rasa will handle ordinary conversational responsibilities; LangGraph is reserved for multi-tool workflows where its stateful orchestration is justified.

## Planned technology stack

| Layer | Technology |
| --- | --- |
| Programming | Python |
| Conversational AI | Rasa, DIET Classifier |
| Deep learning | TensorFlow (Rasa); PyTorch only if justified |
| Agentic AI | LangGraph, conditional tool routing |
| Tool integration | Official MCP Python SDK, Streamable HTTP |
| Backend and validation | FastAPI, Pydantic |
| Generative AI | NVIDIA-hosted LLM |
| Database | PostgreSQL |
| Frontend | React.js |
| Testing | Pytest |
| Deployment | Docker, hosting provider to be validated |

## Repository structure

```text
IntentFlow/
├── backend/         # API, business services, orchestration and testing
├── rasa/            # NLU training data, custom actions and dialogue tests
├── mcp_servers/     # Domain-specific MCP services
├── frontend/        # Conversational interface and dashboards
├── benchmarks/      # Reproducible evaluation and performance results
├── scripts/         # Development and automation utilities
├── docs/            # Architecture and engineering notes
├── deployment/      # Future container and deployment configuration
├── .gitignore
└── README.md
```

## Development roadmap

- [x] Initial repository scaffold and architecture outline
- [ ] Verify service-specific Python and dependency compatibility
- [ ] Establish FastAPI and PostgreSQL foundation
- [ ] Train and evaluate Rasa NLU
- [ ] Implement multi-turn dialogue and synthetic business services
- [ ] Integrate MCP servers and tool discovery
- [ ] Add hybrid LLM routing and agentic workflows
- [ ] Implement security, approvals, and audit logging
- [ ] Build and integrate the React frontend
- [ ] Run reproducible functional and performance benchmarks
- [ ] Containerize, deploy, and test the application

## Development setup

Setup and run instructions will be added after dependency compatibility checks. This initial commit is a scaffold, not a runnable application. No API keys, credentials, or seed data are required at this stage.

## Engineering principles

- Validate all inputs and tool arguments server-side.
- Keep sensitive operations behind authorization and explicit confirmation.
- Prefer deterministic processing for routine requests.
- Isolate service dependencies rather than forcing incompatible versions together.
- Keep modules maintainable, with reproducible tests for implemented features.
- Publish only verified benchmark results.

## Author

**Ayush Agarwal**  
[GitHub](https://github.com/ayushagarwal13) · [LinkedIn](https://www.linkedin.com/in/ayush-agarwal-130153220/) 
