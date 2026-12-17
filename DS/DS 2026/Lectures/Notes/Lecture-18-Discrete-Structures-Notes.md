# Discrete Structures — Lecture 18 — The Pigeonhole Principle

> **Source:** 1 photo of a notebook spread (left and right page). The reading order was checked from the content (see Reconstruction notes).
> **Professor's note:** not available yet, so the date and official title are left out; the title above is based on the notebook contents.
> **Rosen reading:** not available yet.

---

## 1. Problem — Choosing 6 numbers from $\{1, \dots, 10\}$

**Problem (notebook).** Consider the set $B = \{1, 2, 3, 4, 5, 6, 7, 8, 9, 10\}$. Choose a set of 6 numbers from $B$.

*(The question itself is not written. From the solution it is: show that among any 6 chosen numbers there are two, $x$ and $y$, with $x + y = 11$.)*

**Solution (notebook).**

- $B$ can be partitioned into 5 unordered pairs $(x, y)$ such that $x + y = 11$.
- There always exist $x, y \in B$ such that $x + y = 11$.
- The pairs are
$$\{1, 10\},\ \{2, 9\},\ \{3, 8\},\ \{4, 7\},\ \{5, 6\}$$
- If put in a set of 6, at least one such $(x, y)$ exists.

*(Addition: this is the pigeonhole idea. The 6 chosen numbers are the objects and the 5 pairs are the boxes, so two chosen numbers lie in the same pair, and they add up to $11$.)*

---

## 2. The Pigeonhole Principle

**Statement (notebook).** If $k + 1$ or more objects are placed in $k$ boxes, then at least one box must contain at least two objects.

---

## 3. Theorem — Generalized Pigeonhole Principle

**Theorem (notebook).** If $n$ objects are placed into $k$ boxes, then at least one box will contain at least $\left\lceil \dfrac{n}{k} \right\rceil$ objects.

**Proof.** Suppose, for the sake of contradiction, that every box will contain at most $\left\lceil \dfrac{n}{k} \right\rceil - 1$ objects.

Then the total number of objects is
$$k\left(\left\lceil \frac{n}{k} \right\rceil - 1\right) < k \cdot \frac{n}{k} = n$$

This contradicts that $n$ objects are placed. $\blacksquare$

*(Addition: the strict inequality holds because $\lceil n/k \rceil - 1 < n/k$.)*

---

## 4. Theorem — Five Pairs of Natural Numbers (Parity)

**Theorem (notebook).** Suppose you choose 5 unordered pairs of natural numbers. Then there exist two pairs $(x_1, y_1)$ and $(x_2, y_2)$ such that

1. $x_1 \bmod 2 = x_2 \bmod 2$
2. $y_1 \bmod 2 = y_2 \bmod 2$

**Proof (notebook).** If 5 pairs from $\mathbb{N} \times \mathbb{N}$ are chosen, then any $(x, y)$ is of the following types:

| Type | $x \bmod 2$ | $y \bmod 2$ |
|---|---|---|
| (i) | $1$ | $1$ |
| (ii) | $0$ | $0$ |
| (iii) | $1$ | $0$ |
| (iv) | $0$ | $1$ |

*(The notebook stops here. The remaining step is the pigeonhole principle: there are 4 types and 5 chosen pairs, so two of the pairs, $(x_1, y_1)$ and $(x_2, y_2)$, have the same type. That means $x_1 \bmod 2 = x_2 \bmod 2$ and $y_1 \bmod 2 = y_2 \bmod 2$. $\blacksquare$)*

---

## Reconstruction notes

- **Source and order.** One photo of a notebook spread. I read the left page top to bottom, then the right page top to bottom. The generalized pigeonhole theorem ends at the bottom of the left page and its proof starts at the top of the right page.
- **Lecture 17 material left out.** The top of the left page (the office problem with Sandoz and Patel, answer $16 \times 15 = 240$, and the $n$-bit binary strings, answer $2^n$) is already in your Lecture 17 notes, so I did not repeat it. Lecture 18 starts at "Q- Consider set $B$". Tell me if you want those two examples repeated here.
- **Slips in the notebook.**
  - The proof of the generalized theorem says every box contains at most $\lceil n/k \rceil - 1$ "boxes"; it should be objects, so I wrote objects.
  - The second pair in the parity theorem is written $(x_2, y_x)$; I wrote $(x_2, y_2)$.
  - The parity theorem says "unordered pairs", but the four types treat $(x, y)$ as ordered, since types (iii) and (iv) differ only in order. I kept the notebook's wording.
- **Small handwriting.** The line with the five pairs is written small and tilted; the word "exist" is squeezed in below it. I read it as "If put in a set of 6, at least one $(x, y)$ exist".
- **Missing details.** The notebook does not name the first problem's question or finish the proof of the parity theorem. Both gaps are filled by the marked additions above.
