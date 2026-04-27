# System Diagram — How Zustand Works Internally

## Zustand Data Flow

![Zustand Data Flow](./diagrams/zustand-create-design.png)

## setState Flow (What Happens When You Update State)

```
Component calls set({ count: 1 })
          │
          ▼
  setState() merges into state
  state = { ...state, count: 1 }
          │
          ▼
  Notify all listeners
  listeners.forEach(fn => fn(state))
          │
          ▼
  Each subscriber runs selector
  e.g. (s) => s.count
          │
          ▼
  Compare result to previous (Object.is)
          │
     ┌────┴─────┐
     │          │
  Changed?    Same?
     │          │
     ▼          ▼
  Re-render   Skip
```

## Middleware Composition

Middleware wraps the `set` / `get` / `api` surface. Each layer intercepts and can enhance behaviour before passing through.

```
create(
  devtools(        ← layer 3: logs to Redux DevTools
    persist(       ← layer 2: syncs to localStorage
      immer(       ← layer 1: enables mutable-style state updates
        (set) => ({
          count: 0,
          increment: () => set(s => { s.count++ }) // immer draft
        })
      )
    )
  )
)
```

Call order on `set()`:

```
devtools.set → persist.set → immer.set → actual state update
```

## Abstraction Levels

| Layer                  | What It Is           | Who Cares              |
| ---------------------- | -------------------- | ---------------------- |
| `create()` API         | The public interface | Application developers |
| Closure + listener Set | The store internals  | Library contributors   |
| `useSyncExternalStore` | The React bridge     | Framework integrators  |
| Middleware stack       | Composable enhancers | Feature authors        |

---

> **Note:** A visual version of the data flow diagram is best drawn in [Excalidraw](https://excalidraw.com). Export as PNG and place in this folder. This markdown version serves as the written reference.
