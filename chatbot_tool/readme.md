# Tools in LangGraph | Agentic AI Chatbot

This project extends the LangGraph chatbot by integrating **Tool Calling**, enabling the LLM to perform real-world actions alongside normal conversation [0.1.219, 0.1.220]. Using LangGraph's `ToolNode`, `tools_condition`, and a cyclic graph loop, the chatbot can dynamically execute external tools and refine their outputs into natural language responses [0.1.333, 0.1.444].

---

## Key Features & Tools Integrated

The chatbot is equipped with three distinct tools (both pre-built and custom) [0.1.223, 0.1.347]:

1. **Web Search (`DuckDuckGoSearchRun`)**: A pre-built LangChain community tool that fetches real-time information from the internet [0.1.225, 0.1.340, 0.1.348].
2. **Calculator (`@tool`)**: A custom Python tool decorated with `@tool` that performs arithmetic operations (`add`, `sub`, `mul`, `div`) on two numbers [0.1.353, 0.1.358, 0.1.359].
3. **Stock Price Fetcher (`@tool`)**: A custom tool that queries the **Alpha Vantage API** to retrieve real-time stock market data for a given company ticker [0.1.229, 0.1.361, 0.1.362].

---

## Architecture & Graph Workflow

To handle both single-step tool execution and multi-step reasoning (e.g., *"Who owns YouTube? Find the stock price of that company"*), the LangGraph workflow uses a **feedback loop** between the LLM node and the Tool node [0.1.254, 0.1.444]:

```
[START] ──▶ [chat_node (LLM + bound tools)]
                 │         ▲
  tools_condition│         │ (Always returns tool output to LLM)
        ┌────────┴────────┐│
        ▼                 ▼│
      [END]          [tool_node]
```

### Core Components
* **`llm.bind_tools(tools)`**: Binds the list of available tools to the LLM so it can inspect their docstrings and decide when to emit tool calls [0.1.366, 0.1.367, 0.1.372].
* **`ToolNode(tools)`**: A pre-built LangGraph node that acts as a tool executor—listening for tool calls from the LLM, routing arguments to the matching tool, and returning a `ToolMessage` [0.1.317, 0.1.318, 0.1.321, 0.1.322].
* **`tools_condition`**: A pre-built conditional edge function that routes execution to `tool_node` if the LLM's last message contains `tool_calls`, or to `END` if it is a standard response [0.1.330, 0.1.388, 0.1.389].
* **Cyclic Edge (`graph.add_edge("tools", "chat_node")`)**: Sends raw tool outputs (like JSON) back to the LLM so it can either polish the answer for the user or invoke another tool for multi-step queries [0.1.425, 0.1.427, 0.1.438, 0.1.447].

---

## Setup & Implementation Guide

### 1. Environment Variables (`.env`)
Ensure your `.env` file includes your OpenAI, LangSmith (optional for tracing), and Alpha Vantage API keys [0.1.362, 0.1.458]:

```env
OPENAI_API_KEY="your_openai_api_key"
ALPHAVANTAGE_API_KEY="your_alphavantage_api_key"

# Optional: LangSmith Observability
LANGCHAIN_TRACING_V2=true
LANGCHAIN_ENDPOINT="https://api.smith.langchain.com"
LANGCHAIN_API_KEY="your_langsmith_api_key"
LANGCHAIN_PROJECT="Chatbot Project"
```

### 2. Backend Setup (`langgraph_tool_backend.py`)
Define custom tools using the `@tool` decorator with clear **docstrings** (critical for the LLM to know when to use the tool), bind them to the LLM, and compile the graph [0.1.365, 0.1.366, 0.1.367, 0.1.484]:

```python
from langchain_core.tools import tool
from langchain_community.tools import DuckDuckGoSearchRun
from langgraph.graph import StateGraph, START, END
from langgraph.prebuilt import ToolNode, tools_condition

# 1. Define Tools
search_tool = DuckDuckGoSearchRun()

@tool
def calculator(first_num: float, second_num: float, operation: str) -> dict:
    """Perform basic arithmetic operations (add, sub, mul, div) on two numbers."""
    # Arithmetic logic here...

@tool
def get_stock_price(symbol: str) -> dict:
    """Fetch the latest stock price for a given ticker symbol using Alpha Vantage."""
    # API request logic here...

tools = [search_tool, calculator, get_stock_price]
llm_with_tools = llm.bind_tools(tools)

# 2. Build Graph with Loop
graph = StateGraph(ChatState)
graph.add_node("chat_node", chat_node)
graph.add_node("tools", ToolNode(tools))

graph.add_edge(START, "chat_node")
graph.add_conditional_edges("chat_node", tools_condition)
graph.add_edge("tools", "chat_node")
```

### 3. Frontend Updates (Streamlit)
When streaming messages in the Streamlit UI:
* **Filter for `AIMessage` only**: Check `isinstance(message_chunk, AIMessage)` before rendering streamed tokens so raw `ToolMessage` JSON payloads are hidden from the chat bubble [0.1.509, 0.1.513, 0.1.514].
* **Status Container (`st.status`)**: Use Streamlit's status container to give users real-time visual feedback indicating which tool is actively running in the background [0.1.522, 0.1.531, 0.1.532].

---

## Interview Questions & Answers

### 1. What is a `ToolNode` in LangGraph, and how does it work?
**Answer:**  
`ToolNode` is a pre-built LangGraph node that acts as a bridge between the graph state and external tools [0.1.318, 0.1.319]. It inspects the last `AIMessage` in the state for `tool_calls`, automatically routes the extracted arguments to the corresponding tool function(s) from its registered list, executes them, and appends the output back into the graph state as a `ToolMessage` [0.1.321, 0.1.322, 0.1.509].

### 2. What is the role of `tools_condition` in a LangGraph workflow?
**Answer:**  
`tools_condition` is a pre-built conditional edge routing function [0.1.330]. After the LLM node executes, `tools_condition` checks whether the LLM's output contains any tool invocation requests (`tool_calls`). If tool calls are present, it routes execution to the `"tools"` node; otherwise, it routes to `END` to finish the turn [0.1.388, 0.1.389].

### 3. Why must we add a directed edge from `ToolNode` back to the `chat_node` instead of going directly from `ToolNode` to `END`?
**Answer:**  
Routing `ToolNode` back to `chat_node` creates an agentic loop that solves two major issues [0.1.407, 0.1.414, 0.1.444]:
1. **Response Refinement**: Raw tool outputs (such as JSON from an API) are passed back to the LLM so it can summarize and present them in clean, human-readable text [0.1.408, 0.1.410, 0.1.427, 0.1.429].
2. **Multi-Step Reasoning**: For complex queries requiring sequential tools (e.g., *"Find Apple's stock price and calculate the cost of 50 shares"*), the LLM needs to inspect the output of Tool 1 before deciding to call Tool 2 [0.1.415, 0.1.418, 0.1.420, 0.1.438, 0.1.439].

### 4. Why are docstrings mandatory when creating custom tools with the `@tool` decorator?
**Answer:**  
When tools are bound to an LLM via `llm.bind_tools(tools)`, the model relies on each tool's function name, type hints, and **docstring** to understand its purpose and input schema [0.1.366, 0.1.367, 0.1.372]. Without a clear docstring, the LLM cannot accurately determine when to select that tool or what parameters to pass [0.1.367].

### 5. When streaming responses in a UI (like Streamlit) from a tool-enabled LangGraph agent, how do you prevent raw tool outputs from appearing in the chat?
**Answer:**  
Because `graph.stream(..., stream_mode="messages")` yields both `AIMessage` chunks (from the LLM) and `ToolMessage` chunks (from `ToolNode`), you must filter the stream using `isinstance(message_chunk, AIMessage)` (and ensure `message_chunk.content` is non-empty) before displaying tokens to the user [0.1.508, 0.1.509, 0.1.513, 0.1.514].
