# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is an AI Agents Masterclass repository accompanying a YouTube series. Numbered folders (`1-first-agent` through `10-deploy-ai-agent-langserve`) correspond to specific video lessons in order. All other folders are supplemental content that pairs with the series. Each folder is a standalone project with its own `requirements.txt` and `.env.example`.

## Running Any Python Agent

Each project follows the same setup pattern:

```bash
# One-time: create a shared virtual environment at the repo root
python -m venv ai-agents-masterclass
source ai-agents-masterclass/bin/activate   # Windows: .\ai-agents-masterclass\Scripts\activate

cd <project-folder>
pip install -r requirements.txt

# Copy and fill in environment variables
cp .env.example .env
# Edit .env with your API keys

# Run the agent (terminal-only agents)
python <script>.py

# Run a Streamlit UI agent
streamlit run <script>.py
```

## Project-Specific Startup Steps

Some projects require additional setup before running the main script:

**RAG projects with persistent Chroma DB** (`6-rag-task-agent`): Run the document loader first to build the vector store on disk:
```bash
python rag-document-loader.py   # creates ./chroma_db/
python rag-task-agent.py        # then run the agent
```

**SQL Swarm agents** (`sql-ai-agent`, `local-swarm-agent`): Load the SQLite database before running:
```bash
python load_sql_data.py   # creates rss-feed-database.db
python run.py
```

**LangServe deployment** (`10-deploy-ai-agent-langserve`): Start the FastAPI server, then in a separate terminal run the Streamlit chatbot:
```bash
python langserve-endpoints.py   # starts FastAPI on http://localhost:8000
streamlit run langserve-chatbot.py
```

**Local AI stack** (`local-ai-packaged`): Docker Compose with CPU or GPU profile:
```bash
docker compose --profile cpu up       # CPU-only (uses Ollama)
docker compose --profile gpu-nvidia up  # NVIDIA GPU
```
This spins up n8n (port 5678), Postgres (5432), Ollama (11434), Qdrant (6333), Open-WebUI (3000), and Flowise (3001).

**Next.js frontend** (`v0-agent-frontend/v0-agent-frontend`):
```bash
npm install
npm run dev    # dev server
npm run build  # production build
npm run lint   # ESLint
```

**Firebase Cloud Functions** (`gohighlevel-saas-backend/functions`):
```bash
npm install
npm run serve   # local emulator
npm run deploy  # deploy to Firebase
```

## Architecture Patterns

### Core Tool-Calling Loop

All Python agents share the same fundamental pattern: pass tools to the LLM, check if it requested tool calls, invoke those tools, append the results to the message list, and call the LLM again. Two implementations are used:

**Raw OpenAI SDK** (`1-first-agent`): Tools defined as JSON schema dicts in `get_tools()`, dispatched via `available_functions` dict. Uses `completion.choices[0].message.tool_calls`.

**LangChain streaming with recursion** (most other projects): Tools defined with `@tool` decorator, bound to the LLM with `chatbot.bind_tools(tools)`. The `prompt_ai(messages, nested_calls=0)` generator streams chunks while accumulating them, then recursively calls itself with tool results appended. Hard stop at `nested_calls > 5`.

### LangGraph State Machine (`7-langgraph-agent`, `10-deploy-ai-agent-langserve`, `llm-agent-evaluation-framework`)

The graph structure is always: `agent` node → `should_continue` conditional edge → either `END` or `tools` node → back to `agent`. State is typed as `GraphState(TypedDict)` with `messages: Annotated[list[AnyMessage], add_messages]`. Conversation memory uses `AsyncSqliteSaver.from_conn_string(":memory:")`. The runnable is factored out into `runnable.py` / `get_runnable()` so it can be imported by both the UI and the LangServe endpoint.

### LangServe Deployment (`10-deploy-ai-agent-langserve`)

`langserve-endpoints.py` wraps the LangGraph runnable as a FastAPI app using `add_routes(app, runnable)`. The Streamlit chatbot (`langserve-chatbot.py`) connects via `RemoteRunnable(agent_endpoint_url)` and uses the same `astream_events` loop as the local version.

### Multi-Agent Swarm Routing (`sql-ai-agent`, `local-swarm-agent`)

Uses OpenAI Swarm. A router agent classifies the request and transfers control via `transfer_to_*()` functions that return specialist agent objects. Specialist agents can transfer back via `transfer_back_to_router_agent()`. The local variant (`local-swarm-agent`) connects Swarm to Ollama via `OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")`.

### Cost-Saving AI Router (`cost-saving-ai-router`)

A Groq model (fast/cheap) acts as a classifier, outputting `CHEAP` or `EXPENSIVE` based on request complexity. Simple single-action requests go to Groq; multi-action requests route to OpenAI GPT-4o.

### RAG Pattern

Documents (PDFs + txt) are loaded with `DirectoryLoader`, split via `CharacterTextSplitter(chunk_size=1000, chunk_overlap=0)`, and embedded with `SentenceTransformerEmbeddings(model_name="all-MiniLM-L6-v2")` into Chroma. In-session RAG (`5-rag-agent`) builds the Chroma instance in memory at startup. Persistent RAG (`6-rag-task-agent`) writes `./chroma_db/` to disk via the loader script and reads it back.

### LLM Provider Selection

The pattern used throughout for supporting both OpenAI and Anthropic:
```python
model = os.getenv('LLM_MODEL', 'gpt-4o')
chatbot = ChatOpenAI(model=model) if "gpt" in model.lower() else ChatAnthropic(model=model)
```
For local Ollama support (Pydantic AI, local-swarm-agent), models are pointed at `http://localhost:11434/v1` with `api_key="ollama"`.

### Streamlit UI Convention

All Streamlit agents follow the same structure: initialize `st.session_state.messages` with a `SystemMessage` containing the current date, render history by iterating messages and checking `message_json["type"]` for `"human"`, `"ai"`, or `"system"`, then use `st.chat_input` + `st.write_stream` for streaming responses. The `@st.cache_resource` decorator is used on expensive initialization (LLM clients, vector DB instances).

## n8n Workflows

JSON files in the `8-n8n-asana-agent`, `9-n8n-rag-agent`, `supabase-n8n-rag-agent`, `n8n-rag-pdfs-excel`, `n8n-streamlit-agent`, and `v0-agent-frontend` folders are n8n workflow exports. Import them via the n8n UI (Settings → Import). The `local-ai-packaged` stack auto-imports workflows from `local-ai-packaged/n8n/backup/` on first startup.

## Key Environment Variables

All projects use `python-dotenv` with `.env` files. Common variables across projects:

| Variable | Used by |
|---|---|
| `OPENAI_API_KEY` | All OpenAI-based agents |
| `ANTHROPIC_API_KEY` | Agents with Anthropic support |
| `LLM_MODEL` | Selects the model; defaults vary by project |
| `ASANA_ACCESS_TOKEN` | Asana tool-using agents |
| `ASANA_PROJECT_ID` / `ASANA_WORKPLACE_ID` | Asana agents |
| `HUGGINGFACEHUB_API_TOKEN` | `5-rag-agent` (HuggingFace Endpoint) |
| `BRAVE_API_KEY` | `pydantic-ai` web search agent |
| `GROQ_API_KEY` | `cost-saving-ai-router` |
| `AGENT_ENDPOINT_URL` | `10-deploy-ai-agent-langserve` chatbot |
