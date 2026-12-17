# Discrete Structures — Lecture 15 — Cantor's Theorem and Relations

> **Note:** The professor's summary (date, official title, reading list) was not posted yet, so the title above is based on the board contents. Class was taught on the board (no scribbles). Reconstructed from 13 board photos; the page order was checked and is consistent. A few board quirks are listed at the end of the file.

---

## 1. Cantor's Theorem — a Set is Smaller than its Power Set

Notation: $\mathcal{P}(S) = \text{power}(S)$ is the set of all subsets of $S$.

**Theorem:** For any set $S$, $|\mathcal{P}(S)| > |S|$.

**Proof:**

For the empty set: $|\emptyset| = 0$ and $|\mathcal{P}(\emptyset)| = |\{\emptyset\}| = 1$.

**Step 1: $|S| \le |\mathcal{P}(S)|$.**
Define $f: S \to \mathcal{P}(S)$ by $f(x) = \{x\}$.
Observe that if $x \ne y$ are two distinct elements of $S$, then $\{x\} \ne \{y\}$. Hence, $f$ is an injective function.
It implies that $|S| \le |\mathcal{P}(S)|$.

**Step 2: there is no surjection from $S$ onto $\mathcal{P}(S)$.**
It is sufficient to prove that there cannot exist any surjective function $h: S \to \mathcal{P}(S)$.

Suppose, for the sake of contradiction, that $g: S \to \mathcal{P}(S)$ is a surjective function.

Define a set
$$F = \{x \in S \mid x \notin g(x)\}$$
Observe that $F \subseteq S$.

By assumption, $g$ is surjective. Then there exists $y \in S$ such that $g(y) = F$.

- Suppose $y \in F$. Then $y \notin g(y)$.
- Suppose $y \notin F$. Then $y \in g(y)$.

This contradicts that $F = g(y)$. *(Since $g(y) = F$, "$y \in g(y)$" and "$y \in F$" must agree, but each case above makes them disagree.)*

Hence, $F \ne g(y)$ for any $y \in S$. Therefore, $g$ is not surjective.

Hence, $|S| < |\mathcal{P}(S)|$. $\blacksquare$

*(Board diagram: $S$ on the left, $\mathcal{P}(S)$ on the right, each element of $S$ sent by $g$ to one subset; the set $F$ is a subset that no element hits.)*

### Comparing cardinalities
For $f: A \to B$: $|A| \le |B|$ and $|B| \le |A|$ are both written on the board. *(The conditions were not written; the ones used in the proof above are: an injection $A \to B$ gives $|A| \le |B|$, and a surjection $A \to B$ gives $|B| \le |A|$.)*

### Different sizes of infinity (summary board)
- $(0,1)$ is uncountable.
- $|\mathbb{N}| = |\mathbb{Z}|$
- $|\mathbb{N}| < |\mathbb{R}|$
- $|\mathbb{N}| < |(0,1)|$

---

## 2. Relations

**Definition:** A **relation** $R$ on a set $A$ is a subset of $A \times A$.
$$R \subseteq A \times A = \{(x, y) \mid x, y \in A\}$$

### Examples on $\mathbb{N}$
$$R_1 = \{(x, y) \in \mathbb{N} \times \mathbb{N} \mid x \le y\}$$
$$R_2 = \{(x, y) \in \mathbb{N} \times \mathbb{N} \mid y \text{ is divisible by } x\}$$

### Example on a finite set
$A = \{1, 2, 3, 4\}$
$$R_3 = \{(x, y) \in A \times A \mid y \text{ is divisible by } x\}$$
$$= \{(1,1), (1,2), (1,3), (1,4), (2,2), (2,4), (3,3), (4,4)\}$$

### Examples on $\mathbb{Z}$
$$R_4 = \{(x, y) \in \mathbb{Z} \times \mathbb{Z} \mid x = y \text{ or } x = -y\}$$
$$R_5 = \{(x, y) \mid y = x + 1\}$$
$$R_6 = \{(x, y) \mid x + y \le 3\}$$

### Combining relations
If $R_1$ and $R_2$ are two relations on a set $B$, then each of the following is again a relation on $B$:
1. $R_1 \cup R_2$
2. $R_1 \cap R_2$
3. $R_1 \oplus R_2$
4. $R_1 - R_2$

---

## 3. Properties of Relations

**Reflexive:** A relation $R$ on a set $B$ is **reflexive** if for every $x \in B$, $(x, x) \in R$.

**Symmetric:** A relation $R$ on a set $B$ is **symmetric** if for every $x, y \in B$, if $(x, y) \in R$ then $(y, x) \in R$.

**Transitive:** A relation $R$ on $B$ is **transitive** if for every $a, b, c \in B$, if $(a, b), (b, c) \in R$, then $(a, c) \in R$.

**Antisymmetric:** For every $x, y \in B$, $(x, y) \in R$ and $(y, x) \in R$ implies that $x = y$.

**Example:**
$$R_8 = \{(1,1), (2,2), (3,3), (4,4), (2,3), (1,3), (3,1)\}$$
*(The pair $(2,3)$ is written above the list as an insertion; I placed it where the caret points.)*

---

## 4. Equivalence Relations, Partial Orders, Total Orders

**Equivalence relation:** reflexive, symmetric and transitive.

**Partial order:** reflexive, antisymmetric and transitive.

**Comparable:** Let $R$ be a partial order on $B$. Two elements $x, y \in B$ are **comparable with respect to $R$** if $(x, y) \in R$ or $(y, x) \in R$.

**Total order:** If for every $x, y \in B$, $(x, y) \in R$ or $(y, x) \in R$, then $R$ is a **total order**.

---

## 5. Theorem — $x - y \in \mathbb{Z}$ is an Equivalence Relation on $\mathbb{R}$

**Theorem:** Let $S$ be a relation on $\mathbb{R}$ such that
$$S = \{(x, y) \mid x - y \in \mathbb{Z}\}$$
Then $S$ is an equivalence relation.

**Proof of reflexivity:** Consider any arbitrary $b \in \mathbb{R}$. Then $b - b = 0 \in \mathbb{Z}$. Hence, $(b, b) \in S$. Therefore, $S$ is reflexive.

**Proof of symmetricity:** Consider any $a, b \in \mathbb{R}$. Assume that $(a, b) \in S$. Then $a - b \in \mathbb{Z}$. Then $b - a = -(a - b) \in \mathbb{Z}$. Hence, $(b, a) \in S$. Therefore, $S$ is symmetric.

**Proof of transitivity:** Consider any $a, b, c \in \mathbb{R}$. Assume that $(a, b), (b, c) \in S$. Then $a - b \in \mathbb{Z}$ and $b - c \in \mathbb{Z}$.

Observe that
$$a - c = (a - b) + (b - c)$$
As the sum of two integers is an integer, $a - c \in \mathbb{Z}$. Hence, $(a, c) \in S$. Therefore, $S$ is transitive.

Since $S$ is reflexive, symmetric and transitive, $S$ is an equivalence relation. $\blacksquare$

---

## Reconstruction notes (for your reference)

- Photos 1–3 are Cantor's theorem; photo 4 is the summary board. Photos 5–11 are the relations definitions, and several boards were extended over time (photos 5 and 10 are the same board, as are 6 and 8, and 7, 9 and 11). I merged them into the logical order above. Photos 12–13 are the equivalence-relation proof.
- The board's antisymmetric definition writes "$(x,y), (y,x) \in B$"; it should be $\in R$, which is what I wrote.
- The examples jump from $R_6$ to $R_8$; no $R_7$ appears in any photo.
- The last line of photo 4 is written as "$< (0,1)$" under "$|\mathbb{N}| < |\mathbb{R}|$"; I read it as $|\mathbb{N}| < |(0,1)|$.
- For $R_8$: without the inserted $(2,3)$ the list is reflexive, symmetric and transitive; with it the relation is reflexive but not symmetric and not transitive. I could not tell from the photos which version the professor intended, so check this against your own memory of the class.
