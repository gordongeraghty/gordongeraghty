# Gordon Geraghty

I build developer tooling, local-first MCP infrastructure, and workflow automation across software engineering, research, and marketing. Creator of [Fusion Bridge](https://github.com/gordongeraghty/fusion-bridge) (`v2.1.5`, zero-dependency Node.js MCP router, MIT).

## Featured Project

- **[Fusion Bridge](https://github.com/gordongeraghty/fusion-bridge)** (`dependencies: {}`, MIT): Local-first `stdio` MCP server for Antigravity, Claude Code, Cursor (Grok Build), Windsurf, and Codex. Keeps your frontier agent in charge of planning while sending bounded subtasks, `file_paths` packing, and second-opinion diff reviews to local GPUs (`llama-server`, Ollama, LM Studio, vLLM) in `$0.00` `local-only` mode, with secret redaction and budget caps enforced in Node.js code.
  - **Hardware note:** Fast local offload works best on Apple Silicon (`16 GB+` unified memory) or a discrete GPU (`8 to 12 GB+` VRAM). On thin-and-light laptops without a GPU, switch to the opt-in `cloud-multi-model` preset with a spend cap instead of forcing slow CPU-only inference.

## Focus Areas

- Local-first MCP infrastructure and code-enforced safety gates in plain Node.js
- Cross-model verification and token-saving context offload workflows
- Structured data serialization (`XRON`) and analytics/marketing automation tooling

## Links

- Website: [gordongeraghty.com](https://gordongeraghty.com)
- Fusion Bridge Docs: [gordongeraghty.github.io/fusion-bridge](https://gordongeraghty.github.io/fusion-bridge/)
- LinkedIn: [linkedin.com/in/gordongeraghty](https://www.linkedin.com/in/gordongeraghty/)
