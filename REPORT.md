# Report: Complete Resolution of Conjectures 3 and 4 of arXiv:2610.22248

## 1. Target Problem and Literature Audit

- **Source paper**: I. Kaygorodov, C. Martín González, and A. Viruel, *Evolution algebras: a survey of results and a list of open problems*, `arXiv:2610.22248` (October 2026).
- **Resolved conjectures**:
  - **Conjecture 3 (`c:maxperfect`)**: Over $\mathbb{C}$, the maximal order of $\operatorname{Aut}(A)$ for a perfect $n$-dimensional evolution algebra is $`\max\{\prod_l (l(2^l-1))^{m_l} m_l! : \sum_l l m_l = n\}`$, i.e. $1, 6, 21, 72, 155, 1296$ for $n = 1, \dots, 6$ and $n!$ for $n \ge 7$.
  - **Conjecture 4 (`c:maxsimple`)**: Over $\mathbb{C}$, the maximal order of $\operatorname{Aut}(A)$ for a simple $n$-dimensional evolution algebra is $\max\{n!,\; n(2^n-1)\}$.
- **Exclusions respected**: Distinct from Conjecture 5, Conjecture 8, Question 10, Question 31, and the two subquestions in `sec:questions`.
- **Literature audit (through December 2026)**: Prior work bounded only the diagonal subgroup $|\mathbf{D}| \le 2^n - 1$ (Sriwongsa–Zou) and verified Conjectures 3 and 4 only for $n \le 4$ by computer enumeration (`arXiv:2610.22248`, Section 4). No prior proof or disproof of Conjecture 3 or Conjecture 4 existed through December 2026.

## 2. Mathematical Proof Summary

### Step 1: Elduque–Labra Monomiality and Exact Sequence
For any perfect $n$-dimensional evolution algebra $A$ over an arbitrary field $K$ (meaning its structure matrix $\omega$ is invertible):
- Every automorphism $\varphi \in \operatorname{Aut}(A)$ is monomial in the natural basis: $`\varphi(e_i) = t_i e_{\sigma(i)}`$ with $`t_i \in K^\times`$, $\sigma \in \operatorname{Aut}(\Gamma(\omega))$, and $`t_i^2 \omega_{\sigma(i),\sigma(j)} = t_j \omega_{i,j}`$ (`monomial_of_aut`).
- Hence $|\operatorname{Aut}(A)| \le |\operatorname{Aut}(\Gamma(\omega))| \cdot |\mathbf{D}(K)|$ (`evoAut_cardLe_mul`), where $`\mathbf{D}(K) = \{t \in (K^\times)^n : \omega_{ij} \ne 0 \implies t_j = t_i^2\}`$.

### Step 2: Balance-Coloring Tradeoff for Indecomposable (Weakly Connected) Perfect Algebras
Let $A$ be a weakly connected perfect $n$-dimensional evolution algebra ($n \ge 1$).
- Because $\omega$ is invertible, every vertex has out-degree $\ge 1$, so $\Gamma(\omega)$ contains a directed cycle, hence a closed walk of positive net weight (`exists_pos_closed_walk`).
- Let $h \ge 1$ be the **balance** of $\Gamma(\omega)$: the greatest common divisor of the net weights (forward edges minus backward edges) of all closed undirected walks (`exists_balance`).
- **Diagonal bound**: Fix a base vertex $`v_0`$. Any $t \in \mathbf{D}(K)$ is uniquely determined by $`t_{v_0}`$, and every closed walk of net weight $w > 0$ forces $`t_{v_0}^{2^w - 1} = 1`$. Since $`\gcd_w (2^w - 1) = 2^{\gcd_w w} - 1 = 2^h - 1`$ and $X^{2^h - 1} - 1$ has at most $2^h - 1$ roots in any field $K$ (`pow_eq_one_roots_cardLe`), we obtain $|\mathbf{D}(K)| \le 2^h - 1$.
- **Graph automorphism bound**: The net weight modulo $h$ of a walk from $`v_0`$ to $v$ defines a canonical $h$-coloring $\mathrm{col} : V \to \mathbb{Z}/h\mathbb{Z}$ preserved up to cyclic shift by $\operatorname{Aut}(\Gamma(\omega))$. Moreover, the invertibility of $\omega$ gives a cycle cover (a permutation $\pi$ with $`\omega_{i,\pi(i)} \ne 0`$), which maps each color class $`V_r`$ bijectively onto $`V_{r+1 \bmod h}`$. Therefore all $h$ color classes have the **exact same cardinality** $k = n / h \ge 1$, so $n = h k$ and
  $$|\operatorname{Aut}(\Gamma(\omega))| \le h \cdot (k!)^h.$$
- **Combinatorial inequality (`indec_bound`)**: For all $h, k \ge 1$ with $n = hk$,
  $$(2^h - 1) \cdot h \cdot (k!)^h \le \max\{n!,\; n(2^n - 1)\}.$$
  (Equality holds at $k = 1$ giving $n(2^n-1)$, and for $h \ge 2, k \ge 2$ one proves $(2^h - 1) h (k!)^h \le (hk)!$ by induction on $h$.)
- This yields $|\operatorname{Aut}(A)| \le \max\{n!,\; n(2^n - 1)\}$ for every weakly connected perfect evolution algebra over **any** field $K$ (`indec_perfect_aut_cardLe`), and in particular for every simple evolution algebra (`simple_aut_cardLe`), since simple implies perfect and strongly connected (`simple_implies_perfect_and_sc`).

### Step 3: Weakly Connected Decomposition for General Perfect Algebras
For an arbitrary perfect $n$-dimensional evolution algebra $A$ over any field $K$:
- Decompose $\Gamma(\omega)$ into weakly connected components; let $`m_l`$ be the number of components of size $l$ ($1 \le l \le n$), so $`\sum_{l=1}^n l m_l = n`$.
- Because $\omega$ is block-diagonal across weakly connected components, each component restriction $`A|_C`$ is itself a weakly connected perfect evolution algebra of dimension $l$, so $`|\operatorname{Aut}(A|_C)| \le g(l) := \max\{l!,\; l(2^l - 1)\}`$.
- Any isomorphism between two components $`C_1, C_2`$ of size $l$ is determined up to $`\operatorname{Aut}(A|_{C_1})`$ (`evoIso_cardLe_aut`). Encoding each $\varphi \in \operatorname{Aut}(A)$ by the component permutations $`\pi_l \in S_{m_l}`$ and the component isomorphisms yields
  $$|\operatorname{Aut}(A)| \le \prod_{l=1}^n g(l)^{m_l} m_l! = \mathrm{partProdMax}(m, n).$$
- By exact combinatorial absorption (`tail_absorb`, `five_tuple_bound`, `partProdMax_le_maxPerfectVal`), for every multiplicity function $m$ with $`\sum_{l=1}^n l m_l = n`$,
  $$\prod_{l=1}^n g(l)^{m_l} m_l! \le \mathrm{maxPerfectVal}(n),$$
  establishing `perfect_aut_cardLe` over **every** field $K$.

### Step 4: Exact Attainment and Formula Identity
- **Cyclic algebra** `cycOmega n` ($`e_i^2 = e_{(i+1) \bmod n}`$): Simple for all $n \ge 1$; whenever $K$ has a primitive $(2^n - 1)$-th root of unity, $|\operatorname{Aut}(\mathrm{cycOmega}\ n)| = n(2^n - 1)$ (`cycOmega_simple`, `cycOmega_aut_cardGe`).
- **Complete-graph symmetric algebra** `symOmega n` ($`e_i^2 = 2 e_i + \sum_{j \ne i} e_j`$): Simple for all $n \ge 1$ when $\operatorname{char}(K) = 0$, with $|\operatorname{Aut}(\mathrm{symOmega}\ n)| \ge n!$ (`symOmega_simple`, `symOmega_aut_cardGe`).
- **Wreath-product direct sums** `directSumPow m ω`: For any $l$-dimensional perfect algebra $\omega$, $A^{\oplus m}$ is perfect with $|\operatorname{Aut}(A^{\oplus m})| \ge |\operatorname{Aut}(A)|^m m!$ (`directSumPow_perfect`, `directSumPow_aut_cardGe`).
- Together these attain:
  - `maxSimpleBound n` for all $n \ge 1$ (`conjecture4_max_simple`);
  - `maxPerfectVal n` for all $n \ge 1$ via $`C_1, C_2, C_3, C_2^{\oplus 2}, C_5, C_2^{\oplus 3}`$, and $`C_1^{\oplus n}`$ ($n \ge 7$) (`conjecture3_max_perfect`);
  - Exact identity between `maxPerfectVal n` and $`\max\{\prod_l (l(2^l - 1))^{m_l} m_l! : \sum_l l m_l = n\}`$ (`maxPerfectVal_eq_sup`).

## 3. Lean 4 Formalization Audit

- **File**: `Solution.lean` (5,274 lines, standalone pure Lean 4 `v4.36.0`, `Init`-only, zero external imports).
- **Compilation**: Exit code `0`, zero warnings, zero errors.
- **Axioms** (verified via `#print axioms`):
  - `EvoMaxAut.conjecture3_max_perfect`: `[propext, Classical.choice, Quot.sound]`
  - `EvoMaxAut.conjecture4_max_simple`: `[propext, Classical.choice, Quot.sound]`
  - `EvoMaxAut.perfect_aut_cardLe`: `[propext, Classical.choice, Quot.sound]`
  - `EvoMaxAut.simple_aut_cardLe`: `[propext, Classical.choice, Quot.sound]`
  - `EvoMaxAut.maxPerfectVal_eq_sup`: `[propext, Classical.choice, Quot.sound]`
- **Independent Python verification (`verify_all.py`)**: All hygiene, arithmetic, exhaustive digraph ($n = 1, 2, 3$), and Lean 4 compilation/axiom checks pass.
