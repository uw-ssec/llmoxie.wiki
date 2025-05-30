# 🧰 LLMaven Agent System Design

The Agent System in LLMaven is the backbone of its multi-agent architecture. It is designed to support flexible, intelligent orchestration of tasks across documentation, code, data, pipelines, and human-in-the-loop workflows. This page outlines the principles, structure, and logic behind the design of LLMaven's agents.

## 🔄 Design Goals

The Agent System is designed to:

1. **Decentralize functionality** via task-specialized agents.
2. **Enable non-deterministic reasoning** through agent collaboration.
3. **Support structured, typed interactions** using the A2A Protocol.
4. **Allow injection of new capabilities** via tools, memory, and plugins.
5. **Maintain modularity and fault isolation** through containerized deployment.

## 🛀 Core Agent Roles

Each agent is a containerized microservice deployed via Helm + Kubernetes. All agents speak a shared language through the **Agent-to-Agent Protocol (A2A)** and communicate via JSON-based message passing with schema validation.

### ✏️ Supervisor Agent

* **Purpose:** Planning and orchestration.
* **Function:** Interprets user input, queries tool availability, and sequences sub-agents to complete tasks.
* **Notes:** Central to coordinating multi-agent workflows.

### 📖 Docs Agent

* **Purpose:** Extract, structure, and reason over documentation and long-term memory.
* **Function:** Interfaces with Neo4j using:

  * Graffiti MCP (temporal knowledge graph)
  * Cypher MCP (query execution)
  * Neo4j MCP (node/edge editing)
* **Notes:** Maintains and updates a knowledge graph.

### 💻 Coding Agent

* **Purpose:** Interact with GitHub repositories.
* **Function:** Uses GitHub MCP to:

  * Open/create issues
  * Evaluate pull requests
  * Modify code with context
* **Notes:** Uses GitHub auth tokens passed from OpenWebUI.

### 📊 Data Agent

* **Purpose:** Manage internal and external data.
* **Function:** Interacts with MinIO, Azure Blob, or other sources via:

  * Azure MCP
  * LocalStorage MCP
  * (Future) AWS S3 MCP, GCP MCP
* **Notes:** Provides data to other agents during analysis or synthesis.

### ⚙️ Pipeline Agent

* **Purpose:** Execute analysis pipelines and invoke user-defined logic.
* **Function:** Connects to MCP Gateway, which dispatches calls to custom MCPs.
* **Notes:** Enables users to write their own tools, maintaining extensibility.

## 🧬 General Agent Node Types

The internal design of each agent conforms to a common logic model built from 7 node types:

### 1. LLM Node

* **Purpose:** Central reasoning and generation.
* **Examples:** Summarization, planning, natural language responses.
* **Why It Matters:** Provides nondeterministic flexibility.

### 2. Tool Node

* **Purpose:** External actions and data retrieval.
* **Examples:** API calls, database queries, code execution.
* **Why It Matters:** Grounds the agent in executable logic.

### 3. Control Node

* **Purpose:** Rules, branching, and conditions.
* **Examples:** Deterministic decision trees, filters, error routing.
* **Why It Matters:** Ensures predictable, governed flows.

### 4. Memory Node

* **Purpose:** Short- and long-term memory.
* **Examples:** Vector stores (short), Neo4j (long).
* **Why It Matters:** Enables continuity and personalized results.

### 5. Guardrail Node

* **Purpose:** Safety and validation.
* **Examples:** Format checkers, output filters.
* **Why It Matters:** Provides safety guarantees.

### 6. Fallback Node

* **Purpose:** Failover handling.
* **Examples:** Retry logic, escalation paths.
* **Why It Matters:** Improves robustness under uncertainty.

### 7. Human-in-the-Loop Node

* **Purpose:** Incorporate user judgment.
* **Examples:** Clarification requests, user approvals.
* **Why It Matters:** Prevents over-automation in sensitive tasks.

## 🚀 Multi-Agent System Flow

1. **Input Prompt** is received via OpenWebUI.
2. **Supervisor Agent** plans required steps and delegates them to sub-agents.
3. Each sub-agent:

   * Validates inputs.
   * Retrieves memory if needed.
   * Uses LLM to reason or generate.
   * Invokes tools or requests human input.
   * Passes results through guardrails.
4. Results are aggregated by the supervisor and returned to the user.

This allows for non-linear, adaptive processing tailored to complex research workflows.

## 📚 Future Directions

* **Authentication Agent** for internal permissioning.
* **Evaluation Agent** for dynamic metric analysis.
* **Fine-Tuned RSE Model** as a standalone agent and guardrail.
* **Dynamic Agent Spawning** using task-based requirements.

LLMaven’s agent system is designed not just to execute tasks, but to think, reason, and evolve alongside research needs.

> “We’re building agents that reason like researchers. Because science deserves more than static scripts.”
