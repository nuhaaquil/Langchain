# LangChain Learning Journey 🚀

A hands-on repository documenting my journey of learning **LangChain** from the fundamentals to building AI applications using **LLMs, LCEL (LangChain Expression Language), Chains, Structured Outputs, and ReAct Agents**.

This repository contains well-organized Jupyter notebooks, examples, and notes that explain the core concepts of LangChain through practical implementations.

---

## 📚 Topics Covered

### 📖 Chapter 1 – LangChain Fundamentals

* Calling LLMs using LangChain
* Messages (`HumanMessage`, `SystemMessage`, `AIMessage`)
* Prompt Templates
* Structured Outputs using Pydantic
* Output Parsers

### 🔗 Chapter 2 – LangChain Expression Language (LCEL)

* Building your first chain
* Custom Runnables
* RunnableLambda
* RunnableParallel
* RunnableBranch (Conditional Chains)
* Chain Composition
* Prompt → LLM → Output Parser Pipeline
* Orchestrating multiple chains

### 🤖 Chapter 3 – AI Agents

* Introduction to ReAct Agents
* Building Database Agents
* SQL Database Integration
* Tool Calling
* Agent Reasoning and Execution

---

## 🛠️ Tech Stack

* Python
* LangChain
* OpenAI
* Pydantic
* SQLite
* Jupyter Notebook
* UV (Package Management)

---

## 📂 Repository Structure

```text
.
├── CH-1
│   ├── 1_LLM_Call.ipynb
│   ├── 2_Messages.ipynb
│   └── 3_Structured_Outputs.ipynb
│
├── CH-2
│   ├── 1_first_chain.ipynb
│   ├── 2_chain_with_customRunnable.ipynb
│   ├── 3_parallel_chains.ipynb
│   └── 4_conditional_chains.ipynb
│
├── CH-3
│   ├── 1_ReAct_Agent_Intro.ipynb
│   ├── 2_React_DB_Agent.ipynb
│   ├── SalesDB/
│   └── init_db.py
│
├── README.md
├── pyproject.toml
└── uv.lock
```

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/nuhaaquil/Langchain.git
cd Langchain
```

### 2. Install dependencies

Using UV:

```bash
uv sync
```

or

```bash
uv pip install -r requirements.txt
```

### 3. Create a `.env` file

```text
OPENAI_API_KEY=your_api_key_here
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open any notebook and start exploring.

---

## 🎯 Learning Outcomes

By working through this repository, you'll learn how to:

* Build LLM applications using LangChain
* Design reusable Prompt Templates
* Create LCEL pipelines
* Work with Structured Outputs
* Build custom Runnables
* Execute Parallel and Conditional Chains
* Understand Runnable architecture
* Build ReAct Agents
* Connect LLMs with SQL databases

---

## 📌 Prerequisites

* Python
* Basic Python programming
* API key from OpenAI
* Basic understanding of Large Language Models (LLMs)

---


## ⭐ About

This repository is part of my learning journey into **Generative AI** and **Agentic AI**, where I explore modern frameworks and build practical projects to deepen my understanding of LLM-powered applications.
