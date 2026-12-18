# Proposed space bounds for directed planar reachability

Given two vertices $s$ and $t$ in a planar digraph with $n$ vertices, how much memory does a deterministic algorithm need to decide whether $s$ can reach $t$? These four drafts study that question for general planar digraphs and for planar directed acyclic graphs (DAGs).

**Open for independent review.** The drafts were prepared with assistance from OpenAI's ChatGPT. The proofs have not been peer reviewed. We welcome [questions, corrections and counterexamples](https://github.com/ronakbhadra/New-Space-Complexity-Upper-bounds-for-Reachability-in-Planar-Graphs/issues/new).

## Claimed bounds and proof drafts

Let $L = \lceil \log_2(n+2) \rceil$. Each row gives the time and space bounds claimed for the same run. The read-only input need not include a planar embedding or, for DAGs, a topological order.

| Proof draft | Input graph | Work space (bits) | Running time |
| --- | --- | --- | --- |
| [Theorem 1.1 (PDF)](./planar_reachability_11.pdf) | Planar digraph | $O_{\varepsilon}(n^{\varepsilon})$ | $n^{O_{\varepsilon}(1)}$ |
| [Theorem 1.2 (PDF)](./planar_reachability_12.pdf) | Planar digraph | $O(L^2/\log L)$ | $n^{O(L/\log L)}$ |
| [Theorem 2.1 (PDF)](./planar_dag_reachability_21.pdf) | Planar DAG | $O_{\varepsilon}(L^{1+\varepsilon})$ | $n^{O_{\varepsilon}(1)}$ |
| [Theorem 2.2 (PDF)](./planar_dag_reachability_22.pdf) | Planar DAG | $L \cdot 2^{O(\sqrt{\log L})}$ | $n^{2^{O(\sqrt{\log L})}}$ |

**Polynomial time.** Theorems 1.1 and 2.1 each give a proposed algorithm for every fixed $\varepsilon > 0$. The exponent of the running time may depend on $\varepsilon$. Theorem 1.1 also claims that the algorithm computes the minimum number of arcs on a path from $s$ to $t$, returning $\infty$ if no path exists.

**Smaller space bounds.** Theorems 1.2 and 2.2 allow quasipolynomial time. Theorem 1.2 covers graphs with directed cycles. For DAGs, Theorem 2.2 proposes a single algorithm whose space bound is $o((\log n)^{1+\delta})$ for every fixed $\delta > 0$. This requires a separate argument because the constants in Theorem 2.1 can depend on $\varepsilon$.

## How to review the proofs

We welcome reviews of individual steps, especially the following.

- **Theorem 1.1, Lemmas 4.1 and 5.1.** Does every extra vertex introduced during separator reconstruction have an exact distance label? After the last exit, does the relevant search prefix lie in one small component?
- **Theorem 1.2, Lemma 5.2 and Section 11.** Can the algorithm reconstruct overlapping cuts in $O(L)$ bits? Does equation (15) account for every call to an earlier round?
- **Theorem 2.1, Sections 9, 11.2 and 12.1.** After the partition is chosen, does each local operation make at most $B^{O(1)}$ calls to the preceding round, even when a boundary is long? Here $B$ is the scale parameter of the partition.
- **Theorem 2.2, Section 13.** When a recursive call pauses to request an input symbol, do equations (8) and (9) count all the memory held by suspended calls?

Please [open a GitHub issue](https://github.com/ronakbhadra/New-Space-Complexity-Upper-bounds-for-Reachability-in-Planar-Graphs/issues/new) with the theorem number and the relevant page, lemma or equation. If you have a counterexample, a small graph with its directed edges, designated vertices and the step that fails would help others reproduce it. References to related work are also welcome.
