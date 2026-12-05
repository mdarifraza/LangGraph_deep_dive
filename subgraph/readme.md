# Subgraphs in LangGraph — Modular & Multi-Agent Architecture

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)
![LangGraph](https://img.shields.io/badge/LangGraph-Subgraphs-orange)
![Architecture](https://img.shields.io/badge/Architecture-Multi--Agent-green)

This guide covers how to design and implement **Subgraphs in LangGraph**—an essential architectural pattern for building modular, scalable, and multi-agent GenAI applications. Using a practical **Answer Generation + English-to-Hindi Translation** pipeline, it demonstrates both subgraph integration mechanisms side by side.

---

## 📋 Table of Contents

1. [What Are Subgraphs?](#-what-are-subgraphs)
2. [Why Subgraphs Are Needed](#-why-subgraphs-are-needed)
3. [Implementation Mechanisms](#-implementation-mechanisms)
   - [Mechanism 1: Invoking a Subgraph Inside a Node (Isolated State)](#mechanism-1-invoking-a-subgraph-inside-a-node-isolated-state)
   - [Mechanism 2: Adding a Subgraph Directly as a Node (Shared State)](#mechanism-2-adding-a-subgraph-directly-as-a-node-shared-state)
4. [Comparison: Isolated vs. Shared State](#-comparison-isolated-vs-shared-state)
5. [Persistence & Observability in Subgraphs](#-persistence--observability-in-subgraphs)
6. [Interview Questions & Answers](#-interview-questions--answers)

---

## 🧩 What Are Subgraphs?

A **subgraph** in LangGraph is a compiled `StateGraph` that is embedded and executed inside another (parent) `StateGraph`. Instead of placing all nodes, tools, and conditional edges inside one massive monolithic graph, you encapsulate specialized sub-workflows into independent graphs and compose them together.

```
Parent Graph:
  [START] ──▶ [generate_answer] ──▶ [translate_subgraph] ──▶ [END]
                                            │
                                            ▼
                                  Subgraph Workflow:
                                  [START] ──▶ [translate_text] ──▶ [END]
```

---

## 🚀 Why Subgraphs Are Needed

As GenAI applications evolve from simple LLM calls into complex multi-agent systems (e.g., an automated software development pipeline with a Team Lead, Frontend/Backend Coding agents, Testing agent, Code Review agent, and DevOps agent), monolithic graphs become difficult to manage.

### Core Software Engineering Benefits
* **Modularity:** Decomposes large, complex agentic workflows into self-contained, single-responsibility units.
* **Reusability:** A compiled subgraph (such as a translation or code-generation agent) can be reused across multiple parent workflows or different branches of the same graph.
* **Maintainability:** Simplifies debugging and testing since individual subgraphs can be invoked and validated independently.

### LangGraph-Specific Benefits
* **Failure Isolation:** Errors inside a subgraph can be caught and handled cleanly without crashing the entire parent workflow.
* **State Separation:** Prevents state bloat and key collisions by allowing each specialized agent to maintain its own private state schema.
* **Granular Observability:** When integrated with **LangSmith**, traces break down execution per subgraph, letting you inspect token usage, latency, and errors for each sub-agent individually.

---

## 🛠️ Implementation Mechanisms

LangGraph provides two primary ways to connect a parent graph and a subgraph depending on whether they share the same state schema.

### Mechanism 1: Invoking a Subgraph Inside a Node (Isolated State)

Use this pattern when the parent graph and subgraph have **different, independent state schemas** (e.g., reusable microservice-style subgraphs). A wrapper node in the parent graph maps inputs into the subgraph's state, invokes it, and extracts the output back into the parent state.

```python
from typing import TypedDict
from dotenv import load_dotenv
from langchain_openai import ChatOpenAI
from langgraph.graph import StateGraph, START, END

load_dotenv()

# 1. Define Isolated Subgraph State & Graph
class SubState(TypedDict):
    input_text: str
    translated_text: str

subgraph_llm = ChatOpenAI(model="gpt-4o-mini")

def translate_text(state: SubState) -> dict:
    prompt = (
        "Translate the following text to Hindi. "
        "Keep it natural and clear. Do not add extra content.\n\n"
        f"{state['input_text']}"
    )
    response = subgraph_llm.invoke(prompt)
    return {"translated_text": response.content}

sub_builder = StateGraph(SubState)
sub_builder.add_node("translate_text", translate_text)
sub_builder.add_edge(START, "translate_text")
sub_builder.add_edge("translate_text", END)
translation_subgraph = sub_builder.compile()

# 2. Define Parent State & Parent Graph
class ParentState(TypedDict):
    question: str
    answer_eng: str
    answer_hin: str

parent_llm = ChatOpenAI(model="gpt-4o-mini")

def generate_answer(state: ParentState) -> dict:
    prompt = f"You are a helpful assistant. Answer this question:\n\n{state['question']}"
    response = parent_llm.invoke(prompt)
    return {"answer_eng": response.content}

# Wrapper node invokes the compiled subgraph and maps states
def translate_node(state: ParentState) -> dict:
    sub_result = translation_subgraph.invoke({"input_text": state["answer_eng"]})
    return {"answer_hin": sub_result["translated_text"]}

parent_builder = StateGraph(ParentState)
parent_builder.add_node("generate_answer", generate_answer)
parent_builder.add_node("translate", translate_node)

parent_builder.add_edge(START, "generate_answer")
parent_builder.add_edge("generate_answer", "translate")
parent_builder.add_edge("translate", END)

parent_graph = parent_builder.compile()

# 3. Run Parent Graph
result = parent_graph.invoke({"question": "What is LangGraph in simple terms?"})
print("English:", result["answer_eng"])
print("Hindi:", result["answer_hin"])
```

---

### Mechanism 2: Adding a Subgraph Directly as a Node (Shared State)

Use this pattern when the parent graph and subgraph **share overlapping state keys**. You pass the compiled subgraph directly into `parent_builder.add_node()`, eliminating the need for a wrapper function.

```python
from typing import TypedDict
from dotenv import load_dotenv
from langchain_openai import ChatOpenAI
from langgraph.graph import StateGraph, START, END

load_dotenv()

# 1. Shared State Schema
class SharedState(TypedDict):
    question: str
    answer_eng: str
    answer_hin: str

parent_llm = ChatOpenAI(model="gpt-4o-mini")
subgraph_llm = ChatOpenAI(model="gpt-4o-mini")

# 2. Build Subgraph using the Shared State keys
def translate_text(state: SharedState) -> dict:
    prompt = (
        "Translate the following text to Hindi. "
        "Keep it natural and clear. Do not add extra content.\n\n"
        f"{state['answer_eng']}"
    )
    response = subgraph_llm.invoke(prompt)
    return {"answer_hin": response.content}

sub_builder = StateGraph(SharedState)
sub_builder.add_node("translate_text", translate_text)
sub_builder.add_edge(START, "translate_text")
sub_builder.add_edge("translate_text", END)
translation_subgraph = sub_builder.compile()

# 3. Build Parent Graph and add the compiled subgraph directly as a node
def generate_answer(state: SharedState) -> dict:
    prompt = f"You are a helpful assistant. Answer this question:\n\n{state['question']}"
    response = parent_llm.invoke(prompt)
    return {"answer_eng": response.content}

parent_builder = StateGraph(SharedState)
parent_builder.add_node("generate_answer", generate_answer)
parent_builder.add_node("translate", translation_subgraph)  # Direct subgraph node

parent_builder.add_edge(START, "generate_answer")
parent_builder.add_edge("generate_answer", "translate")
parent_builder.add_edge("translate", END)

parent_graph = parent_builder.compile()

# 4. Run Parent Graph
result = parent_graph.invoke({"question": "What is LangGraph in simple terms?"})
print("English:", result["answer_eng"])
print("Hindi:", result["answer_hin"])
```

---

## ⚖️ Comparison: Isolated vs. Shared State

| Feature | Mechanism 1: Invoke Inside a Node (Isolated State) | Mechanism 2: Add Subgraph as a Node (Shared State) |
| :--- | :--- | :--- |
| **State Schema** | Parent and subgraph have completely separate `TypedDict` schemas. | Parent and subgraph share state keys. |
| **Integration Method** | Called explicitly via `subgraph.invoke(...)` inside a parent node function. | Passed directly to `parent_builder.add_node("name", subgraph)`. |
| **Data Mapping** | Explicit manual mapping of inputs before invoking and outputs after returning. | Automatic state propagation across overlapping keys. |
| **Boilerplate Code** | Slightly more (requires a wrapper node function). | Minimal (no wrapper node needed). |
| **Best Use Case** | Reusable, decoupled agents with private internal scratchpads/states. | Tightly coupled sub-workflows operating on the same global state. |

---

## 💾 Persistence & Observability in Subgraphs

* **Automatic Checkpointing:** You only need to pass a `checkpointer` (e.g., `InMemorySaver()` or `SqliteSaver`) when compiling the **parent graph**. LangGraph automatically propagates persistence down to child subgraphs, enabling checkpoint inspection and Human-in-the-Loop (`interrupt`) inside subgraphs.
* **Subgraph Streaming:** Setting `subgraphs=True` in `.stream(..., subgraphs=True)` yields step-by-step updates from nodes executing inside nested subgraphs as well as the parent graph.
* **LangSmith Tracing:** Nested subgraph executions appear hierarchically inside LangSmith traces, making it easy to measure latency and token usage per sub-agent.

---

## 🎯 Interview Questions & Answers

### 1. What is a subgraph in LangGraph, and why is it essential for multi-agent systems?
**Answer:** A subgraph is a compiled `StateGraph` embedded and executed as a component inside another parent `StateGraph`. In multi-agent architectures, each specialized agent (e.g., planner, coder, tester, reviewer) has its own tools, retry logic, guardrails, and memory. Encapsulating each agent as a subgraph provides **modularity**, **reusability**, **state separation**, **failure isolation**, and **granular LangSmith observability**, preventing a single giant graph from becoming unmaintainable.

### 2. What are the two ways to implement subgraphs in LangGraph, and how do they differ?
**Answer:**
1. **Invoking a subgraph inside a node (Isolated State):** The parent graph and subgraph define separate state schemas. A parent node explicitly maps parent state fields into the subgraph's input schema, calls `subgraph.invoke()`, and writes the relevant output keys back to the parent state.
2. **Adding a subgraph directly as a node (Shared State):** The compiled subgraph is passed directly to `parent_graph.add_node("node_name", compiled_subgraph)`. Both graphs share overlapping state keys, so LangGraph automatically passes state in and merges updates out without requiring a wrapper function.

### 3. When should you choose Isolated State over Shared State when designing subgraphs?
**Answer:** Choose **Isolated State** when building general-purpose, reusable sub-agents (like a standalone translation, research, or SQL agent) whose internal variables (e.g., intermediate retries, raw tool outputs, scratchpad notes) should not pollute or collide with the parent graph's global state. Choose **Shared State** when the subgraph is a direct modular extension of the parent workflow that naturally reads and updates the exact same state keys.

### 4. How does persistence (checkpointing) work when a parent graph contains subgraphs?
**Answer:** You only attach the checkpointer when compiling the top-level **parent graph** (`parent_builder.compile(checkpointer=checkpointer)`). LangGraph automatically cascades checkpointing down to all child subgraphs, tracking their state snapshots and supporting pause/resume (`interrupt`) workflows seamlessly across nested graphs.

### 5. How can you inspect or stream intermediate steps happening inside a subgraph?
**Answer:** When calling `.stream()` or `.astream()` on the parent graph, pass the flag `subgraphs=True` (e.g., `parent_graph.stream(input_data, subgraphs=True)`). This emits events tagged with the namespace path of the active subgraph so you can monitor internal node transitions in real time.
