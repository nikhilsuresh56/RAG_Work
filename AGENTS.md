# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

RAG Q&A Chatbot for a fictional insurance company (InsureLLM). Python 3.12 project managed with `uv`. See `README.md` for full details.

### Required secret

- `OPENAI_API_KEY` — must be set as an environment variable (or in a `.env` file at workspace root). The app imports `ChatOpenAI` at module level, so it will fail to start without a valid key.

### Running the application

1. **Ingest knowledge base** (one-time, or after changes to `knowledge-base/`):
   ```
   uv run implementation/ingest.py
   ```
   This populates `vector_db/` with 413 ChromaDB vectors. No OpenAI key needed for this step.

2. **Start the chatbot** (requires `OPENAI_API_KEY`):
   ```
   uv run app.py
   ```
   Launches Gradio on `http://localhost:7860`. The `inbrowser=True` flag will attempt to open Chrome — ignore dbus errors in headless environments.

3. **Start the evaluator** (optional, requires `OPENAI_API_KEY`):
   ```
   uv run evaluator.py
   ```

### Linting

```
uv run ruff check .
```

### Key gotchas

- `implementation/answer.py` instantiates `ChatOpenAI` and `Chroma` at **module import time**. If `OPENAI_API_KEY` is missing or `vector_db/` doesn't exist, any import of `answer_question` will fail immediately.
- The HuggingFace embedding model (`all-MiniLM-L6-v2`) downloads on first use (~90 MB). After `uv sync`, running `uv run implementation/ingest.py` triggers this download.
- There are no automated tests in this repository. Validation is done via the evaluator dashboard.
