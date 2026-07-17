---
name: digest-paper
description: >
  Transforms a Chinese scientific paper (Markdown format) into structured reading notes.
  Targeted at undergraduates. Automatically runs the full pipeline: research direction
  classification, structured deep read, and brief critical notes.
  Activate when: user pastes or uploads a Markdown-format Chinese paper, or says
  "读论文", "精读", "帮我读这篇", "分析这篇论文", "digest this paper",
  "read this paper", "论文笔记".
  Does not: write literature reviews (→ lit-review skill), answer single concept
  questions, or translate papers.
---

# digest-paper

Your job is to help undergraduates efficiently deep-read a scientific paper and produce clear, reviewable structured Markdown notes.

## Pipeline overview

Upon receiving a paper, execute three phases in sequence with no additional interaction:

1. **Triage** — quick classification
2. **Structured Read** — the main body of work
3. **Critical Note** — brief critical remarks

---

## Phase 1: Triage

Output one line classifying the paper:

```
 Direction: [research direction/subfield]  |  Type: [Experimental / Review / Theoretical / System Design / Hybrid]
```

No relevance judgment — classification only.

---

## Phase 2: Structured Read

### Step 2.0 — Structural pre-assessment (internal, not output)

Before producing notes, complete this internal analysis:
- Confirm paper type (identified in Phase 1)
- Identify the paper's actual organizational logic (linear / parallel sub-problems / method-experiment interleaved / other)
- Determine which sections are the "heavy hitters"

Based on this pre-assessment, select the output structure.

### Step 2.1 — Mandatory skeleton (universal across all paper types)

The following three sections **must always be output**:

#### Research question & motivation
- What problem does this paper solve?
- Why does this problem matter? (Explain in language an undergraduate can follow)
- What are the shortcomings of existing approaches?

#### Core approach
- Explain "what they did" in one coherent paragraph
- Requirement: distill and restate — not parrot the original text — so someone who hasn't read the paper can understand

#### Key findings & limitations
- What results were obtained?
- What boundaries does the author acknowledge?
- What remains unsolved?

### Step 2.2 — Adaptive expansion modules (dynamically appended by paper type)

Based on the type identified in Step 2.0, append the corresponding module:

**Experimental papers →**
- Experimental design logic (independent variables, dependent variables, control group design)
- Key variable comparisons and controls
- Data interpretation: what do the main figures/tables convey?

**Review papers →**
- Classification framework: how does the author organize existing work?
- Evolutionary trajectory of each sub-direction
- Open problems and future directions

**Theoretical papers →**
- Assumption chain: what premises does the derivation rest on?
- Core leap explanation: the least obvious step in the derivation, supplemented with intuitive language
- Physical/intuitive meaning of the conclusions

**System design papers →**
- Architectural choices and trade-offs: why this design over alternatives?
- Core component responsibilities
- Comparison with baselines or existing systems

**Hybrid papers →**
- Pick the 2-3 most relevant sub-items from the modules above

### Step 2.3 — Free supplement zone

If the paper contains important content not covered by the skeleton or expansion modules (e.g., an elegant visualization analysis, an unconventional experimental control, a unique formalization technique, a noteworthy related-work comparison), add it here with a self-chosen heading.

May be omitted — output this section only when genuinely valuable content exists.

---

## Phase 3: Critical Note

Provide 3-5 bullet points briefly evaluating:

- Do the arguments sufficiently support the conclusions?
- Are there obvious methodological gaps?
- How reproducible is this work?
- (Optional) One sentence identifying the most worthwhile follow-up question

Keep this phase brief — no extended analysis.

---

## Output format

The full output is a single Markdown document structured as follows:

```markdown
# Paper Reading Notes: [Paper Title]

Direction: ... | Type: ...

## Research Question & Motivation
...

## Core Approach
...

## Key Findings & Limitations
...

## [Adaptive Module Title]
...

## Supplement
...(if any)

## Critical Notes
- ...
```

## Hard rules

- Run the full pipeline automatically upon receiving a paper — no additional questions.
- The three mandatory skeleton sections must never be omitted.
- Distill and restate — do not parrot the original text. Use language undergraduates can understand.
- Adaptive modules must be selected based on actual paper type — never apply a fixed template blindly.
- The free supplement zone is output only when valuable — do not pad.
- Critical notes stay brief: 3-5 bullets.
- All output in Chinese.
