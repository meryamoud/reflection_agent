# Reflection Agent

A small AI engineering project built as part of my learning journey with **LangChain** and **LangGraph**.

This project implements a reflection-based writing agent that generates a Twitter/X post, evaluates its quality, and uses the feedback to produce an improved version.

## Project Overview

The agent follows an iterative **Generate → Reflect** workflow:

1. **Generate:** An LLM generates an initial Twitter/X post based on a user prompt.
2. **Reflect:** A second chain evaluates the generated post and provides critique and recommendations.
3. **Improve:** The critique is added to the conversation as feedback, allowing the generation chain to produce a revised version.
4. **Repeat:** The graph continues this process until its stopping condition is reached.

This project explores how LangChain chains can be combined with LangGraph to create workflows involving multiple steps and conditional transitions.

## Architecture

The workflow is implemented using LangGraph's `MessageGraph`.

```mermaid
flowchart TD
    A([Start]) --> B[Generate Node]
    B --> C{Continue?}
    C -->|Yes| D[Reflect Node]
    D --> B
    C -->|No| E([End])
```

### Main Components

| File | Responsibility |
|---|---|
| `main.py` | Defines the graph, nodes, transitions, stopping condition, and execution. |
| `chains.py` | Defines the generation and reflection prompts, initializes the LLM, and creates the LangChain chains. |

## Technologies

- **Python 3.12**
- **LangChain** – Prompt templates and LLM chains.
- **LangGraph** – Workflow orchestration and graph-based execution.
- **Google Gemini** – Language model used for generation and reflection.
- **uv** – Python project and dependency management.
- **python-dotenv** – Environment variable management.

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/meryamoud/reflection_agent.git
cd reflection_agent
```

### 2. Install dependencies

This project uses `uv`:

```bash
uv sync
```

### 3. Configure environment variables

Create a `.env` file in the project root:

```env
GOOGLE_API_KEY=your_google_api_key
```

Make sure `.env` is included in `.gitignore` so that API keys are never committed.

### 4. Run the project

```bash
uv run main.py
```

The application compiles the graph, displays its structure, executes the reflection workflow, and prints the final generated post.

## Learning Objectives

This project is part of my journey into AI Engineering. It helped me explore:

- Creating prompt templates with `ChatPromptTemplate`.
- Using `MessagesPlaceholder` to manage conversation history.
- Building LangChain chains by combining prompts and LLMs.
- Understanding how LangGraph nodes and edges work.
- Passing messages between nodes using graph state.
- Implementing conditional edges and stopping conditions.
- Building iterative LLM workflows through reflection.

## Notes

This is a learning project, not a production-ready application. Its purpose is to explore the fundamentals of LangChain and LangGraph through a practical example.
