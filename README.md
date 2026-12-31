# Diameter simplices and finite nets

Siyuan Li · [Dimension paper](main.pdf) · [TeX](main.tex) · [Hom complex paper](hom.pdf) · [TeX](hom.tex) · [Checksums](SHA256SUMS)

**Can all edges be arbitrarily close to unit length in four dimensions?** Take a finite net on the unit three-sphere in $\mathbb C^2$ with chordal distance and form the graph below using multiplication by $e^{2\pi i/3}$. Both papers study placements of this graph with image diameter at most one in $\mathbb R^4$.

* [Theorem 7](main.pdf#page=5) in the first paper gives necessary conditions. For a fixed $c>0$, if every edge has length at least $1-c$, then the squared enclosing radius exceeds $1/3+c$ and there are two centres whose closed net balls intersect but whose images are more than $c$ apart.
* [Corollary 2](hom.pdf#page=2) in the second paper gives a negative answer. Some edge is shorter than $1-\delta$ for a uniform $\delta>0$, even allowing large jumps and imposing no extra radius bound. [Section 7](hom.pdf#page=9) transfers the loss to specific high-girth graphs built from these nets. No claim is made for arbitrary six-chromatic graphs.

Why does the second argument need more than interpolation? In a regular unit four-simplex, the midpoints of disjoint edges are only $1/\sqrt2$ apart although every distance between their endpoints is one. The second paper [keeps the variance](hom.pdf#page=2) as well as the mean.

**Common hypotheses.** A group of order $k$ acts freely by isometries on a nonempty compact metric space. Assume that $d+1$ open sets, each meeting every orbit at most once, cannot cover it. The closed $\eta$-balls of the finite net cover the space, and $0<2\eta$ is smaller than the minimum displacement over all points and all nonidentity group elements. Join two centres exactly when some nonidentity group element sends one to a point at distance at most $2\eta$ from the other. Placements have diameter at most one in $\mathbb R^d$.

The first test applies for $2\le k\le d+1$, with $(k-1)/(2k)$ in place of $1/3$ and $c$ depending only on $d,k$. The second applies for $k=d-1$ and $d\ge4$, with $\delta$ depending only on $d$. [Proposition 8](main.pdf#page=6) explains why fixing the dimension matters.

## The dimension of families of diameter simplices

How many parameters can a regular simplex have if every edge attains the diameter of one compact set? In $\mathbb R^d$, for $2\le k\le d+1$, the sharp upper bound for the covering dimension of the family is $d-k+1$ for $k$ vertices. Fixing all but one vertex already attains the bound.

* [Theorem 1](main.pdf#page=1) gives all nonempty cases in Euclidean space and on spheres, including quotients by vertex permutations. On a sphere of dimension $d$ the maximum for $k\le d+1$ rises by one at the circumradius $R_k=\sqrt{(k-1)/(2k)}$. For $k=d+2$ this is the only possible radius.
* [Theorem 2](main.pdf#page=2) controls nearly unit simplices in a set of diameter at most one at any prescribed resolution. The edge tolerance is uniform over the sets. The conclusion uses small open covers respecting all vertex permutations.
* [Corollary 6](main.pdf#page=5) bounds the genus of a free action whose orbits admit a continuous near-diameter placement. For the threefold scalar action on $S^3$ no such placement exists in $\mathbb R^4$ at sufficiently small loss.
* [Theorem 7](main.pdf#page=5) tests arbitrary placements of finite nets. For the threefold example every such placement in four dimensions with diameter at most one and every edge of length at least $1-c$ must have squared enclosing radius greater than $1/3+c$, for some uniform $c>0$.
* [Proposition 8](main.pdf#page=6) gives a comparison when the dimension can grow. The same fine nets need six colours and admit injective placements with unit edges, diameter one and squared radius tending to $1/3$.

The interpolation argument alone does not exclude placements with both large local oscillation and larger radius. **The paper does not settle the four-dimensional Borsuk problem.**

### Background and authorship

The slicing proof is included. For context see [Cantor manifolds](https://arxiv.org/abs/0807.3756v1) and the [coarea inequality](https://arxiv.org/abs/2006.00419v2). [Tolmachev](https://opencombgeo.github.io/preprints/diameter-clique-multiplicity-tangent-threshold.pdf) studies the distinct question of unbounded clique matchings. The topology of colours and genus comes from [Bogatyi](https://www.mathnet.ru/eng/fpm277) and [Aarts, Brouwer, Fokkink and Vermeer](https://doi.org/10.1016/S0166-8641(01)00276-0). The graphs and the ordinary net colouring argument are covered by [Martinez-Figueroa](https://arxiv.org/abs/2110.06453v1). See also the related [random sector construction](https://github.com/1337isnot1337/solved-conjectures/blob/55d74eb07527e03d78caaa2adf9e6509bf71940a/results/fractional-chi-boundedness/PROOF.md) of Claude and Cinna Davis. We make no claim of priority.

Siyuan Li organised the project and set the goals and review criteria. Gemini 4 Neon proposed testing the threefold action on the three-sphere with finite nets and random independent sets. OpenAI Codex with GPT models developed the dimension argument, the extensions and the proofs presented here, wrote the paper and conducted the internal reviews. There has been no independent human verification.

## The Hom complex of near-diameter simplices of codimension two

[Paper (PDF)](hom.pdf) · [LaTeX source](hom.tex)

Take any finite $\eta$-net on $S^3\subset\mathbb C^2$ in chordal distance, with $0<2\eta<\sqrt3$. Join two points when multiplying one by $e^{2\pi i/3}$ brings it within $2\eta$ of the other. **Every placement of diameter at most one in four dimensions has an edge shorter than $1-\delta$**, for a single $\delta>0$ independent of the net. Vertices may coincide and nearby vertices may be sent far apart. The proof gives no numerical value of $\delta$.

[Theorem 1](hom.pdf#page=1) treats the full complex $\operatorname{Hom}(K_{d-1},G)$ for $d\ge4$, with no additional bound on distances within a slot. [Corollary 2](hom.pdf#page=2) applies to finite nets of free isometric actions of groups of order $d-1$ with open colour number above $d+1$. [Section 7](hom.pdf#page=9) transfers the four-dimensional loss to six-chromatic graphs of bounded degree and arbitrarily large girth. The equivariant map gives a necessary condition for near-diameter placement. It does not produce a colouring or settle the four-dimensional Borsuk problem.

To rebuild offline with Tectonic 0.17.0 and its TeX files cached, run `SOURCE_DATE_EPOCH=1798720860 tectonic --only-cached --untrusted --keep-logs hom.tex` in a POSIX shell. The timestamp is a build constant.

Siyuan Li organised the project and set its goals and review criteria. Google Antigravity with Gemini 4 Neon proposed the threefold orbit and finite-net test. OpenAI Codex with GPT models developed the proofs, wrote the paper and conducted the internal reviews. There has been no independent human verification. No priority claim is made.

## Rebuilding

With Tectonic 0.17.0 and the TeX bundle already cached, verify the files before rebuilding.

~~~sh
sha256sum -c SHA256SUMS
SOURCE_DATE_EPOCH=1798720549 tectonic --untrusted --only-cached main.tex
SOURCE_DATE_EPOCH=1798720860 tectonic --only-cached --untrusted hom.tex
~~~
