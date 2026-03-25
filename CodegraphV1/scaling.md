# Scaling Reference

Architecture decisions for different codebase sizes.

## Scaling Tiers

| Tier | Entities | What Breaks | Fixes |
|------|----------|-------------|-------|
| Small | < 5K | Nothing | Use defaults |
| Medium | 5K–20K | Large function embeddings | Chunking, incremental indexing |
| Large | 20K+ | Flat search, slow index | Hierarchical search, IVF, code embeddings |

## Problem 1: Search Quality

At 50K entities, top-10 = 0.02% of codebase. Relevant results fall off.

**Fix: Hierarchical Search**

```python
class HierarchicalSearch:
    def __init__(self, vector_store):
        self.file_index = None      # File-level embeddings
        self.entity_index = None    # Entity-level embeddings
        self.file_to_entities = {}
    
    def search(self, query: str, k: int = 10):
        # Stage 1: Find top-5 files
        top_files = self.file_index.search(query, k=5)
        
        # Stage 2: Search within those files
        candidates = []
        for file_path, _ in top_files:
            candidates.extend(self.file_to_entities[file_path])
        
        return self.entity_index.search_filtered(query, candidates, k=k)
```

## Problem 2: Large Functions Truncated

500-line function → only first 40 lines embedded.

**Fix: Chunked Embeddings**

```python
def add_entity(self, entity_id: str, content: str, chunk_size=1500, overlap=300):
    if len(content) <= chunk_size:
        # Single chunk
        self.add_chunk(entity_id, 0, content)
        return
    
    # Split with overlap
    step = chunk_size - overlap
    for i, start in enumerate(range(0, len(content), step)):
        self.add_chunk(entity_id, i, content[start:start+chunk_size])
```

## Problem 3: FAISS Too Slow

| Entities | IndexFlatIP | Fix |
|----------|-------------|-----|
| < 10K | ✅ Fast | — |
| 10K–100K | ⚠️ Slow | IndexIVFFlat |
| 100K+ | ❌ Unusable | IndexIVFPQ |

Already handled in vector.md implementation.

## Problem 4: Embedding Model Not Code-Aware

`text-embedding-3-small` is English, not code.

**Fix: Code-specific model**

```python
# Instead of text-embedding-3-small, use:
from transformers import AutoModel, AutoTokenizer

model = AutoModel.from_pretrained("microsoft/codebert-base")
# or "microsoft/unixcoder-base"
# or "jinaai/jina-embeddings-v2-base-code"
```

## Problem 5: Re-indexing Too Slow

| Entities | Full Index Time |
|----------|-----------------|
| 500 | 4 sec |
| 50K | 7 min |

**Fix: Incremental Indexing**

```python
class IncrementalIndexer:
    def __init__(self, storage: Path):
        self.manifest = self._load_manifest(storage / "manifest.json")
    
    def get_changed_files(self, project: Path):
        current = {str(f): self._hash(f) for f in project.rglob("*.swift")}
        previous = self.manifest.get("files", {})
        
        added = [Path(p) for p in current if p not in previous]
        modified = [Path(p) for p, h in current.items() if previous.get(p) != h]
        deleted = [Path(p) for p in previous if p not in current]
        
        return added, modified, deleted
    
    def update(self, graph, vector_store, project: Path):
        added, modified, deleted = self.get_changed_files(project)
        
        for f in deleted + modified:
            for eid in graph.get_entities_in_file(str(f)):
                graph.remove_node(eid)
                vector_store.remove(eid)
        
        for f in added + modified:
            entities, rels = parse_file(f)
            for e in entities:
                graph.add_node(e)
                vector_store.add(e)
        
        self._save_manifest()
```

## Configuration

```python
@dataclass
class Config:
    embedding_model: str = "text-embedding-3-small"
    chunk_size: int = 1500
    hierarchical_search: bool = False
    incremental: bool = True
    
    @classmethod
    def for_size(cls, entity_count: int):
        if entity_count < 5000:
            return cls()
        elif entity_count < 20000:
            return cls(hierarchical_search=True)
        else:
            return cls(embedding_model="microsoft/codebert-base", hierarchical_search=True)
```
