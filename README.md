# My Implementation Notes

This project is based on the original [Agent-Steps](https://github.com/nilay1400/Agent-Steps) repository and was implemented as a learning exercise for my AI course.

## Environment

- OS: Windows 10
- Python: 3.12
- Package Manager: uv
- Frameworks: LangChain and LangGraph
- LLM: Qwen via Groq API

---

## Project 1. Basic AI Agent and Tool Calling

### Changes I Made

1. Set up and ran the project on Windows instead of WSL Ubuntu.
2. Modified the `.env` file path in `main.py`.
3. Changed the language model to `qwen/qwen3.8-27b`.
4. Changed the test numbers to `731137371 + 371137317`.
5. Successfully tested the agent using the `add` and `get_weather` tools.

### Result

The agent successfully called both tools and generated the final response.

This project helped me understand AI Agents, API calls, and tool calling using LangChain and LangGraph.

---

## Project 2. MCP Server and Custom Tools

This week, I extended the original project's MCP server by implementing two custom tools using **FastMCP**.

### 1. Privacy Guard

The `privacy_guard` tool uses Python regular expressions to detect and hide email addresses in text.

**Example:**

Input: `My email is student@gmail.com`

Output: `My email is [HIDDEN EMAIL]`

**Purpose:** Basic privacy protection before sharing text or logs.

### 2. Sampling Analyzer

The `sampling_analyzer` tool analyzes how temperature scaling changes a probability distribution and calculates its Shannon entropy.

Temperature scaling is defined as:

$$
q_i = \frac{p_i^{1/T}}{\sum_j p_j^{1/T}}
$$

**Example:**

Input:
- Probabilities: `[0.7, 0.2, 0.1]`
- Temperature: `2.0`

Output:
- Adjusted probabilities: `[0.5229, 0.2795, 0.1976]`
- Entropy: `1.0158`

**Purpose:** Exploring probability distributions and sampling behavior in language models.

### MCP Client Testing

I created `test_mcp.py` to connect to the MCP server through the stdio transport.

The client successfully:
- Initialized an MCP session.
- Discovered all five registered tools.
- Called `privacy_guard` and `sampling_analyzer`.
- Received the expected results from both tools.

**Run the test:**

```bash
uv run python test_mcp.py
```

The two new tools do not require Docker or an external LLM API. The existing `run_python` tool uses Docker.

---

## Project 3. Memory and Context Management

In this project, I extended the agent with memory and context management features using LangChain, LangGraph, and MCP.

### 1. Token Measurement

Added `measure.py` to observe how the conversation history grows over multiple interactions.

The goal is to understand how sending the entire conversation history repeatedly increases input token usage.

### 2. Tool Output Clipping

Added a `clip()` function to the MCP server.

This function limits large tool outputs returned to the agent and saves the complete output in a file. The agent receives a shortened result and a reference to the saved file.

**Purpose:** Reducing unnecessary context usage without losing the original output.

### 3. History Compaction

Added `compact.py` to manage long conversation histories.

The compaction process:
- Preserves the original task.
- Summarizes older messages.
- Keeps recent messages in their original form.

**Purpose:** Reducing token usage while preserving important information.

### 4. Short-Term Memory

Added `memory_chat.py` to use a LangGraph checkpointer.

The checkpointer stores conversation history using a `thread_id`, allowing the agent to continue a conversation without manually sending the entire previous history.

### 5. Long-Term Memory

Added a separate MCP memory server using `memory_server.py`.

The memory system provides tools to:
- Save important information.
- Retrieve previously stored information.
- Preserve facts across separate program executions.

The `memory_longterm.py` script connects the agent to both the basic MCP server and the memory MCP server.

### Memory Persistence Test

I tested the memory system using two separate executions.

**First execution — Saving information:**

```powershell
uv run python -m basic_agent.memory_longterm "My name is Faeze. Remember it."
```

**Second execution — Retrieving information:**

```powershell
uv run python -m basic_agent.memory_longterm "What is my name?"
```

**Result:**

```text
Your name is Faeze!
```

The agent successfully retrieved the saved information in a new execution.

### What I Learned

- The difference between short-term and long-term memory.
- Persistent information storage.
- Context window and token usage.
- Conversation history summarization.
- Memory management using LangGraph and MCP.

---

## Project 4. Planning, Checking, and Sub-agents

This project extends the AI agent with planning capabilities, task verification, research sub-agents, and explicit LangGraph workflows.

### 1. Planning Tool

Added `plan_tools.py` with a `write_todos` tool.

This tool allows the agent to create a list of tasks, track completed steps, and update its plan during execution.

**Purpose:** Helping the agent organize complex tasks into smaller steps.

### 2. Research Sub-agent

Added `research.py` to implement a separate research agent.

The researcher uses the `search_web` tool to search through local research notes and provide information based on the available sources.

**Purpose:** Delegating research tasks to a specialized agent.

### 3. Lead Agent

Added `lead_agent.py` to coordinate the main agent and delegate research tasks to the researcher.

**Purpose:** Separating task coordination from specialized research.

### 4. LangGraph Workflow

Added `graph_workflow.py` to implement an explicit workflow using LangGraph.

This approach organizes the agent's execution into connected steps and manages how tasks move between different parts of the workflow.

### 5. Cost Comparison

Added `cost_compare.py` to compare three different agent setups.

The goal is to evaluate the trade-offs between different agent architectures in terms of token consumption, execution cost, and answer quality.

### What I Learned

- Task planning and decomposition.
- Delegation between agents.
- Research sub-agents.
- Explicit workflow orchestration using LangGraph.
- Comparing agent architectures and their cost-performance trade-offs.

**Files added or updated:** `src/basic_agent/mcp_server.py`, `test_mcp.py`, `pyproject.toml`, and `uv.lock`.
