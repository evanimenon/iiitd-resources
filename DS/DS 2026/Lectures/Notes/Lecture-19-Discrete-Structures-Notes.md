# Discrete Structures — Lecture 19 (date not available) — Permutations, Combinations and Combinatorial Proofs

> **Source:** scanned PDF of board photos (16 pages, no text layer). Page order was checked from the content and differs from the PDF order (see Reconstruction notes).
> **Professor's note:** not available yet, so the title above is taken from the board contents and no date or Rosen reading is given.

---

## 1. Opening problems

**(1)** How many ways can we select 3 students out of 6 students to stand in a line for picture?

**(2)** How many ways can we form a committee of 3 students from a group of 6 students.

Board diagrams next to the problems:

- The group of students is written as $\{A_1, A_2, A_3, A_4, A_5, A_6\}$ "= all 6 students".
- A horizontal line with three marked positions, with sample line-ups written along it:
  - above the line: $A_6,\ A_5,\ A_2$
  - just below the line: $A_2,\ A_6,\ A_5$
  - lower still: $A_4,\ A_1,\ A_3$

---

## 2. Solution of (1): order matters

(1) Order in which the students stand in a line matters.

- The first student can be selected in $6$ ways.
- For each such selection of the first student, the second student can be selected in $5$ ways. Hence, total $(6\times 5)$ ways.
- Subsequently, the third student can be selected in $4$ different ways. (Boxed on the board: **3-permutation**.)

Hence, the total number of ways of selection is $(6\times5\times4)$.

There are $6$ distinct objects. The number of **ordered arrangements** of $3$ objects out of $6$ objects.

---

## 3. Q1 — $r$-permutations

**(Q1)** If there are $n$ distinct objects, how many ways can we have ordered arrangements of $r$ objects?

Board label: **$r$-Permutations** (boxed). Board diagrams:

- A line with three positions, with one line-up above ($A_3,\ A_6,\ A_2$) and one below ($A_2,\ A_3,\ A_6$).
- Next to the box, two written triples: $A_1, A_3, A_4$ and, boxed, $A_4, A_2, A_5$.

**Solution (board).**

- The first object can be selected in $n$ ways.
- For each choice of the first object, the 2nd object can be selected in $(n-1)$ ways. Hence, a total of $n(n-1)$ ways.
- $\vdots$
- For each fixed choice of the first $(r-1)$ objects, the $r$-th object can be selected in $(n-r+1)$ ways, that is $n-(r-1)$.

Side list written on the board:

$$1\text{st} \to n,\quad 2\text{nd} \to n-1,\quad 3\text{rd} \to n-2,\quad \vdots,\quad r\text{-th} \to n-(r-1)$$

Hence, the total number of ways to choose **$r$-permutations** is

$$n(n-1)(n-2)\cdots(n-r+1) \qquad (\text{boxed: } {}^{n}P_{r})$$

**$n$-permutation** is $n(n-1)(n-2)\cdots 1 = n!$

The number of $n$-permutations of $n$ objects. *(This line is written at the top of a later photo, under the Q1 work. It reads as a caption for the $n!$ line.)*

---

## 4. Solution of (2) and Q2 — $r$-element subsets

Under problem (2) the board adds the count

$$\frac{6\times5\times4}{3!}$$

and the symbols $\binom{n}{r}$ and $\binom{6}{3}$.

*(Addition: the photos show no spoken or written reason for dividing by $3!$. The usual reason is that each 3-element committee is counted $3!$ times among the $6\times5\times4$ ordered selections, once per ordering. Also, $\tfrac{6\cdot5\cdot4}{3!} = 20$.)*

**(Q2)** If there is a set of $n$ elements, then the number of ways of choosing an $r$-element subset is

$$\frac{n(n-1)\cdots(n-r+1)}{r!} = \frac{n!}{r!\,(n-r)!}$$

$${}^{n}C_{r} = \binom{n}{r} \qquad\qquad = \binom{n}{r}$$

*(Both "$=\binom{n}{r}$" expressions are on the board: one after ${}^nC_r$ and one at the far right after the factorial fraction.)*

---

## 5. Combinatorial proof

Boxed term: **COMBINATORIAL PROOF**, with two branches:

- **Bijective Proof**
- **Counting Arguments** to prove that both sides of the identity are equal.

---

## 6. Q3 — Symmetry of binomial coefficients

**(Q3)** Let $n$ and $k$ be two nonnegative integers such that $n \ge k$. Then

$$\binom{n}{k} = \binom{n}{n-k}.$$

**Proof.** Consider a set $S$ of $n$ elements.

Let $\mathcal{B}$ denote the collection of all subsets of $S$ each having exactly $k$ elements. $|\mathcal{B}| = \binom{n}{k}$.

Let $\mathcal{D}$ denote the collection of all subsets of $S$ with exactly $(n-k)$ elements. Then $|\mathcal{D}| = \binom{n}{n-k}$.

Define $g : \mathcal{B} \to \mathcal{D}$ by

$$g(A) = S - A.$$

Informally, $g$ maps $A$ to the complement of $A$.

**$g$ is injective.** Consider $A_1, A_2 \in \mathcal{B}$ such that $A_1 \neq A_2$.

- $g(A_1) = S - A_1$ and $g(A_2) = S - A_2$.
- As $A_1 \neq A_2$, there exists $x \in A_1$ such that $x \notin A_2$.
- Then $x \notin S - A_1$ and $x \in S - A_2$.
- Hence, $S - A_1 \neq S - A_2$.

Therefore, $g$ is injective.

*(Addition: choosing $x\in A_1\setminus A_2$ rather than the other way round is allowed because $|A_1|=|A_2|=k$, so neither set is contained in the other.)*

**$g$ is surjective.** Consider a set $B \in \mathcal{D}$. Note that $|B| = n-k$ and $|S-B| = k$. Then $g(S-B) = B$.

*(Addition: $|S-B|=k$ is what shows $S-B\in\mathcal{B}$, so $g(S-B)$ is defined.)*

Hence, $g$ is surjective.

Therefore, $g$ is a bijection.

Hence, proved $\binom{n}{k} = \binom{n}{n-k}$. $\blacksquare$

Board box next to the surjectivity part: **PROVE USING COMBINATORIAL ARGUMENT**. A bracket runs from the end of the "Note that $|B| = n-k$ and $|S-B| = k$" line down to this box.

---

## 7. Q3 (second item with this label) — Pascal's Identity

**(Q3)** Let $n$ and $k$ be two positive integers such that $n \ge k$. Then, prove by combinatorial argument that

$$\binom{n}{k} = \binom{n-1}{k-1} + \binom{n-1}{k}.$$

**Proof.** Let $\mathcal{B}$ be the collection of all subsets of an $n$-element set $S$ of size exactly $k$.

Then LHS $= |\mathcal{B}| = \binom{n}{k}$.

Fix an arbitrary element $x \in S$.

Consider any $A \in \mathcal{B}$. Hence $A \subseteq S$ and $|A| = k$.

There are two possible cases: (i) $x \in A$, (ii) $x \notin A$.

Board diagram: a blob $S$ with an element $x \in S$ marked. Below it, "$A \in \mathcal{B}$" splits into two branches:

- $x \in A \Rightarrow A - \{x\} \subseteq S - \{x\}$, labelled $\binom{n-1}{k-1}$.
- $x \notin A \Rightarrow A \subseteq S - \{x\}$, labelled $\binom{n-1}{k}$.

**Case (i): $x \in A$.** Then $A - \{x\} \subseteq S - \{x\}$.

Since $|S - \{x\}| = n-1$ and $|A - \{x\}| = k-1$, there are $\binom{n-1}{k-1}$ possible subsets that contains $x$.

**Case (ii): $x \notin A$.** Then $A \subseteq S - \{x\}$.

Since $|S - \{x\}| = n-1$ and $|A| = k$, there are $\binom{n-1}{k}$ possible subsets of $S$ that does not contain $x$.

Hence, the total number of all subsets of $S$ with exactly $k$ elements is

$$\binom{n-1}{k-1} + \binom{n-1}{k} = \text{RHS} \qquad (\text{arrow on the board: "same as } |\mathcal{B}|\text{"})$$

Therefore, LHS $=$ RHS. $\blacksquare$

Board label: **PASCAL's IDENTITY**.

*(Addition: the board does not say why the two cases can simply be added. Every $A\in\mathcal{B}$ falls in exactly one case, so the case counts add.)*

---

## 8. Pascal's Identity — bijection set-up (as far as the photos go)

Added below the Pascal's Identity label:

- $\mathcal{D}_1 =$ all subsets of $S - \{x\}$ of size $k$.
- $\mathcal{D}_2 =$ all subsets of $S - \{x\}$ of size $(k-1)$.

$$g : \mathcal{B} \to \mathcal{D}_1 \cup \mathcal{D}_2 \qquad\qquad f : \mathcal{D}_1 \cup \mathcal{D}_2 \to \mathcal{B}.$$

*(Addition: $\mathcal{D}_1$ and $\mathcal{D}_2$ are disjoint because their sets have different sizes, so $|\mathcal{D}_1\cup\mathcal{D}_2| = |\mathcal{D}_1| + |\mathcal{D}_2|$.)*

Definition of $f$ (board):

$$f(A) = \begin{cases} A & \text{if } A \in \mathcal{D}_1 \\ A \cup \{x\} & \text{if } A \in \mathcal{D}_2 \end{cases}$$

Then, written below it:

$$B \in \mathcal{B}.\qquad x \in B \to\ \in f(B - \{x\})\ (\text{with } B-\{x\} \text{ underlined}),\qquad x \notin B \to B.\ f(B)$$

*(I could not read these last two lines with certainty. Guess: they say $B = f(B-\{x\})$ when $x\in B$, and $B = f(B)$ when $x\notin B$, that is, that every $B\in\mathcal{B}$ is an image under $f$. The definition of $g$ and the rest of the bijection argument are not on the photos.)*

---

## Reconstruction notes

- **Page order.** The PDF pages are not in lecture order. The order I used, in PDF page numbers, is: 1, 2, 3, 4, 5, 6, 10, 7, 8, 9, 12, 11, 13, 14, 15, 16.
  - Pages 1, 3 and 5 are the same board photographed three times, each time with more written on it. Page 1 has the two problems. Page 3 adds Q1 and the committee box. Page 5 adds $(6\times5\times4)/3!$ and the binomial symbols. Page 2 is the solution of (1), and page 4 is the solution of Q1.
  - Page 6 is the Q2 board. Page 10 is a wider photo of the same board with the **COMBINATORIAL PROOF** box added. Q2 text is still visible at its top.
  - Pages 7, 8 and 9 are the Q3 proof in order. Page 9 sits on a board with faded leftovers of problem (1) at the top.
  - Page 12 has the Pascal statement and start of the proof. Page 11 has only the case diagram on a board with the upper part blank. Page 13 has the cases text plus the same diagram, so it is the later photo. Pages 14 and 15 are the same board, and page 15 adds $\mathcal{D}_1$, $\mathcal{D}_2$, $g$, $f$.
  - Page 16 is the Case-(i)/(ii) board of page 13 re-photographed after the diagram was erased and the definition of $f$ was written there. I placed it after page 15 because it uses $\mathcal{D}_1$ and $\mathcal{D}_2$, which are first defined on page 15.
- **Inferred placement of the COMBINATORIAL PROOF box (page 10).** I placed it after Q2 and before Q3 because the photo is the Q2 board with the box added. It could instead have been written after the Q3 proof. Please check against your memory of class.
- **Two Q3 labels.** Both the symmetry identity (page 7) and Pascal's identity (page 12) are labelled "Q3" in the top-left corner. I kept the labels as written and did not renumber.
- **Differences between the two statements.** The symmetry identity says "nonnegative integers"; the Pascal statement says "positive integers". Both say $n \ge k$.
- **Board slips.**
  - Page 9 writes the last line as $\binom{h}{n-k}$. This is clearly a slip for $\binom{n}{n-k}$, and I wrote $n$.
  - The board repeats "$=\binom{n}{r}$" twice in Q2 (kept as written).
- **Symbol reading.** I read the looped letter used for the second collection in Q3 as $\mathcal{D}$ and the one for the first collection as $\mathcal{B}$. Both are handwritten script letters.
- **Missing justification for $\div 3!$.** The board shows $(6\times5\times4)/3!$ with no written reason. The reason in my italic note is an addition.
- **Bracket on page 9.** The bracket from the "Note that…" line to the "PROVE USING COMBINATORIAL ARGUMENT" box is ambiguous. It may mean the whole identity is to be proved in the combinatorial way, or that the two size claims are the part to justify.
- **Different set notation on the pages.** Page 1 writes the set of students with curly braces and "= all 6 students". Pages 3 and 5 show $A_1,\dots,A_6$ in a tilted box without that label.
- **Unfinished bijection.** The photos end partway through the bijective version of Pascal's identity. The definition of $g$, the argument that $f$ is well defined and bijective, and the conclusion are not shown. The professor may have finished it verbally, or a later photo may exist. Nothing is marked as an exercise on the board.
- **Scanner artifacts.** Every page has an "OKEN Scanner" mark, and most pages have a small red-and-black stamp in a corner. Neither is part of the lecture.
