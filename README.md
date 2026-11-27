# Traditional RAG | Modular Implementation

A modular **Retrieval-Augmented Generation (RAG)** system built with Python, LangChain, FAISS, Sentence Transformers, and Google Gemini.

The project implements an end-to-end RAG pipeline, from document ingestion and embedding generation to semantic retrieval and context-aware response generation.

## Architecture

```text
Documents
    |
    v
Document Loading
    |
    v
Text Splitting
    |
    v
Embedding Generation
    |
    v
FAISS Vector Store
    |
    v
Similarity Search <---- User Query
    |
    v
Retrieved Context
    |
    v
Google Gemini
    |
    v
Generated Response
```

## Features

- **Multi-format Document Loading:** PDF, TXT, CSV, Excel, Word, and JSON.
- **Text Splitting:** RecursiveCharacterTextSplitter with configurable chunk size and overlap.
- **Local Embeddings:** Sentence Transformers (`all-MiniLM-L6-v2`).
- **Vector Database:** FAISS for vector indexing and similarity search.
- **Persistent Storage:** Save and load FAISS indexes.
- **Top-K Retrieval:** Retrieve relevant document chunks based on query similarity.
- **LLM Integration:** Google Gemini for context-aware response generation.
- **Modular Design:** Independent components for loading, embedding, storage, and retrieval.
- **RAG Evaluation:** LangSmith datasets, tracing, experiments, and LLM-as-judge metrics.
- **Experiment Comparison:** Compare chatbot and RAG configurations across repeatable test cases.

## Tech Stack

| Technology | Usage |
|---|---|
| Python | Core development |
| LangChain | Document processing |
| Sentence Transformers | Embeddings |
| FAISS | Vector storage and retrieval |
| Google Gemini | Response generation |
| NumPy | Vector operations |
| UV | Dependency management |
| LangSmith | Tracing, datasets, evaluation, and experiment comparison |

## Project Structure

```text
Agentic_RAG/
│
├── data/                  # Input documents
├── faiss_store/           # Persistent vector index
├── notebook/              # Experiments
├── RAG_Evaluation.ipynb   # Chatbot and RAG evaluation experiments
│
├── src/
│   ├── data_loader.py     # Document ingestion
│   ├── embedding.py       # Splitting and embeddings
│   ├── vector_store.py    # FAISS operations
│   └── search.py          # Retrieval and LLM integration
│
├── app.py                 # Application entry point
├── requirements.txt
├── pyproject.toml
└── uv.lock
```

## RAG Pipeline

| Stage | Implementation |
|---|---|
| Ingestion | Load documents from multiple formats |
| Chunking | Recursive character-based splitting |
| Embedding | `all-MiniLM-L6-v2` |
| Indexing | FAISS with `IndexFlatL2` |
| Retrieval | Similarity search with Top-K |
| Generation | Google Gemini with retrieved context |

## Configuration

Create a `.env` file and add the API credentials used by the application and evaluation notebook:

```env
GOOGLE_API_KEY=your_google_api_key
LANGSMITH_API_KEY=your_langsmith_api_key
LANGSMITH_TRACING=true
```

Optional: set `LANGSMITH_PROJECT` if you want the traces and experiments grouped under a specific LangSmith project.

## RAG Evaluation with LangSmith

[RAG_Evaluation.ipynb](RAG_Evaluation.ipynb) demonstrates how to evaluate chatbot responses and a complete RAG pipeline. It uses LangSmith for tracing, datasets, experiments, LLM-as-judge evaluators, and result comparison.

### Evaluation Workflow

```text
Test Questions
    |
    v
LangSmith Dataset
    |
    v
RAG Target: Retrieve Documents + Generate Answer
    |
    v
LLM-as-Judge Evaluators
    |
    v
LangSmith Experiment Results
```

The notebook covers two evaluation stages:

1. **Chatbot evaluation:** Creates a simple question-and-reference-answer dataset and compares Gemini model configurations using correctness and concision.
2. **RAG evaluation:** Builds an in-memory vector store from three Lilian Weng articles, retrieves the top six document chunks for each question, generates an answer with Gemini, and evaluates the complete input-context-answer flow.

### Evaluation Metrics

| Metric | What it measures | Reference answer required? |
|---|---|---|
| **Correctness** | Whether the generated answer is factually accurate relative to the ground-truth answer | Yes |
| **Relevance** | Whether the generated answer addresses the user's question | No |
| **Groundedness** | Whether the generated answer is supported by the retrieved documents and does not hallucinate beyond them | No |
| **Retrieval Relevance** | Whether the retrieved document set contains information relevant to the user's question | No |
| **Concision (`concision`)** | Whether the chatbot response remains reasonably concise relative to the expected answer | Yes |

All RAG metrics are implemented as Boolean LLM-as-judge evaluators using Gemini with structured JSON output and zero temperature. The evaluators provide an explanation and a pass/fail score.

### RAG Test Dataset

The RAG dataset contains questions and expected answers about:

- ReAct agent reasoning and self-reflection
- Biases introduced by few-shot prompting
- Types of adversarial attacks

Each dataset example includes:

- `question`: the input sent to the RAG target
- `answer`: the reference answer used by correctness evaluation

### Running the Evaluation

Open and execute the evaluation notebook:

```bash
uv run jupyter notebook RAG_Evaluation.ipynb
```

Before running it, configure `GOOGLE_API_KEY` and `LANGSMITH_API_KEY` in `.env`. LangSmith tracing is enabled with `LANGSMITH_TRACING=true`.

The notebook uses `client.evaluate(...)` to run each test case through the RAG target and compare the result with:

- Correctness
- Groundedness
- Relevance
- Retrieval relevance

Each experiment is assigned a prefix and can be viewed and compared in the LangSmith UI.


## Key Learnings

- Implementing an end-to-end traditional RAG pipeline.
- Working with document loaders and text splitters.
- Generating and managing vector embeddings.
- Building persistent FAISS indexes.
- Implementing similarity-based retrieval.
- Connecting retrieved context with an LLM.
- Organizing RAG applications using modular Python components.
- Creating LangSmith datasets and repeatable evaluation experiments.
- Using LLM-as-judge evaluators for correctness, relevance, groundedness, and retrieval relevance.
- Separating generation quality from retrieval quality when diagnosing RAG failures.
- Comparing RAG configurations and tracing retrieval and generation behavior in LangSmith.

---