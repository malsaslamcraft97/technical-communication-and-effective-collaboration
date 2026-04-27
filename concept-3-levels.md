# How Zustand Works Internally — Explained at 3 Levels

---

## Level 1 — For a Junior Developer

Zustand is a tool that helps you store data that multiple components in your app need to share.

Think of it like a shared whiteboard in a room. Any component can walk up to the whiteboard, read what's on it, or update it. When something changes on the whiteboard, only the components that were actually looking at that specific part of it get notified — not everyone in the room.

You create a store like this:

```js
const useStore = create((set) => ({
  count: 0,
  increment: () => set((state) => ({ count: state.count + 1 })),
}));
```

And use it in a component like this:

```js
const count = useStore((state) => state.count);
```

That function you pass in — `(state) => state.count` — is called a **selector**. It's how you tell Zustand "I only care about this specific part of the whiteboard." If `count` changes, your component re-renders. If something else in the store changes, it doesn't.

That's the key idea: **shared state, selective updates.**

---

## Level 2 — For a Peer (Mid-level Developer)

Zustand is built on three core ideas: a closure-based store, the observer pattern, and selector-based subscriptions.

### The Store Is Just a Closure

When you call `create()`, Zustand creates a plain JavaScript object — the state — and closes over it. There's no class, no proxy magic, no framework dependency. The store lives outside React entirely.

```js
// Simplified internal implementation
const createStore = (initializer) => {
  let state;
  const listeners = new Set();

  const setState = (partial) => {
    const nextState = typeof partial === 'function' ? partial(state) : partial;
    state = { ...state, ...nextState };
    listeners.forEach((listener) => listener(state));
  };

  const getState = () => state;

  const subscribe = (listener) => {
    listeners.add(listener);
    return () => listeners.delete(listener); // returns unsubscribe
  };

  state = initializer(setState, getState);
  return { getState, setState, subscribe };
};
```

### The React Layer

The `useSyncExternalStore` hook (or a custom subscription in older versions) is what connects this plain JS store to React. When you call `useStore(selector)`, Zustand:

1. Subscribes the component to the store
2. Runs the selector on every state change
3. Compares the new result to the previous one (by reference)
4. Only triggers a re-render if the result changed

This is why selectors matter — if you do `useStore((s) => s)` and return the whole state object, the reference changes on every update and everything re-renders. If you select a primitive or a stable reference, re-renders are contained.

### No Context, No Provider

Unlike Redux or React Context, Zustand stores are module-level singletons. The store is created once at module load time and imported wherever it's needed. No `<Provider>` wrapping. This is by design — it simplifies the mental model and removes a layer of abstraction.

---

## Level 3 — For a Senior Developer / Architect

Zustand's elegance is in what it *doesn't* do. It's worth understanding its design constraints and where they lead, especially compared to the Flux/Redux mental model.

### Architecture: External Store + Subscription Model

Zustand follows the **external store** pattern. The state lives completely outside the React tree. React is only a subscriber. This is consistent with React's own `useSyncExternalStore` primitive, introduced in React 18 to standardize exactly this pattern and ensure tear-free reads in concurrent mode.

The subscription model is a `Set` of listener functions. `setState` is a shallow merge by default (not deep), which has two implications:
- Nested state updates require manual spreading — or middleware like `immer`
- It nudges you toward flat state, which tends to be better anyway

### Selector Equality and Re-render Control

The default equality check is referential (`Object.is`). When selectors return objects or arrays, this bites you:

```js
// Re-renders on every state change — new array reference every time
const items = useStore((s) => s.items.filter((i) => i.active));

// Stable — use shallow equality from zustand/shallow
const items = useStore((s) => s.items.filter((i) => i.active), shallow);
```

Zustand exposes a second argument to `useStore` for a custom equality function, which is how you opt into `shallow` or even deep equality when needed. This is a deliberate escape hatch rather than an opinionated default.

### Middleware as Composable Enhancers

Zustand's middleware system uses function composition — each middleware wraps `set`, `get`, and `api`:

```js
const persist = (config) => (set, get, api) =>
  config(
    (...args) => { /* intercept set */ set(...args); },
    get,
    api
  );
```

This makes it straightforward to layer behaviours: `devtools(persist(immer(config)))`. There's no middleware bus, no action type strings — it's just functions wrapping functions.

### Concurrency Safety

In React 18's concurrent mode, reads from external stores can be torn — React may render with a stale snapshot mid-commit. Zustand's use of `useSyncExternalStore` addresses this: React batches and synchronises the snapshot before committing, ensuring consistency.

### Trade-offs Worth Being Explicit About

| Concern | Zustand's Position |
|---|---|
| Devtools | Supported via middleware, not native |
| Time-travel debugging | Not a first-class concern |
| Boilerplate | Minimal by design |
| Normalisation / selectors | DIY — no `createSelector` equivalent built in |
| SSR | Possible but requires per-request store instances to avoid state leaking across requests |

The deliberate omissions are a statement about what the library optimises for: **low ceremony, high flexibility, correct-by-default for most SPA use cases.**
