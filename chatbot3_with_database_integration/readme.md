# LangGraph + SQLite Persistence — Interview Notes

**Reference Video:** [LangGraph + SQLite | Chatbot with Database Integration | CampusX](https://youtu.be)

---

## 1. Core Problem Solved
* **Limitation of `InMemorySaver`:** Stores all conversation state and thread histories in volatile RAM. Refreshing the Streamlit app or restarting the Python server wipes every conversation.
* **Solution (`SqliteSaver`):** Replaces the in-memory checkpointer with a persistent disk-backed SQLite database (`chatbot.db`), allowing users to resume past conversations across page reloads, browser closes, and server restarts.

---

## 2. LangGraph Checkpointer Options (Interview Comparison)

| Checkpointer | Package / Import | Storage Medium | Best Use Case |
| :--- | :--- | :--- | :--- |
| **`InMemorySaver`** | `langgraph.checkpoint.memory` | RAM (Volatile) | Quick demos, unit tests, single-session prototypes. |
| **`SqliteSaver`** | `langgraph.checkpoint.sqlite` (`langgraph-checkpoint-sqlite`) | Local Disk (`.db` file) | Local apps, MVPs, single-instance prototypes with persistence. |
| **`PostgresSaver`** | `langgraph.checkpoint.postgres` | PostgreSQL Database | Production multi-user apps requiring high concurrency and scalability. |

---

## 3. Backend Implementation (`langgraph_database_backend.py`)

### A. Installation
```bash
pip install langgraph-checkpoint-sqlite
```

### B. SQLite Connection & `check_same_thread=False`
```python
import sqlite3
from langgraph.checkpoint.sqlite import SqliteSaver

conn = sqlite3.connect(database="chatbot.db", check_same_thread=False)
checkpointer = SqliteSaver(conn=conn)
```
* **Why `check_same_thread=False`?** By default, Python's `sqlite3` restricts a database connection to the exact OS thread that created it. Because Streamlit and LangGraph handle multiple threads/requests asynchronously across reruns, keeping the default (`True`) raises a `ProgrammingError`. Setting it to `False` allows safe reuse of the connection across threads.

### C. Extracting All Unique Threads (`retrieve_all_threads`)
Because SQLite persists checkpoints across sessions, the frontend can no longer initialize `chat_threads = []` as empty on startup.
```python
def retrieve_all_threads():
    all_threads = set()
    for checkpoint in checkpointer.list(None):
        all_threads.add(checkpoint.config["configurable"]["thread_id"])
    return list(all_threads)
```
* **`checkpointer.list(None)`:** Passing `None` fetches checkpoints across **all** threads (passing a specific `config` filters by that single `thread_id`). It returns a Python generator yielding `CheckpointTuple` objects.
* **Why a `set`?** A single graph execution creates multiple checkpoints (e.g., at `START`, after the `chat_node`, and at `END`). Collecting `thread_id` into a `set` deduplicates repeated entries so each conversation appears once in the UI sidebar.

---

## 4. Frontend Hydration (`streamlit_frontend_database.py`)

Only **one** initialization step changes in the Streamlit frontend compared to the in-memory multi-thread version:

```python
from langgraph_database_backend import chatbot, retrieve_all_threads

if "chat_threads" not in st.session_state:
    st.session_state["chat_threads"] = retrieve_all_threads()
```
* **How Hydration Works:** When the app loads for the first time (or after a hard browser refresh), `st.session_state["chat_threads"]` queries SQLite via `retrieve_all_threads()`, populates the sidebar with existing `thread_id` buttons, and lets `chatbot.get_state(config)` fetch the full message history whenever a user clicks any past thread.

---

## 5. High-Yield Interview Questions & Answers

### Q1: Why do we see multiple rows/checkpoints for a single user message in `chatbot.db`?
**Answer:** LangGraph saves a state snapshot at every super-step of graph execution (e.g., `START` -> `chat_node` -> `END`). Even a single turn in a simple 1-node graph writes multiple checkpoint records sharing the same `thread_id` but unique `checkpoint_id`s. This enables time-travel debugging, replay, and fault recovery.

### Q2: How does `checkpointer.list(None)` behave in terms of memory and performance?
**Answer:** `checkpointer.list(None)` returns a lazy **Python generator** of `CheckpointTuple` objects rather than loading the entire database into memory at once. However, iterating through every checkpoint in Python to find unique `thread_id`s becomes slow as the database grows—in production, you should query distinct `thread_id`s directly via SQL (`SELECT DISTINCT thread_id FROM checkpoints`) or maintain a dedicated `threads` metadata table.

### Q3: Why is `SqliteSaver` not recommended for high-traffic production deployments?
**Answer:** SQLite is file-based and uses database-level write locking, which creates bottlenecks under concurrent writes from multiple users or horizontally scaled containers (where local disk isn't shared). In production, `PostgresSaver` (or `AsyncPostgresSaver`) is used instead.

### Q4: What happens if you pass `check_same_thread=True` (the default) in a Streamlit + LangGraph app?
**Answer:** Streamlit executes script reruns across different worker threads. Attempting to use a `sqlite3.Connection` created on one thread inside another thread triggers `sqlite3.ProgrammingError: SQLite objects created in a thread can only be used in that same thread`. Setting `check_same_thread=False` disables this check.

### Q5: How does the frontend stay decoupled from the database schema?
**Answer:** Streamlit never runs raw SQL queries. It interacts purely through LangGraph's abstractions—`chatbot.stream()` to write turns, `chatbot.get_state(config)` to load messages for a selected thread, and `retrieve_all_threads()` to list available thread IDs—meaning you can swap `SqliteSaver` for `PostgresSaver` in the backend without changing frontend code.
