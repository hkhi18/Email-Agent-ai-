# Personal Assistant with Subagents — Calendar & Email Coordination

**Author:** Hanin Alhazmi
**Program:** Building AI Agent Systems Bootcamp — SDAIA Academy
**Capstone Track:** A — Personal Assistant with Subagents

---

## Overview

This project is an end-to-end agentic assistant that coordinates two domain-specific subagents — **calendar** and **email** — through a supervisor agent. It was built as the final capstone for the *Building AI Agent Systems* bootcamp and demonstrates every core concept covered in the course: agents and tools, subagents, retrieval-augmented generation (RAG), context and state management, the LangGraph Functional API, human-in-the-loop control, workflow patterns, and LangSmith observability.

## Architecture

```
                    ┌─────────────────────┐
                    │   Supervisor Agent    │
                    │  (routes + approves)  │
                    └──────────┬───────────┘
                 ┌─────────────┼─────────────┐
                 ▼                            ▼
        ┌─────────────────┐         ┌─────────────────┐
        │  Calendar Agent   │         │   Email Agent     │
        │ (schedule_event)  │         │  (manage_email)   │
        └────────┬─────────┘         └────────┬─────────┘
                 │                             │
                 ▼                             ▼
     create_calendar_event         check_office_policy (RAG)
     get_available_time_slots      → draft only, no sending
     check_office_policy (RAG)

        Supervisor also owns: request_send_approval()
        → interrupt() pauses for human sign-off before any email is sent
```

The **Orchestrator-Worker** workflow pattern is used: the supervisor dynamically breaks each user request into subtasks, delegates them to the calendar or email specialist, and synthesizes the results into one final response.

## Tech Stack

- **LangChain** / **LangGraph** — agent orchestration, Functional API (`@task`, `@entrypoint`)
- **LangGraph Store & Checkpointer** — short-term (per-thread) and long-term (cross-thread) memory
- **HuggingFace Embeddings + InMemoryVectorStore** — RAG pipeline over office policy documents
- **OpenRouter** — LLM inference
- **LangSmith** — tracing and observability

## Rubric Coverage

| Section | Implementation |
|---|---|
| Agent fundamentals | Real tool calls (`create_calendar_event`, `get_available_time_slots`, `send_email`) with structured classification schema |
| Multi-agent / routing | Supervisor + calendar/email subagents, matching the course's Orchestrator-Worker reference pattern |
| RAG pipeline | Office policy documents → chunked → embedded → retrieved via `check_office_policy`, using Agentic RAG (the agent decides when to retrieve) |
| Context & state | `InMemorySaver` checkpointer (short-term) + `InMemoryStore` (long-term, cross-thread user preferences) |
| Human-in-the-loop | `request_send_approval` calls `interrupt()` before any email is sent, resumable via `Command(resume=...)` |
| Functional API & error handling | `@task`/`@entrypoint` wrapping the supervisor call, with `RetryPolicy` (transient) and interrupt-based (user-fixable) error handling |
| Workflow pattern | Orchestrator-Worker, named explicitly in code comments |
| LangSmith observability | Tracing enabled via `LANGSMITH_TRACING_V2`, with trace-based findings documented in the notebook write-up |

## Setup

1. Clone this repository.
2. Open `capstone_personal_assistant.ipynb` in Google Colab (or Jupyter locally).
3. Add your API keys:
   - **In Colab:** use the 🔑 Secrets panel — add `OPENROUTER_API_KEY` and `LANGSMITH_API_KEY`, and enable notebook access for each.
   - **Locally:** create a `.env` file in the project root:
     ```
     OPENROUTER_API_KEY=your_key_here
     LANGSMITH_API_KEY=your_key_here
     ```
4. Run all cells (**Runtime → Run all**).

## Example Usage

```python
result = personal_assistant_workflow.invoke(
    {"request": "Schedule a team standup for tomorrow at 9am"},
    {"configurable": {"thread_id": "demo-session"}},
)
print(result)
```

For requests involving email, the workflow pauses at the approval step:

```python
if "__interrupt__" in result:
    resumed = personal_assistant_workflow.invoke(
        Command(resume={"approved": True}),
        config,
    )
```

## Project Structure

```
.
├── capstone_personal_assistant.ipynb   # main notebook — full implementation
└── README.md                           # this file
```

## Author

**Hanin Alhazmi**
Building AI Agent Systems Bootcamp — SDAIA Academy
