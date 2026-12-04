# Agentic Text-to-SQL System

An agentic system that converts natural-language questions into executable SQL for PostgreSQL. It uses an LLM-based workflow built with LangGraph, validates queries against the database schema, and automatically fixes and retries queries that fail.

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-REST%20API-009688)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-336791)
![LangGraph](https://img.shields.io/badge/LangGraph-Agents-orange)

## Overview

Writing SQL by hand is a barrier for non-technical users, and LLM-generated SQL often fails on wrong table names, bad joins, or syntax errors. This project tackles that with a multi-agent workflow: instead of generating a query once and hoping it works, the system validates the query, runs it, reads any error, and regenerates a corrected query until it succeeds.

## Features

- **Natural language to SQL:** ask questions in plain English and get executable PostgreSQL queries.
- **Schema-aware validation:** generated queries are checked against the real database schema before execution.
- **Self-correction loop:** when execution fails, the error is analyzed, the query is regenerated, and the system retries automatically.
- **Modular agents:** separate agents for query understanding, SQL generation, validation, execution, and error correction.
- **REST API:** the whole pipeline is exposed through FastAPI endpoints.

## How It Works

```mermaid
flowchart LR
    A[User question] --> B[Query Understanding]
    B --> C[SQL Generation]
    C --> D[Schema-Aware Validation]
    D --> E[Execution on PostgreSQL]
    E -->|Success| F[Results returned]
    E -->|Error| G[Error Correction]
    D -->|Invalid| G
    G --> C
```

1. **Query Understanding:** interprets the user's question and the intent behind it.
2. **SQL Generation:** the LLM produces a PostgreSQL query using the database schema as context.
3. **Validation:** the query is checked against the schema (tables, columns, structure).
4. **Execution:** the validated query runs on PostgreSQL.
5. **Error Correction:** if validation or execution fails, the error is analyzed and fed back to the generator, which retries with a corrected query.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | Python |
| Agent orchestration | LangGraph |
| LLM | `<your LLM provider / model>` |
| API | FastAPI |
| Database | PostgreSQL |

## Getting Started

### Prerequisites

- Python 3.10+
- A running PostgreSQL database
- An API key for your LLM provider

### Installation

```bash
git clone https://github.com/VighneshMasram/Agentic-Text-to-SQL.git
cd Agentic-Text-to-SQL
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### Configuration

Create a `.env` file in the project root (adjust the names to match your code):

```env
DATABASE_URL=postgresql://user:password@localhost:5432/your_db
LLM_API_KEY=your_api_key_here
```

### Run the API

```bash
uvicorn main:app --reload
```

Then open the interactive docs at `http://localhost:8000/docs`.

## Example Usage

**Request**

```bash
curl -X POST http://localhost:8000/query \
  -H "Content-Type: application/json" \
  -d '{"question": "Show the top 5 customers by total order value"}'
```

**Response**

```json
{
  "sql": "SELECT ... LIMIT 5;",
  "result": [ ... ]
}
```

> Replace the endpoint path, request body, and response above with the actual ones from your API.

## Project Structure

```
Agentic-Text-to-SQL/
├── main.py            # FastAPI app and routes
├── agents/            # Understanding, generation, validation, execution, correction
├── requirements.txt
└── README.md
```

> Update this tree to match your real folders and files.

## Future Improvements

- Support for more databases (MySQL, SQLite)
- A simple web UI for asking questions
- Query result caching
- Evaluation on a benchmark dataset to measure accuracy

## Author

**Vighnesh Masram**
[LinkedIn](https://www.linkedin.com/in/vighneshkhushal) | [GitHub](https://github.com/VighneshMasram)
