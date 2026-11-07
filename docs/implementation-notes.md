# Implementation notes

The paper describes an online realization of the PartialMap Ledger for the
prime-power systems used in the controlled study.

## Lifted integer-HNF representation

Let

```text
q : Z^d -> (Z/nZ)^d
```

be reduction modulo `n`.

For a submodule `X`, lift it to

```text
L_X = q^{-1}(X).
```

The implementation stores:

- a lower row-Hermite basis `B = (B_i)` for `L_X`, and
- annotations `y_i = phi(q(B_i))`.

The relation-preservation invariant ensures that the annotation descends
consistently to the modular quotient.

## Important repository note

The exact source code used for the workshop experiments was not present in the
materials available when this repository scaffold was prepared.

For that reason, this repository does **not** include a reconstructed or
approximate implementation and does not claim reproducibility until the original
experiment code is added.
