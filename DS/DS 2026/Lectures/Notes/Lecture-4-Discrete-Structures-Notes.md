# Discrete Structures — Lecture 4 (Aug 19) — Predicates & Quantifiers

## 1. From Statements to Predicates

**Motivating statement:** "Every computer that is connected to the university network is functioning properly."

This breaks down into two component statements about a subject (e.g. CS4):
- "CS4 is connected to the university network" — **subject** = CS4, **predicate** = "is connected to the university network"
- "CS4 is functioning properly" — **subject** = CS4, **predicate** = "is functioning properly"

**Generalizing with a variable $x$:**
- "$x$ is connected to the university network" → denote by $A(x)$
- "$x$ is functioning properly" → denote by $B(x)$

**Domain:** The set of all computers.

### Universal Quantifier ($\forall$)
$\forall$ means **"for all"** / **"for every"** — called the **universal quantifier**.

$$\forall x \big(A(x) \land B(x)\big)$$

Here $A(x)$ and $B(x)$ are each **propositions** (once $x$ is fixed) — they can hold the value true or false, but not both.

$$\forall x \big(A(x) \lor B(x)\big)$$

is a **compound proposition** that applies to every element $x$ in the domain.

---

## 2. Predicates — More Examples

### Single-variable predicate
$P(x)$: "$x > 12$" — $x$ is the **subject**, "greater than 12" is the **predicate**.
**Domain:** the set of all integers.

- $P(6)$: "$6 > 12$" → **False**
- $P(27)$: "$27 > 12$" → **True**

### Predicate of two variables
$D(x, y)$ denotes "$x = y + 7$" — a **predicate of two variables**.

- $D(2, 4)$ denotes $2 = 4 + 7$, which is **false**. Hence, $D(2,4)$ is false.
- $D(28, 21)$ denotes $28 = 21 + 7$, which is **true**. Hence, $D(28, 21)$ is true.

> In principle, a predicate can have more than two variables. Domain: set of all real numbers.

---

## 3. Universal Quantifier — Worked Examples

**$A(x)$:** $x^2 \ge 0$, where the domain is the set of all real numbers.

$$\forall x\, A(x): \text{"For every real number } x,\ x^2 \ge 0\text{"} \rightarrow \text{True}$$

**$B(x)$:** $x^2 \ge x$, where the domain is the set of all real numbers.

$$\forall x\, B(x): \text{"For every real number } x,\ x^2 \ge x\text{"}$$

**Check with $x = \tfrac{1}{2}$:** $x^2 = \tfrac{1}{4} < \tfrac{1}{2} = x$. So the statement fails for this value.

$$\therefore \forall x\, B(x) \text{ is False.}$$

(A declarative statement like $\forall x\, B(x)$ is either true or false but not both — here it's false.)

### Definition — Universal Quantifier
If a statement is meant for **all elements of a specific domain**, then $\forall$ ("for all") is used to express it. $\forall$ is called the **universal quantifier**.

---

## 4. Negation of a Universally Quantified Statement

**Negation of $\forall x\, B(x)$:**

$$\lnot B(x) \text{ is } \lnot(x^2 \ge x) \equiv (x^2 < x)$$

"There exists a real number $x$ such that $x^2 < x$."

$$\exists x\, (x^2 < x), \quad \text{Domain: the set of all real numbers}$$

$$\lnot\big(\forall x\, B(x)\big) \text{ is equivalent to } \exists x\, \lnot B(x)$$

### Existential Quantifier ($\exists$)
$\exists$ means **"there exists"** — called the **existential quantifier**. It is used to express a property that holds true for **at least one** element in the domain.

**Check:** Is $\exists x\,(x^2 < x)$ true? Yes — true when $x = \tfrac{1}{2}$.

---

## 5. Nested Quantifiers — $D(x,y)$: "$x = y + 7$"

Domain: the set of all real numbers.

| Statement | Reading | Truth Value |
|---|---|---|
| $\forall x\, \exists y\; D(x,y)$ | For every real number $x$, there exists a real number $y$ such that $x = y+7$ | **True** |
| $\exists x\, \exists y\; D(x,y)$ | There exist two real numbers $x$ and $y$ such that $x = y+7$ | **True** |
| $\forall x\, \forall y\; D(x,y)$ | For all real numbers $x$ and $y$, $x = y+7$ | **False** |
| $\exists x\, \forall y\; D(x,y)$ | There exists a real number $x$ such that for every real number $y$, $x = y+7$ | **False** |

### Justifications

**$\forall x\, \exists y\; D(x,y)$ is True:**
Hence, for every $x \in \mathbb{R}$, choosing $y = x - 7$ ensures us that $D(x,y)$ is true.

**$\forall x\, \exists y\, \big(\lnot D(x,y)\big)$ is True:**
For every real number $x$, choosing $y = x$ ensures us that $\lnot D(x,y)$ is true.

**$\exists x\, \exists y\; D(x,y)$ is True:**
Why? $x = 27,\ y = 20 \Rightarrow D(x,y)$ is true.

**$\forall x\, \forall y\; D(x,y)$ is False:**
For all real numbers $x$ and $y$: take $x = 2, y = 3$, then $x = y+7$ is False.

**$\exists x\, \forall y\; D(x,y)$ is False:**
"There exists a real number $x$ such that for every real number $y$, $x = y+7$."

$$\lnot\big(\exists x\, \forall y\; D(x,y)\big) \text{ is } \forall x\, \exists y\, \big(\lnot D(x,y)\big)$$

For every real number $x$, choosing $y = x$ ensures us that $D(x,y)$ is false. This is why $\exists x\, \forall y\; D(x,y)$ is false.

---

## 6. A Full Example — Divisibility Statement

**Statement:** "Every natural number that is divisible by 4 is even."

"For every natural number $x$, if $x$ is divisible by 4, then $x$ is even."

**$A(x)$:** $x$ is divisible by 4.
**$B(x)$:** $x$ is even.
**Domain:** the set of all natural numbers.

$$\forall x\, \big(A(x) \rightarrow B(x)\big)$$

$$\forall x \in \mathbb{N}\; \big(A(x) \rightarrow B(x)\big) \quad \text{(allowed for this course — annotating domain inline)}$$

### Negation
$$\exists x\, \big(\lnot(A(x) \rightarrow B(x))\big)$$
is the same as
$$\exists x\, \big(A(x) \land \lnot B(x)\big)$$

### Justification / Proof (that the original statement is True)
Consider any natural number $x$ such that $x$ is divisible by 4. Then there exists an integer $k$ such that $x = 4k$. Then $4k$ is divisible by 2. Hence, $x$ is even.

### Converse
$$\forall x\, \big(B(x) \rightarrow A(x)\big)$$
"For every natural number $x$, if $x$ is even, then $x$ is divisible by 4."

**Is the converse true?** → **False.**

**Counter-example:** Choose $x = 6$. 6 is not divisible by 4. $B(6)$ is true (6 is even) but $A(6)$ is false (6 is not divisible by 4).

$$6 \text{ is a witness that } \forall x\, \big(B(x) \rightarrow A(x)\big) \text{ is false.}$$

**6 is called a COUNTER-EXAMPLE.** Hence, this statement is false.

---

## 7. Note — How to Justify That a Universal Statement is False

If a statement is given as $\forall x\, F(x)$, and it is to be justified as **false**, then identifying **one specific example** (in the case above, $x = 6$) **is sufficient**. Then justify why $F(6)$ is false.
