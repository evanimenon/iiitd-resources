# Discrete Structures — Lecture 8 (Sept ?) — Proof-III: Set Theory Basics

> **Note:** Class was taught entirely on the board (no scribbles from the professor). These notes combine the two board photos taken at the start of class with the notes taken directly in the notebook for the rest of the lecture. Reading reference: Rosen's book, Chapter 2, Sections 2.1 and 2.2.

---

## 1. Sets — Definition and Notation

**Definition:** A **set** is an unordered collection of **distinct objects** — the objects are called **elements** or **members** of a set.

### Example — Roster (list) notation
"The set of all odd positive integers less than 20":
$$\{1, 3, 5, 7, 9, 11, 13, 15, 17, 19\}$$

### Set-builder notation
The same set can be written as:
$$\{x \in \mathbb{N} \mid x \text{ is odd and } x \le 20\}$$

---

## 2. Interval Notation (on the Real Line)

$$(a,b) = \{x \in \mathbb{R} \mid a < x < b\} = \text{open interval between } a \text{ and } b$$
$$[a,b] = \{x \in \mathbb{R} \mid a \le x \le b\} = \text{closed interval}$$
$$(a,b] = \{x \in \mathbb{R} \mid a < x \le b\}$$
$$[a,b) = \{x \in \mathbb{R} \mid a \le x < b\}$$

(On the number line: negative numbers lie to the left of $0$, positive numbers to the right, with $a$ and $b$ marked as reference points.)

---

## 3. Subsets and Set Equality

**Subset:** $X \subseteq Y \implies$ Given two sets $X$ and $Y$, $X$ is a **subset** of $Y$ if and only if for every element $x \in X$, it also holds that $x \in Y$.

**Set equality:** Two sets $X$ and $Y$ are **equal** if $X$ and $Y$ have the same collection of elements.

**How to prove $X = Y$?**
Prove that (1) $X \subseteq Y$ **and** (2) $Y \subseteq X$.

---

## 4. Finite and Infinite Sets

**Finite set:** A set $X$ is **finite** if it has $n$ distinct elements for some $n \in \mathbb{N}$.

**Infinite set:** A set is **infinite** if it is not finite. Examples: $\mathbb{N}, \mathbb{Z}, \mathbb{Z}^+, \mathbb{R}$.

---

## 5. Power Set

**Definition:** Given a set $B$, the **power set** of $B$ is the collection of all subsets of $B$.

**Example:** $B = \{3, 7, 8, 10\}$

Power set of $B$: $\mathcal{P}(B) = 2^{|B|}$ (i.e., $2^4 = 16$ subsets)

$$\mathcal{P}(B) = \big\{ \emptyset, \{3\}, \{7\}, \{8\}, \{3,7\}, \{7,8\}, \{3,8\}, \{3,10\}, \{7,10\}, \{8,10\}, \dots \big\}$$

---

## 6. Cartesian Product

**Definition:** $A \times B$ = **Cartesian product** of $A$ and $B$:
$$A \times B = \{(x,y) \mid x \in A \text{ and } y \in B\}$$

= all ordered pairs $(x,y)$ such that $x \in A$ and $y \in B$.

**Note:** Order matters — $(3,4) \ne (4,3)$.

---

## 7. Complement of a Set

**Complement of $B$:** $\overline{B}$ or $B^c$:
$$\overline{B} = \{x \mid x \notin B\}$$

---

## 8. Basic Set Operations

Given two sets $A$ and $B$:

$$A \cup B = \{x \mid x \in A \text{ or } x \in B\}$$
$$A \cap B = \{x \mid x \in A \text{ and } x \in B\}$$
$$A - B = \{x \mid x \in A \text{ and } x \notin B\}$$

### Exercise (left to do on your own)
Given two sets $A$ and $B$, prove the following:
1. $A \cap B \subseteq A$
2. $A \cap B \subseteq B$
3. $A \subseteq A \cup B$
4. $A - B = A \cap \overline{B}$

---

## 9. Theorem — Distributive Law for Sets

**Statement:** Consider 3 sets, $A$, $B$, and $C$. Then:
$$A \cap (B \cup C) = (A \cap B) \cup (A \cap C)$$

### Proof — Forward Direction ($\subseteq$)

First we prove that:
$$A \cap (B \cup C) \subseteq (A \cap B) \cup (A \cap C)$$

Consider any arbitrary element $x \in A \cap (B \cup C)$. Then:
$$x \in A \text{ and } x \in B \cup C$$

So:
$$x \in A \text{ and } (x \in B \text{ or } x \in C)$$

Hence:
- $x \in A$ and $x \in B$ — **1st situation**, **or**
- $x \in A$ and $x \in C$ — **2nd situation**

Then:
$$x \in (A \cap B) \cup (A \cap C)$$

Hence:
$$A \cap (B \cup C) \subseteq (A \cap B) \cup (A \cap C)$$

### Proof — Backward Direction ($\supseteq$) — Left as an Exercise

> **From the notebook:** "Now, prove the reverse side as exercise and do it yourself."

**To complete the proof yourself:** Show that $(A \cap B) \cup (A \cap C) \subseteq A \cap (B \cup C)$, by taking an arbitrary element $x \in (A \cap B) \cup (A \cap C)$ and showing it must lie in $A \cap (B \cup C)$ (mirroring the forward-direction argument in reverse). Once both directions are shown, $A \cap (B \cup C) = (A \cap B) \cup (A \cap C)$ follows by the definition of set equality (Section 3 above).
