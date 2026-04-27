# Code Review Communication — Constructive Feedback Examples

Good code review feedback is specific, actionable, and separates the code from the person. It also distinguishes between blocking issues, suggestions, and personal preference.

A useful label system:
- **[blocking]** — must be addressed before merge (correctness, security, performance)
- **[suggestion]** — worth considering, but not required
- **[nit]** — minor style/preference, take it or leave it
- **[question]** — genuinely curious, not necessarily a problem

---

## Example 1 — Unnecessary Re-renders (React)

```jsx
// Code under review
function UserList({ users }) {
  return (
    <div>
      {users.map((user) => (
        <UserCard key={user.id} user={user} onClick={() => handleSelect(user.id)} />
      ))}
    </div>
  );
}
```

### ❌ Poor Feedback
> "This is going to cause performance issues. You shouldn't create functions inside render. Did you even think about memoization?"

Problems: vague ("performance issues"), assumes bad intent, no solution offered, condescending tone.

### ✅ Constructive Feedback
> **[suggestion]** The inline arrow function `() => handleSelect(user.id)` creates a new function reference on every render, which means `UserCard` will always see a new `onClick` prop even if nothing changed. If `UserCard` is wrapped in `React.memo`, this defeats the memoization.  
>
> Worth wrapping `handleSelect` in `useCallback`, or extracting an `onSelect` prop to pass down. Depends on how often this list re-renders — if it's rare, it may not matter in practice. What does the parent component look like?

---

## Example 2 — Missing Error Handling (API Call)

```js
// Code under review
async function fetchUser(id) {
  const res = await fetch(`/api/users/${id}`);
  const data = await res.json();
  return data;
}
```

### ❌ Poor Feedback
> "No error handling. This will break."

Problems: states the obvious without explaining what breaks or how to fix it. Doesn't indicate severity.

### ✅ Constructive Feedback
> **[blocking]** If the request fails (network error, 4xx/5xx), `res.json()` will either throw or return an error response that gets silently treated as valid data. This can cause subtle bugs downstream — components rendering with `undefined` fields or, worse, showing stale/incorrect data.
>
> Suggest:
> ```js
> async function fetchUser(id) {
>   const res = await fetch(`/api/users/${id}`);
>   if (!res.ok) throw new Error(`Failed to fetch user: ${res.status}`);
>   return res.json();
> }
> ```
> Then the caller can handle the error explicitly (try/catch or React Query's `onError`). Happy to discuss the error boundary strategy if you want to align on how we handle this across the app.

---

## Example 3 — Naming & Readability

```js
// Code under review
const x = users.filter(u => u.s === 'active').map(u => u.id);
```

### ❌ Poor Feedback
> "Bad variable names. Make it readable."

Problems: no specifics, no example of what "readable" looks like, comes across as dismissive.

### ✅ Constructive Feedback
> **[nit]** `x`, `u`, and `s` are hard to parse at a glance, especially as the logic grows. Something like:
> ```js
> const activeUserIds = users
>   .filter((user) => user.status === 'active')
>   .map((user) => user.id);
> ```
> ...reads as a sentence. Small change, but it pays off in diffs and debugging six months from now. Totally your call.

---

## Example 4 — Zustand Store Design

```js
// Code under review
const useStore = create((set) => ({
  user: null,
  posts: [],
  comments: [],
  filters: {},
  modal: { open: false, type: null },
  sidebar: { collapsed: false },
  setUser: (user) => set({ user }),
  setPosts: (posts) => set({ posts }),
  // ...12 more setters
}));
```

### ❌ Poor Feedback
> "This store is a mess. Split it up."

Problems: no explanation of why it's a problem, no guidance on how to split it, dismissive.

### ✅ Constructive Feedback
> **[suggestion]** One large store with unrelated domains in the same slice can become hard to maintain — changes to `modal` state shouldn't live next to `posts` data, and it makes it harder to reason about what's global vs local.
>
> Something to consider: splitting by concern into separate `create()` stores (e.g., `useAuthStore`, `usePostStore`, `useUIStore`). Zustand makes this easy since there's no single root store requirement.
>
> That said — if the app is small and this is unlikely to grow, keeping it flat is a totally valid tradeoff. Just worth being intentional about it. What's your thinking on the scope of this store long-term?

---

## Example 5 — Giving Positive Feedback (Often Forgotten)

Code review isn't just for catching problems. Specific positive feedback reinforces good patterns.

### ❌ Generic Praise
> "LGTM 👍"

### ✅ Specific Positive Feedback
> Really clean use of `useSyncExternalStore` here — makes the subscription logic explicit and concurrency-safe. Also appreciated the early return pattern in the selector; keeps the happy path easy to follow. Approving.

---

## Principles Summary

| Principle | Why It Matters |
|---|---|
| Label severity | Reviewer and author both know what's blocking vs optional |
| Show, don't just tell | A code example makes feedback immediately actionable |
| Explain the *why* | "This causes X" is more useful than "don't do this" |
| Ask questions, don't assume | "What's the intent here?" invites dialogue |
| Acknowledge good work | Reinforces patterns you want to see more of |
| Separate the code from the person | "This function is hard to follow" not "you made this confusing" |
