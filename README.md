# 🤖 Agentic AI & LangGraph

A hands-on implementation repository focused on building **stateful, tool-using, and retrieval-augmented AI agents** with LangGraph and the modern LangChain ecosystem.

This repository documents my journey from **LangGraph fundamentals to advanced Agentic AI workflows**, with practical implementations covering state management, routing, memory, tools, RAG, MCP, human-in-the-loop systems, and advanced retrieval patterns.

---

## 🎯 Objective

The goal of this repository is to understand and implement how modern AI agents are designed beyond simple LLM calls.

The implementations focus on:

- Stateful AI workflows
- Multi-step reasoning pipelines
- Tool-using agents
- Conditional decision making
- Persistent agent state
- Retrieval-Augmented Generation
- Agentic RAG
- Human-in-the-loop workflows
- MCP-based tool integration
- Advanced RAG architectures

---

## 🧠 Core Technologies

| Technology | Purpose |
|---|---|
| **Python** | Core development |
| **LangGraph** | Agent orchestration & stateful workflows |
| **LangChain** | LLM application framework |
| **LLMs** | Reasoning & generation |
| **LangSmith** | Tracing, debugging & observability |
| **RAG** | Knowledge retrieval |
| **MCP** | Tool and context integration |
| **Streamlit** | Application interface |
| **SQLite** | Persistence |
| **Vector Databases** | Semantic retrieval |
| **Git & GitHub** | Version control |

---

# 📚 Concepts Implemented

## LangGraph Fundamentals

- LangGraph architecture
- State
- Nodes
- Edges
- Reducers
- Graph compilation
- `START` and `END`
- State updates
- Workflow execution

### Core Workflow

```text
             ┌──────────────┐
             │    Input     │
             └──────┬───────┘
                    ↓
             ┌──────────────┐
             │    State     │
             └──────┬───────┘
                    ↓
             ┌──────────────┐
             │    Nodes     │
             └──────┬───────┘
                    ↓
             ┌──────────────┐
             │    Edges     │
             └──────┬───────┘
                    ↓
             ┌──────────────┐
             │ Final Output │
             └──────────────┘
```

---

## 🔀 Workflow Engineering

Implemented different workflow patterns to understand how agents can make controlled decisions:

- Sequential workflows
- Parallel workflows
- Conditional workflows
- Iterative workflows
- Routing
- State-based decision making
- Multi-step execution

---

## 🛠️ Tool-Using Agents

Explored how agents interact with external tools instead of relying only on LLM knowledge.

Key concepts:

- Tool calling
- Tool execution
- Tool routing
- Agent-tool interaction
- Multi-step tool workflows
- Dynamic decision making

---

## 💾 Persistence & Memory

Implemented concepts required for building stateful AI applications:

- State persistence
- Checkpointing
- Short-term memory
- Long-term memory
- Conversation history
- Persistent conversations
- Time travel

---

## 💬 Stateful AI Applications

Built and explored conversational workflows using LangGraph with concepts such as:

- Message state
- Conversation memory
- Streaming
- Persistent sessions
- Stateful chatbots
- Interactive applications

---

# 🔎 Agentic RAG

Explored how LangGraph can be used to create intelligent RAG pipelines where the system can make decisions instead of following a fixed retrieval pipeline.

```text
User Query
     ↓
   Router
     ↓
 ┌───┴────┐
 ↓        ↓
RAG     Direct
 ↓        ↓
Retrieve  LLM
 ↓
Evaluate
 ↓
Generate
```

Key concepts:

- Agentic RAG
- Retrieval workflows
- Query routing
- Retrieval evaluation
- Tool-based retrieval
- Multi-step RAG
- Corrective RAG
- Self-RAG

---

# 🔄 Corrective RAG (CRAG)

Explored a retrieval pipeline where retrieved documents are evaluated before generating the final answer.

```text
Query
  ↓
Retriever
  ↓
Retrieved Documents
  ↓
Document Evaluation
  ↓
 ┌───────────────┐
 │ Relevant?     │
 └───────┬───────┘
      Yes│No
         ↓
      Generate
         │
         └──→ Correct / Refine Retrieval
```

---

# 🧠 Self-RAG

Explored self-evaluating RAG workflows where the system evaluates retrieval quality and generated responses.

Focus areas:

- Retrieval evaluation
- Relevance checking
- Generation evaluation
- Hallucination reduction
- Adaptive retrieval

---

# 👨‍💻 Human-in-the-Loop

Implemented concepts for workflows where human approval can be introduced into an agent's execution.

Key concepts:

- Interrupts
- Human approval
- Workflow control
- Resume execution
- Human-agent collaboration

---

# 🧩 Subgraphs

Explored **subgraphs** for designing modular and reusable agent workflows.

This enables complex systems to be divided into smaller components that can be developed and maintained independently.

---

# 🔌 MCP & Agent Integration

Explored **Model Context Protocol (MCP)** and its integration with agent workflows.

Focus areas:

- MCP fundamentals
- MCP clients
- Tool discovery
- External tool integration
- Agent + MCP workflows

---

# 📊 Observability with LangSmith

Used LangSmith concepts to understand how agentic applications can be traced and debugged.

Focus areas:

- Tracing
- Execution monitoring
- Debugging
- LLM calls
- Workflow inspection
- Agent execution analysis

---

# 🚀 Practical Projects

### 1. Stateful LangGraph Chatbot

A conversational AI application demonstrating:

- LangGraph state
- Message handling
- Memory
- Persistence
- Streaming

### 2. Agentic RAG System

A retrieval-augmented workflow capable of routing queries and using retrieval as part of an agentic decision process.

### 3. MCP + LangGraph Agent

An agent workflow integrating external tools through MCP.

### 4. Corrective RAG

A RAG workflow that evaluates retrieved context and takes corrective action when retrieval quality is insufficient.

### 5. Self-RAG

A self-evaluating retrieval workflow designed to improve the reliability of generated responses.

---

# 📈 Learning Progress

### Foundations

- [x] Agentic AI Fundamentals
- [x] LangChain vs LangGraph
- [x] State
- [x] Nodes
- [x] Edges
- [x] Reducers
- [x] Graph Compilation

### Workflow Engineering

- [x] Sequential Workflows
- [x] Parallel Workflows
- [x] Conditional Workflows
- [x] Iterative Workflows
- [x] Routing

### Agent Development

- [x] Tool Calling
- [x] Agents
- [x] Persistence
- [x] Streaming
- [x] Memory
- [x] Human-in-the-Loop
- [x] Subgraphs

### Retrieval & Agentic RAG

- [x] RAG
- [x] Agentic RAG
- [x] Corrective RAG
- [x] Self-RAG
- [x] Retrieval Evaluation

### Ecosystem

- [x] LangSmith
- [x] MCP
- [x] Streamlit
- [x] SQLite

---

# 💡 Engineering Perspective

The key learning from this repository is the transition from:

```text
Simple LLM Application
        ↓
LLM + Prompt
        ↓
LLM + RAG
        ↓
LLM + Tools
        ↓
Stateful Agent
        ↓
Agentic RAG
        ↓
Multi-Step Agentic Workflow
```

The focus is on building systems where an LLM is not just generating text, but is part of a **controlled workflow capable of reasoning, retrieving information, using tools, maintaining state, and making decisions.**

---

# 🔭 Next Steps

I am continuing to expand this work toward production-oriented Agentic AI systems with:

- Advanced Agentic RAG
- Multi-Agent Systems
- FastAPI
- Docker
- Production deployment
- Agent evaluation
- Observability
- AI governance
- Scalable AI architectures

---

## 📖 Learning Resource

This repository is based on the **Agentic AI using LangGraph** learning series by CampusX.

**Playlist:**  
https://youtube.com/playlist?list=PLKnIA16_RmvYsvB8qkUQuJmJNuiCUJFPL

---

## 👨‍💻 About

**Md Arif Raza**  
AI/ML Engineer | Generative AI | Agentic AI | RAG

Focused on building practical AI systems using **Python, Machine Learning, Generative AI, RAG, LangChain, LangGraph, and modern AI engineering tools.**

---

⭐ If you find this repository useful, consider giving it a star.