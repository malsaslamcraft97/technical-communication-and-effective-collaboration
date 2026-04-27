# Day 10 — Communication & Collaboration Skills

> **Focus:** Becoming a more effective technical communicator — at the right level of abstraction, with clarity, and with professional presence.

---

## Files in This Repo

| File                                                   | What It Covers                                       |
| ------------------------------------------------------ | ---------------------------------------------------- |
| [`concept-3-levels.md`](./concept-3-levels.md)         | How Zustand works internally — explained at 3 levels |
| [`adr-zustand-vs-redux.md`](./adr-zustand-vs-redux.md) | Architecture Decision Record: Zustand vs Redux       |
| [`bluf-examples.md`](./bluf-examples.md)               | BLUF (Bottom Line Up Front) writing practice         |
| [`code-review-feedback.md`](./code-review-feedback.md) | Constructive vs poor code review feedback examples   |
| [`diagrams/`](./diagrams/)                             | System diagrams with proper abstractions             |

---

## Frameworks Practiced

### Pause → Think → Articulate

Before responding in a technical discussion, the habit is:

1. **Pause** — resist the urge to fill silence immediately
2. **Think** — what is the core of what they're asking? what level are they at?
3. **Articulate** — lead with the answer, not the reasoning

### BLUF — Bottom Line Up Front

Military-originated communication principle: state the conclusion first, then support it. The opposite of how most engineers naturally communicate ("so I was looking at the code and noticed X, then Y, and that led me to think...").

See [`bluf-examples.md`](./bluf-examples.md) for practice exercises.

### Disagree and Commit vs Push for Alignment

Two valid responses to disagreement in a team setting:

- **Push for alignment** when: the decision is early-stage, reversible, and your objection is substantive
- **Disagree and commit** when: the decision is made, the team has context you trust, and blocking creates more cost than the disagreement is worth

Example scenario: Team decides to use Redux in a new project. You believe Zustand is the right call.

**Push for alignment (early stage):**

> "Before we lock this in — I've worked with both and I think Zustand would reduce our boilerplate significantly here. Can we do a quick comparison before committing?"

**Disagree and commit (decision made):**

> "I'd have gone with Zustand, but I understand the reasoning around ecosystem familiarity. I'm fully in — let me take the first Redux slice to get us started."

---

## Active Listening & Clarifying Questions

The habit: before answering a technical question, ask one clarifying question to confirm scope.

**Instead of:** immediately explaining how Zustand works  
**Try:** "Are you asking about the API surface, or more about what happens under the hood?"

This prevents over-explaining, under-explaining, or explaining the wrong thing entirely.

---

## Professional Presence

- **Punctuality** — being on time signals respect for others' time; it's a form of communication
- **Acknowledgment** — if you receive a message or request, acknowledge receipt even if you can't act on it yet ("Got it, I'll look into this by EOD")
- **Follow-through** — closing the loop is as important as the initial communication

---

## Interview Reflection

### Wee bit of Communication gaps I noticed

1. **Overwhelming explanation** — In technical rounds, I tended to explain few things few times in details that were intended for a specific answers. Pausing to ask "how deep do you want me to go?" would've helped to channelize and improve overall answer.

2. **Burying the lead** — When explaining design decisions, I gave the reasoning before the conclusion. BLUF would improve this significantly.

3. **Not signposting transitions** — When moving from one part of an answer to another, I didn't signal it clearly ("Now looking at the read path..." vs just continuing). It makes it harder for the interviewer to follow.

### What I'd do differently

- Open with a 1-sentence summary before diving into any explanation
- Explicitly confirm the audience level before going deep
- Use signposting language to structure longer answers
