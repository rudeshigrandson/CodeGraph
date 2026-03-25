# API Reference

FastAPI server for UI integration.

## Implementation

```python
import os
from pathlib import Path
from contextlib import asynccontextmanager
from fastapi import FastAPI, HTTPException, Query
from fastapi.middleware.cors import CORSMiddleware
from pydantic import BaseModel

from core.graph import CodeGraph as GraphDB
from core.vector_store import VectorStore
from retriever.engine import Retriever, ContextBuilder

CODEGRAPH_PROJECT = os.environ.get("CODEGRAPH_PROJECT")
CODEGRAPH_STORAGE = os.environ.get("CODEGRAPH_STORAGE", str(Path.home() / ".codegraph"))

graph, vector_store, retriever, context_builder = None, None, None, None

@asynccontextmanager
async def lifespan(app: FastAPI):
    global graph, vector_store, retriever, context_builder
    if not CODEGRAPH_PROJECT:
        raise RuntimeError("CODEGRAPH_PROJECT not set")
    
    storage = Path(CODEGRAPH_STORAGE) / Path(CODEGRAPH_PROJECT).name
    graph = GraphDB.load(storage / "graph.pkl")
    vector_store = VectorStore.load(storage / "vectors")
    retriever = Retriever(graph, vector_store)
    context_builder = ContextBuilder(retriever)
    yield

app = FastAPI(title="CodeGraph API", lifespan=lifespan)
app.add_middleware(CORSMiddleware, allow_origins=["http://localhost:3000", "http://localhost:5173"], 
                   allow_credentials=True, allow_methods=["*"], allow_headers=["*"])

class SearchRequest(BaseModel):
    query: str
    k: int = 10

class QueryRequest(BaseModel):
    query: str
    max_results: int = 10

class ContextRequest(BaseModel):
    query: str
    max_tokens: int = 2000

@app.get("/health")
async def health():
    return {"status": "ok"}

@app.get("/stats")
async def get_stats():
    return {"graph": graph.get_stats(), "vectors": vector_store.size}

@app.get("/tree")
async def get_tree():
    return graph.get_file_tree()

@app.get("/node/{node_id:path}")
async def get_node(node_id: str):
    node = graph.get_node(node_id)
    if not node: raise HTTPException(404, f"Not found: {node_id}")
    return node

@app.get("/node/{node_id:path}/callers")
async def get_callers(node_id: str):
    return graph.get_callers(node_id)

@app.get("/node/{node_id:path}/callees")
async def get_callees(node_id: str):
    return graph.get_callees(node_id)

@app.get("/node/{node_id:path}/children")
async def get_children(node_id: str):
    return graph.get_children(node_id)

@app.get("/path")
async def get_path(from_id: str = Query(..., alias="from"), to_id: str = Query(..., alias="to")):
    path = graph.get_call_path(from_id, to_id)
    return {"from": from_id, "to": to_id, "path": path, "length": len(path)}

@app.post("/search")
async def search(req: SearchRequest):
    return {"query": req.query, "results": vector_store.search(req.query, req.k)}

@app.post("/query")
async def query(req: QueryRequest):
    result = retriever.query(req.query, req.max_results)
    return {"query": result.query, "query_type": result.query_type, "summary": result.context_summary,
            "primary_entities": result.primary_entities, "related_entities": result.related_entities,
            "relationships": result.relationships}

@app.post("/context")
async def get_context(req: ContextRequest):
    ctx = context_builder.build_context(req.query, req.max_tokens)
    return {"query": req.query, "context": ctx, "estimated_tokens": len(ctx) // 4}

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

## Running

```bash
export CODEGRAPH_PROJECT=/path/to/MyApp
python -m api.server
# Docs at http://localhost:8000/docs
```

## Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | /health | Health check |
| GET | /stats | Graph statistics |
| GET | /tree | File tree for UI |
| GET | /node/{id} | Node details |
| GET | /node/{id}/callers | What calls this |
| GET | /node/{id}/callees | What this calls |
| GET | /path?from=X&to=Y | Call path |
| POST | /search | Semantic search |
| POST | /query | Natural language query |
| POST | /context | LLM-ready context |
