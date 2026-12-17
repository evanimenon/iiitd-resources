# Discrete Structures — Lecture 20 (date not available) — Combinatorial Proofs: Vandermonde's Identity, Hockey-Stick Identity, and Subset Cardinalities

> **Source:** scanned PDF of board photos (`DS Lec 20.pdf`, 13 pages, no text layer). Page order was checked from the content and differs slightly from the PDF order (see Reconstruction notes).
> **Professor's note:** not available yet, so the title above is taken from the board contents and no date or Rosen reading is given.

---

## 1. Recap: Subsets vs. Binary Strings and Proof Techniques

Board header notes (continuing from Lecture 19):

- **BIJECTIVE PROOF** and **COUNTING ARGUMENT**
- Pascal's Identity written on the left board: $\binom{n}{k} = \binom{n-1}{k-1} + \binom{n-1}{k}$, alongside a small diagram of a set $S$ containing $B \subseteq S$ with $|B| = k$ and a marked element $(x)$.
- **Key equivalence (board):** For a set $S$ of $n$ elements,
  $$\text{The number of subsets of } S \text{ with exactly } k \text{ elements} = \text{The number of } n\text{-bit binary strings with exactly } k \text{ many } 1\text{'s} = \binom{n}{k}.$$

*(Note: A small $n$-bit string sketch $a_1\, a_2 \dots$ with sample string $0101$ appears at the top of the board to illustrate the correspondence.)*

---

## 2. Vandermonde's Identity

**Theorem (board).**
$$\binom{m+n}{r} = \sum_{k=0}^{r} \binom{m}{k}\binom{n}{r-k}.$$

**Proof (Counting Argument).** Let $S$ be a set of $m+n$ elements, partitioned into two sets $S_1 \cup S_2 = S$, $S_1 \cap S_2 = \emptyset$ such that $|S_1| = m$ and $|S_2| = n$.

- **LHS** denotes the number of subsets of $S$ with $r$ elements.
- An arbitrary subset $B \subseteq S$ with $r$ elements can be partitioned as
  $$B_1 = S_1 \cap B, \qquad B_2 = S_2 \cap B.$$

*(Board diagram: a large oval $S$ split down the middle into $S_1$ and $S_2$, with an inner subset oval $B$ split across the boundary into $B_1$ and $B_2$. Beside it is a note for the bijective version: $f(B) = (B_1, B_2)$ where $B_1 = S_1 \cap B$ and $B_2 = S_2 \cap B$.)*

Then an $r$-element subset from $S$ can be picked by picking $k$ elements from $S_1$ and $(r-k)$ elements from $S_2$, for every $k = 0, 1, 2, \dots, r$:

1. $k$ elements from $S_1$ can be picked in $\binom{m}{k}$ ways.
2. $(r-k)$ elements from $S_2$ can be picked in $\binom{n}{r-k}$ ways.

**RHS** counts the total number of ways in which $k$ elements can be chosen from $S_1$, and for all such choices $(r-k)$ elements can be chosen from $S_2$, summed over $k = 0, 1, \dots, r$.

Hence, $\text{LHS} = \text{RHS}$. $\blacksquare$

*(Addition: By the Product Rule, for each fixed $k$ there are $\binom{m}{k}\binom{n}{r-k}$ ways to form the subset $B$. Since the cases for $k = 0, 1, \dots, r$ are mutually exclusive and exhaustive, summing over $k$ gives the total count.)*

---

## 3. Hockey-Stick Identity (Binary String Argument)

**Identity (board).**
$$\binom{n+1}{r+1} = \sum_{j=r}^{n} \binom{j}{r}.$$

*(Note: The statement itself is written at the top of the board above the proof; the LHS $\binom{n+1}{r+1}$ is partially cropped in the photo, while the RHS $\sum_{j=r}^{n} \binom{j}{r}$ is visible and matches the derivation below.)*

**Proof (board).** **LHS** counts the number of binary strings of length $(n+1)$ that have exactly $(r+1)$ many $1$'s.

Board diagram: a horizontal sequence of $(n+1)$ bit positions:
$$a_1\ a_2 \dots a_r\ a_{r+1} \dots a_k \dots a_{n+1}$$
with an arrow pointing to $a_k$ labelled **"Last appearance of $1$"** and **"$(r+1)$-th $1$"**, and a brace over $a_1 \dots a_{k-1}$ labelled **"$r$ many $1$'s"**.

- Observe that the $(r+1)$-th $1$ (from the left) appears in the $(r+1)$-th bit or $p$-th bit such that $p \ge r+1$.
- Suppose that the last $1$ (the $(r+1)$-th $1$) appears in the $k$-th position. Then the rest $r$ many $1$'s must appear in the previous $(k-1)$ positions *(and all positions after $k$ must be $0$)*.
- The number of strings in which the last $1$ appears in the $k$-th position is the number of $(k-1)$-bit binary strings with exactly $r$ ones, which is $\binom{k-1}{r}$.
- This $k$-th position can vary from $k = r+1, r+2, \dots, n+1$.

Then the total number of such binary strings is
$$\sum_{k=r+1}^{n+1} \binom{k-1}{r} = \binom{r}{r} + \binom{r+1}{r} + \dots + \binom{n}{r} = \sum_{j=r}^{n} \binom{j}{r} = \text{RHS}.$$

Hence, $\text{LHS} = \text{RHS}$. $\blacksquare$

---

## 4. Parity of Subset Cardinalities (Bijective Proof)

**Theorem (board).** For every nonempty finite set $S$, the number of subsets with even cardinality is the same as the number of subsets of $S$ with odd cardinality.

**Small example on the board.** For $S = \{a, b\}$, the bijection pairs even-sized subsets with odd-sized subsets by toggling the element $a$:

| Even-cardinality subset | Operation | Odd-cardinality subset |
|---|---|---|
| $\emptyset$ | $\emptyset \to \emptyset \cup \{a\}$ | $\{a\}$ |
| $\{a, b\}$ | $\{a, b\} \to \{a, b\} - \{a\}$ | $\{b\}$ |

*(Board sketch: two columns showing $\{\emptyset, \{a, b\}\}$ mapped via arrows to $\{\{a\}, \{b\}\}$.)*

**Proof (board).** Consider a finite nonempty set $S$.

- Let $\mathcal{B}_1$ denote the collection of subsets of $S$ with **odd** cardinality.
- Let $\mathcal{B}_2$ denote the collection of subsets of $S$ with **even** cardinality.

Consider an arbitrary element $x \in S$ *(which exists because $S$ is nonempty)*.

Define $f : \mathcal{B}_2 \to \mathcal{B}_1$ by
$$f(D) = \begin{cases} D \cup \{x\} & \text{if } x \notin D \\ D - \{x\} & \text{if } x \in D \end{cases}$$

*(Addition: Notice that $f$ is well-defined because if $|D|$ is even, adding $x \notin D$ gives $|D \cup \{x\}| = |D| + 1$ (odd), and removing $x \in D$ gives $|D - \{x\}| = |D| - 1$ (odd), so $f(D) \in \mathcal{B}_1$ in both cases.)*

**1. $f$ is surjective.** Consider any $B \subseteq S$ with odd cardinality (i.e., $B \in \mathcal{B}_1$).
- If $x \in B$, then $B - \{x\} \in \mathcal{B}_2$ (even cardinality) and $f(B - \{x\}) = (B - \{x\}) \cup \{x\} = B$.
- If $x \notin B$, then $B \cup \{x\} \in \mathcal{B}_2$ (even cardinality) and $f(B \cup \{x\}) = (B \cup \{x\}) - \{x\} = B$.

Hence, $f$ is surjective.

**2. $f$ is injective.** Consider $A, B \in \mathcal{B}_2$ such that $A \neq B$. There are three cases:

- **Case 1: $x \in A$ and $x \in B$.** Then $f(A) = A - \{x\}$ and $f(B) = B - \{x\}$. Since $A \neq B$ and $x \in A \cap B$, there exists $y \in B - \{x\}$ such that $y \notin A - \{x\}$ (or there is $y \in A - \{x\}$ such that $y \notin B - \{x\}$). Hence $f(A) \neq f(B)$.
- **Case 2: $x \notin A$ and $x \notin B$.** Then $f(A) = A \cup \{x\}$ and $f(B) = B \cup \{x\}$. By similar arguments *(since $A \neq B$ and neither contains $x$, an element distinguishing $A$ and $B$ still distinguishes $A \cup \{x\}$ and $B \cup \{x\}$)*, $f(A) \neq f(B)$.
- **Case 3: $x \in A$ and $x \notin B$** *(or vice versa)*. Then $f(A) = A - \{x\}$ and $f(B) = B \cup \{x\}$. Here $x \in f(B)$ but $x \notin f(A)$. Hence $f(A) \neq f(B)$.

Therefore, $f$ is injective.

Since $f$ is both injective and surjective, $f$ is a bijection, so $|\mathcal{B}_2| = |\mathcal{B}_1|$. $\blacksquare$

---

## 5. Additional Identities and Function Counting Set-up (End of Board)

At the end of the lecture, the following identities and set-up notes were written on the board:

1. **Sum of Binomial Coefficients:**
   $$\sum_{k=0}^{n} \binom{n}{k} = 2^n$$
   - **RHS:** The number of all possible subsets of a set $S$ of $n$ elements *(or the number of $n$-bit binary strings)*.
   - **LHS:** Counts the same subsets grouped by size $k = 0, 1, \dots, n$.

2. **Binomial Theorem / Weighted Sum:**
   $$\sum_{k=0}^{n} \binom{n}{k} r^k = (r+1)^n \qquad \text{(alongside } (a+b)^n \text{)}$$
   *(Addition: Setting $a = r$ and $b = 1$ in $(a+b)^n = \sum_{k=0}^n \binom{n}{k} a^k b^{n-k}$ yields this identity; combinatorially, $(r+1)^n$ counts functions/strings over an alphabet of size $r+1$, grouped by the $k$ positions that take one of the $r$ non-default values.)*

3. **Counting Well-Defined Functions:**
   Given two sets $A, B$ with $|A| = n$ and $|B| = m$, the board introduces the set of all functions from $B$ to $A$:
   $$\{ g : B \to A \mid g \text{ is well-defined} \}$$
   *(The count $n^m$ is not yet written on the photographed board and likely continues in Lecture 21.)*

---

## Reconstruction notes

- **Page order.** The 13 PDF pages are mostly in sequence, with two overlapping/interleaved captures:
  - **Page 1 & Page 4:** Same left-hand board photographed twice. Page 1 shows the Pascal's identity recap, the subset-vs-binary-string equivalence, and the **BIJECTIVE PROOF / COUNTING ARGUMENT** header. Page 4 is a closer shot of the bottom half of that board plus the $S = S_1 \cup S_2$ diagram for Vandermonde's identity.
  - **Page 2 & Page 3:** Vandermonde's identity statement and counting proof.
  - **Page 5, Page 6, & Page 7:** Page 5 captures the top of the Vandermonde board (`f(B) = (B_1, B_2)`) together with the top of the adjacent Hockey-Stick identity proof (`LHS counts...`). Pages 6 and 7 continue the Hockey-Stick proof down the board; the bottom of Page 7 still shows leftover chalk from the end of the Vandermonde proof underneath.
  - **Page 8, Page 9, Page 10, & Page 11:** Theorem and bijective proof that even-cardinality and odd-cardinality subsets of a finite nonempty set $S$ are equinumerous. Page 8 gives the theorem and the $\{a, b\}$ example; Page 9 defines $\mathcal{B}_1, \mathcal{B}_2$, and $f$; Page 10 proves surjectivity; Page 11 proves injectivity across the three cases.
  - **Page 12 & Page 13:** Same board photographed twice, showing the even/odd theorem at the top, followed by $\sum_{k=0}^n \binom{n}{k} = 2^n$, $\sum_{k=0}^n \binom{n}{k} r^k = (r+1)^n$, and the set $\{g : B \to A \mid g \text{ is well defined}\}$. Page 13 is the slightly later photo that adds the $\sum_{k=0}^n \binom{n}{k} r^k = (r+1)^n$ line.
- **Board slips and OCR/handwriting clarifications.**
  - **Vandermonde's Identity (Page 2):** Spelled "VANDERMORE'S IDENTITY" on the board; corrected to **Vandermonde's Identity**. Also, the last line of Page 3 ends with "$k = 0, 1, \dots, n$" (a slip for $r$ on the board, since the sum runs to $r$); written as $r$.
  - **Hockey-Stick Identity (Page 5–7):** On Page 5, the top-left of the board shows $\sum_{j=r}^{n} \binom{j}{r}$ (written with $j=r$ below the $\sum$); the LHS $\binom{n+1}{r+1}$ is cut off at the top edge of the photo, though clearly implied by the text "binary strings of length $(n+1)$ that has exactly $(r+1)$ many $1$'s".
  - **Surjectivity proof (Page 10):** The board has glare/fading on "$x \in B$" and "$x \notin B$" in the two bullet lines ("If $[x \in]$ $B$, then $f(B-\{x\}) = B$" and "If $[x \notin]$ $B$, then $f(B\cup\{x\}) = B$"); reconstructed from standard context and the definition of $f$ on Page 9.
  - **Injectivity proof (Page 11):** In Case 3, the board writes "$x \in f(B)$ but $x \notin f(A)$" (with handwriting that looks like "$n \notin f(A)$"); transcribed as $x \notin f(A)$.
- **Scanner artifacts.** Every page contains the "OKEN Scanner" watermark at the bottom right; ignored in the transcription.