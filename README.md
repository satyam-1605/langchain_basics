# LangChain Basics

A comprehensive project exploring LangChain fundamentals, LangGraph for agentic workflows, and LangServe for deployment.

## Project Overview

This project demonstrates core LangChain concepts including:
- LangChain Essential: Building blocks and core components
- LangGraph: Creating stateful agent workflows with tool calling
- LangServe: Deploying LangChain applications as APIs

## Files

- langchain_essential.ipynb: - Introduction to LangChain fundamentals
- demo_langgraph.ipynb: - Agent workflow with tool calling (weather search example)
- demo_langserve.py: - LangServe API deployment example
- requirements.txt:- Project dependencies

## Setup

1. Create a virtual environment:
   ```bash
   python -m venv venv
   source venv/Scripts/activate  # Windows
   # or
   source venv/bin/activate  # macOS/Linux
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Set up environment variables:
   Create a `.env` file with your API keys:
   ```
   GOOGLE_API_KEY=your_google_api_key_here
   TAVILY_API_KEY=your_tavily_api_key_here
   LANGSMITH_API_KEY=your_langsmith_api_key_here
   LANGSMITH_PROJECT=your_project_name
   LANGSMITH_TRACING_V2=true
   ```
   


## Usage

### Jupyter Notebooks

Run the notebooks to explore LangChain concepts:

```bash
jupyter notebook
```

- Open `langchain_essential.ipynb` for basics
- Open `demo_langgraph.ipynb` for agent workflows

### LangServe

Deploy the LangChain application as an API:

```bash
python demo_langserve.py
```

Access the API at `http://localhost:8000`

## Features

- Tool Calling: Agents that decide when and how to use tools
- State Management: Persistent conversation state with checkpointing
- LLM Integration: Using Google Generative AI (Gemini)
- Interactive Workflows: Multi-turn conversations with decision branching

## Requirements

- Python 3.8+
- LangChain
- LangGraph
- LangServe
- Google Generative AI



## License

MIT
