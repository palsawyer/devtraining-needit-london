## Jarvis AI Assistant - 2025 Setup Guide

This repository captures an opinionated, privacy-first setup for building a modern Jarvis-style AI assistant on an Apple Silicon Mac Studio (M4 Max). The workflow emphasises offline-first voice interaction, LangGraph-based multi-agent orchestration, Ollama-powered local LLMs, and the Cursor 2.0 editor for rapid iteration.

Use this document as a checklist when recreating the environment from scratch. Where possible, automation is delegated to `bootstrap.py`, but each step below explains the rationale and provides manual alternatives.

---

### 1. System Requirements

- **Hardware**: Apple Silicon Mac Studio M4 Max (32+ GPU cores, >= 64 GB RAM recommended for large models)
- **OS**: macOS 15 (Sequoia) or later for full Metal acceleration
- **Access**: Admin privileges for installing Homebrew, CLI tools, and audio permissions
- **Optional Keys**: `ANTHROPIC_API_KEY` for Claude integration, `OPENAI_API_KEY` if hybrid cloud fallback is desired (not required for offline mode)

Verify base tooling before proceeding:

```
xcode-select --install
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew install git
```

---

### 2. Python & Virtual Environment Management (pyenv)

- Install pyenv via Homebrew: `brew install pyenv`
- Add initialisation to your shell profile:
  - Zsh: `echo 'eval "$(pyenv init --path)"' >> ~/.zprofile`
  - Bash: `echo 'eval "$(pyenv init --path)"' >> ~/.bash_profile`
- Reload your shell or run `source ~/.zprofile`
- Install the pinned Python release optimised for current library compatibility: `pyenv install 3.12.7`
- Set defaults:
  - Global: `pyenv global 3.12.7`
  - Project-specific (once repo is cloned): `pyenv local 3.12.7`
- Confirm: `python --version` -> `Python 3.12.7`

> **Why pyenv?** Python 3.13 introduces ABI changes that many audio and ML wheels will not support until 2026. Sticking with 3.12.x delivers a stable base without sacrificing security updates.

---

### 3. Install Cursor 2.0 (Claude-Enabled)

1. Download the latest macOS build from [cursor.com/download](https://cursor.com/download) and move it to `/Applications`.
2. Sign in to unlock Composer and Agentic Mode.
3. Configure models: `Cmd + ,` -> *Models* -> enter your `ANTHROPIC_API_KEY`.
4. Enable **Agentic Coding** in *Settings -> Experimental*. This unlocks automated refactoring and multi-file edits.
5. Install recommended extensions inside Cursor:
   - Python (Microsoft)
   - GitLens (or Cursor Git integration)
   - LangChain / LangGraph helpers
   - Markdown All in One for documentation
6. Use Cursor's Composer prompts for scaffolding (for example, "Build a LangGraph planner-executor workflow with local memory").

---

### 4. Project Bootstrap Workflow

#### 4.1. Clone or create repository

```
mkdir -p ~/Jarvis
cd ~/Jarvis
git init
git remote add origin <your-remote-url>
```

Populate `.gitignore` early:

```
cat <<'EOF' > .gitignore
venv/
.env
__pycache__/
*.pyc
.DS_Store
*.log
EOF
```

#### 4.2. Automated setup script

This repository ships with `bootstrap.py`, designed to handle venv creation, dependency installation, configuration stubs, Makefile generation, and the initial module layout.

1. Copy `bootstrap.py` to your project root (`~/Jarvis/bootstrap.py`).
2. Make it executable: `chmod +x bootstrap.py`
3. Run it with pyenv's interpreter so the pinned Python version is used:

```
pyenv exec python bootstrap.py
```

4. Review the generated artifacts:
   - `venv/` virtual environment (activate with `source venv/bin/activate`)
   - `requirements.txt` with curated versions
   - `config.py` with logging configuration, model defaults, and environment variable loading
   - `.env` placeholder with `ANTHROPIC_API_KEY`
   - `Makefile` exposing `setup`, `run`, `test`, and `update` targets
   - `src/` package scaffold (`main.py`, `voice/`, `agents/`, `rag/` modules)
   - `tests/` directory with a starter unit test

> Tip: Re-run `bootstrap.py --force` if you want to regenerate files; by default the script preserves existing work to avoid clobbering manual edits.

---

### 5. Core Components After Bootstrapping

- **Voice pipeline (`src/jarvis/voice/`)**: Whisper small (Hugging Face, device=`mps`) for STT and Coqui XTTS v2 for TTS. Audio I/O handled via `sounddevice` and `soundfile`. Wake-word detection runs locally for privacy.
- **Agent orchestration (`src/jarvis/agents/`)**: LangGraph state machine with Planner -> Executor -> Reviewer nodes. Chat history is captured per run to provide short-term memory. Ollama-backed LLM nodes by default; optional Claude hybrid path when `.env` contains an Anthropic key.
- **Retrieval and tools (`src/jarvis/rag/`)**: ChromaDB for embeddings, DuckDuckGo search wrapper for optional online fallback, modular tool registry for future expansion (home automation, email, calendar, etc.).
- **Configuration (`config.py`)**: Centralises logging, environment management, model identifiers, device targets, and audio defaults.
- **Automation (`Makefile`)**:
  - `make setup` installs or updates dependencies inside the virtual environment
  - `make run` launches the voice loop in `main.py`
  - `make test` executes unit tests (pytest or unittest ready)
  - `make update` pulls the latest Git changes and refreshes requirements

---

### 6. Installing and Managing Ollama

1. Download and install from [ollama.com/download](https://ollama.com/download). Ensure the app has GPU (Metal) permissions.
2. Launch Ollama (menu bar app) and confirm **Use GPU** is enabled (auto-detected on M4 Max).
3. Pull recommended quantised models:
   - `ollama pull llama3.2:3b-q8_0` for fast, low-memory assistance
   - `ollama pull llama3.2:90b-q4_0` for deeper reasoning (reserve time on high-RAM setups)
4. Smoke test: `ollama run llama3.2:3b-q8_0 --prompt "Test M4 setup"`
5. Monitor GPU usage with Activity Monitor (`Window -> GPU History`) or CLI tools such as `powermetrics`.

> Choose quantisation based on workload. Smaller models keep latency low for wake-word responsiveness; larger models can be routed to Planner/Reviewer nodes when extra context is required.

---

### 7. Post-Bootstrap Development Flow (Cursor)

1. Launch Cursor, open the project folder, and activate the virtual environment in the integrated terminal (`source venv/bin/activate`).
2. Use Composer prompts to flesh out stubs:
   - "Implement wake word detection loop in `src/jarvis/voice/listener.py` using Whisper streaming."
   - "Extend the LangGraph planner with a failure-recovery node."
3. Instrument modules with Python's `logging` (already configured in `config.py`). Prefer `logger = logging.getLogger(__name__)` per module.
4. Keep secrets in `.env` and load with `dotenv`. Default gracefully to local Ollama models when cloud keys are absent.
5. Run locally via `make run`; add `tmux` or a LaunchAgent plist for 24/7 service as needed.

---

### 8. Testing, Monitoring, and Maintenance

- **Testing**: Add unit tests under `tests/` for agents, tools, and voice utilities. Mock LLM calls with LangGraph's test harness or custom stubs.
- **Continuous improvement**: Use LangGraph's visual debugger (`langgraph-cli`) to inspect state transitions. Persist agent memory with a vector store snapshot or light SQLite database as requirements grow.
- **Logging**: Configure rotating file handlers in `config.py` if the assistant runs continuously. Default console logging is INFO level.
- **Updates**: Re-run `make update` weekly, then re-index the Cursor workspace so AI tooling is aware of structural changes.
- **Security**: Store API keys in macOS Keychain or the gitignored `.env`. Restrict outbound network access unless online tools are explicitly enabled.

---

### 9. Troubleshooting Quick Reference

- **Torch cannot find MPS**: Confirm macOS >= 15, Python 3.12.7, then run:

```
python - <<'PY'
import torch
print(torch.backends.mps.is_available())
PY
```

- **Audio permission denied**: Open *System Settings -> Privacy & Security -> Microphone* and grant access to Cursor and Terminal.
- **Whisper latency spikes**: Switch to a quantised Whisper model (`openai/whisper-small.en`), reduce sampling rate, or add VAD preprocessing.
- **Ollama model not found**: Restart the Ollama app or run `ollama list` to confirm availability.
- **LangGraph node errors**: Call `app.get_graph().render()` to visualise transitions and ensure every branch terminates at `END`.

---

### 10. Next Steps and Extensions

- Add home automation through Matter or HomeKit bridges by registering new LangGraph tool nodes.
- Integrate calendar and email connectors with CalDAV/IMAP libraries while maintaining offline caches.
- Implement self-improvement loops (for example, scheduled reflection tasks with `apscheduler`).
- Package the assistant as a macOS LaunchAgent (`~/Library/LaunchAgents/com.yourorg.jarvis.plist`) for persistence across reboots.
- Document architecture decisions in `docs/ADR-xxx.md` using the template generated by `bootstrap.py`.

Following this guide yields a maintainable, secure, and high-performance Jarvis assistant that runs fully locally on modern Apple Silicon hardware while remaining ready for continuous improvement.
