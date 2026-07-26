# AI Agent with Tool Calling

An AI agent built using LangChain that intelligently selects and invokes external tools to answer user queries. The agent leverages a Large Language Model (Qwen2.5 via Ollama) and dynamically chooses between Wikipedia, ArXiv, and a custom LangSmith knowledge retriever based on the user's request.

---

## Overview

This project demonstrates how to build an AI Agent capable of reasoning about a user's query and automatically selecting the most appropriate tool to generate accurate responses. The agent combines the capabilities of Large Language Models with external knowledge sources, enabling it to answer general knowledge questions, retrieve research papers, and search custom documentation.

---

## Features

- AI Agent built using LangChain
- Tool Calling with automatic tool selection
- Wikipedia search integration
- ArXiv research paper search
- Custom LangSmith documentation retriever
- FAISS vector database for semantic search
- Ollama (Qwen2.5:7B) integration
- Prompt-based agent orchestration

---

## Tech Stack

- Python
- LangChain
- Ollama
- Qwen2.5
- FAISS
- Wikipedia API
- ArXiv API
- LangSmith Documentation
- Jupyter Notebook

---

## Project Structure

```
.
├── ai_agents.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

---

## Installation

Install the required packages:

```bash
pip install -r requirements.txt
```

---

## Run the Project

Start Jupyter Notebook:

```bash
jupyter notebook ai_agents.ipynb
```

---

## Tools Used

### Wikipedia Tool
Retrieves concise information about general topics using the Wikipedia API.

### ArXiv Tool
Searches research papers from the ArXiv repository.

### LangSmith Retriever
Performs semantic search over LangSmith documentation using FAISS and Ollama embeddings.

---

## Example Queries

- Tell me about LangSmith
- Tell me about Machine Learning
- What is the paper 1605.08386 about?
- Attention is All You Need

---

## Future Improvements

- Streamlit web interface
- FastAPI REST API
- Multi-agent architecture with LangGraph
- Conversation memory
- Additional tools (Web Search, Calculator, SQL, Weather APIs)
- Support for multiple LLM providers

---

## License

This project is intended for educational and portfolio purposes.