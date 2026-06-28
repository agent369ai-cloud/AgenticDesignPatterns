# Agentic Design Patterns

![Agentic AI](image.png)

A hands-on collection of **Agentic AI Design Patterns** implemented with LangChain, CrewAI, and OpenAI — covering the core architectural blueprints every AI agent developer needs to know.

---

## What This Repo Is About

As Large Language Models (LLMs) move beyond simple chat, developers are building **autonomous agents** — systems that can reason, plan, use tools, reflect on their own output, and collaborate with other agents to solve complex tasks.

This repository documents and demonstrates the **six foundational design patterns** that underpin modern agentic AI systems. Each pattern is presented as a self-contained Jupyter notebook with working code you can run and adapt.

---

## Design Patterns Covered

| Pattern | Notebook | Description |
|---|---|---|
| **Reflection** | [ReflectionPattern.ipynb](ReflectionPattern.ipynb) | Agent generates output, then critiques and improves it in a feedback loop |
| **Tool Use** | [ToolUsePattern.ipynb](ToolUsePattern.ipynb) | Agent selects and calls external tools (APIs, functions, databases) to extend its capabilities |
| **ReAct** | [ReActPattern.ipynb](ReActPattern.ipynb) | Agent interleaves Reasoning and Acting steps to tackle multi-step tasks |
| **Planning** | [PlanningPattern.ipynb](PlanningPattern.ipynb) | Agent decomposes a complex goal into a sequence of sub-tasks before executing |
| **Multi-Agent** | [MultiAgentPattern.ipynb](MultiAgentPattern.ipynb) | Multiple specialized agents collaborate — researcher, writer, critic — to complete a task |
| **Agentic RAG** | [AgenticRAGPattern.ipynb](AgenticRAGPattern.ipynb) | Agent dynamically retrieves relevant context from internal documents and knowledge bases |

See [DesignPatterns.md](DesignPatterns.md) for a conceptual overview of all patterns.

---

## Tech Stack

- **[LangChain](https://www.langchain.com/)** — agent orchestration, tool binding, prompt management
- **[CrewAI](https://www.crewai.com/)** — multi-agent collaboration framework
- **[OpenAI GPT-4o](https://platform.openai.com/)** — underlying LLM powering all agents
- **Jupyter Notebooks** — interactive, runnable examples

---

## Getting Started

### Prerequisites

```bash
pip install langchain langchain-openai langchain-community crewai
```

### Set your OpenAI API key

```python
import os
os.environ["OPENAI_API_KEY"] = "your-api-key-here"
```

### Run any notebook

Open any `.ipynb` file in Jupyter or VS Code and run the cells top to bottom.

---

## Pattern Quick Reference

```
User Goal
   │
   ├─ Simple task?          → Tool Use Pattern
   ├─ Multi-step reasoning? → ReAct Pattern
   ├─ Needs a plan first?   → Planning Pattern
   ├─ Needs self-critique?  → Reflection Pattern
   ├─ Needs internal docs?  → Agentic RAG Pattern
   └─ Needs a team?         → Multi-Agent Pattern
```

---

## Who This Is For

- Developers learning to build production-grade AI agents
- Engineers evaluating LangChain and CrewAI for real projects
- Anyone wanting to understand **how** modern agentic systems are architected — not just what they do

---

## License

MIT — free to use, adapt, and share.
