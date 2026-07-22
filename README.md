# 🤖 Agentic AI Revision & Learning Roadmap

Welcome to the **Agentic AI Revision** repository! This project serves as a structured archive of my learning journey, conceptual revisions, and hands-on implementations in Agentic AI. It is designed to track progress, experiment with modern AI architectures, and keep pace with the latest updates in the **LangChain** and **LangGraph** ecosystems (specifically modern LangChain v0.3+ patterns).

---

## 🚀 Key Concepts & Modules covered so far

### 📁 [Langchain/](file:///c:/Users/lenovo/Desktop/AgenticAI/Langchain)

1. **[Basic Agent](file:///c:/Users/lenovo/Desktop/AgenticAI/Langchain/1.ipynb)**
   - Initializing simple agentic loops using LangGraph's compiling logic and agents.
   - Managing conversational message lists and basic tool execution flows.

2. **[Model Integration & Standardization](file:///c:/Users/lenovo/Desktop/AgenticAI/Langchain/2_Model_Integration.ipynb)**
   - Transitioning from legacy, provider-specific classes (e.g., `ChatGroq`, `ChatOpenAI`, `ChatGoogleGenerativeAI`) to the unified **`init_chat_model()`** constructor.
   - Standardizing model initialization across Groq, OpenAI, and Gemini with zero-code refactors.

3. **[Batch & Streaming](file:///c:/Users/lenovo/Desktop/AgenticAI/Langchain/3_Batch_&_Stream.ipynb)**
   - Leveraging the `stream()` generator method on ChatModels to stream tokens chunk-by-chunk in real-time.
   - Understanding synchronous batch processing and the benefits of generators for real-time user experiences.

4. **[Custom Tools & Tool Binding](file:///c:/Users/lenovo/Desktop/AgenticAI/Langchain/4_tools.ipynb)**
   - Defining custom tools via the `@tool` decorator with precise docstrings that act as schemas for LLM routing.
   - Binding tools directly to LLMs using the native `.bind_tools()` interface.
   - Understanding model-driven tool calling outputs (`tool_calls`) and how parameters are structured.

5. **[Messages & Conversation in LangChain](file:///c:/Users/lenovo/Desktop/AgenticAI/Langchain/5_messages.ipynb)**
   - Understanding System, Human, AI, and Tool messages.
   - Learning why messages exist, how they standardise multi-turn conversation representation, and how lists of messages translate to raw model prompts.

6. **[Structured Output & Parsing](file:///c:/Users/lenovo/Desktop/AgenticAI/Langchain/6_structured_output.ipynb)** (See also: **[Detailed Structured Output Guide](file:///c:/Users/lenovo/Desktop/AgenticAI/Langchain/6_Structured-Output-in-LangChain.ipynb)**)
   - Extracting structured, machine-readable data using Pydantic models.
   - Specifying `response_format` natively in `create_agent` to enforce schemas.
   - Accessing structured payloads (`structured_response`), handling nested structures, and extracting raw messages alongside parsed outputs.

7. **[Middleware in LangChain](file:///c:/Users/lenovo/Desktop/AgenticAI/Langchain/7_Middleware-Overview.md)**
   - Understanding LangChain middlewares as checkpoints sitting between applications and LLMs.
   - Implementing **Summarization Middleware** to compress conversation history.
   - Implementing **Human-in-the-loop Middleware** to enforce approval/moderation steps before critical tool execution.

### 📁 [Langgraph/](file:///c:/Users/lenovo/Desktop/AgenticAI/Langgraph)

1. **[LangGraph Agent Workflows](file:///c:/Users/lenovo/Desktop/AgenticAI/Langgraph/1.ipynb)**
   - Beginning revision of State Graphs and advanced workflows using LangGraph.

---

## 🛠️ Tech Stack & Environment

- **Python**: `>=3.12`
- **Dependencies Management**: Managed using `pyproject.toml` and lockfiles.
- **Key Libraries**:
  - `langchain` (v0.3+)
  - `langchain-community`
  - `langchain-google-genai`
  - `langchain-groq`
  - `langchain-openai`
  - `langgraph` (v1.2+)
  - `langsmith`
  - `python-dotenv`

---

## ⚙️ Getting Started

### 1. Clone & Set Up Environment
```bash
git clone https://github.com/Er-AdityaShirole/Agentic-AI-Revision.git
cd Agentic-AI-Revision
```

### 2. Install Dependencies
This project uses virtual environments to manage isolation:
```bash
python -m venv .venv
# On Windows (PowerShell)
.venv\Scripts\Activate.ps1
# On Linux/macOS
source .venv/bin/activate

pip install -r requirements.txt
```

### 3. Environment Variables
Create a local `.env` file in the root directory (this file is excluded from git tracking via `.gitignore`):
```ini
GROQ_API_KEY=your-groq-api-key
OPENAI_API_KEY=your-openai-api-key
GOOGLE_API_KEY=your-google-api-key
```

---

## 📅 Roadmap & Next Steps
- [x] Complete revision of core LangChain updates (Unified initialization, streaming, custom tools, Pydantic parsing, and middleware).
- [/] Implement multi-agent workflows using LangGraph state graphs.
- [ ] Explore persistent agent state and memory checkpoints.
- [ ] Integrate advanced RAG (Retrieval-Augmented Generation) patterns within agent loops.
- [ ] Add unit testing for tool definitions and agent routes.

---

*Keep learning, keep building!* 🚀
