# Discrete Structures — Lecture 1 (Aug 10)

## 1. Why Discrete Structures Matters in CS

The purpose of CS is **designing computers/algorithms**. Every algorithm's quality is judged on two axes:

- **Correctness**: for *every* possible input, the algorithm must output the correct answer. This is established via a **proof of correctness** (logical reasoning).
- **Efficiency**: the algorithm should take as few steps as possible, as a function of input size. This is measured via **time complexity analysis**.

**Examples (sorting):**
| Algorithm | Time Complexity |
|---|---|
| Bubble Sort | $O(n^2)$ |
| Merge Sort | $O(n \log n)$ |

Both are *correct*, but Merge Sort is more *efficient*. This correctness/efficiency split is the throughline of the whole course.

Applications mentioned: sorting, weather prediction, etc.

---

## 2. Course Structure — Two Pillars

**Pillar A — Proof of Correctness (Logical Reasoning):**
1. Propositional and Predicate Logic (logic for CS)
2. Set Theory, Relations, Functions, Partial Orders, Countable/Uncountable sets

**Pillar B — Basic Counting Techniques (Combinatorics):**

3. Methods of Proof
4. Combinatorics — basic counting techniques
5. Graph Theory

---

## 3. Worked Example — Defining $\mathrm{Leq}(A, B)$

**Setup:** Let $A$ and $B$ be two arrays of positive integers.

**Definition:** $\mathrm{Leq}(A, B)$ is **true** if:
$$\forall x \in A,\ \exists\, y \in B \text{ such that } x < y$$

(In words: every element of $A$ has *some* strictly larger element in $B$.)

### Test Cases

**Case 1:**
$$A_1 = \{18, 12, 15, 24, 9, 10\}, \quad B_1 = \{14, 10, 12, 21, 16, 7\}$$
Is $\mathrm{Leq}(A_1, B_1)$ true? **No.** ($24 \in A_1$ has no larger match — $\max(B_1) = 21 < 24$.)

**Case 2:**
$$A_2 = \{18, 12, 15, 21, 9, 10\}, \quad B_2 = \{14, 10, 12, 24, 12, 7\}$$
Is $\mathrm{Leq}(A_2, B_2)$ true? **Yes.** (Every element in $A_2$ has a larger match in $B_2$.)

### Algorithm 1 — Brute Force

```
Algo-1(A, B):
    for every x ∈ A:
        verify whether there is an element y ∈ B such that x < y
    if each of these checks outputs yes: return TRUE
    else: return FALSE
```

If $|A| = |B| = n$, this checks each element of $A$ against (potentially) each element of $B$ → time complexity is $O(n^2)$.

---

## 4. The Key Insight — Reducing to Maximums

**Crucial observation:** The maximum element of $A$ is also smaller than at least one element of $B$ — specifically, if $\max(A) < \max(B)$, then *every* element of $A$ automatically has a bigger match in $B$ (namely $\max(B)$ itself). This means we don't need to check every pair — just the two maximums.

### Lemma
$$\mathrm{Leq}(A, B) \text{ is true} \iff \max(A) < \max(B)$$

### Proof

**($\Rightarrow$) Forward direction:**
Assume $\mathrm{Leq}(A, B)$ is true. Then for every $x \in A$, there exists $y \in B$ such that $x < y$.

Let $w = \max(A)$ and $z = \max(B)$.

Since $\mathrm{Leq}(A,B)$ is true, applying it to the specific element $w \in A$: there exists $m_w \in B$ such that $w < m_w$. — (i)

But $m_w \le z$, since $z = \max(B)$. — (ii)

Combining (i) and (ii): $\max(A) = w < m_w \le z = \max(B)$.

$$\therefore \max(A) < \max(B) \qquad \blacksquare$$

**($\Leftarrow$) Backward direction:**
Assume $\max(A) < \max(B)$.

Let $w = \max(A)$ and $z = \max(B)$, so $w < z$, and $z \in B$. — (iii)

Since $w = \max(A)$, we know $w \ge x$ for every $x \in A$.

Therefore, for every $x \in A$: $x \le w < z$, where $z = \max(B)$.

So for every $x \in A$, there exists an element ($z$) in $B$ that is strictly greater than $x$.

$$\therefore \mathrm{Leq}(A, B) \text{ is true} \qquad \blacksquare \text{ (End of Proof)}$$

---

## 5. Algorithm 2 — The Efficient Version

Justified directly by the Lemma above (this is a **direct proof**-based algorithm design):

```
Algo-2(A, B):
    (i)   Find w = max(A)
    (ii)  Find z = max(B)
    (iii) If (w < z): return TRUE
    (iv)  Else: return FALSE
```

**Correctness** is based on the Lemma proved above.
**Time complexity:** finding a max is $O(n)$, done twice → overall $O(n)$ — a major improvement over Algorithm 1's $O(n^2)$.

This is the course's running theme in miniature: prove something true (the Lemma) → use it to design a provably correct *and* more efficient algorithm.
