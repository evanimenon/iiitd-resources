# Discrete Structures — Lecture 9 (Sept 10) — Proof-IV: Principle of Mathematical Induction

> **Note:** This lecture was taught entirely on the board (no notebook scribbles beyond one framework page). These notes are reconstructed from photographs of the whiteboard, reordered into a logical sequence since the photos were taken out of order. Reading reference: Rosen's book, Chapter 5, Section 5.1.7 — Examples 1–9.

---

## 1. Background — Axioms of the Positive Integers

1. $1$ is a positive integer.
2. If $n$ is a positive integer, then $(n+1)$ is also a positive integer.
3. For every positive integer $n$ apart from $1$, $n - 1$ is also a positive integer.

## 2. Quick Reference — De Morgan's Laws (for Sets)

$$\text{(i) } \overline{A \cup B} = \overline{A} \cap \overline{B} \qquad \text{(ii) } \overline{A \cap B} = \overline{A} \cup \overline{B} \qquad \text{(iii) } \overline{\overline{A}} = A$$

---

## 3. The Principle of Mathematical Induction — General Framework

**Statement:** For every non-negative (or positive) integer $n$, $P(n)$ is true.

**Basis Step (Base Case):** Prove that $P(1)$ is true. [Equivalently, $P(0)$, depending on where the statement starts.] Equivalently, $P(n)$ is true when $n = 1$ (or $n = 0$).

**Induction Hypothesis:** Assume that $P(k)$ is true for some positive (or non-negative) integer $k \ge 1$ (or $k \ge 0$).

**Induction Step:** Use the induction hypothesis and concepts from first principles to show that $P(k+1)$ is true.

---

## 4. Theorem 1 — Sum of First $n$ Odd Numbers

**Statement:** For every positive integer $n$:
$$1 + 3 + 5 + 7 + \cdots + (2n-1) = n^2$$

**Proof:** We prove by induction on $n$.

**Basis Step:** $n = 1$. Then $\text{LHS} = 1$ and $\text{RHS} = 1^2 = 1$. Hence, $\text{LHS} = \text{RHS}$.

**Induction Hypothesis:** Suppose that the statement is true for $n = k$. Then:
$$1 + 3 + \cdots + (2k-1) = k^2$$

**Induction Step:** Consider $n = k+1$.
$$\text{LHS} = 1 + 3 + \cdots + (2k+1) = \underbrace{\big[1 + 3 + \cdots + (2k-1)\big]}_{k^2 \text{ by induction hypothesis}} + (2k+1)$$

By the induction hypothesis:
$$\text{LHS} = k^2 + 2k + 1 = (k+1)^2 = \text{RHS}$$

This completes the induction step, and hence the proof. $\blacksquare$

---

## 5. Theorem 2 — $n(n+1)(n+2)$ is Divisible by 6

**Statement:** For every non-negative integer $n$, $n(n+1)(n+2)$ is divisible by 6.

**Proof:** We prove by induction on $n$.

**Basis Step (Base Case):** Consider $n = 0$.
$$n(n+1)(n+2) = 0 \cdot 1 \cdot 2 = 0$$
Since $0$ is divisible by 6, $P(0)$ holds true.

**Induction Hypothesis:** Suppose that the statement is true for some non-negative integer $n = k$. That is, there exists an integer $m_1$ such that:
$$k(k+1)(k+2) = 6m_1$$

**Induction Step:** Consider $n = k+1$.
$$(k+1)(k+2)(k+3) = k(k+1)(k+2) + 3(k+1)(k+2)$$

**Claim:** $(k+1)(k+2)$ is always even.
- For every integer $k$: if $k$ is even, then $k+2$ is even. Then $(k+1)(k+2)$ is even.
- Similarly, if $k$ is odd, then $(k+1)$ is even. Then $(k+1)(k+2)$ is even.

Either way, $(k+1)(k+2)$ is even, so there exists an integer $m_2$ such that:
$$(k+1)(k+2) = 2m_2$$

Then, using the induction hypothesis:
$$(k+1)(k+2)(k+3) = k(k+1)(k+2) + 3(k+1)(k+2) = 6m_1 + 3(2m_2) = 6m_1 + 6m_2 = 6(m_1 + m_2)$$

Therefore, $(k+1)(k+2)(k+3)$ is a multiple of 6. Hence, $(k+1)(k+2)(k+3)$ is divisible by 6. $\blacksquare$

---

## 6. Theorem 3 — Intersection Distributes Over a Union of $n$ Sets

**Statement:** Suppose that there are $(n+1)$ sets $A, B_1, B_2, \dots, B_n$. Then, for every positive integer $n$:
$$A \cap \left(\bigcup_{i=1}^{n} B_i\right) = \bigcup_{i=1}^{n} (A \cap B_i)$$

**Proof:** We prove by induction on $n$.

**Basis Step:** $n = 2$.
$$\text{LHS} = A \cap (B_1 \cup B_2), \qquad \text{RHS} = (A \cap B_1) \cup (A \cap B_2)$$
Due to the distributive property: $A \cap (B_1 \cup B_2) = (A \cap B_1) \cup (A \cap B_2)$. Hence $\text{LHS} = \text{RHS}$.

**Induction Hypothesis:** Suppose that the statement holds true for some positive integer $k \ge 2$:
$$A \cap \left(\bigcup_{i=1}^{k} B_i\right) = \bigcup_{i=1}^{k} (A \cap B_i)$$

**Induction Step:** Consider $n = k+1$.
$$\text{LHS} = A \cap \left(\bigcup_{i=1}^{k+1} B_i\right) = A \cap \left[\left(\bigcup_{i=1}^{k} B_i\right) \cup B_{k+1}\right]$$

Due to the distributive property:
$$= \left[A \cap \left(\bigcup_{i=1}^{k} B_i\right)\right] \cup (A \cap B_{k+1})$$

Due to the induction hypothesis:
$$\text{LHS} = \left[\bigcup_{i=1}^{k} (A \cap B_i)\right] \cup (A \cap B_{k+1}) = \bigcup_{i=1}^{k+1} (A \cap B_i) = \text{RHS}$$

This completes the proof. $\blacksquare$

---

## 7. Theorem 4 — $7^{n+2} + 8^{2n+1}$ is Divisible by 57

**Statement:** For every non-negative integer $n$:
$$7^{n+2} + 8^{2n+1} \text{ is divisible by 57}$$

**Proof:** We prove by induction on $n$.

**Basis Step:** $n = 0$.
$$7^{n+2} + 8^{2n+1} = 7^2 + 8^1 = 49 + 8 = 57$$
Hence the statement is true for $n = 0$.

**Induction Hypothesis:** Suppose that for some non-negative integer $n = k$:
$$7^{k+2} + 8^{2k+1} \text{ is divisible by 57}$$
That is, there exists an integer $m_1$ such that $7^{k+2} + 8^{2k+1} = 57m_1$.

**Induction Step:** Consider $n = k+1$.
$$7^{(k+1)+2} + 8^{2(k+1)+1} = 7^{k+3} + 8^{2k+3}$$

$$= 7 \cdot 7^{k+2} + 64 \cdot 8^{2k+1}$$

$$= 7 \cdot 7^{k+2} + 7 \cdot 8^{2k+1} + 57 \cdot 8^{2k+1}$$

$$= 7\left(7^{k+2} + 8^{2k+1}\right) + 57 \cdot 8^{2k+1}$$

Due to the induction hypothesis, there exists an integer $m_1$ such that $7^{k+2} + 8^{2k+1} = 57m_1$. Substituting:
$$7^{k+3} + 8^{2k+3} = 7(57m_1) + 57 \cdot 8^{2k+1} = 57\left(7m_1 + 8^{2k+1}\right)$$

As $k$ and $m_1$ are integers, $7m_1 + 8^{2k+1}$ is also an integer.

Therefore, $7^{k+3} + 8^{2k+3}$ is divisible by 57. $\blacksquare$
