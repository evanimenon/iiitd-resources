# Discrete Structures — Lecture 11 (Sept 14) — Proof-VI: Strong Induction and Contradiction

> **Note:** Reconstructed from two classmates' notebooks (not your own notes). Cross-checking both copies confirmed the proofs below match; the second copy also revealed the fuller Fundamental Theorem of Arithmetic statement (with prime powers) which has been incorporated. The professor's own summary confirms all three statements below and their textbook locations (Rosen's *Discrete Mathematics and Its Applications*):
> 1. Fundamental Theorem of Arithmetic — Chapter 5, Section 5.2.3
> 2. There are infinitely many primes — Chapter 4, Section 4.3, Theorem 3
> 3. A $2^n \times 2^n$ checkerboard can be filled with trominoes — Chapter 5, Section 5.1

---

## 1. Prime Numbers — Definition

**Definition:** A positive integer $n \ge 2$ is **prime** if $n$ is divisible only by $1$ and $n$ itself.

**Observation:** Consider two distinct primes $p$ and $q$ ($p \ne q$). Then neither is $p$ divisible by $q$, nor is $q$ divisible by $p$.

---

## 2. Fundamental Theorem of Arithmetic

**Statement:** Let $n \ge 2$ be a positive integer. Then $n$ can be expressed as a product of primes. More precisely, there exist prime numbers $p_1, p_2, \dots, p_\ell$ and positive integers $a_1, a_2, \dots, a_\ell$ such that:
$$n = p_1^{a_1} \cdot p_2^{a_2} \cdots p_\ell^{a_\ell}$$

**Proof (existence of a prime factorization):** By strong induction on $n$.

**Basis Step:** $n = 2$. Clearly $2 = 2^1$. Hence, $2$ can be written as a product of primes.

**Induction Hypothesis:** Suppose $k \ge 2$ is a positive integer such that for every $2 \le n \le k$, $n$ can be expressed as a product of primes.

**Induction Step:** Consider $n = k+1$.

**Case (i):** If $k+1$ is prime, then we are done — $k+1$ is trivially already a product of primes.

**Case (ii):** If $k+1$ is composite, then there exist integers $x, y \ge 2$ such that:
$$k+1 = x \cdot y, \qquad \text{with } x, y \le k$$

By the induction hypothesis (since $x, y \le k$), $x$ can be expressed as a product of primes, and $y$ can be expressed as a product of primes. Then $xy$ can be written as a product of primes.

Hence, by strong induction, every positive integer $n \ge 2$ can be expressed as a product of primes. $\blacksquare$

---

## 3. There Are Infinitely Many Primes (Euclid's Theorem)

**Statement:** There are infinitely many primes.

**Proof:** Assume that there are only **finitely many** primes.

Let $p_1, p_2, \dots, p_k$ be precisely all of the prime numbers.

Consider:
$$M = (p_1 p_2 p_3 \cdots p_k) + 1$$

**Case (i):** If $M$ is prime, then we arrive at a contradiction that $p_1, \dots, p_k$ are precisely the set of all primes (since $M$ is a prime not in that list). **Hence, $M$ is composite.**

**Case (ii):** By the Fundamental Theorem of Arithmetic (Section 2 above), $M$ can be written as a product of primes.

But $M$ is **not** divisible by any $p_i$ for $1 \le i \le k$: if it was, then $1$ would be divisible by $p_i$, which contradicts the first principle.

Then, $M$ is divisible by some prime $q$ such that $q \ne p_i$ for any $1 \le i \le k$.

Hence, there is a prime not listed in $\{p_1, \dots, p_k\}$, which contradicts our assumption that $\{p_1, \dots, p_k\}$ is the set of all primes.

$$\therefore \text{There are infinitely many primes.} \qquad \blacksquare$$

---

## 4. A $2^n \times 2^n$ Checkerboard Can Be Filled with Trominoes

**Setup:** A **tromino** is an L-shaped piece covering 3 squares; it has 4 possible rotations/orientations.

**Statement:** Let $n$ be a positive integer. Then a $2^n \times 2^n$ checkerboard with exactly one defective (missing) square can be completely filled ("tiled") using trominoes.

**Proof:** By induction on $n$.

**Basis Step:** $n = 1$. Then it is a $2 \times 2$ checkerboard with exactly one defective square. Such a checkerboard can be filled with exactly one tromino.

**Induction Hypothesis:** Suppose that for some positive integer $k$, a $2^k \times 2^k$ checkerboard with exactly one defective square can be filled with trominoes.

**Induction Step:** Consider $n = k+1$: a $2^{k+1} \times 2^{k+1}$ checkerboard with exactly one defective square.

**Crucial observation:** The entire checkerboard can be partitioned into 4 sub-checkerboards, each of size $2^k \times 2^k$. Out of these 4 sub-boards, exactly one has exactly one defective square.

**WLOG**, assume that the defective square appears at the top-left sub-checkerboard of size $2^k \times 2^k$.

By the induction hypothesis, the top-left $2^k \times 2^k$ sub-checkerboard can be filled with trominoes.

Then, we place **1 tromino** by combining: the bottom-left square of the top-right sub-checkerboard, the top-right square of the bottom-left sub-checkerboard, and the top-left square of the bottom-right checkerboard.

Then each of the remaining 3 checkerboards has exactly 1 defective square, with size $2^k \times 2^k$.

By the induction hypothesis, each of these checkerboards can be filled with trominoes.

Hence, the entire $2^{k+1} \times 2^{k+1}$ checkerboard with exactly one defective square can be filled with trominoes. $\blacksquare$
