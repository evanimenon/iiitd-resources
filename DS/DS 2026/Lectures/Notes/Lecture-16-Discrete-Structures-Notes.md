# Discrete Structures — Lecture 16 — Equivalence Classes, Partitions and Partial Orders

> **Note:** The professor's summary (date, official title, reading list) was not posted yet, so the title above is based on the board contents. Class was taught on the board (no scribbles). Reconstructed from 9 board photos; the page order was checked and is consistent. A few board quirks are listed at the end of the file.

---

## 1. Equivalence Classes

Let $S$ be an equivalence relation on $B$. Then for every $x \in B$, the **equivalence class of $x$** is
$$[x]_S = \{\, y \in B \mid (x, y) \in S \,\}$$

**Example:** $S = \{(x, y) \mid x - y \in \mathbb{Z}\}$, $S \subseteq \mathbb{R} \times \mathbb{R}$.

$$[2.7]_S = \{\dots, -3.3, -2.3, \dots, 0.7, 1.7, 2.7, 3.7, \dots\}$$

$$[1.4]_S = \{\dots, -3.6, -2.6, -1.6, \dots, 0.4, 1.4, 2.4, 3.4, \dots\} = \{\, y \in \mathbb{R} \mid y = 1.4 + x \text{ for some } x \in \mathbb{Z} \,\}$$

---

## 2. Theorem — Two Equivalence Classes are Equal or Disjoint

**Theorem:** Let $S$ be an equivalence relation on $B$. Then for every $x, y \in B$,
$$[x]_S = [y]_S \quad \text{or} \quad [x]_S \cap [y]_S = \emptyset$$

**Preliminary observation:** Let $b \in [x]_S$. Then $(x, b) \in S$. Since $S$ is an equivalence relation, $(b, x) \in S$. Conversely, if $b \notin [x]_S$, then $(x, b) \notin S$, and then $(b, x) \notin S$.

It is enough to prove:

- **(i)** If $(x, y) \in S$, then $[x]_S = [y]_S$.
- **(ii)** If $[x]_S \cap [y]_S \ne \emptyset$, then $(x, y) \in S$.

*(Together they give the theorem: if the classes intersect, then (ii) gives $(x,y) \in S$ and (i) gives $[x]_S = [y]_S$; otherwise they are disjoint.)*

### Proof of (ii)
Consider any $b \in [x]_S \cap [y]_S$. Then $(x, b) \in S$.
As $S$ is symmetric, $(b, x) \in S$.
Also, $(y, b) \in S$ and $(b, y) \in S$ by similar reason.
Since $(x, b), (b, y) \in S$, hence $(x, y) \in S$ (transitivity).
Similarly, as $S$ is symmetric, $(y, x) \in S$.

### Proof of (i)
Suppose that $(x, y) \in S$. Then $(y, x) \in S$ because $S$ is symmetric.

**$[x]_S \subseteq [y]_S$:** Consider any arbitrary $p \in [x]_S$. Then $(x, p) \in S$ and $(p, x) \in S$.
Then $(y, p) \in S$ as $S$ is transitive (from $(y, x), (x, p) \in S$).
Hence $p \in [y]_S$. Therefore, $[x]_S \subseteq [y]_S$.

**$[y]_S \subseteq [x]_S$:** Consider any $q \in B$ such that $q \in [y]_S$. Then $(q, y), (y, q) \in S$.
As $(x, y), (y, x) \in S$ and $S$ is transitive, $(x, q) \in S$, also $(q, x) \in S$.
Hence $q \in [x]_S$. Therefore, $[y]_S \subseteq [x]_S$.

Hence proved: $[x]_S = [y]_S$. $\blacksquare$

---

## 3. Partitions

The collection of all equivalence classes $\{\, [x]_S \mid x \in B \,\}$ is a **partition** of $B$:
$$\bigcup_{x \in B} [x]_S = B$$
*(Each $x$ lies in its own class $[x]_S$ by reflexivity, so the classes cover $B$; by Section 2 they are pairwise equal or disjoint.)*

**Example:** $B = \{1, 2, 3, 4\}$ has the partition $\{\{1\}, \{2\}, \{3, 4\}\}$.

**Definition (partition of a set):** $\mathcal{R}$ is a **partition** of a set $B$ if $\mathcal{R} \subseteq \text{power-set}(B)$ such that

1. for every $B_1, B_2 \in \mathcal{R}$ (with $B_1 \ne B_2$), $B_1 \cap B_2 = \emptyset$.
2. $\displaystyle \bigcup_{X \in \mathcal{R}} X = B$.

---

## 4. Partial Orders — Minimal, Maximal, Least and Greatest Elements

Let $S$ be a partial order on $B$. We write
$$(a, b) \in S \quad \text{as} \quad a \le_S b$$

**Minimal element:** An element $x \in B$ is **minimal** with respect to $S$ if there does not exist any element $y \in B$ such that $y \ne x$ and $y \le_S x$ (i.e., $(y, x) \in S$).

**Maximal element:** An element $x \in B$ is **maximal** with respect to $S$ if there exists no element $y \ne x$ such that $x \le_S y$ (i.e., $(x, y) \in S$).

**Least and greatest:** If the minimal (maximal) element is unique, say $x^*$ ($y^*$), then $x^*$ is the **least element** (smallest) and $y^*$ is the **greatest element**. *(This is for finite sets, which is the setting of the examples.)*

### Example — divisibility on $\{1, 2, 3, 4, 6\}$
$$S = \{(x, y) \mid y \text{ is divisible by } x\}$$

Notation: $1 \le_S 2$, $1 \le_S 3$.
Pairs listed on the board: $(1,2), (1,3), (1,4), (2,4), (3,6), (2,6)$.

*(Diagram: arrows $1 \to 2$, $1 \to 3$, $2 \to 4$, $2 \to 6$, $3 \to 6$, and long arcs $1 \to 4$ and $1 \to 6$.)*

**Chain:** the word "Chain" is written under the diagram together with $\{(1,6), (1,1), (6,6)\}$, which is the relation restricted to $\{1, 6\}$; $1$ and $6$ are comparable. *(The definition was not written on the board; the standard one is: a chain is a subset in which every two elements are comparable.)*

### Same example with $12$ added
The diagram is extended with $12$ at the top: arrows $4 \to 12$ and $6 \to 12$.

*(My reading of the two diagrams: in the first, $1$ is the unique minimal element, hence the least element, while $4$ and $6$ are both maximal, so there is no greatest element. Adding $12$ makes it the unique maximal element, hence the greatest element.)*

### Another example
$\{1, 2, 4, 5, 10, 12, 15, 16, 20\}$ with $S = \{(x, y) \mid y \text{ is divisible by } x\}$.

*(My check: $1$ is the unique minimal element, hence the least element; the maximal elements are $12, 15, 16, 20$, so there is no greatest element.)*

---

## Reconstruction notes (for your reference)

- Photos 1–2 and 6 are one board at different times (photo 6 adds the partition material). Photo 3 continues on photo 4; photo 5 is photo 3 again with the labels "Proof of (ii)" and "Proof of (i)" added. On the board, the first line of the proof of (i) is written above the proof of (ii), and the rest of the proof of (i) comes after it; I separated them.
- Photos 8 and 9 are the same board, extended with $12$ and the last example.
- The board's partition condition 1 says "for every $B_1, B_2 \in \mathcal{R}$, $B_1 \cap B_2 = \emptyset$"; it needs $B_1 \ne B_2$, which I added.
- The pair list for $\{1,2,3,4,6\}$ on the board omits the reflexive pairs and $(1,6)$, although the diagram draws the arc $1 \to 6$.
