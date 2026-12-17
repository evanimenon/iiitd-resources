# Discrete Structures — Lecture 2 (Aug 12) — Logical Reasoning

## 1. Propositions

**Definition:** A **proposition** is a sentence that declares a fact — a **declarative statement**. It must have a definite truth value.

**Key rule:** A proposition is either **true** or **false**, but not both. This is called its **truth value**. Propositions are usually denoted $p, q$.

### Examples
| Statement | Proposition? | Truth Value |
|---|---|---|
| (i) Paris is the capital of France. | Yes | True |
| (ii) New York is the capital of United States. | Yes | False (New York is *not* the capital of the US) |
| (iii) $2 + 4 = 6$ | Yes | True |
| (iv) $5 + 7 = 12$ | Yes | True |
| (v) $20 + 24 = 34$ | Yes | False ($20 + 24 \ne 34$) |
| (vi) What time is it? | **No** — not a proposition (it's a question, not a declarative statement) |

### Negation
If $p$ is a proposition, then $\lnot p$ is the **negation** of that proposition.

**Example:**
$p$ = "Clarke's laptop has at least 32 GB RAM"
$\lnot p$ = "It is not the case that Clarke's laptop has 32 GB RAM" (i.e., Clarke's laptop does *not* have 32 GB RAM)

---

## 2. Sets (quick refresher)

**Definition:** A **set** is an unordered collection of distinct objects. The distinct objects are called **elements** or **members** of the set.

**Notation:**
- $B = \{a, b, d, g\}$, and $h \notin B$, $a \in B$
- $D = \{5, 8, 12, 34\}$ — "5 is a member of $D$" is written $5 \in D$

**Standard number sets:**
| Set | Symbol | Definition |
|---|---|---|
| Natural numbers | $\mathbb{N}$ | $\{0, 1, 2, 3, 4, 5, \dots\}$ |
| Integers | $\mathbb{Z}$ | $\{0, 1, -1, 2, -2, 3, -3, \dots\}$ |
| Rational numbers | $\mathbb{Q}$ | Numbers expressible as a quotient/fraction $\dfrac{a}{b}$ such that $b \ne 0,\ a, b \in \mathbb{Z}$ |
| Real numbers | $\mathbb{R}$ | Numbers that can be used to measure a continuous one-dimensional quantity (distance, angle, temperature, etc.) |

### Prime Numbers & Divisibility
- A natural number $x > 1$ is **prime** if $x$ is not divisible by any number other than $1$ and $x$ itself.
- An integer $y$ is **divisible** by an integer $d$ if there exists an integer $q$ such that $y = d \cdot q$.

---

## 3. Compound Propositions

Let $p$ and $q$ be two propositions (each called an **atomic proposition**).

| Operation | Notation | Meaning |
|---|---|---|
| **Conjunction** | $p \land q$ | $p$ **and** $q$ |
| **Disjunction** | $p \lor q$ | $p$ **or** $q$ |
| **Negation** | $\lnot p$ | negation of $p$ |
| **Exclusive OR (XOR)** | $p \oplus q$ | $p$ **xor** $q$ |

> **Caution:** Do not confuse "truth value" with the word "true" — truth value refers to *either* True or False.

A **truth table** captures the truth value of a compound proposition across every combination of values of its atomic propositions. Convention: $T$ = True, $F$ = False.

### Truth Table of $\lnot p$
| $p$ | $\lnot p$ |
|---|---|
| T | F |
| F | T |

### Truth Table of $p \lor q$
$p \lor q$ is true only when $p$ is true **OR** $q$ is true.

| $p$ | $q$ | $p \lor q$ |
|---|---|---|
| T | T | T |
| T | F | T |
| F | T | T |
| F | F | F |

### Truth Table of $p \land \lnot q$
| $p$ | $q$ | $\lnot q$ | $p \land \lnot q$ |
|---|---|---|---|
| T | T | F | F |
| T | F | T | T |
| F | T | F | F |
| F | F | T | F |

$p \land q$ is true **only when both** $p$ and $q$ are true (i.e., $p$ is true **AND** $q$ is true).

### Truth Table of $p \oplus q$
$p \oplus q$ is true when **exactly one** of $p$ and $q$ is true, but not both.

| $p$ | $q$ | $p \oplus q$ |
|---|---|---|
| T | T | F |
| T | F | T |
| F | T | T |
| F | F | F |

### Example — compound expression
$(p_1 \lor p_2) \land (p_3 \lor p_4)$ — combines atomic propositions $p_1, p_2, p_3, p_4$ using $\lor$ and $\land$.

---

## 4. Conditional Statements ($p \rightarrow q$)

**Form:** "If $p$, then $q$" — written $p \rightarrow q$, read as "**$p$ implies $q$**."

**Equivalent interpretations of $p \rightarrow q$:**
- $p$ is **sufficient** for $q$
- $q$ is **necessary** for $p$
- $q$ is true whenever $p$ is true

**Terminology:**
- $p$ is the **assumption / hypothesis / premise**
- $q$ is the **conclusion**

> **Important:** Wrong assumptions can conclude *any* statement. If $p$ is false, then $p \rightarrow q$ is **always true** (regardless of $q$'s truth value).

### Truth Table of $p \rightarrow q$
| $p$ | $q$ | $p \rightarrow q$ |
|---|---|---|
| T | T | T |
| T | F | F |
| F | T | T |
| F | F | T |

**Note:** $p \rightarrow q$ is true whenever $p$ is false **or** $q$ is true. This gives the logical equivalence:
$$p \rightarrow q \equiv \lnot p \lor q$$

### Worked Example
$p$ = "Maria learns Discrete Maths", $q$ = "Maria pursues research in graph theory."

**Statement:** "If Maria learns Discrete Maths, then Maria pursues research in graph theory" $\;(p \rightarrow q)$.

### Related Conditionals
Given $p \rightarrow q$:

| Name | Form |
|---|---|
| **Converse** | $q \rightarrow p$ |
| **Contrapositive** | $\lnot q \rightarrow \lnot p$ |
| **Inverse** | $\lnot p \rightarrow \lnot q$ |

### Truth Table — Compound Conditional $(p_1 \lor p_2) \rightarrow p_3$
| $p_1$ | $p_2$ | $p_3$ | $p_1 \lor p_2$ | $(p_1 \lor p_2) \rightarrow p_3$ |
|---|---|---|---|---|
| T | T | T | T | T |
| T | T | F | T | F |
| T | F | T | T | T |
| T | F | F | T | F |
| F | T | T | T | T |
| F | T | F | T | F |
| F | F | T | F | T |
| F | F | F | F | T |

---

## 5. Biconditional Statement ($p \leftrightarrow q$)

**Form:** "$p$ if and only if $q$" — written $p \leftrightarrow q$.

### Worked Example
$p$ = "You take the flight", $q$ = "You purchase air ticket."

**Statement:** "You take the flight if and only if you purchase an air ticket" $\;(p \leftrightarrow q)$.

### More Examples (conditional statements)
- If $\underbrace{2+3=5}_{p}$, then $\underbrace{3+4=7}_{q}$. *(Both true → whole statement true)*
- If $\underbrace{2+3=4}_{p}$, then $\underbrace{4+5=9}_{q}$. *(p false → whole statement true regardless of q)*
- If $\underbrace{2+3=4}_{p}$, then $\underbrace{3+4=6}_{q}$. *(p false → whole statement true)*
