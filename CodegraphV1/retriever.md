# Retriever Reference

Combines graph traversal + vector search for intelligent context retrieval.

## Implementation

```python
from dataclasses import dataclass
from pathlib import Path

@dataclass
class RetrievalResult:
    query: str
    query_type: str
    primary_entities: list[dict]
    related_entities: list[dict]
    relationships: list[dict]
    context_summary: str

class Retriever:
    def __init__(self, graph, vector_store):
        self.graph = graph
        self.vector_store = vector_store
    
    def classify_query(self, query: str) -> str:
        q = query.lower()
        if any(kw in q for kw in ["where", "used", "who calls", "callers"]): return "usage"
        if any(kw in q for kw in ["what does", "calls", "depends", "callees"]): return "dependencies"
        if any(kw in q for kw in ["flow", "path", "from", "to", "trace"]): return "flow"
        if query.replace(".", "").replace("_", "").isalnum(): return "direct"
        return "semantic"
    
    def query(self, query: str, max_results: int = 10) -> RetrievalResult:
        query_type = self.classify_query(query)
        if query_type == "direct": return self._direct_lookup(query, max_results)
        if query_type == "usage": return self._find_usage(query, max_results)
        if query_type == "dependencies": return self._find_dependencies(query, max_results)
        if query_type == "flow": return self._find_flow(query)
        return self._semantic_search(query, max_results)
    
    def _direct_lookup(self, query: str, max_results: int) -> RetrievalResult:
        node = self.graph.get_node(query)
        primary = [node] if node else self.graph.find_nodes_by_name(query)
        if not primary: return self._semantic_search(query, max_results)
        
        related, relationships = [], []
        for entity in primary[:max_results]:
            for caller in self.graph.get_callers(entity["id"])[:3]:
                related.append(caller["node"])
                relationships.append({"from": caller["node"]["id"], "to": entity["id"], "type": "calls"})
            for callee in self.graph.get_callees(entity["id"])[:3]:
                related.append(callee["node"])
                relationships.append({"from": entity["id"], "to": callee["node"]["id"], "type": "calls"})
        
        return RetrievalResult(query, "direct", primary[:max_results], self._dedupe(related), relationships,
                               f"{primary[0]['type']} '{primary[0]['name']}' in {Path(primary[0]['file']).name}")
    
    def _find_usage(self, query: str, max_results: int) -> RetrievalResult:
        entity_name = self._extract_entity_name(query)
        nodes = self.graph.find_nodes_by_name(entity_name)
        if not nodes:
            results = self.vector_store.search(entity_name, k=3)
            nodes = [r["metadata"] for r in results] if results else []
        if not nodes: return self._semantic_search(query, max_results)
        
        primary = nodes[0]
        callers = self.graph.get_callers(primary["id"])
        relationships = [{"from": c["node"]["id"], "to": primary["id"], "type": "calls"} for c in callers]
        
        return RetrievalResult(query, "usage", [primary], [c["node"] for c in callers[:max_results]], relationships,
                               f"'{primary['name']}' called by {len(callers)} functions")
    
    def _find_dependencies(self, query: str, max_results: int) -> RetrievalResult:
        entity_name = self._extract_entity_name(query)
        nodes = self.graph.find_nodes_by_name(entity_name)
        if not nodes: return self._semantic_search(query, max_results)
        
        primary = nodes[0]
        callees = self.graph.get_callees(primary["id"])
        relationships = [{"from": primary["id"], "to": c["node"]["id"], "type": "calls"} for c in callees]
        
        return RetrievalResult(query, "dependencies", [primary], [c["node"] for c in callees[:max_results]], relationships,
                               f"'{primary['name']}' calls {len(callees)} functions")
    
    def _find_flow(self, query: str) -> RetrievalResult:
        parts = self._extract_flow_parts(query)
        if len(parts) < 2: return self._semantic_search(query, 10)
        
        start_nodes = self.graph.find_nodes_by_name(parts[0])
        end_nodes = self.graph.find_nodes_by_name(parts[1])
        if not start_nodes or not end_nodes: return self._semantic_search(query, 10)
        
        start, end = start_nodes[0], end_nodes[0]
        path = self.graph.get_call_path(start["id"], end["id"])
        relationships = [{"from": path[i]["id"], "to": path[i+1]["id"], "type": "calls", "step": i+1} for i in range(len(path)-1)]
        
        return RetrievalResult(query, "flow", [start, end], path[1:-1] if len(path) > 2 else [], relationships,
                               f"Call flow ({len(path)} steps): {' → '.join(p['name'] for p in path)}" if path else "No path found")
    
    def _semantic_search(self, query: str, max_results: int) -> RetrievalResult:
        results = self.vector_store.search(query, k=max_results)
        primary = [r["metadata"] for r in results]
        
        related, relationships = [], []
        for entity in primary[:3]:
            for c in self.graph.get_callers(entity["id"])[:2]:
                related.append(c["node"])
                relationships.append({"from": c["node"]["id"], "to": entity["id"], "type": "calls"})
        
        return RetrievalResult(query, "semantic", primary, self._dedupe(related), relationships,
                               f"Top matches: {', '.join(r['metadata']['name'] for r in results[:3])}")
    
    def _extract_entity_name(self, query: str) -> str:
        stop = {"where", "is", "used", "what", "does", "call", "calls", "who", "the", "function", "find", "show"}
        words = [w for w in query.replace("?", "").replace("`", "").split() if w.lower() not in stop]
        for w in words:
            if any(c.isupper() for c in w[1:]): return w
        return words[0] if words else query
    
    def _extract_flow_parts(self, query: str) -> list[str]:
        if " to " in query.lower():
            parts = query.lower().split(" to ")
            return [parts[0].split()[-1], parts[1].split()[0]]
        return []
    
    def _dedupe(self, entities: list[dict]) -> list[dict]:
        seen = set()
        return [e for e in entities if e["id"] not in seen and not seen.add(e["id"])]


class ContextBuilder:
    def __init__(self, retriever: Retriever):
        self.retriever = retriever
    
    def build_context(self, query: str, max_tokens: int = 2000) -> str:
        result = self.retriever.query(query, max_results=20)
        sections, token_count = [], 0
        
        summary = f"## Query: {query}\n{result.context_summary}\n"
        sections.append(summary)
        token_count += len(summary) // 4
        
        if result.primary_entities:
            section = "## Primary Entities\n"
            for entity in result.primary_entities:
                if token_count > max_tokens * 0.6: break
                entry = self._format_entity(entity)
                if token_count + len(entry) // 4 > max_tokens: break
                section += entry + "\n"
                token_count += len(entry) // 4
            sections.append(section)
        
        if result.relationships and token_count < max_tokens * 0.8:
            section = "## Relationships\n"
            for rel in result.relationships[:10]:
                entry = f"- {rel['from']} → {rel['to']} ({rel['type']})\n"
                if token_count + len(entry) // 4 > max_tokens: break
                section += entry
                token_count += len(entry) // 4
            sections.append(section)
        
        return "\n".join(sections)
    
    def _format_entity(self, entity: dict) -> str:
        parts = [f"### {entity['type']} {entity['name']}"]
        if entity.get("file"): parts.append(f"File: {Path(entity['file']).name}:{entity.get('line', '?')}")
        if entity.get("signature"): parts.append(f"Signature: {entity['signature']}")
        if entity.get("body"): parts.append(f"Body:\n  {entity['body'][:300]}")
        return "\n".join(parts)
```
