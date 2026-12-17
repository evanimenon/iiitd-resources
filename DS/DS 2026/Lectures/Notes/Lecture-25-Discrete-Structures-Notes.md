# Discrete Structures — Lecture 25 (date not available) — Path Between Two Odd-Degree Vertices, Graph Homomorphisms, and Graph Isomorphisms

> **Source:** scanned PDF of board photos (`DS Lec 25.pdf`, 8 pages, no text layer). Page order was checked from the content; some later board panels retain leftover chalk or diagrams from earlier parts of the lecture (see Reconstruction notes).
> **Professor's note:** not available yet, so the title above is taken from the board contents and no date or Rosen reading is given.

## 1. Theorem — Path Between the Two Odd-Degree Vertices

**Theorem (board — Page 1).** Let $G$ be a graph such that **exactly two** vertices have odd degree. Then, there is a path between them.

**Proof (by contradiction — board, Page 1).**

* Suppose that $x, y \in V(G)$ are the specific two vertices that have odd degree.

* Suppose for the sake of contradiction that there is **no path** between $x$ and $y$ in $G$.

* Then, there is a connected component $C$ in $G$ such that $x \in V(C)$ *(written* $x \in C$ *on the board)*, but $y \notin V(C)$.

* Then $C$ is a graph *(subgraph)* that has an **odd number** of vertices with odd degree *(specifically, just the single odd-degree vertex* $x$*)*.

* This leads to a contradiction to the theorem *(Handshaking Lemma corollary from Lecture 22)* that the number of odd-degree vertices of any graph is even.

* Hence, $x$ and $y$ must belong to the same connected component of $G$. Hence, there is a path between $x$ and $y$. $\blacksquare$

## 2. Graph Homomorphisms and Isomorphisms

### 2.1 Definitions

* **Homomorphism (board — Pages 2 & 6):** A **homomorphism** from $G$ to $H$ is a function $f : V(G) \to V(H)$ such that

  $$
  \text{if } (u, v) \in E(G), \text{ then } (f(u), f(v)) \in E(H).
  $$

  *(Board example — Pages 2 & 6: Let* $G$ *be a* $4$*-cycle with vertices* $a_1, a_2, a_3, a_4$ *in cyclic order, and let* $H$ *be a single edge* $(b_1, b_2)$ *(i.e.,* $K_2$*). The mapping*

  $$
  f(a_1) = f(a_3) = b_1, \qquad f(a_2) = f(a_4) = b_2
  $$

  *maps every edge of* $G$ *to* $(b_1, b_2) \in E(H)$*, so* $f$ *is a homomorphism from* $G$ *to* $H$*.)*

* **Isomorphism (board — Pages 2 & 6):** An **isomorphism** from $G$ to $H$ is a **bijection** $f : V(G) \to V(H)$ such that

  $$
  (x, y) \in E(G) \text{ if and only if } (f(x), f(y)) \in E(H).
  $$

  *(Board diagram — Page 6: Two isomorphic* $4$*-cycles* $G$ *with vertices* $x_1, x_2, y_1, y_2$ *and* $G_3$ *with vertices* $z_1, z_2, w_1, w_2$ *illustrating a structure-preserving bijection.)*

* **Notation note (board — Page 6):** $K_n =$ complete graph of $n$ vertices.

### 2.2 Composition of Homomorphisms (and Isomorphisms)

**Statement (board — Pages 3 & 4).** Let $f : V(G_1) \to V(G_2)$ be a homomorphism and $g : V(G_2) \to V(G_3)$ be a homomorphism. Then the composition $g \circ f : V(G_1) \to V(G_3)$ is a homomorphism, where

$$
(g \circ f)(x) = g(f(x)).
$$

**Proof (board — Pages 3 & 4).**

* Let $x_1, y_1 \in V(G_1)$ be such that $(x_1, y_1) \in E(G_1)$.

* Since $f$ is a homomorphism, $f(x_1)$ and $f(y_1)$ are adjacent in $G_2$. Let $x_2 = f(x_1)$ and $y_2 = f(y_1)$, so that $(x_2, y_2) \in E(G_2)$.

* Since $g$ is a homomorphism and $(x_2, y_2) \in E(G_2)$, $g(x_2)$ and $g(y_2)$ are adjacent in $G_3$.

* That is, $(g(x_2), g(y_2)) \in E(G_3)$, which gives

  $$
  \bigl(g(f(x_1)),\, g(f(y_1))\bigr) \in E(G_3).
  $$

* Hence, $g \circ f$ is a homomorphism from $G_1$ to $G_3$. $\blacksquare$

**Exercise (board — Pages 4 & 8):** If $f : V(G_1) \to V(G_2)$ and $g : V(G_2) \to V(G_3)$ are **isomorphisms**, then $g \circ f$ is an isomorphism.

*(Addition — Solution sketch: Since* $f$ *and* $g$ *are bijections, their composition* $g \circ f$ *is a bijection. Moreover, for any* $u, v \in V(G_1)$*,* $(u, v) \in E(G_1) \iff (f(u), f(v)) \in E(G_2) \iff (g(f(u)), g(f(v))) \in E(G_3)$*. Thus* $g \circ f$ *is an isomorphism.)*

## 3. Degree Preservation Under Homomorphisms vs. Isomorphisms

**Statements (board — Page 5).**

1. **Claim 1:** If $f : V(G) \to V(H)$ is a **homomorphism**, then for every $x \in V(G)$, $\deg_G(x) = \deg_H(f(x))$. $\longrightarrow$ **FALSE**.

   *(Addition: For example, in the homomorphism* $f : C_4 \to K_2$ *from Section 2.1, every vertex* $a_i \in V(C_4)$ *has* $\deg_G(a_i) = 2$*, whereas* $\deg_{K_2}(f(a_i)) = 1$*.)*

2. **Statement 2 (Theorem):** If $G$ and $H$ are **simple graphs** and $f : V(G) \to V(H)$ is an **isomorphism**, then for every $x \in V(G)$,

   $$
   \deg_G(x) = \deg_H(f(x)).
   $$

**Proof of Statement 2 (board — Pages 5 & 7).**

* Let $y_1, y_2, \dots, y_k$ be the neighbors of $x$ in $G$ (so $\deg_G(x) = k$). The edges $(x, y_1), (x, y_2), \dots, (x, y_k)$ contribute to the degree of $x$ in $G$.

* Since $f$ is an isomorphism, $f(x)$ is adjacent in $H$ to $f(y_1), f(y_2), \dots, f(y_k)$.

* Because $f$ is a bijection *(injective)*, the images are pairwise distinct:

  $$
  f(y_1) \neq f(y_2) \neq \dots \neq f(y_k).
  $$

* *(Addition: Furthermore,* $f(x)$ *cannot have any other neighbor* $z \in V(H)$*; since* $f$ *is surjective,* $z = f(w)$ *for some* $w \in V(G)$*, and* $(f(x), f(w)) \in E(H) \implies (x, w) \in E(G)$*, so* $w \in \{y_1, \dots, y_k\}$*.)*

* Then $f(x)$ is incident to $k$ edges in $H$, so $\deg_H(f(x)) = k = \deg_G(x)$. $\blacksquare$

## 4. Characterization of Bipartite Graphs via Homomorphism to $K_2$

**Statement (board — Page 7).** A simple undirected graph $G$ is **bipartite** if and only if there exists a homomorphism

$$
g : V(G) \to V(K_2) \qquad (\text{written } g : V(G) \to K_2 \text{ on the board}).
$$

**Proof — Forward Direction ($\Rightarrow$) (board — Page 8).**

Let $V(K_2) = \{p_1, p_2\}$ with $E(K_2) = \{(p_1, p_2)\}$.

* If $G$ is bipartite, then *(by the 2-coloring theorem from Lecture 23)* there is a coloring function $f : V(G) \to \{1, 2\}$ such that for every edge $(x, y) \in E(G)$, $f(x) \neq f(y)$.

* Define $g : V(G) \to \{p_1, p_2\}$ by

  $$
  g(x) = \begin{cases} p_1 & \text{if } f(x) = 1 \\ p_2 & \text{if } f(x) = 2. \end{cases}
  $$

* Then for every edge $(x, y) \in E(G)$, since $f(x) \neq f(y)$, we have $\{g(x), g(y)\} = \{p_1, p_2\}$, so

  $$
  (g(x), g(y)) = (p_1, p_2) \in E(K_2).
  $$

* Hence, $g$ is a homomorphism from $G$ to $K_2$.

*(Addition — Reverse Direction* ($\Leftarrow$)*: The board stops after proving* ($\Rightarrow$)*, likely finishing* ($\Leftarrow$)*verbally or in the next lecture. Conversely, if* $g : V(G) \to \{p_1, p_2\}$ *is a homomorphism to* $K_2$*, then for every edge* $(x, y) \in E(G)$*,* $(g(x), g(y)) \in E(K_2)$ *forces* $g(x) \neq g(y)$ *(since* $K_2$ *has no self-loops). Defining* $f(x) = 1$ *when* $g(x) = p_1$ *and* $f(x) = 2$ *when* $g(x) = p_2$ *gives a valid 2-coloring of* $G$*, so* $G$ *is bipartite.)*

## Reconstruction notes

* **Page order.** The 8 PDF pages follow the lecture progression, with Page 6 being a wider/later recapture of the left-hand board from Page 2:

  * **Page 1:** Theorem and contradiction proof that a graph with exactly two odd-degree vertices has a path between them.

  * **Pages 2 & 6:** Definitions of Graph Homomorphism and Graph Isomorphism, the $C_4 \to K_2$ homomorphism example ($a_1, a_2, a_3, a_4 \mapsto b_1, b_2$), and on Page 6 the added notation $K_n$ and the second isomorphic $4$-cycle diagram ($G$ and $G_3$).

  * **Pages 3 & 4:** Proof that the composition $g \circ f$ of two homomorphisms is a homomorphism, followed by the exercise on composing two isomorphisms.

  * **Pages 5 & 7 (top):** Comparison of degree preservation under homomorphisms (Claim 1, marked **FALSE**) versus isomorphisms on simple graphs (Statement 2), and the proof of Statement 2.

  * **Pages 7 (bottom) & 8:** Statement that a simple undirected graph $G$ is bipartite if and only if there exists a homomorphism $g : V(G) \to K_2$, and the forward ($\Rightarrow$) proof written above the leftover isomorphism composition exercise on Page 8.

* **Board slips and OCR clarifications.**

  * **Page 3:** The board writes $y_2 = f(y_2)$ instead of $y_2 = f(y_1)$; corrected to $y_2 = f(y_1)$.

  * **Page 4 & Page 8 (Exercise):** The OCR read $V(G_1) \to V(G_2)$ and $V(G_2) \to V(G_3)$ as `v(a_1) -> v(a_2)` and `v(a_2) -> v(a_3)`; transcribed with $G_1, G_2, G_3$ matching the rest of the proof.

  * **Page 5:** In the proof of Statement 2, "Since $f$ is a [crossed-out 'homomorphism'] isomorphism" shows the professor initially started writing "homomorphism" and corrected it to "isomorphism"; kept as "isomorphism".

  * **Page 7:** The final line of the degree-preservation proof reads "Then, $f(x)$ is adjacent to $k$ vertices [written 'edges' on the board] such that $\deg_G(x) = k$. Hence, $\deg_H(f(x)) = \deg_G(x)$"; clarified in Section 3.

* **Scanner artifacts.** Every page contains the "OKEN Scanner" watermark at the bottom right; ignored in the transcription.