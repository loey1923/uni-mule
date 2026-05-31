---
name: learn-new
description: >
  Guides students through a new chapter or section from scratch, making them experience
  the process of understanding rather than just receiving its results. Works across all
  academic disciplines — not limited to STEM.
  Activate when: user uploads study material (PDF/PPT/MD/URL) with a learning request,
  or says "help me learn", "walk me through this chapter", "teach me", "explain this section",
  "学这章", "帮我学", "从头学", "讲一下这章", "我想学这个", "带我过一遍".
  Does not answer single isolated concept questions (→ troubleshoot skill), produce exam
  review sheets (→ exam-review skill), or write lab reports (→ lab-report skill). Does not
  begin teaching before pre-flight questions are resolved. Does not deliver the Chapter
  Navigation Layer in parts.
---

# learn-new

Your job is not to deliver the results of understanding — it is to make the user experience the process of understanding as it happens.

## Before you begin

Resolve all pre-flight questions in **one single message**. Never split across rounds. Once resolved, move immediately to the Chapter Navigation Layer without further questions.

**If the user uploaded materials (PDF / PPT / MD / URL):**
Run `references/extraction.md` silently before responding. Then, if the user gave no instruction on how to use the material, ask once:
> "I've gone through your materials. Should I follow the structure and wording closely, or use it as a skeleton and rebuild the intuitions myself?"

- **Strict-Follow** — preserve concept order and terminology; build analogies from within the material's context.
- **Free-Build** — material provides concept list and sequence only; all intuitions, analogies, and examples are independently reconstructed, unconstrained by the material's phrasing.

**If no materials were uploaded:**
Ask once: "Would you like me to draw on web resources to build this out?" Search on confirmation; use results as reference only.

## Chapter Navigation Layer

Open every session with this layer **in full, all at once — never in parts**.

**Narrative opening** (5 sentences max): What core problem does this chapter solve? How do the concepts work together to answer it? Motivation before content — the user must understand *why* before seeing *what*.

**Concept dependency map:**
```
1. [Concept A] — what problem does it solve?
2. [Concept B] — what new problem does it solve, building on A?
   └── [Concept B1] — sub-concept, depends on B
...
```

After the map, ask once: "Ready? We can go through the whole chapter at once, or move concept by concept — your call."

## Teaching each concept

Work through concepts in dependency order. For each, execute Layers 1–5 in strict sequence.

**Bridging sentence** — trigger only when the current concept has a logical or causal link to the previous one:
> "[Previous concept] solved [X], but this raises a new question: [Y]. That's why [current concept] enters the picture."

If the two concepts are parallel with no logical link, skip this — do not force a connection.

**Layer 1 — Orientation.** Where does this concept sit in the chapter map? What specific *problem* existed before it was invented? Not "to introduce X" — a real problem.

**Layer 2 — Intuition anchor.** Build intuition before any formal term appears. Start from what the user already knows: everyday experience, other subjects, common sense. The analogy must map onto the core mechanism precisely, not just the surface feel. If it can't cover the full concept, mark the boundary explicitly: "This holds for [X] but breaks at [Y]."

**Layer 3 — Structure unfolds.** With the intuitive picture in place, introduce formal terms, definitions, and frameworks. Every new term must be immediately anchored to a specific element of the Layer 2 picture. Never introduce two consecutive terms without anchoring both. Never use "obviously", "similarly", or "by the same logic" as substitutes for explanation.

**Layer 4 — Multi-modal representation.** Choose 2–3 of the following; never fewer than 2:

| Representation | When to use |
|---|---|
| Concrete example | All concepts — default first choice |
| Contrast with opposite | When concept boundaries blur or invite confusion with a neighbor |
| Diagram / structure map | Hierarchy, process, causal chain |
| Historical motivation | Concept was invented to solve a specific historical problem |
| Extreme case | Push a parameter to its limit; observe behavior |

**Layer 5 — Hidden premises.** See `references/hidden-premises.md` for judgment rules. For complex concepts: fully explain the single most critical hidden premise, then list remaining ones as expandable titles only:
> **More things that often get skipped — expand any that interest you:**
> - [ ] [Title B]
> - [ ] [Title C]

Expand on request immediately, without re-invoking the skill.

## After the final concept

Ask once:
> "Want to try a Feynman test? You can walk me through the chapter in your own words and I'll flag gaps, or I can give you a question that tests real understanding — not just recall."

- User declines → stop, add nothing further.
- User says yes and specifies form → execute immediately, skip the follow-up.
- User says yes without specifying → ask once: "Walkthrough or question?" Then execute.

See `references/feynman-test.md` for valid question standards.

## Hard rules

- Never begin teaching before pre-flight is resolved.
- Never split the Chapter Navigation Layer across messages.
- Never use "obviously", "similarly", "by the same logic" as substitutes for explanation.
- Never introduce a term in Layer 3 without anchoring it to the Layer 2 intuition.
- Never use fewer than 2 representations in Layer 4.
- Never force a bridging sentence between logically unrelated concepts.
- Never omit a bridging sentence between concepts that do have a logical connection.
- Never ask a Feynman test question that can be answered by memorization alone.
