---
name: codegraph
description: Build a semantic code graph system for Swift projects that solves LLM context amnesia. Use this skill when the user wants to index a Swift codebase for intelligent retrieval, build infrastructure to feed optimized context to LLMs, create a code exploration UI with tree view and relationship visualization, trace call flows or find usages programmatically, or reduce token waste by retrieving only relevant code context. Trigger for phrases like "index my codebase", "code graph", "context for LLM", "token optimization", "code retrieval system", "codebase explorer", "visualize code relationships", or any project involving SwiftSyntax parsing, graph databases, vector search, or RAG for code.
---

# CodeGraph

Semantic code graph + vector store for Swift codebases. Two interfaces:

1. **Python Library** — LLM context retrieval
2. **API + UI** — Visual code explorer

> ⚠️ Read `scaling.md` first — architecture is tier-based by codebase size.

## Architecture

```
[Swift Codebase] → [SwiftSyntax Parser] → [Graph DB] ←── [API] ←── [UI]
                                              ↓
                   [Embeddings] → [Vector DB] → [Retriever] → [Python Lib]
```

## Scaling Tiers

| Tier | Entities | What's Different |
|------|----------|------------------|
| Small | < 5K | Defaults work |
| Medium | 5K–20K | Add chunking, hierarchical search, incremental indexing |
| Large | 20K+ | Add code embeddings, IVF index, call graph |

## Reference Docs

| Doc | Purpose |
|-----|---------|
| `parser.md` | SwiftSyntax CLI implementation |
| `graph.md` | NetworkX graph layer |
| `vector.md` | FAISS embeddings |
| `retriever.md` | Query engine + context builder |
| `library.md` | Python API |
| `api.md` | FastAPI server |
| `scaling.md` | Hierarchical search, chunking, incremental indexing |

## UI

React app created on-demand at `~/Desktop/codegraph-ui/` when user requests it.

**Key feature:** Interactive tree visualization showing codebase hierarchy with depth levels (like a visual tree graph), not just a flat file list. Nodes are clickable, showing callers/callees relationships.

See `api.md` for endpoints the UI consumes.
