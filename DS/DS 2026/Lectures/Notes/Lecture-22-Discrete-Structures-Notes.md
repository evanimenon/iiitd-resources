# Discrete Structures — Lecture 22 (date not available) — Introduction to Graph Theory: Definitions, Handshaking Lemma, Walks/Paths/Cycles, and Degree Uniqueness

> **Source:** scanned PDF of board photos (`DS Lec 22.pdf`, 12 pages, no text layer). Page order was checked from the content and differs slightly from the PDF order because the professor reused board panels across the lecture (see Reconstruction notes).
> **Professor's note:** not available yet, so the title above is taken from the board contents and no date or Rosen reading is given.

---

## 1. Undirected Graphs, Simple Graphs, and Multigraphs

**Definition (board).** An **undirected graph** is written $G = (V, E)$, where:

* $V$ (also denoted $V(G)$) is the set of **vertices** (endpoints).
* $E$ (also denoted $E(G)$) is the set of **edges**, consisting of unordered pairs of vertices.

**Board example.**

$$V = \{a_1, a_2, a_3, a_4, a_5, a_6, a_7\}$$

$$E = \{(a_1, a_2),\ (a_2, a_3),\ (a_3, a_4),\ (a_4, a_1),\ (a_5, a_6),\ (a_5, a_7)\}$$

Board diagram:

* Left component: a 4-cycle with vertices $a_1, a_2, a_3, a_4$ connected by edges $(a_1, a_2)$, $(a_2, a_3)$, $(a_3, a_4)$, and $(a_4, a_1)$.
* Right component: a V-shaped component with $a_5$ connected to $a_6$ and $a_7$.

*(Note: A single-edge example $V = \{a_1, a_2\}$, $E = \{(a_1, a_2)\}$ is also drawn beside it to illustrate **endpoints** and an edge being **incident** to its endpoints.)*

**Simple Graph vs. Multigraph (board).**

* **Simple Graph:** An undirected graph with no self-loops and no parallel edges.
* **Multigraph:** A graph that allows **self-loops** (an edge from a vertex to itself, e.g., $(a_1, a_1)$ drawn at vertex $a_1$) and/or **parallel edges** (multiple edges between the same pair of vertices, e.g., $(a_2, a_3)_1$ and $(a_2, a_3)_2$ drawn between $a_2$ and $a_3$).

*(Side note on the board: three dates — "20th Nov", "21st Nov", "23rd Nov" — are jotted down near the bottom-middle of the first board, likely scheduling/quiz dates mentioned in class.)*

---

## 2. Adjacency, Neighborhood, and Degree

Given a graph $G = (V, E)$ and a vertex $v \in V(G)$:

* **Adjacency:** If $(v, w)$ is an edge in $G$, then $v$ and $w$ are **adjacent** to each other (and the edge $(v, w)$ is **incident** to $v$ and $w$).
  * *Board examples:* $a_1$ and $a_2$ are adjacent to each other; $a_5$ and $a_6$ are adjacent to each other.
* **Neighborhood of $v$:**
  $$N_G(v) = \{ w \in V(G) \mid (v, w) \in E(G) \}$$
* **Degree of $v$:**
  $$\deg_G(v) = \text{the number of edges incident to vertex } v.$$
  * **Self-loop convention (board):** A self-loop contributes $2$ to the degree of that vertex.
* **Pendant vertex:** A vertex with $\deg(v) = 1$ (i.e., exactly one edge is incident to the vertex).
* **Isolated vertex:** A vertex with $\deg(v) = 0$.

---

## 3. Theorem — The Handshaking Lemma

**Theorem (board — HANDSHAKING LEMMA).** If $G$ is an undirected graph with $n$ vertices and $m$ edges, then

$$\sum_{u \in V(G)} \deg_G(u) = 2m.$$

**Proof (board).**

* **LHS** counts $\deg_G(u)$ of every vertex $u \in V(G)$.
* An edge $(u, v)$ is counted once for $\deg_G(u)$ and is counted once for $\deg_G(v)$. *(Addition: If $u = v$, i.e., a self-loop, the edge still contributes $2$ to $\deg_G(u)$ by definition.)*
* Hence, every edge is counted exactly twice.
* Therefore, $\text{LHS} = 2m = \text{RHS}$. $\blacksquare$

---

## 4. Theorem — Even Number of Odd-Degree Vertices

**Theorem (board).** For an undirected graph $G = (V, E)$, the number of vertices with odd degree is even; that is,

$$\bigl|\{ u \in V(G) \mid \deg_G(u) \text{ is odd} \}\bigr| \text{ is even.}$$

**Proof (board).** Consider partitioning the vertex set as $V(G) = V_1 \cup V_2$ *(with $V_1 \cap V_2 = \emptyset$)* such that:

* $V_1 = \{ u \in V(G) \mid \deg_G(u) \text{ is odd} \}$
* $V_2 = \{ u \in V(G) \mid \deg_G(u) \text{ is even} \}$

By the Handshaking Lemma,

$$\sum_{u \in V(G)} \deg_G(u) = \underbrace{\sum_{u \in V_1} \deg_G(u)}_{S_1} + \underbrace{\sum_{u \in V_2} \deg_G(u)}_{S_2} = 2m.$$

* $S_2$ is always even (since every term in $S_2$ is even).
* Since $S_1 + S_2 = 2m$ is even and $S_2$ is even, $S_1$ must be even.
* Suppose for contradiction that $|V_1|$ is odd. Then $S_1$ is a sum of an odd number of odd integers, so $S_1$ is odd, leading to a contradiction.
* Therefore, $|V_1|$ is even. $\blacksquare$

---

## 5. Walks, Paths, Cycles, and Connected Graphs

Given a graph $G = (V, E)$:

* **Walk:** A walk in a graph $G$ is a finite sequence of vertices $(x_1, x_2, x_3, \dots, x_k)$ such that for every $i \in \{1, \dots, k-1\}$, $(x_i, x_{i+1}) \in E(G)$.
  * *Board example:* $(a_1, a_2, a_3, a_2, a_1, a_4, a_3)$ is a walk (vertices and edges may repeat).
* **Path:** A path is a walk in which no vertex is repeated, except that the first and the last vertex can be the same. *(Addition: Note that in some textbooks such as Rosen, a path allows repeated vertices and a "simple path" forbids them; here the professor defines **path** directly as having no repeated internal vertices.)*
* **Cycle:** A cycle is a path that starts and ends with the same vertex *(and has length $\ge 1$, or $\ge 3$ in a simple graph)*.
  * *Board example:* $(a_1, a_2, a_3, a_4, a_1)$ is a cycle.
* **Connected graph:** An undirected graph is **connected** if there exists a path between every pair of vertices.

---

## 6. Theorem — Two Vertices Have the Same Degree

**Theorem (board).** Let $G$ be a simple graph with at least $2$ vertices. Then there are two vertices in $G$ that have the same degree.

**Proof (board).** Suppose $G$ has $n$ vertices, where $n \ge 2$.

Since $G$ is a simple graph, the possible degrees of a vertex in $G$ belong to the set

$$\{0, 1, 2, \dots, n-1\}.$$

*(Addition: A vertex can be adjacent to at most all other $n-1$ vertices because there are no self-loops or parallel edges.)*

We consider two mutually exclusive cases depending on whether $G$ has an isolated vertex:

* **Case 1:** $G$ has an isolated vertex $w$ (so $\deg(w) = 0$). Then no other vertex is adjacent to $w$. Hence, every other vertex can have degree at most $n-2$. Thus, the set of possible degrees is
  $$\{0, 1, 2, \dots, n-2\},$$
  which has size $n-1$.

* **Case 2:** $G$ has no isolated vertex (so no vertex has degree $0$; every vertex has degree at least $1$). *(Note: On Page 11, the top line reads "If a vertex $w$ has degree $n-1$, then at least one edge is incident to every other vertex"—showing the dual phrasing that degree $0$ and degree $n-1$ cannot coexist in a simple graph.)* Thus, the set of possible degrees is
  $$\{1, 2, \dots, n-1\},$$
  which also has size $n-1$.

In both cases, the number of possible degrees (boxes) is $n-1$, while the number of vertices (objects) is $n$.

By the **Pigeonhole Principle**, there will always exist two vertices that have the same degree. $\blacksquare$

---

## Reconstruction notes

* **Page order.** The 12 PDF pages capture overlapping board sections as the professor erased and rewrote parts of the whiteboard during class. The logical lecture sequence is:
  * **Pages 1 & 4:** Undirected graph definition, the 7-vertex graph example ($a_1, \dots, a_7$), endpoints/incidence, simple graph vs. multigraph (self-loop and parallel edges). Page 4 is a slightly wider/later shot of the same left board that adds the single-edge incidence diagram $\{(a_1, a_2)\} = E$.
  * **Page 2:** Adjacency examples ($a_1, a_2$ and $a_5, a_6$).
  * **Pages 3 & 7 (top):** Definitions of adjacency, neighborhood $N_G(v)$, degree $\deg_G(v)$, self-loop degree rule, pendant vertex, and isolated vertex.
  * **Page 5:** Statement and proof of the Handshaking Lemma ($\sum_{u \in V(G)} \deg_G(u) = 2m$).
  * **Pages 6 & 7 (bottom):** Statement and proof that the number of odd-degree vertices is even ($V(G) = V_1 \cup V_2$, $S_1 + S_2 = 2m$).
  * **Pages 8 & 9:** Definitions of Walk, Path, Cycle, and Connected Graph, along with walk/cycle examples $(a_1, a_2, a_3, a_2, a_1, a_4, a_3)$ and $(a_1, a_2, a_3, a_4, a_1)$ written underneath leftover text from earlier boards.
  * **Pages 10, 11, & 12:** Statement and Pigeonhole Principle proof that any simple graph with $n \ge 2$ vertices has two vertices of the same degree. Pages 11 and 12 also show remnants of the Handshaking Lemma and Connected Graph definition in the upper portion of the board where the professor wrote the continuation of the proof below them.
* **Board slips and handwriting clarifications.**
  * **Page 5:** In the summation $\sum_{u \in V(G)} \deg_G(u) = 2m$, the subscript $V(G)$ looks like $V(n)$ in the OCR due to handwriting; transcribed as $V(G)$.
  * **Page 8:** In the definition of a walk, "$i \in [k-1]$" uses the standard shorthand $[k-1] = \{1, 2, \dots, k-1\}$; expanded in the notes for clarity.
  * **Page 10:** The theorem statement has "exactly" scribbled/crossed out at the end ("have the same degree"); omitted as intended on the board.
  * **Page 11:** The OCR garbled the top of the second case ("If a vertex $w$ has degree $n-1$, then at least one edge is incident to every other vertex"); both the "no vertex of degree $0$" and "vertex of degree $n-1$" perspectives are reconciled in Section 6.
* **Scanner artifacts.** Every page contains the "OKEN Scanner" watermark at the bottom right; ignored in the transcription.