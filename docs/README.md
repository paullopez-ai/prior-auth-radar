# Diagrams

Mermaid source for the Prior Auth Radar architecture diagrams.

| File | Diagram |
|---|---|
| [`architecture.mmd`](architecture.mmd) | Full AWS deployment (VPC, ALB, ECS Fargate, Aurora + pgvector, Bedrock, Secrets Manager, LangSmith) with the 6-node LangGraph state machine embedded in the backend. |
| [`state-machine.mmd`](state-machine.mmd) | The 6-node LangGraph workflow on its own: `fetch → priority → rag → cms → prediction → summary`, with the shared `PAAgentState` rail and external systems. |

## Rendering

- **GitHub** renders fenced ` ```mermaid ` blocks inline; paste the file contents into a code fence to preview in a PR/README.
- **VS Code:** the *Markdown Preview Mermaid Support* extension, or *Mermaid Editor*.
- **CLI → SVG/PNG:**
  ```bash
  npx -y @mermaid-js/mermaid-cli -i docs/architecture.mmd -o docs/architecture.svg
  npx -y @mermaid-js/mermaid-cli -i docs/state-machine.mmd -o docs/state-machine.svg
  ```
- **Live:** https://mermaid.live — paste the file contents.
