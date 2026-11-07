# PartialMap Ledger: When Mathematical Agents May Reuse Tool Receipts

**Gianna Zhang · 2026**

**To appear at the NeurIPS 2026 Workshop on Mathematical Reasoning and AI**

[Paper](paper/PartialMap_Ledger_When_Mathematical_Agents_May_Reuse_Tool_Receipts.pdf)

Mathematical agents often cache outputs from external tools and reuse them later.
But if that history is compressed, preserving individually correct answers does
not necessarily preserve what the agent is justified in doing next.

This project studies that problem in a transparent algebraic setting and
introduces the **PartialMap Ledger**: the partial input-to-output rule determined
by the tool receipts seen so far.

The central question is:

> **What information must a mathematical agent preserve from earlier tool calls
> so that later reuse remains logically justified?**

---

## Setting

A truthful tool implements one fixed but unknown linear map

```text
M : V -> V
```

on

```text
V = (Z/nZ)^d.
```

Each tool call on input `x` returns a receipt

```text
(x, b),  where b = Mx.
```

A reachable history of receipts determines:

- `X_H`: the span of previously queried inputs, and
- `phi_H`: the partial input-to-output map already forced by those receipts.

The pair

```text
(X_H, phi_H)
```

is the **PartialMap Ledger**.

---

## Main result

The paper separates three later decisions an agent may need to make:

1. **Accept a receipt**  
   Is a proposed new receipt compatible with at least one full linear map
   consistent with the history?

2. **Merge histories**  
   Can two histories be explained by one shared full linear map?

3. **Release an invertibility claim**  
   Is every full linear map consistent with the history invertible?

### Exact receipt acceptance

For arbitrary admissible future receipts, two reachable histories have exactly
the same acceptance behavior **if and only if** their PartialMap Ledger states
are equal.

Equivalently:

> **Any two unequal ledger states can be separated by one admissible future
> receipt.**

This gives an exact residual-state characterization for future receipt
acceptance.

### Exact merge test

Two histories admit a shared completion exactly when their partial rules agree
on the overlap of their domains.

### Universal invertibility release

A stronger logical conclusion does not necessarily require a richer memory
state. Universal invertibility can be decided from the action induced on the
socle once the relevant socle is covered.

This creates an important distinction:

> **Logical strength and memory requirement need not increase together.**

---

## Controlled illustration

The paper also includes a controlled study of **3,120 held-out actions** across

- `(Z/4Z)^2`
- `(Z/8Z)^2`
- `(Z/5Z)^3`
- an unseen `(Z/9Z)^2` family

for three tasks:

- receipt acceptance
- history merge
- invertibility release

Five retained-state policies are compared:

- transcript replay
- PartialMap Ledger
- input-only source profile
- recency cache
- six-counter additive hash sketch

Transcript replay and the PartialMap Ledger agree with the exact labels on all
3,120 held-out actions.

The declared lossy policy–decoder pairs make both false allows and false blocks.
These experiments are intended as an **illustration of failure modes**, not as
an information-theoretic lower bound on all possible compressed summaries.

---

## Why this matters for mathematical agents

A cached tool output may be individually correct while still failing to preserve
the relationships needed for a later action.

In a mathematical reasoning workflow, an agent may:

- reuse a cached tool answer,
- combine evidence from two branches,
- or promote local evidence into a stronger global claim.

The PartialMap Ledger isolates a principle for such reuse:

> **Preserving true outputs is different from preserving the relational
> authority those outputs confer on later actions.**

The current theorem applies only to a deliberately narrow linear setting, where
the required state can be characterized exactly. It is not claimed as a direct
model of generic LLMs or deployed theorem provers.

---

## Repository structure

```text
partialmap-ledger/
├── README.md
├── LICENSE
├── CITATION.cff
├── paper/
│   └── PartialMap_Ledger_When_Mathematical_Agents_May_Reuse_Tool_Receipts.pdf
├── docs/
│   ├── theorem-summary.md
│   └── implementation-notes.md
└── experiments/
    └── README.md
```

At this stage, the public repository documents the paper and its exact claims.
The original experimental implementation is not included in the materials
currently archived here; code should be added only when the actual implementation
used for the reported study is available.

---

## Scope

The model assumes:

- one fixed truthful linear tool,
- a finite free `Z/nZ`-module,
- reachable histories,
- and exact algebraic semantics for acceptance, merge, and release.

The work does **not** claim:

- that every compressed memory must fail,
- that the reported learned-baseline errors are information-theoretic lower
  bounds,
- or that the theorem directly models generic language models, solvers, or
  deployed theorem provers.

Its purpose is to isolate a reusable decision principle in a setting where
necessity and sufficiency can be proved exactly.

---

## Paper

The current workshop paper is available in [`paper/`](paper/).

---

## License

Repository documentation is released under the MIT License.
