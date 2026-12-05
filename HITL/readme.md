# Human-in-the-Loop (HITL) using LangGraph

A comprehensive guide and code reference for implementing **Human-in-the-Loop (HITL)** workflows in **LangGraph**, based on the CampusX Agentic AI tutorial. Learn how to pause graph execution at critical decision points, persist state using checkpointers, and resume execution safely with human approval.

---

## Table of Contents
- [What is Human-in-the-Loop (HITL)?](#what-is-human-in-the-loop-hitl)
- [Why Agentic AI Needs HITL](#why-agentic-ai-needs-hitl)
- [Common HITL Patterns](#common-hitl-patterns)
- [How HITL Works in LangGraph](#how-hitl-works-in-langgraph)
- [Prerequisites & Setup](#prerequisites--setup)
- [Example 1: Basic Node-Level HITL](#example-1-basic-node-level-hitl)
- [Example 2: Tool-Level HITL (Stock Purchase Chatbot)](#example-2-tool-level-hitl-stock-purchase-chatbot)
- [Interview Questions & Answers](#interview-questions--answers)

---

## What is Human-in-the-Loop (HITL)?

**Human-in-the-Loop (HITL)** is a design pattern in AI systems where a human actively participates at critical checkpoints of an automated workflow to **supervise, approve, correct, or guide** the model's actions before irreversible steps are executed.

---

## Why Agentic AI Needs HITL

While Agentic AI is designed for autonomy, fully autonomous execution is risky in production environments for two primary reasons:

1. **System Reliability & Accuracy:**
   - **Ambiguity:** User queries can be vague (e.g., *"Book a flight for next Friday"* when today is Monday).
   - **Hallucinations & Misinterpretation:** LLMs can misread numbers on an invoice (e.g., reading `₹1,200` as `₹120,000`) or act on the wrong entity during multi-turn conversations.
2. **Accountability & Safety:**
   - AI systems cannot bear legal, financial, or ethical responsibility.
   - High-stakes actions—such as executing payments, deleting files, sending external emails, or handling sensitive customer escalations—require explicit human sign-off.

### Key Benefits
- **Accuracy:** Catches model mistakes before execution.
- **Safety:** Prevents destructive or irreversible operations.
- **Ethical Alignment:** Ensures responses match human empathy and company policies.
- **User Trust:** Builds confidence through transparency and control.

---

## Common HITL Patterns

| Pattern | Description | Real-World Example |
| :--- | :--- | :--- |
| **Action Approval** | Pauses before executing a high-stakes tool or API call to request `Yes/No` confirmation. | Approving a stock purchase, bank transfer, or file deletion. |
| **Output Review & Edit** | Allows a human to inspect, modify, or refine an LLM-generated draft before publishing. | Reviewing a drafted email reply or social media post before sending. |
| **Ambiguity Clarification** | Prompts the user to clarify unclear instructions before proceeding. | Asking whether *"next Friday"* refers to this week or next week. |
| **Escalation to Human** | Hands over control to a human operator when the AI reaches its capability limit. | Escalating a complex customer support ticket to a live agent. |

---

## How HITL Works in LangGraph

LangGraph implements HITL natively using three core primitives: **`interrupt()`**, **Checkpointers**, and **`Command(resume=...)`**.

```
[START] ──▶ [Node / Tool] ──▶ hits interrupt(payload)
                                    │
                   ┌────────────────┴────────────────┐
                   ▼                                 ▼
         1. Execution Pauses               2. Payload Returned
      (State saved to Checkpointer)      (Available in `__interrupt__`)
                                                     │
                                                     ▼
                                           3. Human Reviews &
                                              Provides Decision
                                                     │
                                                     ▼
[END] ◀── [Node / Tool Resumes] ◀── graph.invoke(Command(resume=input), config)
```

### Execution Lifecycle
1. **Pause & Save:** When `interrupt(value)` is called inside a node or tool, LangGraph halts execution immediately and saves the current graph state to a **Checkpointer** (`InMemorySaver`, `SqliteSaver`, etc.) tied to a `thread_id`.
2. **Surface Payload:** The argument passed to `interrupt(...)` is returned to the caller inside the response under the `"__interrupt__"` key.
3. **Resume Execution:** Once the human provides input, the client re-invokes the graph using `Command(resume=human_input)` with the **exact same `thread_id`**.
4. **Re-execution from Checkpoint:** LangGraph reloads the saved state, re-runs the interrupted node/tool from the beginning, and injects `human_input` as the return value of `interrupt()`.

---

## Prerequisites & Setup

```bash
pip install langgraph langchain-openai langchain-core python-dotenv
```

Create a `.env` file in your project root:
```env
OPENAI_API_KEY=your_openai_api_key
```

---

## Example 1: Basic Node-Level HITL

In this workflow, a `chat_node` pauses using `interrupt()` to ask the user whether their prompt should actually be sent to the LLM.

```python
from typing import TypedDict, Annotated
from dotenv import load_dotenv
from langchain_openai import ChatOpenAI
from langchain_core.messages import BaseMessage, HumanMessage, AIMessage
from langgraph.graph import StateGraph, START, END
from langgraph.graph.message import add_messages
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.types import interrupt, Command

load_dotenv()
llm = ChatOpenAI(model="gpt-4o-mini")

class ChatState(TypedDict):
    messages: Annotated[list[BaseMessage], add_messages]

def chat_node(state: ChatState):
    # Pause execution and send metadata payload to the client/frontend
    decision = interrupt({
        "type": "approval",
        "reason": "Model is about to answer a user question.",
        "question": state["messages"][-1].content,
        "instruction": "Approve this question? (yes/no)"
    })

    # When resumed via Command(resume=...), `decision` receives the human's input
    if decision.get("approved", "").lower() == "no":
        return {"messages": [AIMessage(content="Not approved.")]}

    response = llm.invoke(state["messages"])
    return {"messages": [response]}

# Build and compile graph WITH a checkpointer (mandatory for HITL)
builder = StateGraph(ChatState)
builder.add_node("chat", chat_node)
builder.add_edge(START, "chat")
builder.add_edge("chat", END)

checkpointer = InMemorySaver()
graph = builder.compile(checkpointer=checkpointer)

# --- Execution ---
config = {"configurable": {"thread_id": "thread-1"}}

# Step 1: Initial invocation (pauses at interrupt)
result = graph.invoke(
    {"messages": [HumanMessage(content="Explain gradient descent in simple terms.")]},
    config=config
)

# Extract interrupt payload and prompt the user
interrupt_info = result["__interrupt__"][0].value
print("Interrupt Payload:", interrupt_info)
user_choice = input("Approve? (yes/no): ")

# Step 2: Resume execution using Command
final_result = graph.invoke(
    Command(resume={"approved": user_choice}),
    config=config
)
print("Final Output:", final_result["messages"][-1].content)
```

---

## Example 2: Tool-Level HITL (Stock Purchase Chatbot)

In a real-world agent, routine read-only tools (like `get_stock_price`) should run automatically, while sensitive financial tools (like `purchase_stock`) must pause for explicit user approval.

```python
import requests
from typing import TypedDict, Annotated
from dotenv import load_dotenv
from langchain_openai import ChatOpenAI
from langchain_core.tools import tool
from langchain_core.messages import BaseMessage, HumanMessage
from langgraph.graph import StateGraph, START, END
from langgraph.graph.message import add_messages
from langgraph.prebuilt import ToolNode, tools_condition
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.types import interrupt, Command

load_dotenv()

# 1. Read-only tool (runs without interruption)
@tool
def get_stock_price(symbol: str) -> dict:
    """Fetch the latest stock price for a given ticker symbol (e.g., 'AAPL', 'TSLA')."""
    url = f"https://www.alphavantage.co/query?function=GLOBAL_QUOTE&symbol={symbol}&apikey=demo"
    return requests.get(url).json()

# 2. High-stakes tool (pauses for HITL approval)
@tool
def purchase_stock(symbol: str, quantity: int) -> dict:
    """Purchase a given quantity of shares for a stock symbol."""
    decision = interrupt(f"Approve buying {quantity} shares of {symbol}? (yes/no)")

    if isinstance(decision, str) and decision.strip().lower() == "yes":
        return {
            "status": "success",
            "message": f"Purchase order for {quantity} shares of {symbol} placed successfully."
        }
    return {
        "status": "cancelled",
        "message": f"Purchase of {quantity} shares of {symbol} was declined by the user."
    }

tools = [get_stock_price, purchase_stock]
llm_with_tools = ChatOpenAI(model="gpt-4o-mini").bind_tools(tools)

class ChatState(TypedDict):
    messages: Annotated[list[BaseMessage], add_messages]

def chat_node(state: ChatState):
    return {"messages": [llm_with_tools.invoke(state["messages"])]}

builder = StateGraph(ChatState)
builder.add_node("chat_node", chat_node)
builder.add_node("tools", ToolNode(tools))

builder.add_edge(START, "chat_node")
builder.add_conditional_edges("chat_node", tools_condition)
builder.add_edge("tools", "chat_node")

chatbot = builder.compile(checkpointer=InMemorySaver())

# --- CLI Loop ---
config = {"configurable": {"thread_id": "stock-session-1"}}

while True:
    user_msg = input("You: ")
    if user_msg.lower() == "exit":
        break

    result = chatbot.invoke({"messages": [HumanMessage(content=user_msg)]}, config=config)

    # Check if execution paused due to an interrupt
    if "__interrupt__" in result:
        prompt_text = result["__interrupt__"][0].value
        approval = input(f"[HITL Approval Required] {prompt_text}: ")
        result = chatbot.invoke(Command(resume=approval), config=config)

    print("Bot:", result["messages"][-1].content)
```

---

## Interview Questions & Answers

### 1. What is Human-in-the-Loop (HITL) in Agentic AI, and why is full autonomy not always desirable?
**Answer:**  
HITL is a design pattern where human judgment is integrated into specific checkpoints of an automated AI workflow to approve, edit, clarify, or take over actions. Full autonomy is risky because:
- **LLMs are probabilistic:** They can hallucinate, misinterpret ambiguous prompts, or extract incorrect parameters.
- **Accountability:** AI systems cannot take legal or financial responsibility for high-stakes actions like executing payments, deleting production data, or sending external communications.

---

### 2. How does LangGraph implement Human-in-the-Loop under the hood?
**Answer:**  
LangGraph implements HITL using three components working together:
1. **`interrupt(payload)`:** Called inside a node or tool to immediately suspend graph execution and surface a prompt/payload to the caller.
2. **Checkpointer (`InMemorySaver`, `SqliteSaver`, etc.):** Serializes and saves the exact graph state at the point of interruption against a `thread_id`.
3. **`Command(resume=value)`:** Passed into a subsequent `graph.invoke()` or `graph.stream()` call with the same `thread_id` to restore the checkpoint and inject the human's response back into the node.

---

### 3. Why is a Checkpointer mandatory when using `interrupt()` in LangGraph?
**Answer:**  
When `interrupt()` is triggered, the Python process/request stops executing the graph and returns control to the frontend or CLI so a human can respond (which could take seconds, hours, or days). Without a checkpointer and a `thread_id`, LangGraph would have no way to persist the current state variables, message history, and execution pointer, making it impossible to resume from where it left off.

---

### 4. What happens internally when a graph resumes via `Command(resume=...)`? Does it start from the exact line of code after `interrupt()`?
**Answer:**  
No—LangGraph **re-executes the interrupted node (or tool) from the beginning of that node**, rather than jumping to the exact line after `interrupt()`. During this re-execution, when `interrupt()` is reached again, LangGraph intercepts it and immediately returns the `resume` value instead of pausing.  
*(Best Practice: Avoid placing non-idempotent side effects—like charging a credit card or sending an email—**before** `interrupt()` inside the same node, as they would execute twice.)*

---

### 5. Can `interrupt()` be placed inside a `@tool` function instead of a graph node?
**Answer:**  
Yes. When `interrupt()` is called inside a `@tool` function executed by LangGraph's `ToolNode`, the `ToolNode` catches the interrupt, pauses the graph, and exposes the interrupt payload under `result["__interrupt__"]`. This allows selective HITL—for example, letting `get_stock_price` execute freely while pausing only when `purchase_stock` is invoked.

---

### 6. How does a client or frontend detect that a LangGraph execution has paused for human input?
**Answer:**  
When calling `graph.invoke()`, the returned state dictionary contains a special key called `"__interrupt__"` (a list of `Interrupt` objects whose `.value` attribute holds the payload passed to `interrupt()`). If `"__interrupt__"` is present and non-empty, the client prompts the user and resumes the graph using `graph.invoke(Command(resume=user_input), config=config)`.
