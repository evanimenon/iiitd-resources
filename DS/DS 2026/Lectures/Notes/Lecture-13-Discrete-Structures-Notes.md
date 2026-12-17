# Discrete Structures — Lecture 13 (Oct 7) — Set Theory-II: Cardinality and Countable Sets

> **Note:** Class was taught on the board (no scribbles). Reconstructed from board photos; the page order was checked and is consistent. Reading: Rosen's book, Chapter 2, Sections 2.6.1 and 2.6.2.
> Statements proved: (i) the set of all odd positive integers is countable; (ii) the set of all integers is countable; (iii) a subset of a countable set is countable. Exercise left for you: $\mathbb{N} \times \mathbb{N}$ is countable.

---

## 1. Preliminaries

**Natural numbers:** $\mathbb{N} = \{0, 1, 2, \dots\}$ (includes $0$).

**Well-Ordering Principle:** Every nonempty subset of the natural numbers has a smallest element.

**Injective:** $f: A \to B$ is injective if for every $x, y \in A$: if $x \ne y$, then $f(x) \ne f(y)$.

**Surjective:** $f: A \to B$ is surjective if for every $y \in B$, there exists $x \in A$ such that $f(x) = y$.

**Bijective:** injective and surjective (each proof below shows both parts).

---

## 2. Cardinality and Countability — Definitions

**Equinumerous:** Two sets $A$ and $B$ are **equinumerous** if there exists a bijective function $f: A \to B$ (or equivalently, a bijective function $f: B \to A$).
Equinumerous $\equiv$ **same cardinality**. ($|X| = k$ denotes the cardinality of $X$.)

**Countably infinite set:** An infinite set $B$ is **countably infinite** if there exists a bijective function $f: \mathbb{N} \to B$ (or $f: B \to \mathbb{N}$), i.e., $|B| = |\mathbb{N}|$.

**Countable set:** A set is **countable** if it is finite or countably infinite.

**Uncountable set:** A set is **uncountable** if it is not countable.

---

## 3. Lemma 1 — The Set of All Odd Positive Integers is Countable

Let $B = \{1, 3, 5, \dots\}$ denote the set of all odd positive integers.

**Proof:** Define $f: \mathbb{N} \to B$ by
$$f(n) = 2n + 1$$

**Injective:** Consider $x, y \in \mathbb{N}$ such that $x \ne y$. Then $f(x) = 2x+1$ and $f(y) = 2y+1$. As $x \ne y$, $2x + 1 \ne 2y + 1$. Hence $f(x) \ne f(y)$. Therefore, $f$ is injective.

**Surjective:** Consider $y \in B$. Then $y$ is odd and $y > 0$. Then there exists $k \in \mathbb{Z}$ such that $y = 2k + 1$. As $y > 0$, $y - 1 = 2k \ge 0$. Hence $k \ge 0$. In particular, $f(k) = y$. Hence $f$ is a surjective function.

Therefore, $f$ is a bijection and $B$ is countably infinite. Hence, $B$ is countable. $\blacksquare$

---

## 4. Lemma 2 — The Set of All Integers is Countable

**Proof:** Define $f: \mathbb{N} \to \mathbb{Z}$ as follows:
$$f(x) = \begin{cases} \dfrac{x}{2} & \text{if } x \text{ is even} \\[3mm] -\dfrac{x+1}{2} & \text{if } x \text{ is odd (otherwise)} \end{cases}$$

*Idea (board diagram):* the evens $0, 2, 4, 6, \dots$ map to $0, 1, 2, 3, \dots$, and the odds $1, 3, 5, 7, 9, \dots$ map to $-1, -2, -3, -4, \dots$

**Injective:** Consider two numbers $x, y$ such that $x \ne y$.

- **Case (i):** $x$ and $y$ are both even. Then $\dfrac{x}{2} \ne \dfrac{y}{2}$. Hence $f(x) \ne f(y)$.
- **Case (ii):** $x$ and $y$ are both odd. Then $-\dfrac{x+1}{2} \ne -\dfrac{y+1}{2}$. Then $f(x) \ne f(y)$.
- **Case (iii):** $x$ is odd and $y$ is even (the other way round is symmetric). Then $\dfrac{y}{2} \ne -\dfrac{x+1}{2}$. Hence $f(x) \ne f(y)$. *(Reason: $y/2 \ge 0$ while $-(x+1)/2 \le -1$.)*

Hence, $f$ is injective.

**Surjective:** Consider $d \in \mathbb{Z}$.

- **Case (i):** $d \ge 0$. Then $f(2d) = d$.
- **Case (ii):** $d < 0$. Consider $b = -d$, so $b > 0$. Then
$$f(2b - 1) = -\frac{(2b-1) + 1}{2} = -b = d$$

In both cases, there exists an element $p \in \mathbb{N}$ such that $f(p) = d$. Hence, $f$ is surjective.

Therefore, $f$ is bijective, proving that $\mathbb{Z}$ is a countable set. $\blacksquare$

---

## 5. Lemma 3 — A Subset of a Countable Set is Countable

**Lemma:** If $X$ is countable and $B \subseteq X$, then $B$ is countable.

**Proof:**

**Case 1:** If $X$ is finite, then $B \subseteq X$ is also finite. Then $B$ is countable.

**Case 2:** Consider the case that $X$ is infinite and $B$ is infinite. *(If $B$ is finite it is countable by definition.)*

Since $X$ is countable, there exists a bijection $f: \mathbb{N} \to X$.

Define:
$$S = \{\, n \in \mathbb{N} \mid f(n) \in B \,\}$$

Note that $S \subseteq \mathbb{N}$. As $S$ is infinite, $S \ne \emptyset$.

Due to the **well-ordering principle**, $S$ has a smallest element. Denote
$$S = \{a_0, a_1, a_2, \dots\}, \qquad a_0 < a_1 < a_2 < \cdots \in \mathbb{N}$$

Define $g: \mathbb{N} \to B$ by:
$$g(k) = f(a_k) \quad \text{for all } k \in \mathbb{N}$$

*(Board diagram: $\mathbb{N}$ on the left, $X$ on the right, with arrows from $\mathbb{N}$ into $X$; the indices $a_0, a_1, a_2, \dots$ are exactly those whose images land on the points marked $B$.)*

**Injectivity of $g$:** Consider $x \ne y$. Then $g(x) = f(a_x)$ and $g(y) = f(a_y)$. As $a_x \ne a_y$ and $f$ is injective, $f(a_x) \ne f(a_y)$. Hence, $g$ is injective.

**Surjectivity of $g$:** Consider $y \in B$. There exists $x \in S$ such that $f(x) = y$, because $f$ is surjective. Observe from $S$ that $x = a_p$ for some $p \in \mathbb{N}$. Then:
$$g(p) = f(a_p) = f(x) = y$$
Hence, $g$ is surjective.

So $g: \mathbb{N} \to B$ is a bijection ($|B| = |\mathbb{N}|$). Hence, $B$ is countably infinite, and therefore countable. $\blacksquare$

*(The closing line of this proof was not in the photos; it follows directly from the definitions in Section 2.)*

---

## 6. Exercise

Prove that $\mathbb{N} \times \mathbb{N}$ is countable.
