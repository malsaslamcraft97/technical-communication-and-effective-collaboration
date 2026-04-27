# BLUF — Bottom Line Up Front: Writing Practice

**BLUF** is a communication principle from military writing: state your conclusion or request first, then provide the supporting context. The opposite of how most engineers naturally communicate.

**The anti-pattern (burying the lead):**

> "So I was looking at the login flow, and I noticed that we're making three separate API calls on mount, and each one triggers a re-render, and I ran a profiler and the TTI was around 4 seconds on a mid-range device, so I was thinking we might want to..."

**BLUF version:**

> "The login page is loading too slowly (~4s TTI). Root cause: three sequential API calls on mount. Proposal: consolidate into one call. Happy to spike it."

---

## Exercise 1 — Bug Report in Slack

**Scenario:** You found a critical bug in production. A selector is returning stale data after a Zustand store reset.

### ❌ Burying the Lead

> "Hey, so I was testing the logout flow this afternoon and noticed something weird — after a user logs out and logs back in, the dashboard was still showing the previous user's data. I dug into it and it seems like the Zustand store reset isn't clearing the derived selector cache... or maybe the component isn't re-subscribing? Not 100% sure. Might be worth looking into."

### ✅ BLUF Version

> **Bug (P1): Dashboard shows stale data after logout/login.**  
> After re-authentication, the dashboard renders the previous user's data. Root cause: Zustand store is being reset, but components subscribed via stale closures aren't re-subscribing. Needs a fix before the next release. I can take it — just flagging for visibility.

---

## Exercise 2 — PR Description

**Scenario:** You refactored the filter state from local `useState` to a Zustand store so filters persist across route changes.

### ❌ Burying the Lead

> "In this PR I moved the filter state because I noticed that when users navigated away from the list view and came back, their filters were reset. I looked at a few options like lifting state up or using URL params, but ultimately I went with Zustand since we're already using it and it seemed like the cleanest approach. I also updated the tests..."

### ✅ BLUF Version

> **Persists filter state across navigation using Zustand.**  
> Previously, filters reset on every route change. Moved filter state from local `useState` to the global store. Filters now survive navigation. Tests updated. No API changes.

---

## Exercise 3 — Technical Update in a Team Meeting

**Scenario:** You're giving a quick update on a performance investigation.

### ❌ Burying the Lead

> "So I spent most of yesterday profiling the dashboard. I tried a few different things — I looked at the React DevTools, ran a Lighthouse audit, and also checked the network tab. There were a few issues I found. One was with the bundle size, another with some unnecessary re-renders, and also a slow API call. I think we can improve things..."

### ✅ BLUF Version

> "Dashboard performance has 3 fixable bottlenecks: unnecessary re-renders on filter change, a 400KB unoptimised bundle, and a single slow API call (1.2s). I have fixes scoped for all three. ETA: 2 days. Want me to prioritise any one of these first?"

---

## Exercise 4 — Escalation Message

**Scenario:** The deploy pipeline is broken and blocking the whole team.

### ❌ Burying the Lead

> "Hey not sure if you're aware but the pipeline seems to be having some issues. I tried to push a fix earlier and it failed. I checked with a couple of teammates and they're also seeing failures. It might be related to the Node version change from last week? Or maybe a dependency issue? Not totally sure."

### ✅ BLUF Version

> **Pipeline is broken — blocking all deploys.**  
> Every CI run is failing with a Node version mismatch since the v20 upgrade. Affects the whole team. Needs immediate attention. I've rolled back my branch; someone with infra access should look at the `.nvmrc` or the CI config.

---

## Key Rules

1. **Lead with the conclusion, not the journey.** Your reader/listener should know the point within the first sentence.
2. **One sentence summary, then support.** Think: headline → article, not article → headline.
3. **Include ask or next step.** A BLUF without a clear action item is still incomplete.
4. **Calibrate detail to audience.** A Slack message needs less context than a written doc. An async message needs more than a verbal update.
