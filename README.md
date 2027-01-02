# Research Paper Summarization and Analysis Workflow

![Demo](./assets/demo.gif)

## Overview

This project implements an LLM workflow for **research paper summarization and analysis** using LangGraph.

![Overview](./assets/overview.png)

## Setup

### Prerequisites

- Python 3.11
- LlamaCloud API key
- OpenAI API key

### Installation

```bash
pip install -r requirements.txt
```

### Environment Variables

Copy the `.env.example` file to `.env` and fill in your API keys.

```bash
cp .env.example .env
```

## Usage

### Launch Demo

```bash
streamlit run app.py
```

### Run Tests

```bash
python test.py
```

## Workflow

![Workflow](./assets/workflow.png)

- Decomposes tasks sequentially using prompt chaining
- Synthesizes aspect-based summaries into a comprehensive overview
- Analyzes citation contexts to suggest future research directions
- Evaluates summary quality and final reports using LLM-as-a-Judge
