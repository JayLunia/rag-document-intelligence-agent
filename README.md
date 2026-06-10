# RAG Document Intelligence Agent

## Project Overview

I built this project as part of my 100 Days, 100 Advanced AI Portfolio plan. The project focuses on rag systems and is designed as a medium-to-advanced portfolio project that I can explain clearly in interviews.

## Motivation

My motivation for this project was to take a genuinely useful AI idea, study how similar open-source projects approach it, and rebuild the concept in my own structure. I wanted the final result to show practical engineering, not only a notebook or copied example.

## Project Purpose

This project demonstrates a complete workflow for rag document intelligence agent. It includes a runnable starter pipeline, reusable source code, configuration, tests, report outputs, and documentation that explains the project journey.

## What I Built

- A structured Python project with a runnable pipeline.
- A configuration-driven workflow under `configs/`.
- A generated report under `reports/`.
- A smoke test under `tests/`.
- GitHub inspiration tracking in `inspiration_repos.json`.
- A README that documents motivation, purpose, challenge, setup, and future improvements.

## What Makes This Project Different

I used GitHub projects only as inspiration, then created my own implementation and repository structure. The goal is to practice building original portfolio projects that connect data, modeling, reporting, and software engineering.

## Most Challenging Part

The most challenging part is keeping the project realistic without making it too large for a daily build. I focused on a version that is useful, explainable, and ready to extend with stronger models, real datasets, dashboards, APIs, or agent workflows.

## Skills Demonstrated

- Python
- RAG
- retrieval
- citations
- LLM systems

## Inspiration Repositories

These repositories were used for research and inspiration only. No code was copied.

- [LeDat98/NexusRAG](https://github.com/LeDat98/NexusRAG) - license: NOASSERTION, stars: 316. Hybrid RAG system combining vector search, knowledge graph (LightRAG), and cross-encoder reranking — with Docling document parsing, visual intelligence (image/table captioning), agentic streaming chat, and inline citations. Powered by Gemini or local Ollama models.
- [shrenik-jain/local-rag-agent](https://github.com/shrenik-jain/local-rag-agent) - license: Apache-2.0, stars: 1. Private Document Intelligence. Ingest your files and receive grounded, citation-backed answers, fully offline.
- [MHHamdan/docagentx-agentic-rag](https://github.com/MHHamdan/docagentx-agentic-rag) - license: NOASSERTION, stars: 1. Agentic RAG system for document intelligence—multi-agent PDF ingestion, retrieval, citation verification, evaluation dashboard, and human-in-the-loop review
- [teman67/EU-AI-Act-Compliance-Intelligence-Agent](https://github.com/teman67/EU-AI-Act-Compliance-Intelligence-Agent) - license: MIT, stars: 1. A portfolio-ready Adaptive RAG agent built with LangGraph and ChromaDB that answers questions about the EU Artificial Intelligence Act using self-correcting retrieval, document grading, hallucination detection, and source citation tracking.
- [MohammadSamiullaBilagi/Secure-Doc-Intelligence](https://github.com/MohammadSamiullaBilagi/Secure-Doc-Intelligence) - license: NOASSERTION, stars: 1. Secure Doc-Intelligence Agent is an enterprise-grade Agentic RAG system for Law, Tax, and Compliance. It securely ingests complex PDFs, supports OCR for scanned documents, and delivers hallucination-resistant answers with precise page-number citations using a self-correcting LangGraph workflow and isolated vector databases.

## Setup Instructions

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m src.pipeline --config configs/default.yaml
```

Run tests:

```bash
python -m pytest -q
```

## Repository Structure

```text
configs/        configuration files
data/sample/    sample or placeholder data
notebooks/      experiments and EDA
reports/        generated reports and metrics
src/            reusable implementation
tests/          smoke tests
```

## Future Improvements

- Connect a real public dataset.
- Add stronger model comparison and validation.
- Add explainability, feature importance, or citation outputs.
- Add a dashboard, API, or agent workflow depending on the project.
- Add deployment notes and model monitoring.
