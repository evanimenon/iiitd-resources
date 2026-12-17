# Discrete Structures — Lecture 24 (date not available) — Tree Characterizations, Pendant Vertices, Unique Paths, and the Crossing Lemma

> **Source:** scanned PDF of board photos (`DS Lec 24.pdf`, 10 pages, no text layer). Page order was checked from the content; several pages show new proofs written directly beneath leftover chalk from earlier lemmas (see Reconstruction notes).
> **Professor's note:** not available yet, so the title above is taken from the board contents and no date or Rosen reading is given.

## 1. Main Theorem — Equivalent Characterizations of Trees

**Theorem (board — Page 1).** Let $G$ be a tree with $n$ vertices *(note: a connected acyclic graph)*. Then the following statements hold / are equivalent:

* **(i)** $G$ has exactly $n - 1$ edges.

* **(ii)** There is a unique path between every pair of vertices in $G$.

*(Note: To prove property (i) by induction on the number of vertices, the professor introduces two supporting lemmas about pendant vertices first.)*

**Proof of (i) — Set-up (board — Page 1):** Induction on the number of vertices $n$:

* **Base Case (**$n = 1$**):** A single-vertex tree has $0$ edges ($1 - 1 = 0$). Hence, the statement is true.

* **Induction Hypothesis:** Assume a tree with $k$ vertices has exactly $(k - 1)$ edges.

*(Board side note: "pendant = degree-one vertex".)*

## 2. Lemma 1 — Every Tree on $n \ge 2$ Vertices Has at Least Two Pendant Vertices

**Lemma 1 (board — Page 2).** A tree $G$ with $n \ge 2$ vertices has at least two pendant vertices.

**Proof (board — Pages 2 & 3).**

Since a tree $G$ is connected, between every pair of vertices there is a path.

Now consider a path $P$ in $G$ with the **maximum number of vertices**:

$$
P = x_0, x_1, x_2, \dots, x_p.
$$

*(Addition: Since* $n \ge 2$ *and* $G$ *is connected, there is at least one edge, so* $p \ge 1$ *and the endpoints* $x_0$ *and* $x_p$ *are distinct.)*

We argue that $x_0$ and $x_p$ are pendant vertices in $G$ (i.e., $\deg_G(x_0) = 1$ and $\deg_G(x_p) = 1$).

Suppose not. Without loss of generality *(shown on the board for* $x_p$*)*, suppose $\deg_G(x_p) \ge 2$, so $x_p$ has an additional neighbor $w \neq x_{p-1}$. There are two cases:

* **Case 1:** $w$ **is not in** $P$**.** Then extending $P$ by $w$ gives
  

  $$
  x_0, x_1, x_2, \dots, x_p, w,
  $$

  
  which is a path with $(p + 2)$ vertices *(one more than* $P$*)*, leading to a contradiction that $P$ is a path of maximum number of vertices.

* **Case 2:** $w$ **is in** $P$**.** Then let $w = x_i$ for some $i \le p - 2$ *(written on the board as* $w = x_i$*,* $i \ge 2$ *where* $i$ *is the distance back from* $x_p$*; i.e.,* $x_i$ *is not adjacent to* $x_p$ *along* $P$*)*. Then consider
  

  $$
  x_i, x_{i+1}, \dots, x_p, x_i.
  $$

  
  This forms a cycle, which is a contradiction to the assumption that $G$ is a tree.

By the exact same argument, $x_0$ must also be a pendant vertex. Hence, $G$ has at least $2$ pendant vertices. $\blacksquare$

## 3. Lemma 2 & Completing the Induction for (i)

**Lemma 2 (board — Pages 4 & 5).** If $G$ is a tree and $w$ is a pendant vertex of $G$, then $G - \{w\}$ is a tree.

**Proof (board — Pages 4 & 5).**

1. $G - \{w\}$ **is acyclic:** If $G - \{w\}$ has a cycle $D$, then $D$ is also present in $G$, contradicting that $G$ is a tree.

2. $G - \{w\}$ **is connected:** Consider any two vertices $x, y \in V(G - \{w\})$ (so $x, y \neq w$).
   Since $G$ is connected, there is a path $P$ between $x$ and $y$ in $G$:
   

   $$
   P = x, a_0, a_1, a_2, \dots, a_p, y.
   $$

   
   Every internal vertex $a_0, a_1, \dots, a_p$ on this path has degree at least $2$ in $G$ *(since each has both a predecessor and a successor on* $P$*)*. Since $\deg_G(w) = 1$ and $x, y \neq w$, the vertex $w$ cannot appear anywhere on $P$.
   Hence, $P$ does not use $w$, so the path $P$ is present in $G - \{w\}$.

Therefore, $G - \{w\}$ is connected and acyclic, so $G - \{w\}$ is a tree. $\blacksquare$

**Completing the Induction Step for (i) (implicit from Pages 1–5):**

*(Addition: Given a tree* $G$ *with* $k + 1$ *vertices (*$k + 1 \ge 2$*), Lemma 1 guarantees a pendant vertex* $w$*. By Lemma 2,* $G - \{w\}$ *is a tree with* $k$ *vertices, so by the Induction Hypothesis* $G - \{w\}$ *has* $k - 1$ *edges. Adding* $w$ *and its single incident edge back yields* $(k - 1) + 1 = k$ *edges. Thus every tree on* $n$ *vertices has* $n - 1$ *edges.* $\blacksquare$*)*

## 4. Proof of (ii) — Unique Path Between Every Pair of Vertices

**Statement (board — Pages 1, 6, & 7).** In a tree $G$, there is a unique path between every pair of vertices $x, y$.

**Proof (by contradiction — board, Pages 6 & 7).**

Suppose for the sake of contradiction that there exist two distinct paths $P_1$ and $P_2$ between $x$ and $y$:

$$
P_1 = (x = p_0, p_1, p_2, \dots, p_r = y), \qquad P_2 = (x = q_0, q_1, q_2, \dots, q_\ell = y).
$$

*(Board diagram: two paths starting together at* $x = p_0 = q_0$*, diverging at* $p_i = q_i$ *where* $p_{i+1} \neq q_{i+1}$*, and later reconverging at* $p_j = q_k$*, forming a closed loop between the divergence and reconvergence points.)*

Examine the common vertices $P_1 \cap P_2$:

* Let $i$ be the smallest index such that $p_i = q_i$ and $p_{i+1} \neq q_{i+1}$ *(the first vertex where* $P_1$ *and* $P_2$ *diverge)*.

* Next, let $j > i$ be the smallest index in $P_1$ after $i$ such that $p_j = q_k$ for some $k > i$ *(the first vertex where the two paths meet again; hence* $p_{j-1} \neq q_{k-1}$*)*.

Consider the two subpaths:

$$
\hat{P}_1 = (p_i, p_{i+1}, \dots, p_j), \qquad \hat{P}_2 = (q_i, q_{i+1}, \dots, q_k) \quad (\text{where } p_i = q_i \text{ and } p_j = q_k).
$$

Observe that their internal vertices are disjoint:

$$
\{p_{i+1}, \dots, p_{j-1}\} \cap \{q_{i+1}, \dots, q_{k-1}\} = \emptyset.
$$

Then $\hat{P}_1 \cup \hat{P}_2$ *(traversing* $\hat{P}_1$ *from* $p_i$ *to* $p_j$ *and returning along* $\hat{P}_2$ *from* $q_k$ *to* $q_i$*)* forms a **cycle** in $G$, contradicting that $G$ is a tree.

Hence, there is a unique path between every pair of vertices in $G$. $\blacksquare$

## 5. Edge Cuts, the Crossing Lemma, and Disconnecting Edge Sets

### 5.1 Edge Cut Definition

**Definition (board — Page 8).** Given a graph $G = (V, E)$, a partition $(A, B)$ of $V(G)$ such that $A, B \neq \emptyset$, $A \cap B = \emptyset$, and $A \cup B = V(G)$ defines an **edge cut** $E_G(A, B)$:

$$
E_G(A, B) = \{ (x, y) \in E(G) \mid x \in A,\ y \in B \}.
$$

*(Board diagram: two blobs* $A$ *and* $B$ *separated by a dashed cut line with edges crossing between them.)*

### 5.2 Crossing Lemma

**Lemma (Crossing Lemma — board, Pages 8 & 9).** Consider a graph $G$ and a cut $(A, B)$ of $G$. Let $P = (x_0, x_1, \dots, x_{k+1})$ be a walk in $G$ such that $x_0 \in A$ and $x_{k+1} \in B$. Then there exists an edge $(x_i, x_{i+1})$ in $P$ such that $x_i \in A$ and $x_{i+1} \in B$ *(i.e.,* $(x_i, x_{i+1}) \in E_G(A, B)$*)*.

**Proof (via Well-Ordering Principle — board, Page 9).**

Consider the set of all indices whose corresponding vertex on the walk $P$ lies in $B$:

$$
D = \{ i \mid x_i \in B \}.
$$

Since $x_{k+1} \in B$, we have $k + 1 \in D$, so $D \neq \emptyset$ and $D \subseteq \mathbb{N}$ *(specifically* $D \subseteq \{1, 2, \dots, k+1\}$ *since* $x_0 \in A$ *and* $A \cap B = \emptyset$*)*.

By the **Well-Ordering Principle**, there exists a smallest element $m \in D$ *(written as* $k \in D$ *on the board)* such that $m$ is smaller than all other elements in $D$.

* Since $m \in D$, we have $x_m \in B$.

* Since $x_0 \in A$, we have $m \ge 1$, so $m - 1 \notin D$ (by minimality of $m$), which means $x_{m-1} \in A$.

Therefore, $(x_{m-1}, x_m)$ is an edge of $P$ that satisfies $x_{m-1} \in A$ and $x_m \in B$ (i.e., $(x_{m-1}, x_m) \in E_G(A, B)$). $\blacksquare$

### 5.3 Disconnecting Edge Sets Contain an Edge Cut

**Statement (board — Page 10).** Let $G$ be a connected graph and $F \subseteq E(G)$ be a **disconnecting edge set** (i.e., $G - F$ is disconnected). Then there exists a cut $(A, B)$ of $G$ such that

$$
E_G(A, B) \subseteq F.
$$

**Construction & Exercise (board — Page 10):**

Since $G - F$ is disconnected, it splits into connected components $C_1, C_2, \dots, C_k$ ($k \ge 2$). Construct the partition $(A, B)$ by setting:

$$
A = V(C_1), \qquad B = V(G) - A = V(C_2) \cup \dots \cup V(C_k).
$$

*(Board diagram: component* $C_1$ *on the left side of a dashed cut line in* $A$*, and components* $C_2, \dots, C_k$ *on the right side in* $B$*, with original edges of* $F$ *crossing between* $C_1$ *and* $C_2, C_k$*.)*

* **Exercise (board):** Complete the argument that $E_G(A, B) \subseteq F$.

*(Addition — Solution sketch to the exercise: Suppose for contradiction there is an edge* $e = (u, v) \in E_G(A, B)$ *with* $e \notin F$*. Then* $e$ *remains an edge in* $G - F$*, connecting* $u \in C_1$ *to* $v \notin C_1$*, which contradicts that* $C_1$ *is a maximal connected component of* $G - F$*. Hence* $E_G(A, B) \subseteq F$*.)*

## Reconstruction notes

* **Page order & reused board headers.** The 10 PDF pages are in chronological order across the lecture, with one notable quirk: the professor wrote new proofs on the lower portion of the whiteboard without erasing the lemma statement at the top of that panel:

  * **Page 1:** Main Theorem statement ((i) $n-1$ edges, (ii) unique path) and Base Case / Induction Hypothesis for (i).

  * **Pages 2 & 3:** Statement and proof of Lemma 1 (every tree with $n \ge 2$ vertices has at least $2$ pendant vertices).

  * **Pages 4 & 5:** Statement and proof of Lemma 2 (deleting a pendant vertex $w$ leaves a tree $G - \{w\}$). Note that Page 5 is the lower/right continuation of Lemma 2 written directly below the leftover text of Lemma 1's proof ("If $w$ is not in $P$...").

  * **Pages 6 & 7:** Proof of property (ii) (uniqueness of paths in a tree via divergence index $i$ and reconvergence indices $j, k$). Both pages still show leftover chalk from Lemma 1 at the top of the panel.

  * **Pages 8 & 9:** Definition of a cut $(A, B)$ and edge cut $E_G(A, B)$, statement of the **Crossing Lemma**, and its proof using the Well-Ordering Principle on $D = \{i \mid x_i \in B\}$ (again written below the leftover Lemma 1 header on Page 9).

  * **Page 10:** Theorem that every disconnecting edge set $F \subseteq E(G)$ contains an edge cut $E_G(A, B)$, the construction $A = C_1$, $B = V(G) - A$, the component diagram $C_1, C_2, \dots, C_k$, and the student exercise at the bottom.

* **Board slips and notation clarifications.**

  * **Pages 2, 6, 9:** The OCR read $n \ge 2$ as `n72`; clearly $n \ge 2$.

  * **Page 3 (Lemma 1, Case 2):** In $P = x_0, x_1, \dots, x_p$, if $w = x_i \in P$ is a neighbor of $x_p$ other than $x_{p-1}$, the index condition is $0 \le i \le p - 2$ (written on the board as $i \ge 2$ thinking of distance from $x_p$, or a minor index slip); clarified in Section 2.

  * **Page 9 (Crossing Lemma proof):** The walk endpoints on Page 8 are written $x_0 \in A$ and $x_{k+1} \in B$, and on Page 9 the minimum element of $D$ is also called $k$; renamed $m = \min D$ in the notes to avoid colliding with the walk length $k + 1$.

  * **Page 10 (Exercise line):** The OCR garbled the final line as `Exercise Complete the Grybut thet F_6(A,B) \subset K`; from the handwriting directly below $B = V(G) - A$, it reads: *"Exercise: Complete the argument that* $E_G(A, B) \subseteq F$*."*

* **Scanner artifacts.** Every page contains the "OKEN Scanner" watermark at the bottom right; ignored in the transcription.