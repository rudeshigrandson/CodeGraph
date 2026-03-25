# UI Reference

The UI is a React app that provides a full interactive explorer for the codebase: tree view, relationship visualization, and semantic search.

## Design Goals

1. **File tree on the left** — navigate the codebase structure
2. **Detail panel on the right** — see node details, callers, callees
3. **Search bar** — semantic search across the codebase
4. **Relationship view** — visualize call chains and connections

---

## Tech Stack

- **React 18** + TypeScript
- **Vite** for fast dev/build
- **Tailwind CSS** for styling
- **React Query** for data fetching
- **React Flow** for relationship diagrams (optional, can start simpler)

---

## Project Structure

```
ui/
├── app/
│   ├── src/
│   │   ├── components/
│   │   │   ├── TreeView.tsx
│   │   │   ├── TreeNode.tsx
│   │   │   ├── DetailPanel.tsx
│   │   │   ├── SearchBar.tsx
│   │   │   ├── SearchResults.tsx
│   │   │   ├── RelationshipView.tsx
│   │   │   ├── CallersCallees.tsx
│   │   │   └── CodePreview.tsx
│   │   ├── hooks/
│   │   │   ├── useTree.ts
│   │   │   ├── useNode.ts
│   │   │   ├── useSearch.ts
│   │   │   └── useRelationships.ts
│   │   ├── api/
│   │   │   └── client.ts
│   │   ├── types/
│   │   │   └── index.ts
│   │   ├── App.tsx
│   │   ├── main.tsx
│   │   └── index.css
│   ├── index.html
│   ├── package.json
│   ├── tsconfig.json
│   ├── vite.config.ts
│   └── tailwind.config.js
```

---

## Implementation

### types/index.ts

```typescript
export interface CodeNode {
  id: string;
  type: 'file' | 'class' | 'struct' | 'enum' | 'protocol' | 'function' | 'property' | 'extension';
  name: string;
  file: string;
  line: number;
  column: number;
  parent?: string;
  signature?: string;
  body?: string;
  attributes: string[];
  modifiers: string[];
  children?: CodeNode[];
}

export interface TreeNode extends CodeNode {
  children: TreeNode[];
  path?: string;
}

export interface CallSite {
  file: string;
  line: number;
}

export interface CallerCallee {
  node: CodeNode;
  call_site: CallSite;
}

export interface Relationship {
  from: string;
  to: string;
  type: 'calls' | 'contains' | 'inherits' | 'conforms_to' | 'extends';
  file?: string;
  line?: number;
}

export interface SearchResult {
  id: string;
  score: number;
  description: string;
  metadata: CodeNode;
}

export interface QueryResult {
  query: string;
  query_type: string;
  summary: string;
  primary_entities: CodeNode[];
  related_entities: CodeNode[];
  relationships: Relationship[];
}
```

### api/client.ts

```typescript
const API_BASE = 'http://localhost:8000';

async function fetchJSON<T>(path: string, options?: RequestInit): Promise<T> {
  const res = await fetch(`${API_BASE}${path}`, {
    ...options,
    headers: {
      'Content-Type': 'application/json',
      ...options?.headers,
    },
  });
  
  if (!res.ok) {
    throw new Error(`API error: ${res.status}`);
  }
  
  return res.json();
}

export const api = {
  // Tree
  getTree: () => fetchJSON<TreeNode[]>('/tree'),
  
  // Node details
  getNode: (id: string) => fetchJSON<CodeNode>(`/node/${encodeURIComponent(id)}`),
  getCallers: (id: string) => fetchJSON<CallerCallee[]>(`/node/${encodeURIComponent(id)}/callers`),
  getCallees: (id: string) => fetchJSON<CallerCallee[]>(`/node/${encodeURIComponent(id)}/callees`),
  getChildren: (id: string) => fetchJSON<CodeNode[]>(`/node/${encodeURIComponent(id)}/children`),
  
  // Search
  search: (query: string, k = 10) => 
    fetchJSON<{ query: string; results: SearchResult[] }>('/search', {
      method: 'POST',
      body: JSON.stringify({ query, k }),
    }),
  
  // Query
  query: (query: string, maxResults = 10) =>
    fetchJSON<QueryResult>('/query', {
      method: 'POST',
      body: JSON.stringify({ query, max_results: maxResults }),
    }),
  
  // Call path
  getCallPath: (from: string, to: string) =>
    fetchJSON<{ from: string; to: string; path: CodeNode[]; length: number }>(
      `/path?from=${encodeURIComponent(from)}&to=${encodeURIComponent(to)}`
    ),
  
  // Stats
  getStats: () => fetchJSON<{ graph: any; vectors: any }>('/stats'),
};
```

### hooks/useTree.ts

```typescript
import { useQuery } from '@tanstack/react-query';
import { api } from '../api/client';

export function useTree() {
  return useQuery({
    queryKey: ['tree'],
    queryFn: api.getTree,
    staleTime: 5 * 60 * 1000, // 5 minutes
  });
}
```

### hooks/useNode.ts

```typescript
import { useQuery } from '@tanstack/react-query';
import { api } from '../api/client';

export function useNode(id: string | null) {
  return useQuery({
    queryKey: ['node', id],
    queryFn: () => api.getNode(id!),
    enabled: !!id,
  });
}

export function useCallers(id: string | null) {
  return useQuery({
    queryKey: ['callers', id],
    queryFn: () => api.getCallers(id!),
    enabled: !!id,
  });
}

export function useCallees(id: string | null) {
  return useQuery({
    queryKey: ['callees', id],
    queryFn: () => api.getCallees(id!),
    enabled: !!id,
  });
}
```

### hooks/useSearch.ts

```typescript
import { useQuery } from '@tanstack/react-query';
import { api } from '../api/client';

export function useSearch(query: string) {
  return useQuery({
    queryKey: ['search', query],
    queryFn: () => api.search(query),
    enabled: query.length >= 2,
  });
}

export function useNLQuery(query: string) {
  return useQuery({
    queryKey: ['query', query],
    queryFn: () => api.query(query),
    enabled: query.length >= 3,
  });
}
```

### components/TreeView.tsx

```tsx
import { useState } from 'react';
import { TreeNode as TreeNodeType } from '../types';
import { TreeNode } from './TreeNode';
import { useTree } from '../hooks/useTree';

interface TreeViewProps {
  onSelectNode: (node: TreeNodeType) => void;
  selectedId: string | null;
}

export function TreeView({ onSelectNode, selectedId }: TreeViewProps) {
  const { data: tree, isLoading, error } = useTree();

  if (isLoading) {
    return (
      <div className="p-4 text-gray-500">
        Loading codebase...
      </div>
    );
  }

  if (error) {
    return (
      <div className="p-4 text-red-500">
        Error loading tree: {error.message}
      </div>
    );
  }

  return (
    <div className="h-full overflow-auto p-2">
      <div className="text-xs text-gray-500 uppercase tracking-wide mb-2 px-2">
        Files
      </div>
      {tree?.map((node) => (
        <TreeNode
          key={node.id}
          node={node}
          depth={0}
          onSelect={onSelectNode}
          selectedId={selectedId}
        />
      ))}
    </div>
  );
}
```

### components/TreeNode.tsx

```tsx
import { useState } from 'react';
import { ChevronRight, ChevronDown, File, Folder, Box, Code, Zap } from 'lucide-react';
import { TreeNode as TreeNodeType } from '../types';

interface TreeNodeProps {
  node: TreeNodeType;
  depth: number;
  onSelect: (node: TreeNodeType) => void;
  selectedId: string | null;
}

const typeIcons: Record<string, React.ReactNode> = {
  file: <File className="w-4 h-4 text-gray-400" />,
  class: <Box className="w-4 h-4 text-blue-500" />,
  struct: <Box className="w-4 h-4 text-green-500" />,
  enum: <Box className="w-4 h-4 text-purple-500" />,
  protocol: <Box className="w-4 h-4 text-orange-500" />,
  function: <Code className="w-4 h-4 text-yellow-500" />,
  property: <Zap className="w-4 h-4 text-pink-500" />,
  extension: <Box className="w-4 h-4 text-gray-500" />,
};

export function TreeNode({ node, depth, onSelect, selectedId }: TreeNodeProps) {
  const [expanded, setExpanded] = useState(depth === 0); // Auto-expand top level
  const hasChildren = node.children && node.children.length > 0;
  const isSelected = node.id === selectedId;

  const handleClick = () => {
    if (hasChildren) {
      setExpanded(!expanded);
    }
    onSelect(node);
  };

  return (
    <div>
      <div
        className={`
          flex items-center gap-1 px-2 py-1 rounded cursor-pointer
          hover:bg-gray-100 dark:hover:bg-gray-800
          ${isSelected ? 'bg-blue-100 dark:bg-blue-900' : ''}
        `}
        style={{ paddingLeft: `${depth * 16 + 8}px` }}
        onClick={handleClick}
      >
        {/* Expand/collapse indicator */}
        <span className="w-4 h-4 flex items-center justify-center">
          {hasChildren ? (
            expanded ? (
              <ChevronDown className="w-3 h-3 text-gray-400" />
            ) : (
              <ChevronRight className="w-3 h-3 text-gray-400" />
            )
          ) : null}
        </span>

        {/* Icon */}
        {typeIcons[node.type] || <File className="w-4 h-4 text-gray-400" />}

        {/* Name */}
        <span className={`text-sm truncate ${isSelected ? 'font-medium' : ''}`}>
          {node.name}
        </span>

        {/* Type badge for non-files */}
        {node.type !== 'file' && (
          <span className="text-xs text-gray-400 ml-auto">
            {node.type}
          </span>
        )}
      </div>

      {/* Children */}
      {hasChildren && expanded && (
        <div>
          {node.children!.map((child) => (
            <TreeNode
              key={child.id}
              node={child}
              depth={depth + 1}
              onSelect={onSelect}
              selectedId={selectedId}
            />
          ))}
        </div>
      )}
    </div>
  );
}
```

### components/DetailPanel.tsx

```tsx
import { useNode, useCallers, useCallees } from '../hooks/useNode';
import { CallersCallees } from './CallersCallees';
import { CodePreview } from './CodePreview';
import { CodeNode } from '../types';

interface DetailPanelProps {
  nodeId: string | null;
  onNavigate: (node: CodeNode) => void;
}

export function DetailPanel({ nodeId, onNavigate }: DetailPanelProps) {
  const { data: node, isLoading } = useNode(nodeId);
  const { data: callers } = useCallers(nodeId);
  const { data: callees } = useCallees(nodeId);

  if (!nodeId) {
    return (
      <div className="h-full flex items-center justify-center text-gray-400">
        Select a node to view details
      </div>
    );
  }

  if (isLoading) {
    return (
      <div className="p-4 text-gray-500">
        Loading...
      </div>
    );
  }

  if (!node) {
    return (
      <div className="p-4 text-red-500">
        Node not found
      </div>
    );
  }

  return (
    <div className="h-full overflow-auto">
      {/* Header */}
      <div className="p-4 border-b dark:border-gray-700">
        <div className="flex items-center gap-2">
          <span className="px-2 py-1 text-xs font-medium rounded bg-blue-100 text-blue-700 dark:bg-blue-900 dark:text-blue-300">
            {node.type}
          </span>
          <h2 className="text-lg font-semibold">{node.name}</h2>
        </div>
        
        <div className="mt-2 text-sm text-gray-500">
          {node.file.split('/').pop()}:{node.line}
        </div>

        {node.signature && (
          <div className="mt-2 font-mono text-sm bg-gray-100 dark:bg-gray-800 p-2 rounded">
            {node.signature}
          </div>
        )}

        {/* Modifiers & Attributes */}
        <div className="mt-2 flex flex-wrap gap-1">
          {node.modifiers?.map((mod) => (
            <span key={mod} className="px-2 py-0.5 text-xs rounded bg-gray-200 dark:bg-gray-700">
              {mod}
            </span>
          ))}
          {node.attributes?.map((attr) => (
            <span key={attr} className="px-2 py-0.5 text-xs rounded bg-purple-100 dark:bg-purple-900 text-purple-700 dark:text-purple-300">
              {attr}
            </span>
          ))}
        </div>
      </div>

      {/* Code Preview */}
      {node.body && (
        <div className="p-4 border-b dark:border-gray-700">
          <h3 className="text-sm font-medium text-gray-500 mb-2">Body</h3>
          <CodePreview code={node.body} />
        </div>
      )}

      {/* Callers */}
      {callers && callers.length > 0 && (
        <div className="p-4 border-b dark:border-gray-700">
          <h3 className="text-sm font-medium text-gray-500 mb-2">
            Called by ({callers.length})
          </h3>
          <CallersCallees items={callers} onNavigate={onNavigate} />
        </div>
      )}

      {/* Callees */}
      {callees && callees.length > 0 && (
        <div className="p-4 border-b dark:border-gray-700">
          <h3 className="text-sm font-medium text-gray-500 mb-2">
            Calls ({callees.length})
          </h3>
          <CallersCallees items={callees} onNavigate={onNavigate} />
        </div>
      )}
    </div>
  );
}
```

### components/SearchBar.tsx

```tsx
import { useState, useCallback } from 'react';
import { Search, X } from 'lucide-react';
import { useSearch } from '../hooks/useSearch';
import { SearchResults } from './SearchResults';
import { CodeNode } from '../types';
import { debounce } from '../utils/debounce';

interface SearchBarProps {
  onSelectResult: (node: CodeNode) => void;
}

export function SearchBar({ onSelectResult }: SearchBarProps) {
  const [query, setQuery] = useState('');
  const [debouncedQuery, setDebouncedQuery] = useState('');
  const [showResults, setShowResults] = useState(false);

  const { data, isLoading } = useSearch(debouncedQuery);

  const debouncedSetQuery = useCallback(
    debounce((q: string) => setDebouncedQuery(q), 300),
    []
  );

  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    const value = e.target.value;
    setQuery(value);
    debouncedSetQuery(value);
    setShowResults(true);
  };

  const handleSelect = (node: CodeNode) => {
    onSelectResult(node);
    setShowResults(false);
    setQuery('');
  };

  const handleClear = () => {
    setQuery('');
    setDebouncedQuery('');
    setShowResults(false);
  };

  return (
    <div className="relative">
      <div className="relative">
        <Search className="absolute left-3 top-1/2 -translate-y-1/2 w-4 h-4 text-gray-400" />
        <input
          type="text"
          value={query}
          onChange={handleChange}
          onFocus={() => query && setShowResults(true)}
          placeholder="Search code... (e.g., 'user authentication')"
          className="w-full pl-10 pr-10 py-2 border rounded-lg dark:bg-gray-800 dark:border-gray-700 focus:outline-none focus:ring-2 focus:ring-blue-500"
        />
        {query && (
          <button
            onClick={handleClear}
            className="absolute right-3 top-1/2 -translate-y-1/2 text-gray-400 hover:text-gray-600"
          >
            <X className="w-4 h-4" />
          </button>
        )}
      </div>

      {showResults && debouncedQuery && (
        <SearchResults
          results={data?.results || []}
          isLoading={isLoading}
          onSelect={handleSelect}
          onClose={() => setShowResults(false)}
        />
      )}
    </div>
  );
}
```

### components/SearchResults.tsx

```tsx
import { SearchResult, CodeNode } from '../types';

interface SearchResultsProps {
  results: SearchResult[];
  isLoading: boolean;
  onSelect: (node: CodeNode) => void;
  onClose: () => void;
}

export function SearchResults({ results, isLoading, onSelect, onClose }: SearchResultsProps) {
  if (isLoading) {
    return (
      <div className="absolute top-full left-0 right-0 mt-1 bg-white dark:bg-gray-800 border dark:border-gray-700 rounded-lg shadow-lg p-4 z-50">
        <div className="text-gray-500">Searching...</div>
      </div>
    );
  }

  if (results.length === 0) {
    return (
      <div className="absolute top-full left-0 right-0 mt-1 bg-white dark:bg-gray-800 border dark:border-gray-700 rounded-lg shadow-lg p-4 z-50">
        <div className="text-gray-500">No results found</div>
      </div>
    );
  }

  return (
    <div className="absolute top-full left-0 right-0 mt-1 bg-white dark:bg-gray-800 border dark:border-gray-700 rounded-lg shadow-lg max-h-96 overflow-auto z-50">
      {results.map((result) => (
        <div
          key={result.id}
          className="px-4 py-2 hover:bg-gray-100 dark:hover:bg-gray-700 cursor-pointer border-b dark:border-gray-700 last:border-0"
          onClick={() => onSelect(result.metadata)}
        >
          <div className="flex items-center gap-2">
            <span className="text-xs px-1.5 py-0.5 rounded bg-gray-200 dark:bg-gray-600">
              {result.metadata.type}
            </span>
            <span className="font-medium">{result.metadata.name}</span>
            <span className="text-sm text-gray-400 ml-auto">
              {(result.score * 100).toFixed(0)}%
            </span>
          </div>
          <div className="text-sm text-gray-500 truncate mt-1">
            {result.metadata.file.split('/').pop()}
          </div>
        </div>
      ))}
    </div>
  );
}
```

### components/CallersCallees.tsx

```tsx
import { CallerCallee, CodeNode } from '../types';

interface CallersCalleesProps {
  items: CallerCallee[];
  onNavigate: (node: CodeNode) => void;
}

export function CallersCallees({ items, onNavigate }: CallersCalleesProps) {
  return (
    <div className="space-y-1">
      {items.map((item) => (
        <div
          key={item.node.id}
          className="flex items-center justify-between p-2 rounded hover:bg-gray-100 dark:hover:bg-gray-800 cursor-pointer"
          onClick={() => onNavigate(item.node)}
        >
          <div>
            <span className="font-medium">{item.node.name}</span>
            <span className="text-xs text-gray-400 ml-2">{item.node.type}</span>
          </div>
          <div className="text-xs text-gray-500">
            {item.call_site.file.split('/').pop()}:{item.call_site.line}
          </div>
        </div>
      ))}
    </div>
  );
}
```

### components/CodePreview.tsx

```tsx
interface CodePreviewProps {
  code: string;
  maxLines?: number;
}

export function CodePreview({ code, maxLines = 20 }: CodePreviewProps) {
  const lines = code.split('\n');
  const truncated = lines.length > maxLines;
  const displayLines = truncated ? lines.slice(0, maxLines) : lines;

  return (
    <div className="relative">
      <pre className="font-mono text-sm bg-gray-100 dark:bg-gray-800 p-3 rounded overflow-x-auto">
        <code>{displayLines.join('\n')}</code>
      </pre>
      {truncated && (
        <div className="text-xs text-gray-500 mt-1">
          ... {lines.length - maxLines} more lines
        </div>
      )}
    </div>
  );
}
```

### App.tsx

```tsx
import { useState } from 'react';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { TreeView } from './components/TreeView';
import { DetailPanel } from './components/DetailPanel';
import { SearchBar } from './components/SearchBar';
import { TreeNode, CodeNode } from './types';

const queryClient = new QueryClient();

function AppContent() {
  const [selectedNodeId, setSelectedNodeId] = useState<string | null>(null);

  const handleSelectNode = (node: TreeNode | CodeNode) => {
    setSelectedNodeId(node.id);
  };

  return (
    <div className="h-screen flex flex-col bg-white dark:bg-gray-900 text-gray-900 dark:text-gray-100">
      {/* Header */}
      <header className="flex-none h-14 border-b dark:border-gray-700 flex items-center px-4 gap-4">
        <h1 className="text-lg font-semibold">CodeGraph</h1>
        <div className="flex-1 max-w-xl">
          <SearchBar onSelectResult={handleSelectNode} />
        </div>
      </header>

      {/* Main content */}
      <div className="flex-1 flex overflow-hidden">
        {/* Tree sidebar */}
        <aside className="w-72 flex-none border-r dark:border-gray-700 overflow-hidden">
          <TreeView
            onSelectNode={handleSelectNode}
            selectedId={selectedNodeId}
          />
        </aside>

        {/* Detail panel */}
        <main className="flex-1 overflow-hidden">
          <DetailPanel
            nodeId={selectedNodeId}
            onNavigate={handleSelectNode}
          />
        </main>
      </div>
    </div>
  );
}

export default function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <AppContent />
    </QueryClientProvider>
  );
}
```

### utils/debounce.ts

```typescript
export function debounce<T extends (...args: any[]) => any>(
  fn: T,
  delay: number
): (...args: Parameters<T>) => void {
  let timeoutId: ReturnType<typeof setTimeout>;
  
  return (...args: Parameters<T>) => {
    clearTimeout(timeoutId);
    timeoutId = setTimeout(() => fn(...args), delay);
  };
}
```

---

## Setup

### package.json

```json
{
  "name": "codegraph-ui",
  "private": true,
  "version": "0.1.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "@tanstack/react-query": "^5.0.0",
    "lucide-react": "^0.300.0",
    "react": "^18.2.0",
    "react-dom": "^18.2.0"
  },
  "devDependencies": {
    "@types/react": "^18.2.0",
    "@types/react-dom": "^18.2.0",
    "@vitejs/plugin-react": "^4.0.0",
    "autoprefixer": "^10.4.0",
    "postcss": "^8.4.0",
    "tailwindcss": "^3.4.0",
    "typescript": "^5.0.0",
    "vite": "^5.0.0"
  }
}
```

### vite.config.ts

```typescript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  server: {
    port: 5173,
    proxy: {
      '/api': {
        target: 'http://localhost:8000',
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/api/, ''),
      },
    },
  },
});
```

### tailwind.config.js

```javascript
/** @type {import('tailwindcss').Config} */
export default {
  content: ['./index.html', './src/**/*.{js,ts,jsx,tsx}'],
  darkMode: 'media',
  theme: {
    extend: {},
  },
  plugins: [],
};
```

---

## Running

```bash
cd ui/app

# Install
npm install

# Start dev server
npm run dev

# Open http://localhost:5173
```

Make sure the API server is running on port 8000.

---

## Future Enhancements

1. **Relationship Graph View** — Use React Flow to visualize call chains as an interactive graph
2. **Call Path Finder** — UI to find and visualize paths between two entities
3. **Code Diff View** — Show changes when comparing versions
4. **Keyboard Navigation** — Arrow keys to navigate tree, Cmd+K for search
5. **Breadcrumbs** — Show navigation path (File → Class → Function)
6. **Syntax Highlighting** — Use Prism or Shiki for code preview
