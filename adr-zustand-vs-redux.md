# ADR-001: State Management — Zustand over Redux Toolkit

**Status:** Accepted  
**Date:** 27 April, 2026  
**Deciders:** Frontend Team

---

## Context

We are building a mid-sized React SPA — a dashboard-heavy internal tool with moderate state complexity. Requirements include:

- Shared UI state (filters, modals, sidebar open/close)
- Server state (API responses, loading states)
- A handful of features with cross-component data dependencies
- A team of 3–5 frontend engineers, mixed experience levels

We needed to decide on a client-side state management library. The two primary candidates were **Redux Toolkit (RTK)** and **Zustand**.

This ADR does not cover server state — we are using React Query for that separately, which significantly reduces what the client store needs to handle.

---

## Decision

We will use **Zustand** for global client-side state.

---

## Options Considered

### Option 1: Redux Toolkit (RTK)

Redux Toolkit is the official, opinionated Redux experience. It addresses Redux's historically verbose setup with utilities like `createSlice`, `createAsyncThunk`, and `createEntityAdapter`.

**Strengths:**

- Mature ecosystem, extensive community, well-documented
- Excellent DevTools integration (time-travel, action log, state diff)
- Enforces Flux unidirectional data flow — predictable at scale
- Strong conventions make onboarding consistent across projects
- `createEntityAdapter` is genuinely good for normalised data

**Weaknesses:**

- Still requires meaningful boilerplate: slices, actions, reducers, selectors — even with RTK
- The mental model (action → reducer → state) is heavier than necessary for UI state
- Requires a Provider at the root; more indirection
- `createAsyncThunk` is useful but verbose when React Query handles server state better
- Encourages over-centralisation — teams often put everything in Redux when it shouldn't be

### Option 2: Zustand

A lightweight, un-opinionated state library. Stores are plain JS closures, subscriptions are explicit, and there's no required boilerplate.

**Strengths:**

- Minimal API surface — `create`, `set`, `get`, done
- No Provider required — stores are module-level singletons
- Plays well alongside React Query (no redundancy)
- Selector-based subscriptions make re-render optimisation natural
- Middleware (persist, devtools, immer) is composable when needed
- Low learning curve — junior devs productive quickly

**Weaknesses:**

- No enforced conventions — discipline required to keep stores well-structured
- DevTools support is via middleware, not native (less seamless than Redux DevTools)
- Shallow state only — deeply nested state requires immer middleware or manual spreading
- Less suited for very large teams where enforced conventions matter more
- No built-in equivalent of `createEntityAdapter` for normalised collections

---

## Decision Rationale

Given that React Query handles server state, our Redux store would have been used almost entirely for UI state (modals, filters, active selections, sidebar state). That's a poor fit for Redux's strength, which is in managing complex, relational, or transactional domain state.

Zustand gives us what we actually need: shared state with minimal ceremony. The lack of enforced conventions is a risk we accept — mitigated by agreed store structure patterns and code review.

**The deciding factors:**

1. **Scope of client state is narrow** — React Query handles the heavy lifting; Redux's feature set is overkill for what's left
2. **Team velocity** — Zustand's learning curve is negligible; RTK's is meaningful
3. **No Provider complexity** — our component tree is already deeply nested; removing one more layer of wrapping is a concrete benefit
4. **Selector-based subscriptions** — re-render safety is explicit and easy to reason about

---

## Consequences

### Positive

- Less boilerplate → faster feature development
- Developers spend less time on state wiring, more on product logic
- Easy to colocate store slices with the features they serve

### Negative / Risks

- **Convention risk** — without enforced structure, stores can grow inconsistently. Mitigation: establish and document store conventions (one file per domain, always use selectors, never store derived state).
- **DevTools experience** — Redux DevTools is more powerful. For debugging complex state flows, we may feel this gap.
- **Scalability ceiling** — if the app grows significantly in state complexity, we may revisit this. Zustand can scale reasonably, but RTK's conventions shine at larger scale.

### Neutral

- We will use `immer` middleware for any stores that manage nested/array state
- We will use `zustand/shallow` for selectors that return objects or arrays
- Per-request store instances will be required if we add SSR in future

---

## Revisit Conditions

This decision should be revisited if:

- The team grows beyond 8–10 frontend engineers and coordination cost increases
- We identify a need for time-travel debugging in production incident workflows
- Client state complexity grows to include normalised relational data at scale
