# Discrete Structures — Lecture 12 (Sept 17) — Set Theory-I: Functions, Injective Functions, Bijections

> **Note:** Class was taught on the board (no scribbles). Reconstructed from board photos; the page order was checked and is consistent. Reading: Rosen's book, Chapter 2, Section 2.2 and Sections 2.3.1, 2.3.2.

---

## 1. Topic Roadmap (with Rosen's Chapters)

1. Propositional and Predicate Logic — Chapter 1
2. Various methods of proofs
   - Direct proof, proof by contrapositive, proof by contradiction — Chapter 1 *(the board also writes Chapter 4 beside proof by contradiction)*
   - Proof by induction — Chapter 5
3. Basics of Set Theory — Chapter 2

---

## 2. Functions

**Definition:** Let $A$ and $B$ be two nonempty sets. A **function** $f: A \to B$ is an assignment of every element of $A$ to **exactly one** element of $B$.

- $A$ is the **domain**, $B$ is the **codomain**.
- For $x \in A$, $f(x)$ is a unique element of $B$.
- **Range of $f$:** $\{f(x) \mid x \in A\} \subseteq B$.

**Example:** $f: \mathbb{N} \to \mathbb{N}$, $f(x) = 2x + 1$.
Range of $f$ is $\{x \in \mathbb{N} \mid x \text{ is odd}\}$.

**Well-defined or not:**
- $f: \mathbb{N} \to \mathbb{R}$, $f(x) = \sqrt{x}$ — a well-defined function.
- $g: \mathbb{N} \to \mathbb{Z}$, $g(x) = \sqrt{x}$ — **not a well-defined function** *(e.g., $g(2) = \sqrt{2}$ is not an integer, so it is not in the codomain $\mathbb{Z}$)*.

**Integer-valued / real-valued:** A function $f$ is **integer-valued** if the codomain is the set of all integers; it is **real-valued** if the codomain is the set of all real numbers.

---

## 3. One-to-One (Injective Function) — Injection

**Definition:** A function $f: A \to B$ is **injective** iff (if and only if) for every $x, y \in A$:
$$f(x) = f(y) \implies x = y$$
Equivalently: $x \ne y \implies f(x) \ne f(y)$.

**Example (proof):** $f: \mathbb{N} \to \mathbb{N}$ with $f(x) = 2x + 1$ is injective.

Consider $a, b \in \mathbb{N}$ such that $a \ne b$. Then $f(a) = 2a + 1$ and $f(b) = 2b + 1$. Since $a \ne b$, therefore $f(a) \ne f(b)$.

Hence $f: \mathbb{N} \to \mathbb{N}$ with $f(x) = 2x + 1$ is an injective function. $\blacksquare$

---

## 4. Surjective Function (Onto)

**Definition:** A function $f: A \to B$ is **surjective** if for every element $y \in B$, there exists $x \in A$ such that $f(x) = y$.

For a surjective function, **Range = Codomain**.

**Example (proof):** $g: \mathbb{R} \to \mathbb{R}$, $g(x) = 2x$ is surjective.

Consider any $y \in \mathbb{R}$. Note that $\dfrac{y}{2} \in \mathbb{R}$. Additionally, $g\!\left(\dfrac{y}{2}\right) = y$.

Hence, $g$ is surjective. $\blacksquare$

---

## 5. Bijective Function (Bijection)

**Definition:** A function $f: A \to B$ is a **bijection** (one-to-one correspondence) if $f$ is both injective and surjective.

**Inverse:** If $g: A \to B$ is a bijection, then the **inverse** of $g$ is defined:
$$g^{-1}: B \to A, \qquad g^{-1}(x) = y \text{ if } g(y) = x$$
*(This line is written on the board under "Equinumerous", continuing the sentence above.)*

---

## 6. Equinumerous Sets

**Definition:** Two sets $A$ and $B$ are **equinumerous** if there exists a bijection $f: A \to B$ (or $g: B \to A$).

$A$ and $B$ have the **same cardinality**: $|A| = |B|$.

*(Either direction suffices, since the inverse of a bijection is a bijection the other way; the board places the inverse definition right under this one.)*
