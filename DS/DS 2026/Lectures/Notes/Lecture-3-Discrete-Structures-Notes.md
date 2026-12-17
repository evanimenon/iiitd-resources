# Discrete Structures — Lecture 3 (Aug 17) — Logical Equivalence & Predicates

## 1. Recap — Converse, Contrapositive, Inverse

**Setup:** $p$ = "The home team wins", $q$ = "It is raining."

**"$p$ whenever $q$"** $\equiv q \rightarrow p$

Given $p \rightarrow q$:

| Name | Form |
|---|---|
| Converse | $q \rightarrow p$ |
| Contrapositive | $\lnot q \rightarrow \lnot p$ |
| Inverse | $\lnot p \rightarrow \lnot q$ |

### Worked Example
"The home team wins whenever it is raining" → $p$ whenever $q$ → $q \rightarrow p$.

Also: "$q$ implies $p$" means $q$ is **sufficient** for $p$, and $p$ is **necessary** for $q$.

### Truth Table
| $p$ | $q$ | $p \rightarrow q$ | $q \rightarrow p$ | $\lnot p \rightarrow \lnot q$ | $\lnot q \rightarrow \lnot p$ |
|---|---|---|---|---|---|
| T | T | T | T | T | T |
| T | F | F | T | T | F |
| F | T | T | F | F | T |
| F | F | T | T | T | T |

**Observation 1:** $(p \rightarrow q)$ and $(q \rightarrow p)$ do **not** result in the same truth values across all combinations of $p, q$. So $(p \rightarrow q)$ and $(q \rightarrow p)$ are **not** logically equivalent.

**Observation 2:** $(q \rightarrow p)$ and $(\lnot p \rightarrow \lnot q)$ **do** result in the same truth value for every combination. Hence $(q \rightarrow p)$ and $(\lnot p \rightarrow \lnot q)$ **are logically equivalent**.

(Similarly, $p \rightarrow q$ and its contrapositive $\lnot q \rightarrow \lnot p$ are logically equivalent — visible in the table above, both columns match.)

---

## 2. Logical Equivalence

**Definition:** Compound propositions $\hat{p}$ and $\hat{q}$ are **logically equivalent** if both $\hat{p}$ and $\hat{q}$ result in the same set of truth values for every possible combination of truth values of the atomic propositions inside $\hat{p}$ and $\hat{q}$.

**Requirement:** The set of atomic propositions inside $\hat{p}$ and the set of atomic propositions inside $\hat{q}$ must be the same.

---

## 3. Tautology & Contradiction

### Tautology
**Definition:** A compound proposition is a **tautology** if for **all** possible combinations of truth values of its atomic propositions, the result is **true**.

**Example:** $p \lor \lnot p$ is a tautology.

| $p$ | $\lnot p$ | $p \lor \lnot p$ |
|---|---|---|
| T | F | T |
| F | T | T |

### Contradiction
**Definition:** A compound proposition is a **contradiction** if for all possible combinations of truth values of its propositional variables, the result is **false**.

**Example:** $p \land \lnot p$ is a contradiction.

| $p$ | $\lnot p$ | $p \land \lnot p$ |
|---|---|---|
| T | F | F |
| F | T | F |

---

## 4. Biconditional & Logical Equivalence via Tautology

**Biconditional statement:** "$p$ if and only if $q$" — written $p \leftrightarrow q$.

### Truth Table of $p \leftrightarrow q$
| $p$ | $q$ | $p \leftrightarrow q$ |
|---|---|---|
| T | T | T |
| T | F | F |
| F | T | F |
| F | F | T |

**Key statement:** Two compound propositions $\hat{p}$ and $\hat{q}$ are logically equivalent **if and only if** $(\hat{p} \leftrightarrow \hat{q})$ is a tautology.

> Reasoning: every possible combination of truth values of $p$ and $q$ results in the same set of truth values for $(\hat{p} \leftrightarrow \hat{q})$ — i.e., it's always true.

### Exercise — Prove $(p \leftrightarrow q)$ is logically equivalent to $(p \rightarrow q) \land (q \rightarrow p)$

**Proof:** First construct the truth table for $(p \leftrightarrow q)$, and the truth table for $(p \rightarrow q) \land (q \rightarrow p)$, then enumerate all combinations.

Since both result in the same truth values for every combination, $(p \leftrightarrow q)$ and $(p \rightarrow q) \land (q \rightarrow p)$ are logically equivalent.

### More exercises (stated, left for practice)
1. $(\lnot p \lor q)$ and $(p \rightarrow q)$ are logically equivalent.
2. $p \land (q \lor r)$ is logically equivalent to $(p \land q) \lor (p \land r)$.
3. $p \lor (q \land r)$ is logically equivalent to $(p \lor q) \land (p \lor r)$.

---

## 5. Proving a Tautology — Worked Example

**Claim:** $(p \land q) \rightarrow (p \rightarrow q)$ is a tautology.

**Proof:** Construct truth tables for $(p \land q)$, $(p \rightarrow q)$, and then $(p \land q) \rightarrow (p \rightarrow q)$.

| $p$ | $q$ | $p \land q$ | $p \rightarrow q$ | $(p \land q) \rightarrow (p \rightarrow q)$ |
|---|---|---|---|---|
| T | T | T | T | T |
| T | F | F | F | T |
| F | T | F | T | T |
| F | F | F | T | T |

Observe that for every combination of truth values of $p$ and $q$, $(p \land q) \rightarrow (p \rightarrow q)$ evaluates to **true**.

$$\therefore (p \land q) \rightarrow (p \rightarrow q) \text{ is a tautology.}$$

**Contrast (not tautology / not contradiction):**
- $(p \rightarrow q)$ is **not** a tautology.
- $(p \rightarrow q)$ is **not** a contradiction.

> **Remark:** A compound proposition $\hat{p}$ "is not a tautology" is **not** the same statement as saying $\hat{p}$ "is a contradiction." (A proposition can be neither — true for some assignments, false for others.)

---

## 6. Satisfiability

**Definition:** A compound proposition $\hat{p}$ is **satisfiable** if there **exists** an assignment of truth values of propositional variables that results in $\hat{p}$ being **true**.

**Key fact:** A compound proposition $\hat{p}$ is satisfiable **if and only if** $\hat{p}$ is **not** a contradiction.

---

## 7. Introduction to Predicates

**Motivating example:**
"Every computer is connected to the university network." → "There is a computer. That computer is connected to the university network."

**More examples:**
- "CS2 is functioning properly."
- "CS6 is under malware attack."

In each, "CS2" / "CS6" is the **subject** of the statement, and "is functioning properly" / "is under malware attack" is a **property that the subject can have**.

**Definition:** This property that a statement can have (applied to a subject) is called a **predicate**.
