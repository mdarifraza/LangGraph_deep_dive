# Building an MCP Client using LangGraph

This repository documents how to integrate **Model Context Protocol (MCP)** servers into an **Agentic AI Chatbot** built with **LangGraph** (from the *Agentic AI using LangGraph* series by CampusX). By adopting MCP, the chatbot decouples tool implementation from client logic, allowing seamless connection to both local and remote MCP servers alongside traditional LangChain tools.

---

## 🎯 Why MCP Over Traditional Tools?

In a standard tool-based setup, tool logic lives directly inside the client codebase. This creates an **$N \times M$ maintenance problem** (where $N$ is the number of tools and $M$ is the number of clients/chatbots):
* **Brittleness:** If an external API (e.g., GitHub API v1 $\rightarrow$ v2) changes endpoint URLs or response schemas, every client using that custom tool breaks and requires manual code updates.
* **MCP Solution (Separation of Concerns):**
  * **MCP Server:** Hosts all heavy tool logic, authentication, and API interactions (built using libraries like `FastMCP`).
  * **MCP Client (LangGraph):** Maintains only a lightweight configuration dictionary (`stdio` for local servers or `streamable_http` for remote servers). Server-side updates require **zero changes** on the client.

---

## 🏗️ Architecture & Asynchronous Migration

Because `langchain-mcp-adapters` operates exclusively in **asynchronous mode**, the entire LangGraph pipeline must be migrated from synchronous (`sync`) to asynchronous (`async`):

1. **Async Graph Nodes:** Custom nodes like `chat_node` are defined with `async def` and invoke the LLM using `await llm_with_tools.ainvoke(...)`. *(Note: LangGraph's built-in `ToolNode` natively supports async execution.)*
2. **Async Graph Execution:** Replace `graph.invoke()` / `graph.stream()` with `await graph.ainvoke()` and `async for ... in graph.astream()`.
3. **Async Persistence:** Replace standard synchronous `sqlite3` checkpointers with **`aiosqlite`** (`AsyncSqliteSaver`) for non-blocking conversation memory.
4. **Hybrid Tool Binding:** Tools fetched dynamically via `await client.get_tools()` can be combined with local LangChain tools (e.g., `DuckDuckGoSearchRun`, `get_stock_price`) and bound to the LLM using `llm.bind_tools(all_tools)`.

---

## 🛠️ Setup & Installation

### 1. Install Dependencies
```bash
pip install langgraph langchain-openai langchain-community langchain-mcp-adapters aiosqlite python-dotenv streamlit
# Or using uv:
# uv add langgraph langchain-openai langchain-community langchain-mcp-adapters aiosqlite python-dotenv streamlit
```

### 2. Environment Variables (`.env`)
```env
OPENAI_API_KEY="your-openai-api-key"
ALPHAVANTAGE_API_KEY="your-alphavantage-api-key"
```

---

## 💻 MCP Client Implementation in LangGraph

Use `MultiServerMCPClient` from `langchain_mcp_adapters.client` to connect to multiple local and remote MCP servers simultaneously:

```python
import asyncio
from dotenv import load_dotenv
from langchain_openai import ChatOpenAI
from langchain_mcp_adapters.client import MultiServerMCPClient
from langgraph.graph import StateGraph, START, END
from langgraph.prebuilt import ToolNode, tools_condition

load_dotenv()

llm = ChatOpenAI(model="gpt-4o-mini")

# Configure local (stdio) and remote (streamable_http) MCP servers
client = MultiServerMCPClient(
    {
        "math": {
            "transport": "stdio",
            "command": "python",
            "args": ["/path/to/mcp-math-server/main.py"],
        },
        "expense": {
            "transport": "streamable_http",
            "url": "https://your-remote-mcp-server.example.com/mcp",
        }
    }
)

async def build_graph():
    # Dynamically fetch all tool definitions from connected MCP servers
    mcp_tools = await client.get_tools()
    
    # Bind MCP tools (and optional local tools) to the LLM
    llm_with_tools = llm.bind_tools(mcp_tools)

    async def chat_node(state):
        response = await llm_with_tools.ainvoke(state["messages"])
        return {"messages": [response]}

    tool_node = ToolNode(mcp_tools)

    graph = StateGraph(dict) # Replace with your MessagesState / TypedDict
    graph.add_node("chat_node", chat_node)
    graph.add_node("tools", tool_node)

    graph.add_edge(START, "chat_node")
    graph.add_conditional_edges("chat_node", tools_condition)
    graph.add_edge("tools", "chat_node")

    return graph.compile()

async def main():
    chatbot = await build_graph()
    result = await chatbot.ainvoke(
        {"messages": [("user", "Add an expense of 500 for a Udemy course on 10th November")]}
    )
    print(result["messages"][-1].content)

if __name__ == "__main__":
    asyncio.run(main())
```

---

## 🖥️ Frontend Notes (Streamlit vs. Production)

* **Streamlit Adaptation:** Since Streamlit is fundamentally synchronous, running `chatbot.astream()` requires wrapping the async generator in an `asyncio` event loop helper.
* **Production Recommendation:** For scalable production MCP applications, decouple the backend using **FastAPI** (which natively supports `async`/`await`) and pair it with an asynchronous frontend framework such as **React** or **Next.js**.

---

## 💡 Interview Questions & Answers

### 1. What is the Model Context Protocol (MCP), and what problem does it solve compared to traditional LangChain tools?
**Answer:** MCP is an open, standardized protocol for connecting LLM applications (clients) to external tools and data sources (servers). In traditional tool-based architectures, tool logic and API calls are hardcoded inside each chatbot, creating an $N \times M$ maintenance problem whenever external APIs change. MCP solves this through **separation of concerns**: tool logic is maintained once on an MCP server, while LangGraph clients only store a lightweight connection configuration.

### 2. Why do we need to convert a synchronous LangGraph chatbot to asynchronous when integrating an MCP client?
**Answer:** The `langchain-mcp-adapters` library (`MultiServerMCPClient`) is built exclusively on asynchronous I/O (`async`/`await`). To invoke `await client.get_tools()` and execute MCP server calls without blocking, the LangGraph nodes (`async def`), graph invocation (`ainvoke`/`astream`), and database checkpointer (`aiosqlite`) must all run asynchronously.

### 3. What is the difference between `stdio` and `streamable_http` transports in `MultiServerMCPClient`?
**Answer:** 
* **`stdio` (Standard Input/Output):** Used for **local MCP servers** running on the same machine as the client. The client spawns the server process directly via a command (e.g., `python main.py`) and communicates over standard input/output streams.
* **`streamable_http`:** Used for **remote MCP servers** hosted over a network or cloud URL, communicating via HTTP requests and streaming responses.

### 4. Do you need to wrap LangGraph's `ToolNode` in a custom `async def` function when converting a graph to async?
**Answer:** No. LangGraph's prebuilt `ToolNode` natively supports both synchronous and asynchronous execution out of the box. You only need to convert your custom node functions (such as `chat_node`) to `async def` and use `await` on async model calls (`ainvoke`).

### 5. Can you use both traditional local LangChain tools and remote MCP server tools in the same LangGraph agent?
**Answer:** Yes. Because `await client.get_tools()` returns a standard list of LangChain-compatible tool objects, you can concatenate them with local `@tool` functions or built-in tools (`all_tools = local_tools + mcp_tools`) and pass the combined list to both `llm.bind_tools(all_tools)` and `ToolNode(all_tools)`.

### 6. Why is `aiosqlite` used instead of `sqlite3` when adding persistence to an async LangGraph MCP agent?
**Answer:** Standard `sqlite3` performs blocking synchronous disk I/O, which halts the Python `asyncio` event loop during state checkpoints. `aiosqlite` provides an asynchronous interface to SQLite (`AsyncSqliteSaver`), allowing state persistence to run smoothly alongside async MCP tool calls.

---

## 🔗 References & Resources
* **CampusX LangGraph Chatbot Repository:** [github.com/campusx-official/chatbot-in-langgraph](https://github.com/campusx-official/chatbot-in-langgraph)
* **CampusX MCP Client Repository:** [github.com/campusx-official/mcp-client-langgraph](https://github.com/campusx-official/mcp-client-langgraph)
