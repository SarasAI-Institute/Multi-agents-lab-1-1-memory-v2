# Lab 1.1 — Memory System with Conversation History & Semantic Retrieval

**Course:** Build Autonomous Multi-Agent Systems  
**Module:** 1 · Section 5 · Lab 1.1

See the lab handout distributed via the course LMS for full instructions.

> **Python version:** Use **Python 3.11–3.13** (Python 3.14+ is not yet supported by all dependencies such as `chromadb`/`onnxruntime`).

## Files

| File | Description |
|------|-------------|
| `memory.py` | Two-tier memory system — **implement the 3 TODOs here** |
| `agent.py` | Coder Agent conversation loop — **implement the 1 TODO here** |
| `test_memory.py` | Automated verification — run this to check your work |
| `requirements.txt` | Dependencies — pre-installed, do not edit |
| `.env.example` | Environment variable template for local runs |
| `.devcontainer/` | Codespace configuration — do not edit |

## Setup (Local)

**Python version:** Requires **Python 3.11–3.14** (3.12 or 3.13 recommended). Python 3.15 is not yet supported because `onnxruntime` (a `chromadb` dependency) does not publish `cp315` wheels yet.

In GitHub Codespaces, `OPENROUTER_API_KEY` is injected automatically. If running locally:

```bash
python3.12 -m venv .venv   # or python3.13
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# Add your OPENROUTER_API_KEY in .env
# Optional: set OPENROUTER_BASE_URL if using a custom proxy/gateway endpoint (defaults to https://openrouter.ai/api/v1)
```

## Running

```bash
python agent.py
```

## Verifying

```bash
python test_memory.py
```

## Submitting

```bash
git add memory.py agent.py
git commit -m "Lab 1.1 complete: two-tier memory system"
git push
```
