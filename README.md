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
