# Model Context Protocol (MCP) — Architecture Summary
> Source: https://modelcontextprotocol.io/docs/concepts/architecture

---

## 1. Overview

The **Model Context Protocol (MCP)** is an open protocol that standardizes how applications
provide context to Large Language Models (LLMs). It follows a **client-server architecture**
where a **host application** can connect to multiple **MCP servers** to extend the capabilities
of an AI model.

MCP enables:
- Clean separation between AI model logic and external integrations
- Secure, structured access to tools, data, and prompts
- Interoperability across different AI clients and servers

---

## 2. Core Architecture Components

### 🖥️ Host
- The application that **runs and manages** MCP clients (e.g., Claude Desktop, an IDE, a custom AI app)
- Responsible for creating and lifecycle-managing client instances
- Enforces **security policies** and user consent
- Aggregates context from multiple servers for the LLM

### 🔌 Client
- Lives **inside the host application**
- Maintains a **1:1 connection** with a single MCP server
- Handles the **protocol negotiation** and message routing
- Acts as the bridge between the host/LLM and the server

### 🗄️ Server
- A lightweight program that **exposes capabilities** to clients
- Can be a local process or a remote service
- Provides three core primitives:
  | Primitive  | Description                                         |
  |------------|-----------------------------------------------------|
  | **Tools**    | Executable functions the LLM can invoke           |
  | **Resources**| File-like data the LLM can read                   |
  | **Prompts**  | Reusable prompt templates and workflows           |

---

## 3. Protocol Layer

MCP uses a structured **protocol layer** built on:

- **JSON-RPC 2.0** — All messages are JSON-RPC formatted
- **Stateful sessions** — Connections maintain state across interactions
- **Capability negotiation** — Client and server exchange supported features during handshake

### Message Types
| Type          | Direction         | Purpose                              |
|---------------|-------------------|--------------------------------------|
| **Requests**  | Client ↔ Server   | Expect a response (e.g., call tool)  |
| **Results**   | Server → Client   | Successful response to a request     |
| **Errors**    | Server → Client   | Failure response to a request        |
| **Notifications** | Client ↔ Server | One-way events (no response needed)|

---

## 4. Transport Layer

MCP supports multiple **transport mechanisms**:

### 📡 stdio (Standard Input/Output)
- Used for **local servers** running as subprocesses
- Client spawns the server process and communicates via stdin/stdout
- Best for: local tools, CLI integrations

### 🌐 HTTP + SSE (Server-Sent Events)
- Used for **remote servers** over a network
- Client sends HTTP POST requests; server pushes events via SSE
- Best for: cloud-hosted servers, web integrations

---

## 5. Connection Lifecycle

```
1. INITIALIZATION
   └─ Client sends `initialize` request with protocol version & capabilities
   └─ Server responds with its capabilities
   └─ Client sends `initialized` notification

2. OPERATION
   └─ Normal request/response and notification exchange
   └─ LLM can invoke tools, read resources, use prompts

3. SHUTDOWN
   └─ Either side can terminate
   └─ Clean session teardown
```

---

## 6. Security Model

- **Servers are isolated** — each server only accesses what it's explicitly given
- **User consent** is required before tools are invoked
- **Host enforces** all access control and security boundaries
- Servers **cannot access** each other's context or data
- Supports **sandboxing** of tool execution

---

## 7. Design Principles

| Principle              | Description                                                  |
|------------------------|--------------------------------------------------------------|
| **Simplicity**         | Easy to implement servers with minimal boilerplate           |
| **Composability**      | Combine multiple servers for richer AI capabilities          |
| **Security-first**     | Explicit permissions and isolation by default                |
| **Interoperability**   | Works across different LLMs, clients, and host environments  |
| **Extensibility**      | Protocol is designed to evolve with new capability types     |

---

## 8. Capability Primitives Summary

### 🔧 Tools
- Functions the LLM can **call** to take actions
- Examples: run a query, call an API, execute code
- Require **user approval** before execution

### 📂 Resources
- Data the LLM can **read** as context
- Examples: files, database records, live system data
- URI-addressed and can be static or dynamic

### 💬 Prompts
- **Pre-written prompt templates** exposed by the server
- Can accept arguments and embed resources
- Help standardize common workflows

---

## 9. Architecture at a Glance

```
┌─────────────────────────────────┐
│          HOST APPLICATION       │
│  (Claude Desktop / IDE / App)   │
│                                 │
│  ┌──────────┐  ┌──────────┐     │
│  │ MCP      │  │ MCP      │     │
│  │ Client 1 │  │ Client 2 │     │
│  └────┬─────┘  └────┬─────┘     │
└───────┼─────────────┼───────────┘
        │             │
   (stdio/HTTP)  (stdio/HTTP)
        │             │
  ┌─────▼──────┐ ┌────▼───────┐
  │ MCP Server │ │ MCP Server │
  │     A      │ │     B      │
  │ - Tools    │ │ - Tools    │
  │ - Resources│ │ - Resources│
  │ - Prompts  │ │ - Prompts  │
  └─────┬──────┘ └────┬───────┘
        │             │
   [Local DB]    [Remote API]
```

---

*Summary generated from MCP official documentation.*
