# Research-Enabled Blog Generator

An LLM-powered blog generation application built using **Python, LangGraph, LangChain, and Groq**. The application uses conditional workflow routing, web research, structured content planning, and parallel execution to generate blog articles from a given topic.

## Overview

The Research-Enabled Blog Generator automates the process of creating structured blog articles.

Instead of generating an entire article through a single LLM call, the application divides the workflow into multiple stages. It determines whether external research is required, retrieves relevant information, creates a structured blog plan, and delegates individual sections to parallel workers.

The generated sections are then combined into a Markdown document.

## Features

- **Conditional Workflow Routing:** Uses an LLM-based router to determine whether a topic requires external research.
- **Web Research:** Integrates Tavily Search to retrieve relevant web sources.
- **Webpage Content Extraction:** Uses BeautifulSoup to extract readable content from retrieved webpages.
- **Structured Content Planning:** Uses Pydantic models and structured LLM outputs to generate blog plans and section-level tasks.
- **Parallel Section Generation:** Uses LangGraph's `Send` API to distribute writing tasks across multiple workers.
- **State Management:** Uses LangGraph state and reducers to collect outputs from parallel workers.
- **Markdown Generation:** Combines generated sections into a structured Markdown file.

## Architecture

The application follows a multi-stage LangGraph workflow:

```text
              Topic
                |
                v
             Router
                |
          +-----+-----+
          |           |
    Research       Skip Research
          |           |
          +-----+-----+
                |
                v
           Orchestrator
                |
         Creates Blog Plan
                |
                v
          Parallel Workers
          /   /  |  \   \
         W1  W2  W3  W4  W5
          \   \  |  /   /
                |
                v
              Reducer
                |
                v
          Markdown Output
```

### Workflow Explanation

1. **Router:** An LLM analyzes the input topic and decides whether external research is required. It also generates research queries.

2. **Research:** When research is required, Tavily retrieves relevant sources. BeautifulSoup extracts webpage content, which is organized into structured evidence items.

3. **Orchestrator:** An LLM uses the topic and available research snippets to create a structured blog plan containing the title, audience, tone, and section-level tasks.

4. **Parallel Workers:** LangGraph's `Send` API dispatches individual writing tasks to workers. Each worker generates a specific section of the blog.

5. **Reducer:** Collects the generated sections, combines them into a complete Markdown document, and saves the output as a `.md` file.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application development |
| LangGraph | Workflow orchestration and state management |
| LangChain | LLM integration |
| Groq | LLM inference |
| Tavily Search | Web research |
| BeautifulSoup | Webpage content extraction |
| Pydantic | Structured data models and validation |
| Jupyter Notebook | Development and experimentation |

## Project Structure

```text
research-enabled-blog-generator/
│
├── Blog_Generator.ipynb
├── .env.example
├── .gitignore
└── README.md
```

Generated Markdown files are created when the application runs.

## Setup and Installation

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/research-enabled-blog-generator.git

cd research-enabled-blog-generator
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux/macOS:**
```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install langgraph langchain langchain-core langchain-groq langchain-community tavily-python beautifulsoup4 requests python-dotenv pydantic
```

### 4. Configure API keys

Create a `.env` file in the project directory:

```env
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
```

Obtain API keys from:

- Groq: https://console.groq.com/
- Tavily: https://tavily.com/

**Important:** Never commit your `.env` file or expose your API keys on GitHub.

### 5. Run the application

Open the notebook using Jupyter:

```bash
jupyter notebook
```

Open `Blog_Generator.ipynb`, execute the cells, and provide the topic you want to generate a blog about.

## Example Use Case

**Input topic:**

```text
Understanding Java Multithreading
```

The application processes the topic through its workflow, creates a structured blog plan, generates individual sections, and combines them into a Markdown article.

## Future Improvements

- Complete the integration of evidence assignment so each writing worker receives relevant research sources.
- Implement citation validation to verify that generated references correspond to retrieved sources.
- Add rate-limit-aware retries and worker concurrency control to improve API reliability.
- Introduce LangGraph checkpointing for workflow recovery.
- Improve section ordering and output validation.
- Add a user interface for submitting topics and viewing generated blogs.

## Learning Outcomes

This project provided practical experience with:

- Building multi-step LLM applications.
- Designing stateful workflows using LangGraph.
- Implementing conditional routing and parallel task execution.
- Integrating external search tools and LLM APIs.
- Working with structured outputs using Pydantic.
- Managing token consumption and API rate limits.

---

**Author:** Your Name

**Technologies:** Python | LangGraph | LangChain | Groq | Tavily | Pydantic
