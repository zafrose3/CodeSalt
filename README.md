<div align="center">

# 🧊 CodeSalt

**Autonomous AI Engineering Terminal, Multi-Agent Swarm & Visual Studio**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-brightgreen.svg)](https://www.python.org/)
[![GitHub](https://img.shields.io/badge/GitHub-zafrose3%2FCodeSalt-181717.svg?logo=github)](https://github.com/zafrose3/CodeSalt)

*Multi-turn autonomous coding · Surgical self-healing · 10-provider failover · Vector RAG · Edge image & SVG synthesis*

</div>

---

## ✨ What Is CodeSalt?

**CodeSalt** (powered by **SalticeAgent**) is a terminal and web-based autonomous coding assistant. It pairs a resilient ReAct loop (`SalticeAntigravityEngine`) with multi-agent orchestration, automatic LLM rate-limit failover, semantic workspace indexing, and a built-in visual asset studio.

| Capability | Highlights |
| :--- | :--- |
| **CLI & Web UI** | Run `saltice` anywhere in your terminal, or launch the local web chat UI (`ui_server.py` on port `54321`). |
| **Orchestration Modes** | **Builder** (Cloud ReAct), **Committee Swarm** (4-stage pipeline), **Council Debate** (adversarial synthesis), and **Solo**. |
| **RateLimitShield** | Automatic failover across 10 cloud providers + local Ollama / LM Studio fallback. |
| **Verification Pipeline** | Node `vm` runtime sandbox, 4-layer headless browser & CDP verifier, and pre-tool safety hooks. |
| **Vector Intelligence** | Local FAISS + LangChain RAG (`models/gemini-embedding-2`) and Cloudflare `@cf/baai/bge-base-en-v1.5`. |
| **Visual Studio** | Cloudflare Flux Schnell edge diffusion, HF ZeroGPU Spaces, 4-layer SVG logos, and C.R.A.P. design checks. |

---

## 🏗 Architecture

```mermaid
flowchart LR
    U([CLI / Web UI]) --> E[SalticeAntigravityEngine]

    subgraph Core ["Control & Memory"]
        E --> P[JSON + Markdown Parser]
        E --> S[4-Tier Session State]
        E --> A[12 Async Subagents]
        E --> V[FAISS Vector Index]
    end

    subgraph LLMs ["RateLimitShield Pool"]
        E --> C[10 Cloud Providers]
        E --> L[Local Ollama / LM Studio]
    end

    subgraph Tools ["Execution & Visuals"]
        E --> F[Surgical File & Shell Tools]
        E --> B[4-Layer Browser Verifier]
        E --> I[ImageAgent & SVG Studio]
    end
```

---

## 🚀 Quickstart

### 1. Clone & Install
```bash
git clone https://github.com/zafrose3/CodeSalt.git
cd CodeSalt

python -m venv .venv
# Windows (PowerShell)
.\.venv\Scripts\Activate.ps1
# Linux / macOS
# source .venv/bin/activate

pip install -r requirements.txt
pip install -e .   # Optional: installs `saltice` globally
```

### 2. Configure Environment
```bash
cp .env.example .env
```
Add at least one LLM provider key (e.g., `GEMINI_API_KEY`, `OPENROUTER_API_KEY`, or `GROQ_API_KEY`), or point `LOCAL_MODEL_URL` to a local Ollama / LM Studio instance.

### 3. Run
```bash
# Interactive Terminal CLI
saltice

# Local Web UI (http://localhost:54321)
python ui_server.py

# Visual & SVG Logo CLI
python -m image_agent.cli --prompt "Cybernetic cityscape at sunset" --output artifacts/city.png
python -m image_agent.cli --logo "Quantum security shield" --style modern-tech --output artifacts/shield.svg

# Benchmarks
python benchmark.py
```

---

## 🔑 API & Environment Reference

CodeSalt supports the following environment variables in `.env` (see [`.env.example`](.env.example)):

### Primary LLM Providers
| Variable | Service | Purpose |
| :--- | :--- | :--- |
| `GEMINI_API_KEY` | Google Gemini | Primary reasoning, embeddings (`gemini-embedding-2`), and vision grading |
| `GROQ_API_KEY` | Groq | Ultra-low-latency Llama / Qwen inference |
| `DEEPSEEK_API_KEY` | DeepSeek | DeepSeek V3 / R1 coding & reasoning |
| `OPENROUTER_API_KEY` | OpenRouter | Unified multi-model cloud routing |
| `MISTRAL_API_KEY` | Mistral AI | Mistral & Codestral models |
| `COHERE_API_KEY` | Cohere | Command-series generation |
| `CEREBRAS_API_KEY` | Cerebras | High-throughput wafer-scale inference |
| `NVIDIA_NIM_API_KEY` | NVIDIA NIM | Nemotron & hosted NIM endpoints |
| `SAMBANOVA_API_KEY` | SambaNova | Fast open-weights cloud inference |

### Local LLM Fallback
| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `LOCAL_MODEL_URL` | `http://localhost:11434/v1` | OpenAI-compatible endpoint (Ollama / LM Studio / vLLM) |
| `LOCAL_MODEL_NAME` | `qwen2.5-coder:7b` | Local fallback model identifier |

### Visual Studio, Research & Developer Tools
| Variable | Service | Purpose |
| :--- | :--- | :--- |
| `CLOUDFLARE_ACCOUNT_ID` | Cloudflare | Account ID for Workers AI, D1, Pages & URL Scanner |
| `CLOUDFLARE_API_TOKEN` | Cloudflare | API token for edge diffusion (`flux-1-schnell`, SDXL) & deployments |
| `HUGGINGFACE_TOKEN` | Hugging Face | ZeroGPU multi-model Spaces & model hub access |
| `TAVILY_API_KEY` | Tavily AI | Primary AI web research & search |
| `JINA_API_KEY` | Jina AI | Webpage reader & clean markdown extraction |
| `GITHUB_PAT` | GitHub | Code search & repository operations |
| `SNYK_TOKEN` | Snyk | Dependency & security vulnerability auditing |
| `JULES_API_KEY` | Jules | External autonomous coding integration |

<details>
<summary><b>📋 Copy-pasteable <code>.env</code> template</b></summary>

```dotenv
# Primary LLM Providers
GEMINI_API_KEY=your_gemini_api_key_here
GROQ_API_KEY=your_groq_api_key_here
DEEPSEEK_API_KEY=your_deepseek_api_key_here
OPENROUTER_API_KEY=your_openrouter_api_key_here
MISTRAL_API_KEY=your_mistral_api_key_here
COHERE_API_KEY=your_cohere_api_key_here
CEREBRAS_API_KEY=your_cerebras_api_key_here
NVIDIA_NIM_API_KEY=your_nvidia_nim_api_key_here
SAMBANOVA_API_KEY=your_sambanova_api_key_here

# Local LLM Fallback (Ollama / LM Studio / vLLM)
LOCAL_MODEL_URL=http://localhost:11434/v1
LOCAL_MODEL_NAME=qwen2.5-coder:7b

# Visual Studio & Image Generation Engines
# Cloudflare Workers AI (Sub-2.5s edge diffusion: Flux Schnell & SDXL)
CLOUDFLARE_ACCOUNT_ID=your_cloudflare_account_id_here
CLOUDFLARE_API_TOKEN=your_cloudflare_api_token_here

# Hugging Face (ZeroGPU multi-model spaces & model hub)
HUGGINGFACE_TOKEN=your_huggingface_token_here

# Research & Intelligence Matrix
TAVILY_API_KEY=your_tavily_api_key_here
JINA_API_KEY=your_jina_api_key_here

# Developer & Security Auditing
GITHUB_PAT=your_github_personal_access_token_here
SNYK_TOKEN=your_snyk_security_token_here
JULES_API_KEY=your_jules_api_key_here
```

</details>

---

## 📁 Repository Structure

<details>
<summary><b>View project layout</b></summary>

```text
CodeSalt/
├── main.py                    # CLI entrypoint, banner & interactive loop
├── engine.py                  # SalticeAntigravityEngine, ReActAgent, SalticeArchitectAgent
├── workflow.py                # MultiAgentWorkflow (Builder, Committee Swarm, Council Debate)
├── modular_pipeline.py        # Modular execution pipeline
├── verification_pipeline.py   # 4-layer browser & runtime verification gates
├── providers.py               # 10-provider LLM pool & RateLimitShield failover
├── rate_limited_queue.py      # Rate-limited request queueing & throttling
├── vector_intelligence.py     # LangChain + FAISS semantic workspace indexing
├── subagents.py               # 12 asynchronous background subagent personas
├── skills.py                  # Dynamic skill loader (skills/ & .agents/)
├── tools.py                   # File, shell, search, vector & browser verification tools
├── caveman.py                 # Log offloading, SmartCrusher & prompt compression
├── context_manager.py         # Context window & memory management
├── session_manager.py         # Persistent session storage & history
├── session_state.py           # 4-tier namespaced session state & templating
├── hooks.py                   # Pre-tool safety guards (blocks hanging dev servers)
├── cloudflare_platform.py     # Cloudflare Workers AI, D1, Pages & URL Scanner
├── mcp_catalog.py             # MCP server catalog lookup
├── token_monitor.py           # Token & rate-limit dashboard
├── ui_server.py               # Local HTTP server for the web UI
├── ui_validator.py            # Automated UI validation
├── benchmark.py               # Benchmark suite
├── image_agent/               # Diffusion, SVG vector studio, typography & C.R.A.P. checks
├── web_ui/                    # Glassy chat web frontend
├── skills/                    # Modular skill definitions
├── tests/                     # Test workspace & verification suites
├── AGENTS.md                  # Autonomous engineering conventions & directives
├── requirements.txt           # Python dependencies
├── setup.py                   # Package & `saltice` console script definition
└── .env.example               # Environment variable template
```

</details>

---

## 🔐 Engineering Guardrails

- **Secrets Safety**: `.gitignore` excludes `.env`, runtime databases, session logs, and cache files.
- **Non-Blocking Verification**: `hooks.py` blocks indefinite dev servers (`npm run dev`, `npx vite`, `python -m http.server`) and validates builds with finite `35s` timeouts.
- **Surgical Edits**: Uses targeted line-range replacements to preserve existing code and avoid regressions.

---

## 🤝 Contributing

1. Fork [zafrose3/CodeSalt](https://github.com/zafrose3/CodeSalt)
2. Create a feature branch (`git checkout -b feat/my-feature`)
3. Commit your changes and open a Pull Request.
