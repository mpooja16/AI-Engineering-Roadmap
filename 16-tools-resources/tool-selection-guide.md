# Tool Selection Guide

Tools change. Choose based on the job, team constraints, documentation quality, license, cost, data handling, and operational needs. Avoid learning every alternative at once.

| Need | Start with | Alternatives / notes |
|---|---|---|
| Python development | Python + VS Code | Jupyter for exploration; Colab for hosted notebooks |
| Version control | Git + GitHub | GitLab and other hosted Git platforms |
| Relational database | PostgreSQL | MySQL or SQLite depending on use case |
| Data work | NumPy + Pandas | Polars may suit some larger or performance-sensitive workloads |
| Classical ML | scikit-learn | Specialized libraries for particular tasks |
| Deep learning | PyTorch | TensorFlow/Keras are also used |
| Model hub | Hugging Face | Check model cards and licenses |
| LLM access | One provider API | Compare quality, price, latency, privacy, and reliability |
| Local model experiments | Ollama or other local runtimes | Hardware requirements and model licenses vary |
| RAG prototype | FAISS or Chroma | pgvector, Pinecone, Weaviate and others |
| Agent workflows | LangGraph | Other frameworks exist; understand the underlying control flow |
| API backend | FastAPI | Flask or Django for different application needs |
| Experiment tracking | MLflow | Hosted or platform-specific options |
| Packaging | Docker | Podman and other OCI-compatible tools |

## Selection checklist
- What exact problem does the tool solve?
- Is it actively maintained and documented?
- Is the license compatible with the project?
- What are the pricing, usage limits, and hardware needs?
- Where does data go, and how is it retained?
- Can the team test, observe, and replace it if needed?
