# 🧊 CodeSalt — Autonomous AI Engineering & Visual Studio

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-brightgreen.svg)](https://www.python.org/)
[![Repository](https://img.shields.io/badge/GitHub-zafrose3%2FCodeSalt-181717.svg?logo=github)](https://github.com/zafrose3/CodeSalt)

**CodeSalt** (powered by **SalticeAgent**) is an autonomous terminal & web-based AI engineering assistant and visual asset studio. Built for multi-turn autonomous coding, surgical self-healing, multi-provider LLM orchestration with automatic failover, vector workspace indexing, and integrated visual asset synthesis (diffusion + mathematical SVG generation).

---

## ⚡ Key Highlights

- **Global Terminal CLI (`saltice`) & Local Web UI**: Launch from any directory via `saltice` (`saltice.bat` / `saltice.cmd` / `saltice.ps1` / `pip install -e .`), or start the local HTTP REST & Glassy Chat Web UI via `ui_server.py`.
- **Dual-Mode Resilient Parsing (`SalticeAntigravityEngine`)**: JSON parser with Markdown block recovery so execution never halts on imperfect LLM outputs.
- **Multi-Mode Orchestration**:
  - **Antigravity / Flagship Builder Mode**: Lead Architect + on-demand parallel Subagent Swarm.
  - **Committee Swarm Mode**: Architect → Coder → Reviewer → Executor with workspace awareness.
  - **Council Debate Mode**: Round-table multi-agent critique and consensus synthesis.
  - **Solo / Normal Mode**: Single cloud engine or local model (`qwen2.5-coder:7b` via Ollama/LM Studio) with autonomous ReAct self-healing.
- **RateLimitShield (9-Provider Failover)**: Automatic failover across OpenRouter, Gemini, Groq, DeepSeek, Mistral, Cohere, Cerebras, NVIDIA NIM, SambaNova, and local OpenAI-compatible endpoints.
- **Vector Intelligence & Session State**: Workspace semantic indexing with LangChain + FAISS (`vector_intelligence.py`), 4-tier context/memory management, and persistent sessions (`session_manager.py`).
- **Infinite Execution Runway & Self-Healing**: Captures compiler/test exit codes, tracebacks, and lint failures; inspects line slices and applies surgical edits until verified (`verification_pipeline.py`, `ui_validator.py`).
- **Asynchronous Subagent Swarm (`subagents.py`)**: Spawn specialized background workers (`planner`, `architect`, `tdd-guide`, `code-reviewer`, `image-agent`, `vector-designer`) in parallel.
- **Integrated ImageAgent & Vector Studio (`image_agent/`)**:
  - **Edge Diffusion (<2.5s)**: Serverless generation via Cloudflare Workers AI (`@cf/black-forest-labs/flux-1-schnell`, SDXL).
  - **ZeroGPU Diffusion Matrix**: Multi-model dispatch across Hugging Face Spaces (`gradio_client`) with fallback support.
  - **4-Layer Vector SVG Engine**: Mathematical SVG synthesis with `<defs>` gradients, Iconify registry integration, curated presets, and PNG rasterization via `svglib` + `reportlab`.
  - **Typography & C.R.A.P. Validation**: Automated PIL font auto-fitting for wordmarks and autonomous contrast/repetition/alignment/proximity checks.
- **Multi-Tier Research & Developer Matrix**: Failover search across Tavily AI, Jina AI Reader, DuckDuckGo (`ddgs`), GitHub Code Search, Snyk vulnerability auditing, and Cloudflare Pages deployment (`cloudflare_platform.py`).

---

## 🏗 Architecture Overview

```mermaid
graph TD
    User([User Prompt / CLI / Web UI]) --> Engine[SalticeAntigravityEngine]

    subgraph Control Plane
        Engine --> Parser[Dual-Mode Parser: JSON + Markdown Recovery]
        Engine --> Memory[Context & Session Manager]
        Engine --> Subagents[Asynchronous Subagent Swarm]
        Engine --> Vector[LangChain + FAISS Vector Intelligence]
    end

    subgraph RateLimitShield LLM Pool
        Engine --> Cloud[Gemini / OpenRouter / Groq / DeepSeek / Mistral]
        Engine --> Fast[Cerebras / Cohere / NVIDIA NIM / SambaNova]
        Engine --> Local[Local Ollama / LM Studio]
    end

    subgraph Tooling & Verification
        Engine --> Tools[Unified Tool Suite]
        Tools --> FileOps[Surgical File Operations]
        Tools --> Shell[Non-Blocking Command & Test Runner]
        Tools --> Search[Tavily / Jina / DDG Web Search]
        Tools --> Verify[Verification Pipeline & UI Validator]
    end

    subgraph ImageAgent Studio
        Engine --> VisualStudio[Integrated ImageAgent]
        VisualStudio --> CF[Cloudflare Workers AI: Flux Schnell]
        VisualStudio --> HF[Hugging Face ZeroGPU Spaces]
        VisualStudio --> SVG[4-Layer Vector SVG Engine]
        SVG --> Raster[svglib + reportlab Rasterizer]
    end
```

---

## 🚀 Quickstart & Installation

### 1. Clone the Repository
```bash
git clone https://github.com/zafrose3/CodeSalt.git
cd CodeSalt
```

### 2. Set Up Virtual Environment & Dependencies
```bash
python -m venv .venv

# On Windows (PowerShell)
.\.venv\Scripts\Activate.ps1

# On Linux / macOS
source .venv/bin/activate

# Install requirements
pip install -r requirements.txt
```

### 3. Configure Environment Variables
Copy `.env.example` to `.env` and fill in your API keys:
```bash
cp .env.example .env
```
*(Configure at least one LLM key such as `GEMINI_API_KEY`, `OPENROUTER_API_KEY`, or `GROQ_API_KEY`—or point `LOCAL_MODEL_URL` to a local Ollama/LM Studio server. Add `CLOUDFLARE_ACCOUNT_ID` and `CLOUDFLARE_API_TOKEN` for Cloudflare Workers AI image generation).*

### 4. Install Global CLI Command (Optional)
```bash
pip install -e .
```
This registers the `saltice` console script globally in your environment.

---

## 🖥 Usage

### Interactive Terminal CLI
```bash
saltice
# or
python main.py
```
Starts the interactive session with live streaming, Rich terminal UI, and `/help` slash commands.

### Web UI Server
```bash
python ui_server.py
```
Starts the local HTTP server (default port `54321`) serving the `web_ui/` chat interface, live execution event buffers, session management, and workspace/vector status endpoints.

### Visual & Logo Generation CLI
```bash
# Generate a diffusion image
python -m image_agent.cli --prompt "Cybernetic cityscape at sunset" --output artifacts/city.png

# Generate a mathematical vector SVG logo
python -m image_agent.cli --logo "Quantum security shield with cyan gradients" --style modern-tech --output artifacts/shield.svg
```

### Benchmarks
```bash
python benchmark.py
```

---

## 📁 Repository Structure

```text
CodeSalt/
├── main.py                    # CLI entrypoint, banner, interactive loop & mode routing
├── engine.py                  # SalticeAntigravityEngine, ReActAgent, SalticeArchitectAgent
├── workflow.py                # MultiAgentWorkflow (Builder, Committee Swarm, Council Debate)
├── modular_pipeline.py        # Modular execution pipeline
├── verification_pipeline.py   # Automated build/test verification gates
├── providers.py               # Multi-provider LLM pool & RateLimitShield failover
├── rate_limited_queue.py      # Rate-limited request queueing & throttling
├── vector_intelligence.py     # LangChain + FAISS semantic workspace indexing
├── subagents.py               # Asynchronous background subagent swarm
├── skills.py                  # Dynamic skill loader (skills/ & .agents/)
├── tools.py                   # Unified file, shell, search, and AST inspection tools
├── context_manager.py         # Context window & memory management
├── session_manager.py         # Persistent session storage & history
├── session_state.py           # Runtime state tracking
├── artifacts.py               # Artifact management
├── hooks.py                   # Lifecycle hooks
├── mcp_catalog.py             # MCP server catalog integration
├── cloudflare_platform.py     # Cloudflare Pages deployment, URL scan, semantic search
├── token_monitor.py           # Token & rate-limit dashboard
├── ui_server.py               # Local HTTP server for the web UI
├── ui_validator.py            # Automated UI validation
├── benchmark.py               # Benchmark suite
├── image_agent/               # Diffusion, SVG vector studio, typography & C.R.A.P. checks
├── web_ui/                    # Glassy chat web frontend
├── skills/                    # Modular skill definitions
├── tests/                     # Test workspace & verification suites
├── AGENTS.md                  # Autonomous engineering conventions & Karpathy/ECC directives
├── requirements.txt           # Python dependencies
├── setup.py                   # Package & `saltice` console script definition
└── .env.example               # Environment variable template
```

---

## 🔐 Security & Engineering Conventions

- **Never commit `.env`**: `.gitignore` excludes `.env`, runtime databases, session logs, and cache files.
- **Non-Blocking Verification**: Follows `AGENTS.md` directives to validate apps with non-blocking commands (`npm run build`, `npx tsc --noEmit`, `pytest`) rather than hanging dev servers.
- **Surgical Edits**: Uses targeted line-range replacements to prevent regressions and preserve existing functionality.

---

## 🤝 Contributing

1. Fork the repository: [https://github.com/zafrose3/CodeSalt](https://github.com/zafrose3/CodeSalt)
2. Create a feature branch (`git checkout -b feat/my-feature`)
3. Commit your changes and open a Pull Request.
