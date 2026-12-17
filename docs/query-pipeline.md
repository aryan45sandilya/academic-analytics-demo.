# How a question becomes a query

The API accepts a natural-language question and passes it to the query pipeline. The router decides whether to continue. In offline mode, the proposal comes from deterministic demo logic. The optional Ollama path can propose SQL from a model.

The proposal passes through the SQL validator before the executor opens the dataset in read-only mode. The explanation and audit trace show which stages made a decision. This demo uses a local star schema and synthetic data. The offline path is suitable for reproducing the flow without a model download.

## Source files

- [API routes](../backend/main.py)
- [Pipeline stages](../backend/pipeline.py)
- [Offline and model proposals](../backend/llm.py)
- [Validator](../backend/validator.py)
- [Read-only executor](../backend/executor.py)
