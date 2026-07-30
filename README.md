# SemanticForge

**All-in-one AI framework**

SemanticForge is an all-in-one AI framework for semantic search, LLM orchestration and language model workflows.

> **Note:** the Python package and import name remain `txtai` — every code example below is copy-paste accurate.

The key component is an **embeddings database**: a union of vector indexes (sparse and dense), graph networks and relational databases. This foundation enables vector search and serves as a powerful knowledge source for large language model (LLM) applications — letting you build autonomous agents, retrieval augmented generation (RAG) processes, multi-model workflows and more.

## Table of Contents

- [Features](#features)
- [Why SemanticForge?](#why-semanticforge)
- [Installation](#installation)
- [Use Cases](#use-cases)
  - [Semantic Search](#semantic-search)
  - [LLM Orchestration](#llm-orchestration)
  - [Language Model Workflows](#language-model-workflows)
- [Model Guide](#model-guide)
- [Project Structure](#project-structure)
- [Documentation](#documentation)
- [Contributing](#contributing)
- [License](#license)

## Features

- 🔎 **Vector search** with SQL, object storage, topic modeling, graph analysis and multimodal indexing
- 📄 **Embeddings** for text, documents, audio, images and video
- 💡 **Pipelines** powered by language models that run LLM prompts, question-answering, labeling, transcription, translation, summarization and more
- ↪️ **Workflows** to join pipelines together and aggregate business logic — processes can be simple microservices or multi-model workflows
- 🤖 **Agents** that intelligently connect embeddings, pipelines, workflows and other agents together to autonomously solve complex problems
- ⚙️ **Web and Model Context Protocol (MCP) APIs**, with bindings available for JavaScript, Java, Rust and Go
- 🔋 **Batteries included** — sensible defaults to get up and running fast
- ☁️ **Run local or scale out** with container orchestration

Built with Python 3.10+, Hugging Face Transformers, Sentence Transformers and FastAPI.

## Why SemanticForge?

New vector databases, LLM frameworks and everything in between are sprouting up daily. A few reasons to build here:

**Up and running in minutes** with pip or Docker:

```python
# Get started in a couple lines
import txtai

embeddings = txtai.Embeddings()
embeddings.index(["Correct", "Not what we hoped"])
embeddings.search("positive", 1)
#[(0, 0.29862046241760254)]
```

**A built-in API** makes it easy to develop applications in your language of choice:

```yaml
# app.yml
embeddings:
    path: sentence-transformers/all-MiniLM-L6-v2
```

```bash
CONFIG=app.yml uvicorn "txtai.api:app"
curl -X GET "http://localhost:8000/search?query=positive"
```

- **Run local** — no need to ship data off to disparate remote services
- **Work with micromodels** all the way up to large language models
- **Low footprint** — install additional dependencies and scale up only when needed
- **Learn by example** — over 70 notebooks and applications cover all available functionality in `examples/`

## Installation

The easiest way to install is via pip and PyPI:

```
pip install txtai
```

Python 3.10+ is supported. Using a Python virtual environment is recommended.

The documentation covers optional dependencies, environment-specific prerequisites, installing from source, conda support, a lightweight minimal installation, and running with containers (see `docker/`).

## Use Cases

Over 70 example notebooks and applications live in `examples/`. The sections below introduce the main use cases with a few starting points from that directory.

### Semantic Search

Build semantic/similarity/vector/neural search applications.

Traditional search systems use keywords to find data. Semantic search understands natural language and identifies results that have the same *meaning*, not necessarily the same keywords.

| Example | Description |
|:---|:---|
| `examples/01_Introducing_txtai.ipynb` | Overview of the functionality provided by the framework |
| `examples/13_Similarity_search_with_images.ipynb` | Embed images and text into the same space for search |
| `examples/34_Build_a_QA_database.ipynb` | Question matching with semantic search |
| `examples/38_Introducing_the_Semantic_Graph.ipynb` | Explore topics, data connectivity and run network analysis |

### LLM Orchestration

Autonomous agents, retrieval augmented generation, chat with your data, and pipelines and workflows that interface with LLMs.

| Example | Description |
|:---|:---|
| `examples/44_Prompt_templates_and_task_chains.ipynb` | Build model prompts and connect tasks together with workflows |
| `examples/53_Integrate_LLM_Frameworks.ipynb` | Integrate llama.cpp, LiteLLM and custom generation frameworks |
| `examples/57_Build_knowledge_graphs_with_LLM_driven_entity_extraction.ipynb` | Build knowledge graphs with LLM-driven entity extraction |
| `examples/72_Parsing_the_stars_with_txtai.ipynb` | Explore an astronomical knowledge graph of stars, planets and galaxies |

#### Agents

Agents connect embeddings, pipelines, workflows and other agents together to autonomously solve complex problems.

Agents are built on top of the **smolagents** framework, supporting every LLM the framework supports (Hugging Face, llama.cpp, and OpenAI / Claude / AWS Bedrock via LiteLLM). Agent prompting with `agents.md` and `skill.md` files is also supported.

Start with `examples/agent_quickstart.py`, then:

| Example | Description |
|:---|:---|
| `examples/69_Granting_autonomy_to_agents.ipynb` | Agents that iteratively solve problems as they see fit |
| `examples/83_TxtAI_got_skills.ipynb` | Integrate `skill.md` files with your agent |
| `examples/84_Agent_Tools.ipynb` | Learn about the agent toolkit |
| `examples/71_Analyzing_LinkedIn_Company_Posts_with_Graphs_and_Agents.ipynb` | Improving social media engagement with graphs and agents |

#### Retrieval Augmented Generation

RAG reduces the risk of LLM hallucinations by constraining output with a knowledge base as context — commonly used to "chat with your data."

Start with `examples/rag_quickstart.py`, then:

| Example | Description |
|:---|:---|
| `examples/52_Build_RAG_pipelines_with_txtai.ipynb` | Guide to RAG, including how to create citations |
| `examples/79_RAG_is_more_than_Vector_Search.ipynb` | Context retrieval via web, SQL and other sources |
| `examples/77_GraphRAG_with_Wikipedia_and_GPT_OSS.ipynb` | Deep graph-search powered RAG |
| `examples/65_Speech_to_Speech_RAG.ipynb` | Full cycle speech-to-speech workflow with RAG |

### Language Model Workflows

Language model workflows — also known as semantic workflows — connect language models together to build intelligent applications.

While LLMs are powerful, plenty of smaller, specialized models work better and faster for specific tasks: extractive question-answering, automatic summarization, text-to-speech, transcription and translation.

Start with `examples/workflow_quickstart.py`, then:

| Example | Description |
|:---|:---|
| `examples/14_Run_pipeline_workflows.ipynb` | Simple yet powerful constructs to efficiently process data |
| `examples/09_Building_abstractive_text_summaries.ipynb` | Run abstractive text summarization |
| `examples/11_Transcribe_audio_to_text.ipynb` | Convert audio files to text |
| `examples/12_Translate_text_between_languages.ipynb` | Streamline machine translation and language detection |

## Model Guide

Current recommended models. These all allow commercial use and offer a blend of speed and performance.

| Component | Model(s) |
|---|---|
| Embeddings | `sentence-transformers/all-MiniLM-L6-v2` |
| Image Captions | `Salesforce/blip-image-captioning-base` (BLIP) |
| Labels — Zero Shot | `MoritzLaurer/deberta-v3-base-zeroshot-v2.0-c` |
| Labels — Fixed | Fine-tune with the training pipeline |
| Large Language Model | `google/gemma-4-31B` |
| Summarization | `sshleifer/distilbart-cnn-12-6` (DistilBART) |
| Text-to-Speech | ESPnet JETS (`ljspeech-jets-onnx`) |
| Transcription | `openai/whisper-base` |
| Translation | OPUS model series (Helsinki-NLP) |

Models load as either a path from the Hugging Face Hub or a local directory. Model paths are optional — defaults load when not specified. For tasks with no recommended model, the framework uses the defaults from the Hugging Face Tasks guide.

## Project Structure

```
.
├── src/           # Framework source
├── examples/      # 70+ notebooks and quickstart applications
├── test/          # Test suite
├── docker/        # Container definitions
├── docs/          # Documentation source (MkDocs)
├── mkdocs.yml     # Documentation configuration
├── pyproject.toml # Build and tooling configuration
├── setup.py       # Package definition
└── Makefile       # Common development tasks
```

## Documentation

Full documentation — configuration settings for embeddings, pipelines, workflows and the API, plus an FAQ covering common questions and issues — is built from `docs/` with MkDocs:

```bash
pip install mkdocs-material
mkdocs serve
```

## Contributing

Contributions are welcome. Please open an issue to discuss significant changes before submitting a pull request, and make sure the test suite passes:

```bash
make test
```

## License

Licensed under the Apache License 2.0. See the [LICENSE](LICENSE) file for details.
