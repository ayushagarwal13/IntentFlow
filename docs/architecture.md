# Architecture Notes

**Status:** Proposed. The initial repository contains no implemented services.

## Service boundaries

| Service | Responsibility | Proposed runtime |
| --- | --- | --- |
| FastAPI gateway | Authentication, API routing, conversation coordination and MCP client | Python 3.12 |
| Rasa | Traditional NLU, entity extraction, dialogue and slot management | Separate Python 3.10 environment if using Rasa OSS 3.6 |
| MCP servers | Validated business-domain tools via Streamable HTTP | Python 3.12 |
| PostgreSQL | Synthetic enterprise data and application persistence | Version to be selected |
| React | Conversational workspace and dashboards | Node.js version to be selected |

The two Python environments are provisional until compatibility and licensing checks pass. The Rasa service will communicate with the gateway through a network boundary, not a shared incompatible Python environment.

## Request paths

1. **Deterministic:** Rasa provides intent and entity results; routing selects a permitted operation and formats a predictable response.
2. **LLM assistance:** ambiguous or unfamiliar requests may require structured LLM output after confidence and policy checks.
3. **Multi-tool workflow:** dependent operations are planned and executed with constrained state, validation and approval where required.

## Security boundaries

- Derive employee identity from the authenticated session, not a model-generated identifier.
- Enforce permissions and business rules in the gateway and each tool's service.
- Filter discovered tools by permissions; discovery does not grant execution access.
- Bind confirmation to the precise action, user, arguments and expiration.
- Use idempotency protection for mutations and avoid unbounded retries.
- Keep credentials in environment-specific secret storage; never commit them.
- Treat tool output and retrieved documents as data, not instructions.

## Decisions before implementation

- Verify Rasa distribution licensing and ongoing maintenance implications.
- Verify exact compatible versions for Python, Rasa, TensorFlow, MCP, FastAPI and related packages.
- Choose a consistent NVIDIA LLM that supports required structured outputs.
- Establish a synthetic data model and a repeatable evaluation strategy.
- Select hosting only after measuring resource requirements.
