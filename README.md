# The dimension of families of diameter simplices

Siyuan Li · [Paper](main.pdf) · [TeX source](main.tex) · [Checksums](SHA256SUMS)

How many parameters can a regular simplex have if every edge attains the diameter of one compact set? In $\mathbb R^d$, for $2\le k\le d+1$, the sharp upper bound for the covering dimension of the family is $d-k+1$ for $k$ vertices. Fixing all but one vertex already attains the bound.

* [Theorem 1](main.pdf#page=1) gives all nonempty cases in Euclidean space and on spheres, including quotients by vertex permutations. On a sphere of dimension $d$ the maximum for $k\le d+1$ rises by one at the circumradius $R_k=\sqrt{(k-1)/(2k)}$. For $k=d+2$ this is the only possible radius.
* [Theorem 2](main.pdf#page=2) controls nearly unit simplices in a set of diameter at most one at any prescribed resolution. The edge tolerance is uniform over the sets. The conclusion uses small open covers respecting all vertex permutations.
* [Corollary 6](main.pdf#page=5) bounds the genus of a free action whose orbits admit a continuous near-diameter placement. For the threefold scalar action on $S^3$ no such placement exists in $\mathbb R^4$ at sufficiently small loss.
* [Theorem 7](main.pdf#page=5) tests arbitrary placements of finite nets. For the threefold example every such placement in four dimensions with diameter at most one and every edge of length at least $1-c$ must have squared enclosing radius greater than $1/3+c$, for some uniform $c>0$.
* [Proposition 8](main.pdf#page=6) gives a comparison when the dimension can grow. The same fine nets need six colours and admit injective placements with unit edges, diameter one and squared radius tending to $1/3$.

The interpolation argument alone does not exclude placements with both large local oscillation and larger radius. **The paper does not settle the four-dimensional Borsuk problem.**

## Background and authorship

The slicing proof is included. For context see [Cantor manifolds](https://arxiv.org/abs/0807.3756v1) and the [coarea inequality](https://arxiv.org/abs/2006.00419v2). [Tolmachev](https://opencombgeo.github.io/preprints/diameter-clique-multiplicity-tangent-threshold.pdf) studies the distinct question of unbounded clique matchings. The topology of colours and genus comes from [Bogatyi](https://www.mathnet.ru/eng/fpm277) and [Aarts, Brouwer, Fokkink and Vermeer](https://doi.org/10.1016/S0166-8641(01)00276-0). The graphs and the ordinary net colouring argument are covered by [Martinez-Figueroa](https://arxiv.org/abs/2110.06453v1). See also the related [random sector construction](https://github.com/1337isnot1337/solved-conjectures/blob/55d74eb07527e03d78caaa2adf9e6509bf71940a/results/fractional-chi-boundedness/PROOF.md) of Claude and Cinna Davis. We make no claim of priority.

Siyuan Li organised the project and set the goals and review criteria. Gemini 4 Neon proposed testing the threefold action on the three-sphere with finite nets and random independent sets. OpenAI Codex with GPT models developed the dimension argument, the extensions and the proofs presented here, wrote the paper and conducted the internal reviews. There has been no independent human verification.

## Rebuilding

With Tectonic 0.17.0 and the TeX bundle already cached, verify the files before rebuilding.

~~~sh
sha256sum -c SHA256SUMS
SOURCE_DATE_EPOCH=1798720549 tectonic --untrusted --only-cached main.tex
~~~
