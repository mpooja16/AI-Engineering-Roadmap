# AI Engineering Roadmap

## 1. Field map

```mermaid
flowchart TD
  AI[Artificial Intelligence]
  AI --> ML[Machine Learning]
  ML --> DL[Deep Learning]
  AI --> NLP[Natural Language Processing]
  AI --> CV[Computer Vision]
  DL --> TF[Transformers and Representation Learning]
  TF --> GEN[Generative AI and LLMs]
  GEN --> RAG[RAG and Knowledge-grounded Apps]
  GEN --> AG[Agentic Workflows and Tool-using Agents]
  RAG --> APP[AI Applications]
  AG --> APP
  APP --> PROD[Evaluation, Deployment, Monitoring, Security]
```

These are not strictly separate boxes. NLP and vision may use ML or DL; transformers support language, vision, audio, and multimodal systems. RAG is an application architecture, not a model-training method. Agentic AI is a system design pattern that uses models, tools, state, and control flow.

## 2. Sequence and prerequisites

| Stage | Learn | Prerequisite / reason |
|---|---|---|
| 0 | Computer basics, terminal, VS Code, Git | You need a repeatable development environment. |
| 1 | Python | Primary language for data and AI work. |
| 2 | DSA, SQL, data handling | Build problem-solving and data foundations. |
| 3 | Math and statistics | Understand model behavior and evaluation. |
| 4 | ML | Learn data-driven prediction and generalization. |
| 5 | Deep learning | Understand neural networks and representation learning. |
| 6 | NLP and computer vision | Study major AI application areas. |
| 7 | GenAI and LLMs | Understand generative models and model interfaces. |
| 8 | LLM engineering and RAG | Build grounded, testable applications. |
| 9 | Agentic AI | Add bounded tool use and workflows when useful. |
| 10 | Backend, deployment, MLOps | Turn prototypes into reliable services. |
| 11 | System design and career prep | Explain trade-offs and demonstrate engineering maturity. |

## 3. Competency gates

Do not move forward only because a calendar month ended. Move forward when you can demonstrate the following:

- **Python:** write, debug, structure, and test a small application.
- **Data:** query relational data, clean a dataset, and explain an analysis.
- **Math:** explain vectors, derivatives/gradients, probability, and basic statistics.
- **ML:** build a leakage-aware pipeline and select suitable metrics.
- **DL:** explain training, loss, backpropagation, overfitting, and checkpoints.
- **LLMs:** call a model API, validate structured output, and evaluate responses.
- **RAG:** trace ingestion, chunking, retrieval, context assembly, and generation.
- **Agents:** implement bounded tool use with permissions, limits, and approval.
- **Production:** deploy, test, monitor, secure, and document a service.

## 4. Daily and weekly routine

A sample four-hour session:

| Duration | Activity |
|---:|---|
| 45 min | Learn one concept |
| 45 min | Follow and inspect examples |
| 90 min | Code independently |
| 45 min | Add to a project |
| 15 min | Write notes and commit progress |

Weekly review: What can I now explain? What did I build? What failed? What evidence proves it works? What is next?

## 5. Role directions

- **Machine Learning Engineer:** data pipelines, ML algorithms, model training, evaluation, deployment.
- **AI Engineer:** integrating models into reliable applications, APIs, data, evaluation, and production systems.
- **GenAI / LLM Engineer:** LLM APIs, prompting, RAG, fine-tuning, evaluation, serving, safety.
- **Agentic AI Engineer:** tool-using workflows, orchestration, state, permissions, reliability, observability.
- **Research-oriented roles:** deeper mathematics, papers, experimental design, and advanced model development.

Roles overlap. Read job descriptions and identify the skills actually requested in your target market.
