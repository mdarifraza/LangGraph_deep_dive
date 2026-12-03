# simple chatbot using building chatbot  with ui in Langgraph
# LangGraph & Streamlit Chatbot with UI

A full-stack conversational AI chatbot built using **LangGraph** for the agentic backend workflow and **Streamlit** for an interactive web user interface. The chatbot includes short-term conversation memory across turns.

📺 **Video Tutorial:** [Building a Chatbot with UI in LangGraph & Streamlit | CampusX](https://youtu.be/voZAgDmO-rk)  
💻 **Reference Repository:** [campusx-official/chatbot-in-langgraph](https://github.com/campusx-official/chatbot-in-langgraph)

---

## ✨ Features

- **Clean Web Interface:** Built with Streamlit (`st.chat_message` and `st.chat_input`) for a familiar, scrollable chat experience with distinct user and assistant icons.
- **Persistent UI Chat History:** Uses `st.session_state['message_history']` so previous messages stay visible on screen across Streamlit script reruns.
- **Short-Term Memory (Backend):** Uses LangGraph's `InMemorySaver` checkpointer with a `thread_id` configuration so the LLM remembers context from earlier in the conversation.
- **Modular Architecture:** Separates backend graph logic from frontend UI rendering.

---

## 🗂️ Project Structure

```text
.
├── langgraph_backend.py      # LangGraph state graph, chat node, LLM setup, and InMemorySaver checkpointer
├── streamlit_frontend.py     # Streamlit UI, session state history, and LangGraph chatbot invocation
├── .env                      # Environment variables (OPENAI_API_KEY)
└── README.md                 # Project documentation
```

---

## 🛠️ Prerequisites & Installation

1. **Clone the repository (or create your project folder):**
   ```bash
   git clone https://github.com/campusx-official/chatbot-in-langgraph.git
   cd chatbot-in-langgraph
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

3. **Install required dependencies:**
   ```bash
   pip install streamlit langgraph langchain langchain-openai langchain-core python-dotenv
   ```

4. **Set up environment variables:**
   Create a `.env` file in the root directory and add your OpenAI API key:
   ```env
   OPENAI_API_KEY=your_openai_api_key_here
   ```

---

## 🚀 How to Run

Start the Streamlit frontend application from your terminal:

```bash
streamlit run streamlit_frontend.py
```

Once running, open the local URL shown in your terminal (typically `http://localhost:8501`) in your browser and start chatting.

---

## 🧠 How It Works

1. **Backend (`langgraph_backend.py`):**
   - Defines the conversation `State` containing a list of messages.
   - Connects `START` -> `chat_node` -> `END` in a LangGraph `StateGraph`.
   - Compiles the graph with an `InMemorySaver()` checkpointer to persist conversation state in memory.

2. **Frontend (`streamlit_frontend.py`):**
   - Initializes `st.session_state['message_history']` to store and render past messages on every rerun.
   - Captures user prompts via `st.chat_input()`.
   - Wraps user input in a `HumanMessage` and calls `chatbot.invoke({"messages": [HumanMessage(content=user_input)]}, config=CONFIG)` using a `thread_id` (e.g., `"thread-1"`).
   - Extracts the latest AI response (`response['messages'][-1].content`), appends it to session state, and displays it inside `st.chat_message("assistant")`.
