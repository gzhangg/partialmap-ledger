# Controlled study

The workshop paper reports a controlled illustration comparing five retained
state policies:

1. transcript replay
2. PartialMap Ledger
3. input-only source profile
4. recency cache
5. six-counter additive hash sketch

## Evaluation families

The reported held-out evaluation includes:

- `(Z/4Z)^2`
- `(Z/8Z)^2`
- `(Z/5Z)^3`
- unseen `(Z/9Z)^2`

## Decisions

For each of the three decisions—

- acceptance
- merge
- invertibility release

—the study contains 520 valid and 520 invalid held-out actions.

Total:

```text
3 tasks x (520 valid + 520 invalid) = 3,120 held-out actions.
```

## Split protocol

A stable BLAKE2b hash assigns hidden maps to ten map-disjoint folds.

- folds 0–5: decoder fitting
- folds 6–7: reserved
- folds 8–9: held out

The reported lossy baselines use fixed ExtraTrees decoders.

## Interpretation

The experiments are an illustration of the theorem's qualitative failure modes,
not a proof of the theorem and not an information-theoretic lower bound on all
possible summaries.

Transcript replay and the PartialMap Ledger agree with the exact labels across
all 3,120 held-out arrival-order actions.

The source-only profile, recency cache, and hash sketch make both false allows
and false blocks.

## Code status

The original experiment source code is not included in the archived materials
currently available for this repository. It should be added here only when the
actual implementation used for the reported results is available.
