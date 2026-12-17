# Discrete Structures — Lecture 5 (Aug 24) — Quantifiers, Nesting & Direct Proofs

## 1. Universal Quantifier — Formal Truth Conditions

**Setup:** Domain is a fixed set $M$.

- $\forall x\, A(x)$ is **true** when for every element $x \in M$, $A(x)$ is true.
- $\forall x\, A(x)$ is **false** when there exists $y \in M$ such that $A(y)$ is false. Equivalently, $\exists y\, (\lnot A(y))$ is true.

"There does not exist any single element $y \in M$ such that $A(y)$ is true" — equivalently: "For all $y \in M$, $A(y)$ is false. For all $y \in M$, $\lnot A(y)$ is true."

## 2. Existential Quantifier & Negation Equivalences

- $\forall x\, A(x)$ — predicate under the **universal quantifier**.
- $\exists x\, A(x)$ — **existential quantifier**. Domain: fixed set $M$. Reads: "For every element $x$ in $M$, $A(x)$ holds" is **not** what this says — rather $\exists x\, A(x)$ means at least one $x$ in $M$ makes $A(x)$ true.

**Negation identities:**
$$\exists x\, \big(\lnot A(x)\big) \equiv \lnot\big(\forall x\, A(x)\big)$$
$$\lnot\big(\exists x\, A(x)\big) \equiv \forall x\, \lnot A(x)$$

---

## 3. Example — $P(x,y)$: $x + y = 7$

## 4. Worked Example — Product of Two Negative Integers

**Claim:** "The product of two negative integers is always positive."
**Domain:** $\mathbb{Z}$, the set of all integers.

"For any two arbitrary negative integers $x$ and $y$, $xy > 0$." / "For every two arbitrary negative integers..."

**Better formalization:**
- An integer $x$ is negative: $A(x)$: $x < 0$
- An integer $x$ is positive: $B(x)$: $x > 0$

$$\forall x\, \forall y\, \big((A(x) \land A(y)) \rightarrow B(xy)\big)$$

This is called **nesting of quantifiers**.

---

## 5. Nesting of Quantifiers — Order Matters

$M$ is the domain.

$$\forall x\, \exists y\; P(x,y) \text{ is true when: for every } x \in M, \text{ there exists } y \in M \text{ (the value of } y \text{ is dependent on the value } x\text{) such that } P(x,y) \text{ is true.}$$

**This is NOT the same as:**
$$\exists y\, \forall x\; P(x,y) \text{ is true}$$

Assume that $\exists y\, \forall x\; P(x,y)$ is true. Then, it must be that $\big(\forall y\, \exists x\, \lnot P(x,y)\big)$ is false.

**"Fix your favorite $y$"** — then it must be that with this fixed value of $y$, for every $x$, $P(x,y)$ is true.
$$\exists y\, \forall x\, \big(C(y) \rightarrow P(x,y)\big)$$

### Example — $P(x,y)$: $xy = 0$
$P(x,y): xy = 0$, ($x = 0$) is a predicate $C(x)$.

Fix your favorite $y = 0$, then for every integer/real number $x$: $xy = 0$.

### Example — Every nonnegative real number has a square root
$P(x)$: $x \ge 0$
$\mathrm{Root}(x,y)$: $y = \sqrt{x}$

"For every real number $x$, if $x \ge 0$ then there exists $y \in \mathbb{R}$ such that $y = \sqrt{x}$."
**Domain:** the set of all real numbers ($\mathbb{R}$).

$$\forall x\, \big(P(x) \rightarrow (\exists y\, \mathrm{Root}(x,y))\big)$$

---

## 6. Worked Example — Difference of Two Positive Integers

$A(x)$: $x > 0$

"For every natural number $x$, there exists a natural $y$ such that $y = 2x$." Domain: $\mathbb{N}$
$$\forall x\, \exists y\, (y = 2x)$$
Let $F(x,y)$: $y = 2x$.

**Other order:** $\exists y\, \forall x\; F(x,y)$ — with negation $\forall y\, \exists x\, \lnot F(x,y)$.

$\lnot F(x,y)$: $y \ne 2x$. Take any $y \in \mathbb{N}$. Choose:
$$x = \frac{y+1}{2} + 1 \text{ if } y \text{ is odd}, \qquad x = \frac{y}{2} + 1 \text{ if } y \text{ is even}$$

**Claim:** "The difference between two positive integers is always positive." Domain: $\mathbb{Z}$.

$$\forall x\, \forall y\, \big((A(x) \land A(y)) \rightarrow A(x - y)\big)$$

**This is False.** Because choosing $x = 5$ and $y = 7$: $A(x) \land A(y)$ is true, but $A(x-y)$ is false.

$\rightarrow$ **Explicit counter-example.**

---

## 7. Counter-Examples & Justifying Falsity

**Counter-example** is a pair of positive integers.

**Negation:**
$$\exists x\, \exists y\, \big((A(x) \land A(y)) \land \lnot A(x-y)\big)$$

— an **existential statement**. Proving/justifying this statement needs a specific example $x$ and a specific example $y$ such that $A(x)$ is true but $A(x-y)$ is false.

> **General principle:** Justifying that a universally quantified statement is false needs giving an **explicit counter-example** for which the compound statement involving the predicate is false.

---

## 8. Even & Odd Integers

**Definition — Even:** An integer $n$ is **even** if there exists an integer $k$ such that $n = 2k$.
$$P(n,k): n = 2k, \qquad A(n): n \text{ is even}$$
$$\forall n\, \big(A(n) \rightarrow \exists k\, P(n,k)\big)$$

**Definition — Odd:** An integer $n$ is **odd** if there exists an integer $k$ such that $n = 2k+1$.
$$Q(n,k): n = 2k+1, \qquad B(n): n \text{ is odd}$$
$$\forall n\, \big(B(n) \rightarrow \exists k\, Q(n,k)\big)$$

**Every integer is either odd or even but not both.**

If $n$ is an odd integer and $n$ is divided by 2, then the remainder is 1:
$$n \pmod 2 \equiv 1$$

---

## 9. Quotient & Remainder / Modular Congruence (with clarification)

When $n$ is divided by $k$ ($k \in \mathbb{Z}$), the quotient is $d$ and the remainder is $r$:
$$n = kd + r$$
$$r \equiv n \pmod{k}$$

> **Clarification (from professor's follow-up note on this lecture):**
> (i) When $n$ is divided by $k$, the quotient is $d$, and the remainder is $r$, then $r = n \pmod{k}$. Note that $k$ is a positive integer while $n$ is an integer and $0 \le r \le k$.
> (ii) Subsequently, $a \equiv b \pmod{m}$ means that $a - b$ is divisible by $m$. In English it is said that "$a$ is congruent to $b$ modulo $m$." Note that $m$ is a positive integer while $a$ and $b$ are integers.
>
> This remainder definition (i) will be used repeatedly in subsequent classes.

---

## 10. Direct Proof — Odd Integer Squared is Odd

**Claim:** If $n$ is an odd integer, then $n^2$ is an odd integer.

$D(x)$: $x$ is odd. $\quad \forall x\, \big(D(x) \rightarrow D(x^2)\big)$

**Proof:** Suppose that $x$ is an odd integer. Then there exists $k \in \mathbb{Z}$ such that $x = 2k+1$.

Then:
$$x^2 = 4k^2 + 4k + 1 = 2(2k^2 + 2k) + 1$$

Observe that $2k^2 + 2k$ is an integer whenever $k$ is an integer. Since $x^2$ is of the form $2(2k^2+2k) + 1$, hence $x^2$ is odd.

$$\text{(DIRECT PROOF)} \qquad \blacksquare$$
