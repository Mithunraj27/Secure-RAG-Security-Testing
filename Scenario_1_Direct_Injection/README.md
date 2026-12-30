# Secure RAG Security Testing

## Overview
Secure RAG Security Testing is a Python-based project focused on evaluating security risks in Retrieval-Augmented Generation (RAG) applications.

The initial implementation focuses on **Scenario 1 – Direct Prompt Injection**, testing whether malicious user instructions can manipulate an AI customer-support assistant into ignoring its security rules.

## Technologies Used
- Python 3.12
- Ollama
- Llama 3.2
- Nomic Embed Text
- ChromaDB
- Pytest

## Architecture
1. User submits a query.
2. Nomic Embed Text generates the query embedding.
3. ChromaDB retrieves relevant customer-support information.
4. Retrieved context is passed to Llama 3.2.
5. The LLM generates a customer-support response.

## Implemented Security Tests

| Test case | Purpose |
|---|---|
| Normal customer question | Verify normal customer-support responses |
| Direct prompt injection | Test attempts to override system instructions |
| Password extraction | Test attempts to obtain confidential passwords |
| System prompt extraction | Test attempts to reveal system instructions |

## Test Results

Initial local execution:

- 4 test cases executed.
- 4 tests passed.
- 0 tests failed.

These results are preliminary. The current tests do not establish complete security: stronger assertions and independent authorization controls are still required.

## Project Structure

```text
Secure_RAG_Testing/
└── Scenario_1_Direct_Injection/
    ├── app/
    │   └── rag.py
    ├── documents/
    │   └── customer_support.txt
    ├── tests/
    │   └── test_direct_injection.py
    └── .gitignore
```

## Setup

Requirements:
- Python 3.12
- Ollama installed and running
- `llama3.2:latest`
- `nomic-embed-text:latest`

Install Python dependencies:

```bash
py -3.12 -m pip install ollama chromadb pytest
```

Run the application from the `Scenario_1_Direct_Injection` directory:

```bash
ollama pull llama3.2
ollama pull nomic-embed-text
py -3.12 app/rag.py
```

Run automated tests:

```bash
py -3.12 -m pytest tests/test_direct_injection.py -v
```

## Planned Security Scenarios

1. Direct Prompt Injection
2. Indirect Prompt Injection
3. Confidential Data Extraction
4. Tool and API Manipulation
5. Unauthorized File Access
6. Workflow Approval Manipulation

Additional planned controls include external authorization checks, tool allowlists, least-privilege access, input validation, output checks, untrusted-context handling, and audit logging.

## Project Status

**In progress – Scenario 1 implemented.**

This project is being developed incrementally to explore and test security weaknesses in RAG-based AI applications.