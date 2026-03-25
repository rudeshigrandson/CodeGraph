# CodeGraph

Semantic code graph for Swift projects. Index your codebase into a queryable graph + vector store, then retrieve precisely what you need — for LLMs or for yourself.

![Swift](https://img.shields.io/badge/Swift-5.9+-orange.svg)
![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

## The Problem

LLMs working with codebases face a trilemma:

| Approach | Problem |
|----------|---------|
| Dump entire codebase | Token explosion, context limit exceeded |
| Dump nothing | Hallucination, made-up APIs |
| Manual selection | Tedious, error-prone, doesn't scale |

**CodeGraph solves this.** It indexes your Swift codebase into a semantic graph, then retrieves only the relevant context for any query — optimized for token budget.

## How It Works

```
[Swift Codebase]
       ↓
[SwiftSyntax Parser] → Extracts classes, functions, protocols, relationships
       ↓
[Graph DB] → NetworkX graph with calls, contains, conforms_to edges
       ↓
[Vector Store] → FAISS index with local embeddings (no API key needed)
       ↓
[Retriever] → Combines graph traversal + semantic search
       ↓
[Your LLM] → Gets precise, minimal context
```


## Features

### Graph Queries

```python
# Who calls this function?
cg.get_callers("fetchUser")
# → [UserView.onAppear, ProfileViewModel.refresh, ...]

# What does this function call?
cg.get_callees("fetchUser")
# → [APIClient.get, UserMapper.map, ...]

# Call path between two functions
cg.get_call_path("UserView", "APIClient")
# → [UserView.onAppear, UserViewModel.load, fetchUser, APIClient.get]

# File tree for visualization
cg.get_tree()
```

### Semantic Search

```python
# Find by meaning, not just name
cg.search("user authentication")
cg.search("network error handling")
cg.search("data persistence")
```

### Token-Optimized Context

```python
# Automatically fits within token budget
context = cg.retrieve("how does login work", max_tokens=3000)
# Returns: summary + relevant entities + relationships
# Prioritizes: primary matches > callers/callees > related code
```

## API Server

For UI integration or remote access:

```bash
export CODEGRAPH_PROJECT=/path/to/MyApp
python -m api.server
```

Endpoints:
- `GET /tree` — File tree structure
- `GET /node/{id}` — Node details
- `GET /node/{id}/callers` — What calls this
- `GET /node/{id}/callees` — What this calls
- `POST /search` — Semantic search
- `POST /context` — LLM-ready context

## Scaling

CodeGraph scales differently based on codebase size:

| Size | Entities | What Works | What to Add |
|------|----------|------------|-------------|
| Small | < 5K | Everything | — |
| Medium | 5K–20K | Core features | Chunked embeddings, incremental indexing |
| Large | 20K+ | Needs tuning | Hierarchical search, code-specific embeddings |

See [scaling.md](scaling.md) for detailed guidance.

## Project Structure

```
codegraph/
├── SKILL.md          # Overview and architecture
├── parser.md         # SwiftSyntax CLI implementation
├── graph.md          # NetworkX graph layer
├── vector.md         # FAISS + local embeddings
├── retriever.md      # Query engine + context builder
├── library.md        # Python API
├── api.md            # FastAPI server
└── scaling.md        # Scaling strategies
```

## Why Local Embeddings?

CodeGraph uses `sentence-transformers` with local models — **no API key needed**.

| Model | Size | Speed | Use Case |
|-------|------|-------|----------|
| `all-MiniLM-L6-v2` | 80MB | Fast | Default, good for most projects |
| `jinaai/jina-embeddings-v2-base-code` | 300MB | Medium | Better for large/complex codebases |

First run downloads the model, then everything runs offline.


## Requirements

- **macOS** (for SwiftSyntax parser)
- **Swift 5.9+**
- **Python 3.10+**
- ~500MB disk for models + index



## Roadmap
- [ ] This is initial version not even near prefect many things are still off , when you see the ui server there are many things in unknowns.
- [ ] Incremental indexing (only re-index changed files)
- [ ] Interactive tree visualization UI

## Contributing

PRs welcome. Key areas:

1. **Parser improvements** — Better call extraction, property tracking
2. **Scaling** — Hierarchical search, better chunking
3. **UI** — Tree visualization with relationship explorer
4. **Language support** — Adapters for other languages

## License

MIT

---

Built by developers who was fustrated by tokens consumed by his LLMs to actually understand their codebase.
