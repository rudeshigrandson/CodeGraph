# Library Reference

Clean Python API for LLM integration.

## Implementation

```python
from pathlib import Path
from typing import Optional, Union

from core.parser import parse_swift_project
from core.graph import CodeGraph as GraphDB
from core.vector_store import VectorStore
from retriever.engine import Retriever, ContextBuilder, RetrievalResult

class CodeGraph:
    DEFAULT_STORAGE = Path.home() / ".codegraph"
    
    def __init__(self, project_path: Union[str, Path], storage_path: Optional[Path] = None, auto_index: bool = True):
        self.project_path = Path(project_path).resolve()
        if not self.project_path.exists():
            raise FileNotFoundError(f"Project not found: {self.project_path}")
        
        project_name = self.project_path.name
        self.storage_path = Path(storage_path) if storage_path else self.DEFAULT_STORAGE / project_name
        
        self._graph: Optional[GraphDB] = None
        self._vector_store: Optional[VectorStore] = None
        self._retriever: Optional[Retriever] = None
        self._context_builder: Optional[ContextBuilder] = None
        
        if auto_index:
            self._ensure_indexed()
    
    def retrieve(self, query: str, max_tokens: int = 2000) -> str:
        """Get context for LLM injection."""
        self._ensure_indexed()
        return self._context_builder.build_context(query, max_tokens)
    
    def query(self, query: str, max_results: int = 10) -> RetrievalResult:
        """Execute query, return structured results."""
        self._ensure_indexed()
        return self._retriever.query(query, max_results)
    
    def search(self, query: str, k: int = 10) -> list[dict]:
        """Semantic search."""
        self._ensure_indexed()
        return self._vector_store.search(query, k)
    
    def get_callers(self, entity_name: str) -> list[dict]:
        self._ensure_indexed()
        nodes = self._graph.find_nodes_by_name(entity_name)
        return self._graph.get_callers(nodes[0]["id"]) if nodes else []
    
    def get_callees(self, entity_name: str) -> list[dict]:
        self._ensure_indexed()
        nodes = self._graph.find_nodes_by_name(entity_name)
        return self._graph.get_callees(nodes[0]["id"]) if nodes else []
    
    def get_call_path(self, from_name: str, to_name: str) -> list[dict]:
        self._ensure_indexed()
        from_nodes = self._graph.find_nodes_by_name(from_name)
        to_nodes = self._graph.find_nodes_by_name(to_name)
        if not from_nodes or not to_nodes: return []
        return self._graph.get_call_path(from_nodes[0]["id"], to_nodes[0]["id"])
    
    def get_tree(self) -> list[dict]:
        """Get file tree for UI."""
        self._ensure_indexed()
        return self._graph.get_file_tree()
    
    def index(self, force: bool = False) -> dict:
        if not force and self._is_cached():
            self._load_cache()
            return self.stats()
        
        print(f"Indexing {self.project_path}...")
        entities, relationships = parse_swift_project(self.project_path)
        
        self._graph = GraphDB()
        self._graph.build_from_parse_result(entities, relationships)
        
        self._vector_store = VectorStore()
        self._vector_store.build_from_graph(self._graph)
        
        self._retriever = Retriever(self._graph, self._vector_store)
        self._context_builder = ContextBuilder(self._retriever)
        
        self._save_cache()
        return self.stats()
    
    def stats(self) -> dict:
        self._ensure_indexed()
        return {"project": str(self.project_path), "graph": self._graph.get_stats(), "vectors": self._vector_store.size}
    
    def _ensure_indexed(self):
        if self._graph: return
        if self._is_cached(): self._load_cache()
        else: self.index()
    
    def _is_cached(self) -> bool:
        return (self.storage_path / "graph.pkl").exists() and (self.storage_path / "vectors/index.faiss").exists()
    
    def _load_cache(self):
        self._graph = GraphDB.load(self.storage_path / "graph.pkl")
        self._vector_store = VectorStore.load(self.storage_path / "vectors")
        self._retriever = Retriever(self._graph, self._vector_store)
        self._context_builder = ContextBuilder(self._retriever)
    
    def _save_cache(self):
        self.storage_path.mkdir(parents=True, exist_ok=True)
        self._graph.save(self.storage_path / "graph.pkl")
        self._vector_store.save(self.storage_path / "vectors")
```

## Usage

```python
from codegraph import CodeGraph

cg = CodeGraph("/path/to/MyApp")

# For LLM
context = cg.retrieve("fetchUser")
prompt = f"Context:\n{context}\n\nQuestion: How does login work?"

# Structured queries
callers = cg.get_callers("fetchUser")
path = cg.get_call_path("UserView", "APIClient")

# Semantic search
results = cg.search("authentication logic")
```
