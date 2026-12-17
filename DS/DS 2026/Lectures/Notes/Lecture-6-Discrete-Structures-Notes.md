# Discrete Structures — Lecture 6 (Aug 31) — Proof-I: Direct and Contrapositive Proofs

> **Reference:** Some proofs in this lecture correspond to the textbook, Chapter 1, Sections 1.7.4, 1.7.5, 1.7.6.

## 1. Direct Proof — General Method

**To prove $p \rightarrow q$:** we assume that $p$ is true, then use mathematical reasoning to justify that $q$ is true.

**General recipe (Direct Proof):**
- Include everything in the premise as part of the hypotheses.
- Use the first principle to infer something new from the hypothesis (using mathematical reasonings). More such steps can be added if felt necessary.
- Finally, explain **why** the derived sentences imply the clause/sentence written as the conclusion.

---

## 2. Example 1 — Product of Two Perfect Squares

**Statement:** If $m$ and $n$ are perfect squares, then $mn$ is a perfect square.

**Assumption/Premise:** $m$ is a perfect square; $n$ is a perfect square.
**Conclusion:** $mn$ is a perfect square.

**Definition:** A nonnegative integer $m$ is a **perfect square** if there exists an integer $b$ such that $m = b^2$.

**Proof:** As $m$ is a perfect square, there exists an integer $x$ such that $m = x^2$.
Similarly, as $n$ is a perfect square, there exists an integer $y$ such that $n = y^2$.

Then:
$$mn = x^2 y^2 = (xy)^2$$

As $x, y \in \mathbb{Z}$, $xy \in \mathbb{Z}$ — (**first principle**: use the first principle to infer something new from the hypothesis).

Since $mn = (xy)^2$, therefore $mn$ is a perfect square. $\blacksquare$

---

## 3. Example 2 — $3n+2$ Odd $\Rightarrow$ $n$ Odd (via Contraposition)

**Statement:** Let $n$ be an integer. If $3n+2$ is odd, then $n$ is odd.

This is proved via the **contrapositive**: to justify that $p$ is false, assume $\lnot p$ is true (i.e., here: assume $n$ is even, and show $3n+2$ is even).

**Proof:** Assume that $n$ is even. There exists an integer $k$ such that $n = 2k$.

Then:
$$3n + 2 = 3(2k) + 2 = 6k + 2 = 2(3k+1)$$

Note that $k$ is an integer, hence $3k+1$ is an integer.

Since $3n+2 = 2(3k+1)$, therefore $3n+2$ is even. This completes the proof.

### Set Difference (used elsewhere in the course)
$$A \setminus B = \{x \mid x \in A \text{ and } x \notin B\} = A - B$$

---

## 4. Example 3 — $n = ab \Rightarrow a \le \sqrt{n}$ or $b \le \sqrt{n}$ (Proof by Contradiction)

**Statement:** If $n = ab$ where $a$ and $b$ are positive integers, then $a \le \sqrt{n}$ or $b \le \sqrt{n}$.

**Premise:** $n = ab$ such that $a, b \in \mathbb{N} - \{0\}$.
**Conclusion:** $a \le \sqrt{n}$ (call this $q_1$) or $b \le \sqrt{n}$ (call this $q_2$).

**Proof:** Assume that the conclusion is **false**. Then $a > \sqrt{n}$ and $b > \sqrt{n}$.

Then:
$$ab > \sqrt{n} \cdot \sqrt{n} = n$$

Then $ab > n$, which is **false** because our premise says that $n = ab$. (Contradiction — the assumption that the conclusion is false leads to a false statement, so the conclusion must be true.)

---

## 5. Vacuous Truth

**Key fact:** $p \rightarrow q$ is true when $p$ is **false**. This is called a **vacuously true statement**.

> If the premise ($p$) is false, then the statement $p \rightarrow q$ becomes true irrespective of whether $q$ is true or $q$ is false.

### Example 4 — Vacuous Truth in Action
**Statement:** If $n$ is an integer with $10 \le n \le 15$ which is a perfect square, then $n$ is a perfect cube.

**Definition — Perfect cube:** $x \in \mathbb{Z}$ is a **perfect cube** if there exists an integer $b$ such that $x = b^3$.

**Proof:** There does not exist any integer $n$ with $10 \le n \le 15$ that is a perfect square. Hence, premise is false. Hence, statement is **vacuously true**.

---

## 6. Divisibility & Modulo — Formal Definitions

**Definition — Divisibility:** An integer $x$ is **divisible** by an integer $k \ne 0$ if there exists an integer $d$ such that $x = kd$.

**Definition — Modulo:** Consider 3 integers $n, d, r$ such that $d \ne 0$ and $0 \le r \le d-1$. If an integer $n$ is not divisible by an integer $d$ (such that $d \ne 0$), then $n \pmod{d} \in \{1, 2, \dots, d-1\}$.

$$n \pmod{d} = r \text{ if and only if there exists an integer } k \text{ such that } n = kd + r$$

Observe that if $r = 0$, then $n$ is divisible by $d$: $d \mid n$.

---

## 7. Example 5 — Case Analysis: $n^2 \pmod{3} = 1$

**Statement:** For every positive integer $n$, if $n$ is not divisible by 3, then $n^2 \pmod{3} = 1$.

**Proof:** Assume that an integer $n$ is not divisible by 3. Then, $n \pmod{3} \in \{1, 2\}$.

**Proof by Cases (Case Analysis):**

**Case (i): $n \pmod{3} = 1$.**
Then there exists an integer $k$ such that $n = 3k+1$.
$$n^2 = 9k^2 + 6k + 1 = 3(3k^2 + 2k) + 1$$
Observe that $k$ is an integer, hence $3k^2 + 2k$ is an integer. Therefore, $n^2 \pmod{3} = 1$.

**Case (ii): $n \pmod{3} = 2$.**
Then there exists an integer $y$ such that $n = 3y + 2$.
$$n^2 = 9y^2 + 12y + 4 = 3(3y^2 + 4y + 1) + 1$$
Since $y$ is an integer, hence $3y^2 + 4y + 1$ is also an integer. Hence, $n^2 \pmod{3} = 1$.

Since the cases are **mutually exhaustive**, this completes the proof of this statement.

### Expressing in Predicates and Quantifiers
Domain is the set of all positive integers.

Let $A(n)$: "$n$ is divisible by 3." Let $B(n)$: "$n^2 \pmod 3 = 1$."

$$\forall n\, \big(\lnot A(n) \rightarrow B(n)\big)$$
$$\forall n \in \mathbb{Z}^+ \; \big(\lnot A(n) \rightarrow B(n)\big)$$

**Contrapositive:**
$$\forall n\, \big(\lnot B(n) \rightarrow A(n)\big)$$

"For every positive integer $n$, if $n^2 \pmod 3 \ne 1$, then $n$ is divisible by 3."

---

## 8. Where Direct Proof Gets Stuck — Motivating Proof by Contraposition/Contradiction

**Direct Proof attempt (of the contrapositive statement above):**
Assume that $n^2 \pmod{3} \ne 1$. Then $n^2$ is divisible by 3, or $n^2 \pmod 3 = 2$.

**Case (i):** If $n^2$ is divisible by 3, then there exists an integer $k$ such that $n^2 = 3k$.

**No obvious way to justify that $n^2$ is divisible by 9** (needed to conclude $n$ is divisible by 3 directly this way).

> **Moral of the story:** The direct proof approach gets stuck here.

**Alternative approach — Proof by Contraposition:**
$$p \rightarrow q$$
Assume $q$ is false, and justify that $p$ is false.

**Alternative approach — Proof by Contradiction:**
Assume that $p$ is true but $q$ is false. Then, use mathematical reasoning to either:
- infer that $p$ is false (leads to contradiction), **or**
- infer something $q^*$ such that $q^*$ contradicts something else that is valid.

> This relies on the **fundamental first principle of mathematics**: a statement cannot be both true and false.
