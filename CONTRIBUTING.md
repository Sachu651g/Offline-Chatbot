# Contributing to NEXUS-RAG

Thank you for your interest in contributing to **NEXUS-RAG**!

## Getting Started

1. **Fork & Clone** the repository:
   ```bash
   git clone https://github.com/shivanandk0299/Offline-Chatbot.git
   cd Offline-Chatbot
   ```
2. **Create a new branch** from `main` for your changes:
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Set up the environment** by following the instructions in [README.md](./README.md) and [OFFLINE_SETUP.md](./OFFLINE_SETUP.md).

## Project Structure

- `backend/` — FastAPI server, RAG pipeline, ChromaDB vector store, and document ingestion
- `frontend/` — React web application
- `scripts/` — Helper and setup scripts

## Pull Request Guidelines

- Keep pull requests focused and small when possible.
- Test your changes locally across `backend/` or `frontend/` before opening a PR.
- Use clear, descriptive commit messages (e.g., `docs: add contributing guide`, `fix: ...`, `feat: ...`).
- Do not commit `.env` files, local databases, or model weights.
