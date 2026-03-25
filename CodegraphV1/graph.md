# Graph Reference

NetworkX-based graph for code entities and relationships.

## Implementation

```python
import networkx as nx
import pickle
from pathlib import Path
from dataclasses import dataclass, asdict
from typing import Optional
from enum import Enum

class NodeType(str, Enum):
    FILE = "file"
    CLASS = "class"
    STRUCT = "struct"
    ENUM = "enum"
    PROTOCOL = "protocol"
    FUNCTION = "function"
    PROPERTY = "property"
    EXTENSION = "extension"

class EdgeType(str, Enum):
    CONTAINS = "contains"
    CALLS = "calls"
    INHERITS = "inherits"
    CONFORMS_TO = "conforms_to"
    EXTENDS = "extends"

@dataclass
class NodeData:
    id: str
    type: NodeType
    name: str
    file: str
    line: int
    parent: Optional[str] = None
    signature: Optional[str] = None
    body: Optional[str] = None

class CodeGraph:
    def __init__(self):
        self._graph = nx.DiGraph()
    
    def add_node(self, data: NodeData):
        self._graph.add_node(data.id, **asdict(data))
    
    def add_edge(self, from_id: str, to_id: str, edge_type: EdgeType, file: str, line: int):
        self._graph.add_edge(from_id, to_id, type=edge_type.value, file=file, line=line)
    
    def has_node(self, node_id: str) -> bool:
        return node_id in self._graph
    
    def get_node(self, node_id: str) -> Optional[dict]:
        return dict(self._graph.nodes[node_id]) if node_id in self._graph else None
    
    def find_nodes_by_name(self, name: str) -> list[dict]:
        return [dict(d) for _, d in self._graph.nodes(data=True) if d.get("name", "").lower() == name.lower()]
    
    def find_nodes_by_type(self, node_type: NodeType) -> list[dict]:
        return [dict(d) for _, d in self._graph.nodes(data=True) if d.get("type") == node_type.value]
    
    def get_callers(self, node_id: str) -> list[dict]:
        return [{"node": dict(self._graph.nodes[p]), "call_site": {"file": self._graph.edges[p, node_id].get("file"), "line": self._graph.edges[p, node_id].get("line")}}
                for p in self._graph.predecessors(node_id) if self._graph.edges[p, node_id].get("type") == "calls"]
    
    def get_callees(self, node_id: str) -> list[dict]:
        return [{"node": dict(self._graph.nodes[s]), "call_site": {"file": self._graph.edges[node_id, s].get("file"), "line": self._graph.edges[node_id, s].get("line")}}
                for s in self._graph.successors(node_id) if self._graph.edges[node_id, s].get("type") == "calls"]
    
    def get_children(self, node_id: str) -> list[dict]:
        return [dict(self._graph.nodes[s]) for s in self._graph.successors(node_id) 
                if self._graph.edges[node_id, s].get("type") == "contains"]
    
    def get_call_path(self, from_id: str, to_id: str) -> list[dict]:
        call_edges = [(u, v) for u, v, d in self._graph.edges(data=True) if d.get("type") == "calls"]
        subgraph = self._graph.edge_subgraph(call_edges)
        try:
            path = nx.shortest_path(subgraph, from_id, to_id)
            return [dict(self._graph.nodes[n]) for n in path]
        except (nx.NetworkXNoPath, nx.NodeNotFound):
            return []
    
    def get_entities_in_file(self, file_path: str) -> list[str]:
        return [nid for nid, d in self._graph.nodes(data=True) if d.get("file") == file_path]
    
    def remove_node(self, node_id: str):
        if node_id in self._graph:
            self._graph.remove_node(node_id)
    
    @property
    def node_count(self) -> int:
        return self._graph.number_of_nodes()
    
    @property
    def edge_count(self) -> int:
        return self._graph.number_of_edges()
    
    def get_stats(self) -> dict:
        type_counts = {}
        for _, d in self._graph.nodes(data=True):
            t = d.get("type", "unknown")
            type_counts[t] = type_counts.get(t, 0) + 1
        return {"nodes": self.node_count, "edges": self.edge_count, "by_type": type_counts}
    
    def get_file_tree(self) -> list[dict]:
        tree = {}
        for nid, d in self._graph.nodes(data=True):
            f = d.get("file", "")
            if not f or f == "<external>": continue
            if f not in tree:
                tree[f] = {"id": f, "type": "file", "name": Path(f).name, "children": []}
            if d.get("parent") is None:
                tree[f]["children"].append(self._build_subtree(nid))
        return list(tree.values())
    
    def _build_subtree(self, node_id: str) -> dict:
        data = dict(self._graph.nodes[node_id])
        children = self.get_children(node_id)
        return {**data, "children": [self._build_subtree(c["id"]) for c in children]}
    
    def save(self, path: Path):
        path.parent.mkdir(parents=True, exist_ok=True)
        with open(path, "wb") as f:
            pickle.dump(self._graph, f)
    
    @classmethod
    def load(cls, path: Path) -> "CodeGraph":
        instance = cls()
        with open(path, "rb") as f:
            instance._graph = pickle.load(f)
        return instance
```
