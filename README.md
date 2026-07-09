# Personal Assistant with Subagents — Capstone (Track A)

A supervisor-based multi-agent personal assistant built with **LangChain** + **LangGraph**, coordinating a **Calendar subagent** and an **Email subagent**, with RAG-based office policy lookup, short/long-term memory, human-in-the-loop email approval, and resilient error handling via the LangGraph Functional API.

## Features

- **Supervisor + Subagents architecture** — a supervisor agent routes requests to a calendar specialist and an email specialist.
- **Agentic RAG** — office policy documents (meeting rules, email rules) are embedded and retrieved on demand via a `check_office_policy` tool.
- **Memory** — short-term memory via `InMemorySaver` (per-thread checkpointing) and long-term memory via `InMemoryStore` (persists user preferences across threads).
- **Human-in-the-loop** — emails require explicit human approval (`interrupt()`) before being sent.
- **Resilient execution** — the supervisor call is wrapped in a LangGraph `@task` with automatic retries on transient failures (e.g. rate limits).
- **LangSmith tracing** — full observability of agent runs.

## Requirements

- Python 3.10+
- An [OpenRouter](https://openrouter.ai/) API key (the notebook uses the free `nvidia/nemotron-3-nano-30b-a3b:free` model)
- A [LangSmith](https://smith.langchain.com/) API key (optional, for tracing)

## Installation

### 1. Clone / download the project

Place `capstone_personal_assistant.ipynb` in your working directory.

### 2. Create a virtual environment (recommended)

```bash
python3 -m venv venv
source venv/bin/activate      # on Windows: venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -q langchain langchain_openai langchain_community langchain_huggingface langgraph sentence-transformers python-dotenv
```

Or, if you prefer a `requirements.txt`:

```bash
pip install -r requirements.txt
```

**requirements.txt**
```
langchain
langchain_openai
langchain_community
langchain_huggingface
langgraph
sentence-transformers
python-dotenv
```

### 4. Set up your API keys

#### Option A — Running locally (Jupyter Notebook / VS Code)

Create a `.env` file in the project root:

```env
OPENROUTER_API_KEY=your_openrouter_api_key_here
LANGSMITH_API_KEY=your_langsmith_api_key_here
```

The notebook automatically loads this file via `python-dotenv`.

#### Option B — Running on Google Colab

1. Open the notebook in Colab.
2. Click the **key icon (🔑)** in the left sidebar to open **Secrets**.
3. Add two secrets:
   - `OPENROUTER_API_KEY`
   - `LANGSMITH_API_KEY`
4. Enable **Notebook access** for both secrets.

The notebook detects the Colab environment automatically and pulls keys from `google.colab.userdata`.

### 5. Run the notebook

Open `capstone_personal_assistant.ipynb` in Jupyter or Colab and run all cells in order.

- Cell 1 installs dependencies.
- Cell 6 downloads the `sentence-transformers/all-mpnet-base-v2` embedding model (~438 MB) on first run — this may take a minute.
- Cells 19, 21, and 23 run three example requests end to end.

## Project Structure

| Section | What it covers |
|---|---|
| Model & API setup | OpenRouter model config, LangSmith tracing |
| Tools | `create_calendar_event`, `get_available_time_slots`, `send_email` |
| RAG pipeline | Office policy embedding + retrieval (`check_office_policy`) |
| Memory | `InMemorySaver` (short-term), `InMemoryStore` (long-term) |
| Human-in-the-loop | `request_send_approval` with `interrupt()` |
| Supervisor & Subagents | `calendar_agent`, `email_agent`, `supervisor_agent` |
| Functional API | `@task` with retry policy, `@entrypoint` workflow |
| Example runs | Calendar-only, multi-domain, RAG + email approval |

## Troubleshooting

- **`OPENROUTER_API_KEY` warning on Colab** — make sure the secret name matches exactly and notebook access is toggled on.
- **HuggingFace "unauthenticated requests" warning** — harmless; set an `HF_TOKEN` env variable for higher rate limits if downloads are slow.
- **`pip` dependency resolver error** — safe to ignore; it does not block installation.
- **No `__interrupt__` appearing in results** — verify the supervisor is actually invoking `request_send_approval` before claiming an email was sent; check LangSmith traces to confirm the tool call occurred.

## Author

**Hanin Alhazmi**
Building AI Agent Systems Bootcamp — SDAIA Academy
