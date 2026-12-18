# IntentFlow Development Guidelines

- This repository is an independent enterprise conversational AI portfolio project.
- Begin with planning and compatibility verification. Do not introduce dependencies until the relevant environment has been checked.
- Make incremental, modular changes. Keep stable functionality working.
- Prefer deterministic logic for routine requests; introduce LLM calls and LangGraph only when justified.
- Keep Rasa's conversational responsibilities distinct from complex multi-tool orchestration.
- Use controlled service functions and MCP tools. Never give the LLM unrestricted database access.
- Enforce server-side authorization, confirmation and argument validation for sensitive actions.
- Use synthetic enterprise data only. Do not store real employer or customer records.
- Never commit secrets, local credentials, generated model binaries or private configuration.
- Test each implemented component independently, and report only verified results.
- Obtain explicit approval for major system changes, production deployment and changes of scope.
