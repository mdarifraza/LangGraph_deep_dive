# Observability in LangGraph with LangSmith Integration

This project demonstrates how to integrate **LangSmith** into a **LangGraph** chatbot to enable end-to-end observability, tracing, and thread-level conversation monitoring.

---

## 📋 Table of Contents
1. [Overview](#overview)
2. [Prerequisites](#prerequisites)
3. [Environment Setup](#environment-setup)
4. [Logging Conversation Threads](#logging-conversation-threads)
5. [Running & Monitoring](#running--monitoring)
6. [Interview Questions & Answers](#interview-questions--answers)
7. [References](#references)

---

## 🔍 Overview

**Observability** in LLM applications allows you to trace every execution step from user input to final model output. By integrating LangSmith with LangGraph, you can automatically capture:
- **Execution Traces:** Node-by-node workflow execution (`chat_node`, `ChatOpenAI`, etc.).
- **Token Usage:** Input, output, and total tokens consumed per turn.
- **Latency Metrics:** Time to first token (TTFT) and total response generation time.
- **Conversation Threads:** Grouped multi-turn conversations organized by `thread_id`.

---

## 🛠️ Prerequisites

1. **Python 3.9+** installed.
2. **OpenAI API Key** for running the LLM.
3. **LangSmith Account:**
   - Go to [smith.langchain.com](https://smith.langchain.com) and sign up or log in.
   - Navigate to **Settings -> API Keys** and click **Create API Key**.
   - Copy and save the generated key securely.

---

## ⚙️ Environment Setup

Create a `.env` file in the root directory of your project and add the following environment variables:

```env
OPENAI_API_KEY="your-openai-api-key"

# LangSmith Observability Configuration
LANGCHAIN_TRACING_V2=true
LANGCHAIN_ENDPOINT="https://api.smith.langchain.com"
LANGCHAIN_API_KEY="your-langsmith-api-key"
LANGCHAIN_PROJECT="Chatbot Project"
```

> **Note:** Once these environment variables are configured, LangSmith automatically traces your LangGraph executions behind the scenes without requiring changes to your core graph logic.

---

## 🧵 Logging Conversation Threads

By default, every chat turn is logged as an independent trace under your project. To group turns belonging to the same conversation under **Threads** in LangSmith, pass `thread_id` inside the `metadata` dictionary when invoking or streaming your graph.

Update your configuration dictionary as shown below:

```python
CONFIG = {
    "configurable": {
        "thread_id": st.session_state["thread_id"]
    },
    "metadata": {
        "thread_id": st.session_state["thread_id"]
    },
    "run_name": "chat_turn",
}
```

### Why these keys matter:
- **`configurable.thread_id`**: Used by LangGraph's checkpointer/database persistence to maintain conversation memory.
- **`metadata.thread_id`**: Used by LangSmith to group individual traces into unified conversation threads (you can also use `session_id` or `conversation_id`).
- **`run_name`**: Replaces the default `LangGraph` trace label with a readable custom name like `chat_turn`.

---

## 📊 Running & Monitoring

1. Run your chatbot application (e.g., Streamlit frontend).
2. Send messages across one or multiple conversation threads.
3. Open your **LangSmith Dashboard** -> **Tracing Projects** -> **Chatbot Project**:
   - **Traces Tab:** Inspect individual turns, prompts, outputs, latency, and token counts.
   - **Threads Tab:** View complete, chronological conversations grouped cleanly by `thread_id`.

---

## 🎯 Interview Questions & Answers

### 1. What is LLM Observability, and why is it important in LangGraph applications?
**Answer:**  
LLM Observability is the ability to monitor, trace, and debug the internal execution of AI workflows from end to end. In LangGraph applications—especially those involving multi-step workflows, tool calls, or RAG—observability helps developers inspect exact inputs/outputs at every graph node, track token consumption, measure latency (including Time to First Token), and identify bottlenecks or hallucinations in production.

### 2. How do you enable LangSmith tracing in a LangGraph project?
**Answer:**  
LangSmith tracing is enabled purely through environment variables without modifying core graph code:
- `LANGCHAIN_TRACING_V2=true` (activates tracing)
- `LANGCHAIN_ENDPOINT="https://api.smith.langchain.com"` (sets the LangSmith API endpoint)
- `LANGCHAIN_API_KEY="<your-key>"` (authenticates the project)
- `LANGCHAIN_PROJECT="<project-name>"` (organizes traces under a specific dashboard project)

### 3. What is the difference between a "Trace" and a "Thread" in LangSmith?
**Answer:**  
- **Trace:** Represents a single end-to-end execution run (e.g., one user message and the corresponding AI response, including all intermediate node/LLM calls).
- **Thread:** A collection of multiple traces grouped together chronologically to represent an entire multi-turn conversation between a user and the chatbot.

### 4. Why doesn't LangSmith automatically group LangGraph checkpointer threads unless `metadata` is added?
**Answer:**  
LangGraph uses `configurable={"thread_id": ...}` internally for state persistence and memory checkpointers. However, LangSmith looks for `thread_id`, `session_id`, or `conversation_id` inside the **`metadata`** dictionary of the run configuration to associate separate traces with a single thread in its UI. Passing `thread_id` in both `configurable` and `metadata` ensures both LangGraph persistence and LangSmith thread grouping work together.

### 5. What is the purpose of the `run_name` parameter in the LangGraph `CONFIG` dictionary?
**Answer:**  
By default, LangSmith labels every top-level graph execution trace as `LangGraph`. Setting `"run_name": "chat_turn"` assigns a descriptive, human-readable name to each trace, making logs much easier to scan and filter in the dashboard.

### 6. What key metrics can you inspect inside a single LangSmith trace?
**Answer:**  
Inside a trace, you can inspect:
1. **Node & Model Hierarchy:** Execution order of nodes (e.g., `chat_node`) and LLM calls (e.g., `ChatOpenAI`).
2. **Inputs & Outputs:** Exact messages/prompts sent to the model and the generated responses.
3. **Token Usage:** Prompt (input) tokens, completion (output) tokens, and total tokens.
4. **Latency & Timing:** Start/end timestamps, total execution duration, and Time to First Token (TTFT).
5. **Run Status:** Whether the execution succeeded or encountered an error.

---

## 🔗 References
- **Source Code:** [CampusX Chatbot in LangGraph](https://github.com/campusx-official/chatbot-in-langgraph)
- **Video Tutorial:** [Observability in LangGraph | LangSmith Integration with LangGraph](https://youtu.be/ikzN6byFNWw)
