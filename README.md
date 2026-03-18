# MCP Hands-on Learning Project

This repository serves as a hands-on learning project for the Model Context Protocol (MCP), demonstrating how to build a multi-agent system using Python, `uv` for dependency management, and various MCP-enabled components. The project includes a chatbot that interacts with custom and reference MCP servers to perform tasks such as searching academic papers and managing resources.

## Introduction to Model Context Protocol (MCP)

The Model Context Protocol (MCP) is an open and interoperable standard that enables Large Language Models (LLMs) to interact with the real world through structured tools, resources, and prompts. It defines a universal interface for applications to expose context to LLMs, allowing them to access external information and perform actions securely and effectively. MCP facilitates the creation of powerful, context-aware AI systems by providing a clear mechanism for communication between AI agents and diverse services or data sources.

## Project Overview

The core of this project revolves around the Model Context Protocol (MCP), an open standard for applications to provide context to Large Language Models (LLMs). This repository showcases:

-   **MCP Chatbot (`mcp_project/mcp_chatbot.py`):** An interactive chatbot that acts as an MCP client, connecting to multiple MCP servers. It uses the Anthropic API (e.g., Claude) to process user queries and leverage tools and resources exposed by connected servers.
-   **MCP Research Server (`mcp_project/research_server.py`):** A custom MCP server designed to manage academic paper information. It exposes the following capabilities:
    -   **Tools:** `search_papers` (searches arXiv for papers on a given topic and saves their metadata) and `extract_info` (retrieves detailed information for a specific paper).
    -   **Resources:** `papers://folders` (lists available research topics) and `papers://{topic}` (provides papers related to a specific topic).
    -   **Prompts:** `generate_search_prompt` (generates a structured prompt for the LLM to search and summarize papers).
-   **Reference MCP Servers:** The chatbot is configured to potentially connect to additional reference MCP servers (e.g., `filesystem`, `fetch`) as defined in `mcp_servers.json` (which is copied to `mcp_project/server_config.json`).
-   **Jupyter Notebooks (`.ipynb`):** A collection of notebooks that guide through the development process, explaining concepts, and demonstrating the usage of the chatbot, custom server, and MCP features (tools, resources, prompts).
-   **Paper Data Storage (`papers/`):1 A directory where metadata for academic papers retrieved from arXiv is stored in JSON files, organized by topic.

## MCP Architecture Diagram

```
================================================================
       MODEL CONTEXT PROTOCOL (MCP) - VISUAL ARCHITECTURE
================================================================

SOURCE: https://modelcontextprotocol.io/docs/concepts/architecture

----------------------------------------------------------------
                     FULL SYSTEM OVERVIEW
----------------------------------------------------------------

  +----------------------------------------------------------+
  |                   HOST APPLICATION                       |
  |          (e.g. Claude Desktop / IDE / Custom App)        |
  |                                                          |
  |   +------------------+      +------------------+        |
  |   |   MCP CLIENT 1   |      |   MCP CLIENT 2   |        |
  |   | (1:1 per server) |      | (1:1 per server) |        |
  |   +--------+---------+      +---------+--------+        |
  |            |                          |                  |
  +----------------------------------------------------------+
               |                          |
          [Transport]               [Transport]
         stdio / HTTP              stdio / HTTP
               |                          |
  +------------+----------+  +-----------+------------+
  |       MCP SERVER A    |  |      MCP SERVER B      |
  |  [Local Process]      |  |  [Remote Service]      |
  |                       |  |                        |
  |  +------------------+ |  | +------------------+  |
  |  |  TOOLS           | |  | |  TOOLS           |  |
  |  | - Executable fns | |  | | - LLM can invoke |  |
  |  | - LLM can invoke | |  | | - LLM can invoke |  |
  |  +------------------+ |  | +------------------+  |
  |  +------------------+ |  | +------------------+  |
  |  |  RESOURCES       | |  | |  RESOURCES       |  |
  |  | - Files/DB data  | |  | | - Files/DB data  |  |
  |  | - URI-addressed  | |  | | - URI-addressed  |  |
  |  +------------------+ |  | +------------------+  |
  |  +------------------+ |  | +------------------+  |
  |  |  PROMPTS         | |  | |  PROMPTS         |  |
  |  | - Templates      | |  | | - Templates      |  |
  |  | - Reusable flows | |  | | - Reusable flows |  |
  |  +------------------+ |  | +------------------+  |
  +-----------+-----------+  +-----------+------------+
              |                          |
       [Local Database]           [Remote API / Cloud]


================================================================
                     PROTOCOL LAYER
================================================================

  ALL MESSAGES USE: JSON-RPC 2.0

  +-----------------------------------------------------------+
  |  MESSAGE TYPES                                            |
  |                                                           |
  |  CLIENT ------[Request]------> SERVER                     |
  |          <----[Result]-------- SERVER  (success)          |
  |          <----[Error]--------- SERVER  (failure)          |
  |  CLIENT <--->[Notification]<-> SERVER  (one-way events)   |
  +-----------------------------------------------------------+


================================================================
                     TRANSPORT LAYER
================================================================

  +-------------------------+  +-----------------------------+
  |   stdio (Local)         |  |   HTTP + SSE (Remote)       |
  |                         |  |                             |
  |  Client spawns Server   |  |  Client sends HTTP POST     |
  |  as a subprocess        |  |  Server pushes via SSE      |
  |                         |  |                             |
  |  Best for:              |  |  Best for:                  |
  |  - Local tools          |  |  - Cloud-hosted servers     |
  |  - CLI integrations     |  |  - Web integrations         |
  +-------------------------+  +-----------------------------+


================================================================
                   CONNECTION LIFECYCLE
================================================================

  CLIENT                                         SERVER
    |                                               |
    |----[1. initialize (version + caps)]---------->|
    |<---[2. capabilities response]-----------------|
    |----[3. initialized notification]------------->|
    |                                               |
    |  === OPERATION PHASE ===                      |
    |                                               |
    |----[Request: list_tools]--------------------->|
    |<---[Result: tools list]------------------------|
    |----[Request: call_tool]---------------------->|
    |<---[Result: tool output]----------------------|
    |----[Request: read_resource]------------------>|
    |<---[Result: resource data]-------------------|
    |                                               |
    |  === SHUTDOWN ===                             |
    |                                               |
    |----[Close / Terminate]----------------------->|
    |                                               |


================================================================
                   SECURITY MODEL
================================================================

  +-----------------------------------------------------------+
  |                  HOST ENFORCES                            |
  |                                                           |
  |   [User Consent] --> [Access Control] --> [Sandboxing]    |
  |                                                           |
  |   * Servers are ISOLATED from each other                  |
  |   * Servers cannot access each other's data               |
  |   * Tools require explicit user approval                  |
  |   * Each server only sees what it is given                |
  +-----------------------------------------------------------+


================================================================
                   CAPABILITY PRIMITIVES
================================================================

  +------------------+------------------------------------------+
  | PRIMITIVE        | PURPOSE                                  |
  +------------------+------------------------------------------+
  | TOOLS            | Functions the LLM can CALL/EXECUTE       |
  |                  | e.g. query DB, call API, run code        |
  +------------------+------------------------------------------+
  | RESOURCES        | Data the LLM can READ as context         |
  |                  | e.g. files, records, live system data    |
  +------------------+------------------------------------------+
  | PROMPTS          | Pre-built templates and workflows        |
  |                  | e.g. standard tasks, argument prompts    |
  +------------------+------------------------------------------+


================================================================
                   DESIGN PRINCIPLES
================================================================

  [1] SIMPLICITY      - Easy to build servers, minimal boilerplate
  [2] COMPOSABILITY   - Stack multiple servers for richer AI
  [3] SECURITY-FIRST  - Explicit permissions, isolated by default
  [4] INTEROPERABILITY- Works with any LLM, client, or host
  [5] EXTENSIBILITY   - Protocol evolves with new capability types


================================================================
  MCP = Standardized context delivery for LLMs
  One protocol. Many servers. Infinite capabilities.
================================================================
```

## Directory Structure

```
.
├── .env.example              # Example environment variables
├── .gitignore                # Git ignore rules
├── .python-version           # Specifies Python version (e.g., 3.13)
├── Chatbot.ipynb             # Jupyter notebook demonstrating the MCP chatbot
├── main.py                   # A placeholder Python script at the root
├── mcp_servers.json          # Configuration for MCP servers
├── Mcp-client.ipynb          # Jupyter notebook for MCP client interactions
├── MCP-reference-server.ipynb # Jupyter notebook on setting up a reference MCP server
├── MCP-Server.ipynb          # Jupyter notebook demonstrating the custom research server
├── pyproject.toml            # Project dependencies and configuration (root)
├── README.md                 # This file
├── Resources&Prompts.ipynb   # Jupyter notebook focusing on MCP resources and prompts
├── uv.lock                   # uv dependency lock file
├── .venv/                    # Python virtual environment
└── mcp_project/              # Contains core MCP components for the project
    ├── main.py               # A placeholder Python script
    ├── mcp_architecture_diagram.txt # ASCII diagram of MCP architecture
    ├── mcp_chatbot.py        # The main MCP chatbot application
    ├── mcp_summary.md        # Summary of the MCP architecture
    ├── pyproject.toml        # Project dependencies for mcp_project
    ├── research_server.py    # The custom MCP server for research papers
    └── server_config.json    # Configuration for MCP servers (used by mcp_chatbot.py)
```

## Setup Instructions

Follow these steps to set up and run the project locally.

### Prerequisites

-   **Python 3.13 or newer:** Ensure you have a compatible Python version installed. You can check with `python3 --version`.
-   **`uv`:** A fast Python package installer and resolver. If you don't have it, install it:
    ```bash
    pip install uv
    ```

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/mcp-handson.git
cd mcp-handson
```

### 2. Install Dependencies

This project uses `uv` for efficient dependency management. Run the following command from the root directory to create a virtual environment and install all necessary packages for both the root project and the `mcp_project` sub-project:

```bash
uv sync
```

Activate the virtual environment:

```bash
source .venv/bin/activate
```

### 3. Configure Environment Variables

Create a `.env` file in the root directory of the project by copying the example file:

```bash
cp .env.example .env
```

Open the newly created `.env` file and replace `YOUR_ANTHROPIC_API_KEY` with your actual Anthropic API key. This key is required for the chatbot to interact with the Claude LLM.

```dotenv
DLAI_LOCAL_URL=http://localhost:{port}/
ANTHROPIC_API_KEY=sk-ant-YOUR_ANTHROPIC_API_KEY
```

## Running Applications and Scripts

After setting up the project, you can run the various components. Ensure your virtual environment is activated (`source .venv/bin/activate`).

### 1. Running the MCP Research Server

The `research_server.py` is a custom MCP server that provides tools and resources for paper search and extraction.

To start the research server:

```bash
uv run mcp_project/research_server.py
```

This server will run in your terminal. You will need to keep this terminal window open for the chatbot to connect to it.

### 2. Running the MCP Chatbot

The `mcp_chatbot.py` connects to configured MCP servers (including the research server) and provides an interactive chat interface powered by Anthropic's Claude.

To start the chatbot:

```bash
uv run mcp_project/mcp_chatbot.py
```

Once started, the chatbot will display a prompt:
```
MCP Chatbot Started!
Type your queries or 'quit' to exit.
Use @folders to see available topics
Use @<topic> to search papers in that topic
Use /prompts to list available prompts
Use /prompt <name> <arg1=value1> to execute a prompt

Query:
```

You can now interact with the chatbot, for example:
-   `Query: search for papers on quantum computing`
-   `Query: @folders`
-   `Query: @quantum`
-   `Query: /prompts`
-   `Query: /prompt generate_search_prompt topic=generative_ai num_papers=3`

### 3. Using Jupyter Notebooks

The `.ipynb` files provide interactive explanations and demonstrations.

To open and run the notebooks:

1.  Make sure you have Jupyter installed in your virtual environment:
    ```bash
    uv add jupyter
    ```
2.  Start the Jupyter server from the root of the repository:
    ```bash
    jupyter lab
    ```
3.  Your web browser will open to the Jupyter Lab interface, where you can navigate to and open any of the `.ipynb` files (e.g., `Chatbot.ipynb`, `MCP-Server.ipynb`).