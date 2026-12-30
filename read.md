1. Complete application flow
Your question → Oracle Fusion → Answer
1. React frontend

App.jsx

You type the question and click Send.

2. Frontend API service

frontend/src/services/api.js

Sends the question and conversation ID to FastAPI.

3. FastAPI backend

backend/main.py

Receives and validates the HTTP request at /ask.

4. Agent service

services/agent_service.py

Restores conversation context and invokes the LangChain agent.

5. LLM / AI Agent

Configured inside agent_service.py

Understands the question and decides whether an MCP tool is needed.

6. MCP client integration

MCPAdapter in agent_service.py

Discovers and invokes the appropriate MCP tool.

7. Oracle MCP server

mcp_servers/oracle_fusion_mcp_server.py

Receives the tool call and executes the corresponding Python function.

8. Fusion API client

services/fusion_api_client.py

Calls the Oracle Fusion REST API and obtains the data.

9. Response travels back

Oracle JSON → MCP result → LLM answer → main.py → api.js → App.jsx


2. Now let's understand each Python file's responsibility
These are the main Python files involved in your request:
Python file	Responsibility
backend/main.py	Receives the user's question through FastAPI
services/agent_service.py	Manages the AI agent, conversation and tool execution
mcp_servers/oracle_fusion_mcp_server.py	Exposes Oracle Fusion operations as MCP tools
services/fusion_api_client.py	Communicates with Oracle Fusion REST APIs
Let's follow the execution in order.
Step 1 – backend/main.py
Your question arrives at:
@app.post("/ask")
async def ask_question(request: AskRequest):


FastAPI receives something like:
{
  "question": "Check on-hand for CM18759",
  "conversation_id": "conversation-123"
}


It extracts the two values and calls:
result = await ask_agent(
    question=question,
    conversation_id=conversation_id
)


Execution now moves to agent_service.py.
Step 2 – services/agent_service.py
This is the brain of your application.

The important statement is:
result = await agent.ainvoke(
    {
        "messages": [
            {
                "role": "user",
                "content": question,
            }
        ]
    },
    config=config,
)


Here the agent receives your question.

It has access to:
- The configured LLM.
- Conversation history.
- Available MCP tools.
- System instructions defining how it should behave.
The LLM interprets the request and decides which tool, if any, is needed.

For our example, it may select the inventory on-hand tool.
Step 3 – mcp_servers/oracle_fusion_mcp_server.py
This file exposes the Oracle operations.

For example, imagine the MCP server exposes a tool named:
get_inventory_onhand


The tool receives the item number and any applicable organization filter.

It then calls the API client.

The tool name above is illustrative; we will verify the exact function and parameters in your source code.
Step 4 – services/fusion_api_client.py
This file handles the actual Oracle Fusion REST API communication.

Conceptually:
response = await client.get(
    "/inventoryOnhandBalances",
    params=params
)


The client:
1. Prepares the REST request.
2. Handles authentication.
3. Sends the GET request.
4. Receives Oracle's response.
5. Returns the data to the MCP server.
Step 5 – Result comes back to the agent
Now the response travels backwards:
Oracle Fusion REST API
        ↓
fusion_api_client.py
        ↓
oracle_fusion_mcp_server.py
        ↓
agent_service.py
        ↓
main.py
        ↓
React frontend


The agent can interpret the returned inventory information and prepare a readable answer.

FastAPI then returns the response to your React application.
3. Important: Your application has two server processes
This is something I want you to understand clearly.
Server 1 – FastAPI application
Port 8000
uvicorn backend.main:app --reload --port 8000


Loads backend/main.py, initializes the agent and serves your chat API.

Server 2 – Oracle Fusion MCP server
Port 8003
python -m mcp_servers.oracle_fusion_mcp_server


Exposes Oracle Fusion tools for the agent to call.

Frontend development server
Port 5173
npm run dev


Runs the React application.

These processes work together. Starting the FastAPI server does not automatically mean the separate MCP server process has been started; your agent service connects to the configured MCP endpoint.
4. The most important distinction
Don't confuse these four responsibilities:
Component	What it does
LLM	Understands your question and decides what to do
Agent	Coordinates the LLM, conversation and tools
MCP Server	Provides callable business operations
Fusion API Client	Actually communicates with Oracle Fusion
For example, the LLM does not directly retrieve inventory from Oracle. It selects a tool, and the Python implementation of that tool performs the business-data retrieval.
5. Our practical learning sequence
Now that you understand the complete flow, we should inspect the files in exactly this order:
1. backend/main.py – already studied.
2. services/agent_service.py – understand agent creation, ainvoke() and MCPAdapter.
3. mcp_servers/oracle_fusion_mcp_server.py – understand the actual inventory tool.
4. services/fusion_api_client.py – understand the Oracle REST request.
5. Trace the returned response back to React.
Let's start with agent_service.py next. We will follow one real question, CM18759, through the actual code, line by line. No code changes until we understand the execution.
