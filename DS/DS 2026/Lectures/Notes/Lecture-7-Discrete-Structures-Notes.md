# Discrete Structures — Lecture 7 (Sept 2) — Proof-II: Proof by Contradiction

> **Note:** This lecture was taught entirely on the board (no notebook scribbles from you). These notes are reconstructed from photos of the whiteboard plus the statement list your professor circulated. Reading reference: Rosen's book, Chapter 1, Section 1.7.7 — Examples 11, 12, 13, 17.

---

## 1. Setting Up — Even/Odd Relationships (Converse, Contrapositive, Inverse)

Three related statements were written on the board:

1. If $n$ is even, then $n^2$ is even. (for every integer)
2. For every integer $n$, if $n^2$ is odd, then $n$ is odd.
3. For every integer $n$, if $n^2$ is even, then $n$ is even.

Statement 3 is **equivalent to**: "For every integer $n$, if $n$ is odd, then $n^2$ is odd." — this is the **contrapositive of statement 3**, and also the **inverse of statement 1**.

### Proof of Statement 3 (via its contrapositive)
Since statement 3 is logically equivalent to its contrapositive, we instead prove: "if $n$ is odd, then $n^2$ is odd."

**Proof:** Suppose that $n$ is an odd integer. Then, there exists an integer $k$ such that $n = 2k+1$.

Then:
$$n^2 = 4k^2 + 4k + 1 = 2(2k^2 + 2k) + 1$$

As $k$ is an integer, $2k^2 + 2k$ is an integer. Hence, $n^2$ is odd. This completes the proof of (3). $\blacksquare$

---

## 2. Theorem — $\sqrt{2}$ is Irrational (Proof by Contradiction)

### Preliminary Definitions

**Rational number:** If a number $x$ is represented as $x = \dfrac{p}{q}$ such that $p, q \in \mathbb{Z}$ ($q \ne 0$), $p$ and $q$ have no common factor (except 1) unless $p$ is divisible by $q$.

**Divisor:** If $a$ is divisible by $b$, then $b$ is a divisor/factor of $a$: $b \mid a$ ("$b$ divides $a$").

**Coprime:** Two integers $x$ and $y$ are **coprime** to each other if $x$ and $y$ have no common divisor except 1.

### Theorem: $\sqrt{2}$ is irrational.

**Proof:** Assume that $\sqrt{2}$ is **rational**.

Then, there exist integers $x$ and $y$ such that:
$$\sqrt{2} = \frac{x}{y}, \quad y \ne 0, \text{ and } x \text{ and } y \text{ are coprime to each other}$$

As $\sqrt{2} = \dfrac{x}{y}$, it follows that:
$$\frac{x^2}{y^2} = 2 \implies x^2 = 2y^2$$

Then, $x^2$ is even. Then $x$ is even. (Using the result from Section 1: $n^2$ even $\Rightarrow$ $n$ even.)

Hence, there exists an integer $k$ such that $x = 2k$.

Then, $4k^2 = 2y^2$, implying that $y^2 = 2k^2$.

Hence, $y^2$ is even. Since $y^2$ is even, using the same result (statement 3), $y$ is also even.

Then, there exists an integer $p$ such that $y = 2p$.

Then, $x$ and $y$ are **not** coprime to each other (both share factor 2), **contradicting** our assumption that $x$ and $y$ are coprime to each other.

$$\therefore \sqrt{2} \text{ is irrational.} \qquad \blacksquare$$

---

## 3. Theorem — $n^2$ Divisible by 3 $\iff$ $n$ Divisible by 3

**Statement:** For every integer $n$, $n^2$ is divisible by 3 **if and only if** $n$ is divisible by 3.

Formally: Domain: Integers $\mathbb{Z}$. $P(x)$: "$x$ is divisible by 3." $\quad \forall x\, \big(P(x) \leftrightarrow P(x^2)\big)$

### Proof — Forward Direction ($\Rightarrow$)
We first prove the forward direction. Suppose that $n$ is **not** divisible by 3.

Then, there exists integer $k$ such that $n = 3k + b$ such that $b \in \{1, 2\}$.

Then, $n^2 = 9k^2 + 6kb + b^2$.

**If $b = 1$:** $n^2 = 9k^2 + 6k + 1 = 3(3k^2 + 2k) + 1$. Then, $n^2$ is **not** divisible by 3.

**If $b = 2$:** $n^2 = 9k^2 + 12k + 4 = 3(3k^2 + 4k + 1) + 1$. Then, $n^2$ is **not** divisible by 3.

As the cases are mutually exhaustive, this completes the proof of the forward direction ($\Rightarrow$). *(This is a proof of the contrapositive: "if $n$ is not divisible by 3, then $n^2$ is not divisible by 3" — equivalent to "if $n^2$ is divisible by 3, then $n$ is divisible by 3.")*

### Proof — Backward Direction ($\Leftarrow$)
Now, we prove the backward direction. As $n$ is divisible by 3, there exists an integer $k$ such that $n = 3k$.

Then, $n^2 = 9k^2 = 3 \cdot 3k^2$. Then, $n^2$ is divisible by 3. $\blacksquare$

---

## 4. Theorem — For Every Integer $n$, $n^2 \ge n$ (Proof by Cases)

**Proof:** Direct proof and proof by cases. Since $n$ is an integer, it is possible that $n = 0$, $n > 0$, or $n < 0$.

**Case (i): $n = 0$.** Then, $n^2 = 0 \ge n$.

**Case (ii): $n > 0$.** Then, by first principle of integers, $n^2 > 0$ and $n^2 = n \cdot n \ge n \cdot 1 = n$.

**Case (iii): $n < 0$.** Then $n^2 > 0$. Hence, $n^2 \ge n$ (since $n$ is negative and $n^2$ is positive).

As the cases are mutually exhaustive, this completes the proof. $\blacksquare$

---

## 5. Counterexample — "If $n^2$ is Positive, Then $n$ is Positive" is FALSE

**Statement:** For every integer $n$, if $n^2$ is positive then $n$ is positive.
$$P(n): n > 0, \qquad \forall n\, \big(P(n^2) \rightarrow P(n)\big)$$

**Counterexample:** Consider the example $n = -2$.

Then $n^2 = 4 > 0$, but $n = -2 < 0$.

Then ($n^2$ is positive) is **true**, but ($n$ is positive) is **false**.

Hence, the statement is **false**.

---

## 6. Theorem — If $xy$ and $x+y$ Are Both Even, Then Both $x$ and $y$ Are Even

**Statement:** For every two positive integers $x$ and $y$, if $xy$ and $x+y$, both are even, then both $x$ and $y$ are even.
**Domain:** Set of positive integers.

$$\forall x\, \forall y\, \Big(\big(P(xy) \land P(x+y)\big) \rightarrow \big(P(x) \land P(y)\big)\Big)$$

where $P(\cdot)$ denotes "is even."

**To prove by using contrapositive**, what you need:
$$\forall x\, \forall y\, \Big(\big(\lnot P(x) \lor \lnot P(y)\big) \rightarrow \big(\lnot P(xy) \lor \lnot P(x+y)\big)\Big)$$

(I.e.: if $x$ is odd **or** $y$ is odd, then $xy$ is odd **or** $x+y$ is odd.)

### Proof — We prove the contrapositive by using Cases

**Case (i): $x$ is odd and $y$ is even.**
Then there exist integers $p$ and $q$ such that $x = 2p+1$ and $y = 2q$.

Then:
$$x + y = 2p + 2q + 1 = 2(p+q) + 1$$

Then $x+y$ is odd, implying that the assumption of "$x+y$ is even" is false.

**Case (ii): $x$ is even and $y$ is odd.**
By using similar arguments to Case (i), we can prove that $x+y$ is odd.

**Case (iii): $x$ is odd and $y$ is odd.**
Then, there exist integers $p$ and $q$ such that $x = 2p+1$ and $y = 2q+1$.

Then:
$$xy = (2p+1)(2q+1) = 4pq + 2p + 2q + 1 = 2(2pq + p + q) + 1$$

Then $xy$ is odd, which implies that our assumption "$xy$ is even" is false.

As the cases are mutually exhaustive (covering all ways at least one of $x, y$ is odd), this completes the proof of the contrapositive, and hence the original theorem. $\blacksquare$
