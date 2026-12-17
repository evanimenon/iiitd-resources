# Discrete Structures — Lecture 23 (date not available) — Bipartite Graphs, 2-Coloring, Cuts, Induced Subgraphs, Trees, and Chromatic Number

> **Source:** scanned PDF of board photos (`DS Lec 23.pdf`, 13 pages, no text layer). Page order was checked from the content and differs significantly from the PDF order because the professor erased and reused board panels throughout the lecture (see Reconstruction notes).
> **Professor's note:** not available yet, so the title above is taken from the board contents and no date or Rosen reading is given.

## 1. Bipartite Graphs, Complete Graphs, and Independent Sets

* **Bipartite Graph (board):** A graph $G = (V, E)$ whose vertex set is partitioned as $V(G) = A \cup B$ *(with* $A \cap B = \emptyset$*)* such that for every edge $(u, v) \in E(G)$,
  

  $$
  u \in A \text{ if and only if } v \in B.
  $$

  * Board diagram: Two vertical ovals labelled $A$ and $B$, with edges crossing between vertices in $A$ (e.g., $u$) and vertices in $B$ (e.g., $v$), and no edges inside $A$ or inside $B$.

  * Board note: "$\vert{}A\vert{} = \vert{}B\vert{}$ — Not always the case."

* **Complete Graph:** Every vertex is adjacent to every other vertex.

* **Complete Bipartite Graph ($K_{m,n}$):** A bipartite graph with $\vert{}A\vert{} = m$ and $\vert{}B\vert{} = n$ in which every vertex of $A$ is adjacent to every vertex of $B$.

* **Independent Set:** A set of vertices $S \subseteq V(G)$ is **independent** if for every $u, v \in S$, $(u, v) \notin E(G)$.

  *(Addition: Equivalently, a graph is bipartite if and only if its vertex set can be partitioned into two disjoint independent sets* $A$ *and* $B$*.)*

## 2. Theorem — Characterization of Bipartite Graphs via 2-Coloring

**Theorem (board).** A graph $G$ is bipartite if and only if it is possible to assign two colors to vertices, $g : V(G) \to \{1, 2\}$, such that for every edge $(u, v) \in E(G)$, $g(u) = 1$ and $g(v) = 2$ *(or vice versa; i.e., endpoints receive distinct colors)*.

**Proof (board).**

* **($\Rightarrow$) Forward direction:** Suppose that $G$ is bipartite.
  Then there exists a partition $(A, B)$ of $V(G)$ such that for every $(u, v) \in E(G)$, $u \in A$ and $v \in B$ (or $u \in B$ and $v \in A$).
  Define $g : V(G) \to \{1, 2\}$ by
  

  $$
  g(u) = \begin{cases} 1 & \text{if } u \in A \\ 2 & \text{otherwise } (u \in B). \end{cases}
  $$

  Consider an arbitrary edge $(x, y) \in E(G)$. If $x \in A$, then $y \in B$ (and vice versa). Hence $g(x) = 1$ and $g(y) = 2$ (or vice versa).
  Hence, there exists a function $g : V(G) \to \{1, 2\}$ that satisfies the requirement.

* **($\Leftarrow$) Converse direction:** Suppose that it is possible to assign $2$ colors $g : V(G) \to \{1, 2\}$ such that for every $(u, v) \in E(G)$, $g(u) = 1$ and $g(v) = 2$ (up to ordering of endpoints).
  Define $A$ and $B$ by:

  * If $g(x) = 1$, then put $x$ into $A$.

  * If $g(x) = 2$, then put $x$ into $B$.

  *(Addition: Since* $g$ *assigns every vertex in* $V(G)$ *uniquely to either* $1$ *or* $2$*,* $(A, B)$ *partitions* $V(G)$*.)*
  Consider any arbitrary edge $(u, v) \in E(G)$. Since $g(u) = 1$ and $g(v) = 2$ (up to swapping $u, v$), it follows by our construction of $A$ and $B$ that $u \in A$ and $v \in B$.
  Therefore, $G$ is bipartite. $\blacksquare$

## 3. Lemma — Transitivity of Path Existence

**Lemma (board).** Suppose that in a graph $G$, there are $3$ distinct vertices $x, y, z$ such that there is a path between $x$ and $y$, and there is a path between $y$ and $z$. Then there is a path between $x$ and $z$.

**Proof (board — partial).**

* If there is a path between $x$ and $y$ in $G$, then there exists a sequence of distinct vertices $(x, a_1, a_2, \dots, y)$.

* Similarly, there is a sequence of distinct vertices $(y, b_1, b_2, \dots, z)$.

* Combining the sequences gives us a walk $(x, a_1, \dots, y, b_1, \dots, z)$ from $x$ to $z$.

*(Addition: The board stops at the combined walk. To finish the proof, if the combined walk repeats any vertex—say at its first repeated vertex* $w$*—we delete the closed sub-walk between the two occurrences of* $w$ *and repeat until no vertices repeat; the resulting sequence is a simple path between* $x$ *and* $z$*.)*

## 4. Induced Subgraphs, Vertex Cuts, and Edge Cuts

* **Induced Subgraph and Vertex Deletion (board — Pages 7 & 13):**
  Given a graph $G = (V, E)$ and a vertex subset $S \subseteq V(G)$:

  * $G - S$: obtained by deleting all vertices in $S$ (along with all edges incident to vertices in $S$).

  * **Induced subgraph** $G[S]$ (or $G[V(G) - S]$): the subgraph formed by the specified subset of vertices and *all* edges from $G$ whose endpoints both lie in that subset.

  * *Board example:* Starting from a graph $G$ on vertices $\{x_1, x_2, x_3, x_4, x_5\}$:

    * Deleting $x_1$ and $x_3$ (i.e., $G - \{x_1, x_3\}$) yields the induced subgraph $G[\{x_2, x_4, x_5\}]$.

    * Deleting $x_3$ (i.e., $G - \{x_3\}$) yields the induced subgraph $G[\{x_1, x_2, x_4, x_5\}]$, removing incident edges such as $(x_3, x_4)$ and $(x_2, x_3)$.

* **Vertex Cut and Edge Cut (board — Pages 8, 9, & 11):**
  Let $G$ be a connected graph.

  * **Vertex cut:** If $S \subseteq V(G)$ is a vertex subset such that $G - S$ is a disconnected graph, then $S$ is a **vertex cut** of $G$.

  * **Edge cut:** If $F \subseteq E(G)$ is an edge subset such that $G - F$ is a disconnected graph, then $F$ is an **edge cut** of $G$.

  * **Cut-set / Partition Cut** $E_G(A, B)$ **(board — Pages 8 & 9):**
    For a partition $(A, B)$ of $V(G)$, the cut $E_G(A, B)$ is the set of all edges with one endpoint in $A$ and one endpoint in $B$:
    

    $$
    E_G(A, B) = \{ (x, y) \in E(G) \mid x \in A,\ y \in B \}.
    $$

    * *Board diagram (Page 8):* Two regions $A$ and $B$ with multiple edges crossing between them marked with hatch/cut ticks.

    * *Board example (Page 9):* A 7-vertex graph ($x_1, \dots, x_7$) split into $A = \{x_1, x_2, x_3, x_4, x_5\}$ and $B = \{x_6, x_7\}$, showing the cut edges $\{(x_5, x_7), (x_6, x_7)\}$ / $\{x_2, x_6\}$ connecting the two parts.

## 5. Trees, Graph Coloring, and Chromatic Number

* **Tree (board — Pages 10, 11, & 12):**

  * A **tree** is a connected graph that has **no cycle**.

  * Property noted on the board: A tree on $n$ vertices has $(n - 1)$ edges.

* **Proper Graph Coloring (board — Pages 10, 11, & 12):**

  * A ($k$-)**graph coloring** is a function $g : V(G) \to \{1, 2, \dots, k\}$ such that for every edge $(u, v) \in E(G)$,
    

    $$
    g(u) \neq g(v).
    $$

* **Chromatic Number (board — Pages 11 & 12):**

  * The **chromatic number** of a graph $G$ *(standard notation* $\chi(G)$*)* is the **minimum** number of colors needed to assign a proper coloring to $G$.

  *(Addition: Connecting back to Section 2, a graph with at least one edge is bipartite if and only if its chromatic number is* $2$*.)*

## Reconstruction notes

* **Page order.** The 13 PDF pages capture overlapping regions of the whiteboard as sections were erased and overwritten during class. The logical lecture sequence is:

  * **Page 1:** Definitions of Bipartite Graph, Complete Graph, Complete Bipartite Graph ($K_{m,n}$), and Independent Set, plus the bipartite oval diagram $A$ and $B$.

  * **Pages 2, 3, 4, & 5:** Statement and full two-way proof of the 2-coloring theorem for bipartite graphs. Pages 2 and 3 are duplicate/slightly shifted shots of the statement and forward direction; Page 4 finishes the forward direction and begins the converse; Page 5 completes the converse.

  * **Page 6 (and top of Pages 10 & 11):** Lemma on transitivity of path existence between three distinct vertices $x, y, z$ and the beginning of its walk-concatenation proof.

  * **Pages 7 & 13:** Vertex deletion $G - S$ and induced subgraphs $G[\{x_1, x_2, x_4, x_5\}]$ and $G[\{x_2, x_4, x_5\}]$ written on the left board beneath leftover text from the bipartite theorem.

  * **Pages 8, 9, & 11 (bottom):** Definitions of vertex cut $S \subseteq V(G)$, edge cut $F \subseteq E(G)$, and partition cut $E_G(A, B)$ with the $A/B$ cut diagram (Page 8) and the 7-vertex cut example (Page 9).

  * **Pages 10, 11, & 12:** Definitions of a tree ($n$ vertices, $n-1$ edges, connected with no cycle), proper graph coloring $g : V(G) \to \{1, \dots, k\}$ with $g(u) \neq g(v)$, and chromatic number. Page 12 is a closer/later shot of Page 11 adding the full "CHROMATIC NUMBER" heading.

* **Board slips and handwriting clarifications.**

  * **Pages 2, 3, & 4:** The theorem statement and converse hypothesis write "$g(u) = 1$ and $g(v) = 2$" for every edge $(u, v) \in E(G)$; because $(u, v)$ is an unordered edge in an undirected graph, this is shorthand for one endpoint having color $1$ and the other color $2$ (noted explicitly as "and vice versa" on Page 4).

  * **Page 11:** The OCR garbled the chromatic number definition as "to assign a Draben coloring to a graph"; from the handwriting and surrounding text ("Graph Coloring: $g(u) \neq g(v)$"), the word is **proper** ("to assign a proper coloring to a graph").

  * **Page 12:** A leftover word fragment (`JEANG`) appears near the top-left of the tree definition from earlier erased chalk; omitted from the notes.

* **Scanner artifacts.** Every page contains the "OKEN Scanner" watermark at the bottom right; ignored in the transcription.