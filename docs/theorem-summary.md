# Theorem summary

This note summarizes the main mathematical statements from the paper.

## Setup

Let

```text
R = Z/nZ
V = R^d
```

and let a truthful tool implement one fixed but unknown linear map

```text
M in End_R(V).
```

A reachable history

```text
H = ((x_i, b_i))_{i=1}^t
```

satisfies `b_i = M x_i` for some full map `M`.

The queried inputs span

```text
X_H = <x_1, ..., x_t>.
```

The receipts determine a partial map

```text
phi_H : X_H -> V
```

by linearity.

Let

```text
C_H = { A in End_R(V) : A|_{X_H} = phi_H }.
```

## Receipt acceptance

A proposed receipt `(x,b)` is accepted when

```text
there exists A in C_H such that A(x) = b.
```

The paper proves:

> Two reachable histories have identical acceptance decisions for every
> admissible future receipt if and only if their ledger states `(X_H, phi_H)`
> are equal.

Therefore, every pair of unequal ledger states has a one-receipt separator.

## Merge

Two histories admit one shared completion exactly when

```text
phi_H = phi_K on X_H intersect X_K.
```

When this condition holds, the joined state is the glued partial map on

```text
X_H + X_K.
```

## Release of universal invertibility

Let `r` be the product of the distinct primes dividing `n`, and define the socle

```text
S = Soc(V) = (n/r)V.
```

Every completion in `C_H` is invertible exactly when:

1. `S` is contained in `X_H`, and
2. the restriction `phi_H|_S` is an automorphism of `S`.

This is the paper's key example showing that a stronger logical permission can
sometimes depend on less retained information than exact future-receipt
acceptance.

## Proof ingredients

The full proof uses:

- Chinese remainder decomposition,
- Smith coordinates over `Z/p^e Z`,
- extension of submodule homomorphisms,
- gluing on domain overlaps,
- and the fact that invertibility is detected on the socle.

See the paper appendix for the complete argument.
