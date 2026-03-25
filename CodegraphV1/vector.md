# Vector Store Reference

FAISS-backed semantic search with **local embeddings** (no API key needed).

## Dependencies

```bash
pip install sentence-transformers faiss-cpu
```

## Implementation

```python
import faiss
import numpy as np
import json
from pathlib import Path
from dataclasses import dataclass
from sentence_transformers import SentenceTransformer

# Local model - runs on your machine, no API key
model = SentenceTransformer('all-MiniLM-L6-v2')  # 384 dims, fast
EMBEDDING_DIM = 384

# For larger codebases, use code-specific model:
# model = SentenceTransformer('jinaai/jina-embeddings-v2-base-code')
# EMBEDDING_DIM = 768

@dataclass
class EmbeddedEntity:
    id: str
    description: str
    embedding: list[float]
    metadata: dict

class VectorStore:
    def __init__(self):
        self._index = None
        self._entities: list[EmbeddedEntity] = []
        self._id_to_idx: dict[str, int] = {}
    
    @staticmethod
    def embed(text: str) -> list[float]:
        return model.encode(text, normalize_embeddings=True).tolist()
    
    @staticmethod
    def embed_batch(texts: list[str]) -> list[list[float]]:
        return model.encode(texts, normalize_embeddings=True, show_progress_bar=True).tolist()
    
    @staticmethod
    def build_description(node: dict) -> str:
        parts = [f"{node.get('type', 'entity')} {node.get('name', 'unknown')}"]
        if node.get("parent"): parts.append(f"in {node['parent']}")
        if node.get("file"): parts.append(f"file {Path(node['file']).name}")
        if node.get("signature"): parts.append(f"signature: {node['signature']}")
        if node.get("body"): parts.append(f"body: {node['body'][:200]}")
        return ", ".join(parts)
    
    def build_from_graph(self, graph, show_progress: bool = True):
        nodes = [(nid, d) for nid, d in graph._graph.nodes(data=True) if d.get("file") != "<external>"]
        if show_progress: print(f"Embedding {len(nodes)} entities...")
        
        descriptions = [self.build_description(d) for _, d in nodes]
        embeddings = self.embed_batch(descriptions)
        
        self._entities = []
        for (nid, d), desc, emb in zip(nodes, descriptions, embeddings):
            self._entities.append(EmbeddedEntity(nid, desc, emb, dict(d)))
            self._id_to_idx[nid] = len(self._entities) - 1
        
        self._build_index()
        if show_progress: print(f"Indexed {len(self._entities)} entities")
    
    def _build_index(self):
        if not self._entities: return
        emb = np.array([e.embedding for e in self._entities]).astype("float32")
        
        n = len(emb)
        if n < 10_000:
            self._index = faiss.IndexFlatIP(EMBEDDING_DIM)
        elif n < 100_000:
            nlist = int(np.sqrt(n))
            quantizer = faiss.IndexFlatIP(EMBEDDING_DIM)
            self._index = faiss.IndexIVFFlat(quantizer, EMBEDDING_DIM, nlist, faiss.METRIC_INNER_PRODUCT)
            self._index.train(emb)
            self._index.nprobe = 10
        else:
            nlist = int(np.sqrt(n))
            quantizer = faiss.IndexFlatIP(EMBEDDING_DIM)
            self._index = faiss.IndexIVFPQ(quantizer, EMBEDDING_DIM, nlist, 8, 8)
            self._index.train(emb)
            self._index.nprobe = 20
        
        self._index.add(emb)
    
    def search(self, query: str, k: int = 10) -> list[dict]:
        if not self._index: return []
        q = np.array([self.embed(query)]).astype("float32")
        scores, indices = self._index.search(q, min(k, len(self._entities)))
        return [{"id": self._entities[i].id, "score": float(s), "metadata": self._entities[i].metadata}
                for s, i in zip(scores[0], indices[0]) if i >= 0]
    
    def remove(self, entity_id: str):
        if entity_id in self._id_to_idx:
            del self._id_to_idx[entity_id]
            self._entities = [e for e in self._entities if e.id != entity_id]
    
    def add(self, entity: dict):
        desc = self.build_description(entity)
        emb = self.embed(desc)
        self._entities.append(EmbeddedEntity(entity["id"], desc, emb, entity))
        self._id_to_idx[entity["id"]] = len(self._entities) - 1
    
    def rebuild_index(self):
        self._build_index()
    
    def save(self, directory: Path):
        directory.mkdir(parents=True, exist_ok=True)
        if self._index: faiss.write_index(self._index, str(directory / "index.faiss"))
        with open(directory / "entities.json", "w") as f:
            json.dump([{"id": e.id, "description": e.description, "embedding": e.embedding, "metadata": e.metadata} for e in self._entities], f)
    
    @classmethod
    def load(cls, directory: Path) -> "VectorStore":
        instance = cls()
        if (directory / "index.faiss").exists():
            instance._index = faiss.read_index(str(directory / "index.faiss"))
        if (directory / "entities.json").exists():
            with open(directory / "entities.json") as f:
                data = json.load(f)
            instance._entities = [EmbeddedEntity(e["id"], e["description"], e["embedding"], e["metadata"]) for e in data]
            instance._id_to_idx = {e.id: i for i, e in enumerate(instance._entities)}
        return instance
    
    @property
    def size(self) -> int:
        return len(self._entities)
```

## Model Options

| Model | Dims | Size | Speed | Quality | API Key |
|-------|------|------|-------|---------|---------|
| `all-MiniLM-L6-v2` | 384 | 80MB | Fast | Good | ❌ No |
| `all-mpnet-base-v2` | 768 | 420MB | Medium | Better | ❌ No |
| `jinaai/jina-embeddings-v2-base-code` | 768 | 300MB | Medium | Best for code | ❌ No |

All run locally on your machine. First run downloads the model (~80-420MB).

## Chunked Embeddings (for large functions)

```python
@dataclass
class EntityChunk:
    entity_id: str
    chunk_index: int
    content: str
    embedding: list[float]

class ChunkedVectorStore(VectorStore):
    def __init__(self, chunk_size: int = 1500, overlap: int = 300):
        super().__init__()
        self.chunk_size = chunk_size
        self.overlap = overlap
        self.chunks: list[EntityChunk] = []
        self.entity_to_chunks: dict[str, list[int]] = {}
    
    def add_entity(self, entity_id: str, content: str):
        if len(content) <= self.chunk_size:
            chunk = EntityChunk(entity_id, 0, content, self.embed(content))
            self.chunks.append(chunk)
            self.entity_to_chunks[entity_id] = [len(self.chunks) - 1]
            return
        
        chunk_indices = []
        step = self.chunk_size - self.overlap
        for i, start in enumerate(range(0, len(content), step)):
            end = min(start + self.chunk_size, len(content))
            chunk_content = content[start:end]
            chunk = EntityChunk(entity_id, i, chunk_content, self.embed(chunk_content))
            self.chunks.append(chunk)
            chunk_indices.append(len(self.chunks) - 1)
            if end >= len(content): break
        
        self.entity_to_chunks[entity_id] = chunk_indices
```
