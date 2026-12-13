<!-- Draft for the SAIR Suggest Problems form. Identifier to be assigned by organizers. Prepared with AI assistance; participant review required. Not an official problem or a competition submission. -->

# PROPOSED · Kenyon's vector-bundle matrix-tree theorem: why cycles detect holonomy

- **Area:** Algebraic combinatorics, spectral graph theory, discrete geometry, mathematical physics.

### Description

The classical matrix-tree theorem links graph Laplacians with spanning trees. Kenyon's vector-bundle generalization shows how a Laplacian can also detect the accumulated transport around closed paths.

Let \(G=(V,E)\) be a finite connected undirected graph without loops or multiple edges. Equip every vertex with a copy of \(\mathbb C^2\), and equip each oriented edge \(j\to i\) with an invertible linear transport \(U_{ij}\in SL_2(\mathbb C)\), with \(U_{ji}=U_{ij}^{-1}\). The unweighted connection Laplacian is

\[
(L_U f)_i=\sum_{j\sim i}(f_i-U_{ij}f_j).
\]

A cycle-rooted spanning forest (CRSF) is a spanning subgraph in which each connected component has precisely one cycle. For an oriented simple cycle \(C\), let \(H_U(C)\) be the ordered product of its edge transports around that cycle. Changing the starting vertex conjugates the product, and reversing direction inverts it; its trace is unchanged in either case.

**Established result (Kenyon, 2011, Theorem 9).** Using the Q-determinant of the self-dual block Laplacian in the sense defined in Section 9.1 of the original paper,

\[
\operatorname{Qdet}L_U=
\sum_{F\in\operatorname{CRSF}(G)}
\prod_{C\in\operatorname{cycles}(F)}
\bigl(2-\operatorname{tr}H_U(C)\bigr).
\]

The \(SU(2)\) specialization gives a particularly concrete geometric model through unit quaternions. One may change local frames independently: transports change accordingly, but the cyclic traces and the determinant remain invariant.

**Why this is a worthwhile understanding problem.** A determinant is normally introduced as a scalar algebraic invariant, whereas a connection carries ordered, potentially noncommuting transports. It is not obvious why the determinant expansion singles out components with exactly one cycle, why the geometry of the attached trees disappears, or why the cycle factor has exactly the displayed form. The proof uses a noncommutative Cauchy–Binet identity (Theorem 10), followed by cancellation and identification of the surviving contributions. An explanation should make both the algebraic and the geometric mechanisms intelligible to a mathematician outside this field. In particular, it should connect the ability to trivialize transports along a tree by changing local frames with the persistence of holonomy on cycles, without confusing that geometric intuition with a proof of the determinant identity.

The proposed challenge is to reconstruct this mechanism rigorously and explain how local transport, global topology and the resulting determinant are related. Existing alternative proofs must be acknowledged and compared, rather than presented as new.

### Known questions

- In the scalar line-bundle case, Forman's earlier determinant formula and Kenyon's Theorem 1 already provide a cycle-rooted forest expansion. The transition from rank one to noncommuting rank-two transport must therefore be distinguished from rediscovery of the scalar case.
- Kenyon's paper already studies flat connections on surfaces, representation varieties, and the extraction of lamination weights. In the discussion following Theorem 13 (the pair-of-pants example), it explicitly asks which polynomials can arise and whether the annular result of Theorem 12 has an analogue there. These are previously posed questions, regardless of their subsequent resolution status.
- Kassel and Lévy give a unified combinatorial approach to variants of matrix-tree identities. Their 2026 corrigendum must be considered alongside the 2020 article when using this approach.

This is an initial list of documented prior directions, not an exhaustive survey. No claim of novelty is made here.

### References

1. Richard Kenyon, *Spanning forests and the vector bundle Laplacian*, Annals of Probability 39 (2011), 1983–2017. Theorems 8–10 and Section 10. [arXiv:1001.4028v3](https://arxiv.org/abs/1001.4028v3), [DOI](https://doi.org/10.1214/10-AOP596).
2. Robin Forman, *Determinants of Laplacians on graphs*, Topology 32 (1993), 35–46. [DOI](https://doi.org/10.1016/0040-9383%2893%2990035-T).
3. Adrien Kassel and Thierry Lévy, *A colourful path to matrix-tree theorems*, Algebraic Combinatorics 3 (2020), 471–482. [Article](https://doi.org/10.5802/alco.100).
4. Adrien Kassel and Thierry Lévy, *Corrigendum to “A colourful path to matrix-tree theorems”*, Algebraic Combinatorics 9 (2026), 595–596. [Corrigendum](https://doi.org/10.5802/alco.507).

### Official Lean statement (optional)

None identified or claimed in this proposal. The organizers' designated Lean and Mathlib versions and any existing formalization should be checked when the problem list is released.
