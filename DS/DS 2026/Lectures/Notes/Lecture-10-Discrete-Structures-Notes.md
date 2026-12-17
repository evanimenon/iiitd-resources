# Discrete Structures — Lecture 10 (Sept 12) — Strong Mathematical Induction

> **Note:** Reconstructed from board photos where the professor alternates writing between the left and right half of the board rather than filling one side at a time. Fragments from both sides have been merged into a single continuous proof per theorem.

---

## 1. Theorem 1 — $(n^2 - 1)$ is Divisible by 8 for Every Odd Positive Integer $n$

**Statement:** For every odd positive integer $n$, $(n^2 - 1)$ is divisible by 8.

Odd positive integers: $1, 3, 5, 7, 9, \dots$, i.e., $n = 2k - 1$.

**Proof:** We induct not directly on $n$, but on **$k$, the index of the odd number** (i.e., $n$ is the $k$-th odd positive integer, $n = 2k-1$).

**Basis Step:** $n$ is the first positive odd number. Then $n = 1$.
Hence, $n^2 - 1 = 0$, which is divisible by 8. Therefore, the basis step holds true.

**Induction Hypothesis:** Assume that the statement holds true for the $k$-th odd positive integer, i.e., for $n = 2k - 1$:
$$(2k-1)^2 - 1 = 8\ell \quad \text{for some integer } \ell$$

**Induction Step:** $n$ is the $(k+1)$-th odd positive integer. Then $n = 2k+1$.

$$n^2 - 1 = (2k+1)^2 - 1 = 4k^2 + 4k + 1 - 1 = 4k^2 + 4k$$

Rewrite $4k^2 + 4k$ in terms of the induction hypothesis:
$$4k^2 + 4k = (4k^2 - 4k) + 8k = (2k-1)^2 - 1 + 8k$$

**Idea:** Prove by induction on the $n$-th odd positive integer's index.

By the induction hypothesis, $(2k-1)^2 - 1$ is divisible by 8 — i.e., there exists an integer $\ell$ such that $(2k-1)^2 - 1 = 8\ell$.

Substituting:
$$(2k+1)^2 - 1 = 8\ell + 8k = 8(\ell + k)$$

Hence, $(2k+1)^2 - 1$ is divisible by 8. $\blacksquare$

---

## 2. Principle of Strong Mathematical Induction — General Framework

**Statement:** For every positive integer $n$, $P(n)$ holds true.

**Basis Step:** Prove that the statement holds true for $n = 1, n = 2, n = 3, n = 4$ (more than one base case is necessary, most of the time).

**Induction Hypothesis:** The statement $P(n)$ holds true for **all** positive integers $n = 1, n = 2, \dots, n = k$, i.e., $P(1) \land P(2) \land \cdots \land P(k)$ holds true.

**Induction Step:** Prove that the statement holds true (i.e., $P(k+1)$) assuming the induction hypothesis.

---

## 3. Theorem 2 — Postage Stamp Problem (Strong Induction Example)

**Statement:** Every amount of postage of 12 cents or more can be formed using 4-cent and 5-cent stamps.

**Proof:**

**Basis Step:** (multiple base cases, since we'll need to subtract 4 later)
- $n = 12$: $12 = 4 \times 3$
- $n = 13$: $13 = 4 \times 2 + 5 \times 1$
- $n = 14$: $14 = 4 \times 1 + 5 \times 2$
- $n = 15$: $15 = 5 \times 3$

**Induction Hypothesis:** For some positive integer $k \ge 15$, every postage of $12, 13, 14, 15, \dots, k$ cents can be formed using 4-cent and 5-cent stamps.

**Induction Step:** Consider a postage with $(k+1)$ cents.

Note that $k + 1 = 16$ or $(k+1) > 16$ (since $k \ge 15$). So:
$$k + 1 - 4 = k - 3 \ge 13$$

Then, a postage of $k - 3$ cents can be formed using 4-cent and 5-cent stamps — this follows because $k - 3 \ge 12$, and due to **strong mathematical induction**, every postage of $n$ cents with $n = 12, 13, 14, 15, \dots, k$ can be formed using 4-cent and 5-cent stamps (this is exactly where strong induction is needed — we use the hypothesis for a value, $k-3$, that may be much smaller than $k$, not just the immediately preceding case).

So there exist integers $p, q \ge 0$ such that:
$$k - 3 = 4p + 5q$$

Then observe that:
$$k + 1 = 4(p+1) + 5q$$

Hence, a postage of $(k+1)$ cents can be formed using 4-cent and 5-cent stamps. $\blacksquare$

---

## 4. Theorem 3 — A Finite Set with $n$ Elements has $2^n$ Subsets

**Statement:** For every non-negative integer $n$, a finite set with $n$ elements has $2^n$ subsets.

**Background — Cardinality:** If $A$ is a finite set, $|A|$ denotes the number of elements in $A$ — the **cardinality** of $A$. If $|A| = n$, then $|\mathcal{P}(A)| = 2^n$.

**Example:** $A = \{a, b, c, d\}$. Then $\mathcal{P}(A)$ has $16 = 2^4$ elements.

**Proof:** By induction on the number of elements.

**Basis:** $n = 0$. Note that $\emptyset$ has only one subset, which is $\{\emptyset\}$. Hence, the statement holds true.

**Induction Hypothesis:** Suppose that the statement holds true for some non-negative integer $n = k$.

**Induction Step:** Consider a set $B$ with $k+1$ elements. Note that $B \ne \emptyset$. We choose an arbitrary element $x \in B$.

Note that $B - \{x\}$ has exactly $k$ elements. Due to the induction hypothesis, $B - \{x\}$ has $2^k$ subsets.

In addition, every subset of $B - \{x\}$ is also a subset of $B$ (since if $X \subseteq Y$ and $Y \subseteq Z$, then $X \subseteq Z$; here $Y = B - \{x\} \subseteq B = Z$). Hence, there are $2^k$ subsets of $B - \{x\}$ that are also subsets of $B$ — i.e., $2^k$ subsets of $B$ that do **not** contain $x$.

Now consider a set $A = A' \cup \{x\}$ such that $A' \subseteq B - \{x\}$. Note that there are $2^k$ such subsets $A$ (one for each choice of $A' \subseteq B-\{x\}$) — i.e., $2^k$ subsets of $B$ that **do** contain $x$.

Hence, there are $2^k$ (containing $x$) $+ 2^k$ (not containing $x$) $= 2^{k+1}$ subsets of $B$. $\blacksquare$

---

## 5. Theorem 4 — For Every Non-negative Integer $n$, $n < 2^n$

**Statement:** For every non-negative integer $n$, $n < 2^n$.

**Proof:**

**Base Case:** $n = 0$. Then $2^0 = 1 > 0$. Hence, the statement is true.

**Induction Hypothesis:** Suppose that the statement holds true for some non-negative integer $k$: $k < 2^k$.

**Induction Step:** $n = k+1$.
$$2^{k+1} = 2^k + 2^k$$

We know $2^k > k$ (induction hypothesis). Also, for every non-negative integer $k$, $2^k \ge 1$ (from first principle).

Hence:
$$2^{k+1} = 2^k + 2^k > k + 1$$

(since $2^k > k$ contributes more than $k$, and the second $2^k \ge 1$ contributes at least $1$, together exceeding $k+1$)

$$= k + 1$$

Therefore, the statement is true for every non-negative integer. $\blacksquare$
