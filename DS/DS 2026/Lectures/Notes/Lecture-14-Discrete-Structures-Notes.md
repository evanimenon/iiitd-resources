# Discrete Structures — Lecture 14 — Uncountable Sets: Diagonalization, Schröder–Bernstein, and $\mathbb{N} \times \mathbb{N}$

> **Note:** The professor's summary (date, official title, reading list) was not posted yet, so the title above is based on the board contents. Class was taught on the board (no scribbles). Reconstructed from 14 board photos; the page order was checked (see the end of the file for what I changed).

---

## 1. Recap — Countable and Uncountable Sets

**Examples of countable sets:** $\mathbb{Z}$, the set of all odd positive integers.

**Rule 1:** If $B$ is countable and $X \subseteq B$, then $X$ is countable.

**Rule 2:** If $X$ is uncountable and $X \subseteq B$, then $B$ is uncountable. *(The contrapositive of Rule 1.)*

Define
$$D = (0, 1) = \{x \in \mathbb{R} \mid 0 < x < 1\}$$

---

## 2. Theorem — $D = (0,1)$ is Uncountable (Diagonalization)

**Proof:** Suppose, for the sake of contradiction, that $D$ is countable.

Then there exists $g: \mathbb{N} \to D$ such that $g$ is a bijection, with $0 < g(k) < 1$.

For every $k \in \mathbb{N}$, $g(k) \in D$ and can be represented as
$$0.a_{k,0}\, a_{k,1}\, a_{k,2} \cdots \qquad \text{where } a_{k,i} \in \{0, 1, 2, \dots, 9\}$$

Write the numbers $g(0), g(1), g(2), \dots$ as rows and box the **diagonal** entries $a_{k,k}$:

| | Decimal expansion |
|---|---|
| $g(0)$ | $0.\ \boxed{a_{0,0}}\ a_{0,1}\ a_{0,2} \cdots$ |
| $g(1)$ | $0.\ a_{1,0}\ \boxed{a_{1,1}}\ a_{1,2} \cdots$ |
| $g(2)$ | $0.\ a_{2,0}\ a_{2,1}\ \boxed{a_{2,2}} \cdots$ |
| $\vdots$ | |
| $g(k)$ | $0.\ a_{k,0}\ a_{k,1} \cdots \boxed{a_{k,k}}\ a_{k,k+1} \cdots$ |
| $g(k+1)$ | $0.\ a_{k+1,0} \cdots a_{k+1,k}\ \boxed{a_{k+1,k+1}} \cdots$ |

We construct a number by **changing the $(k+1)$-th digit of $g(k)$** for every $k \in \mathbb{N}$.

Define $r = 0.r_0\, r_1\, r_2 \cdots r_k\, r_{k+1} \cdots$ where
$$r_k = \begin{cases} 5 & \text{if } a_{k,k} = 4 \\ 4 & \text{if } a_{k,k} \ne 4 \end{cases}$$

*(Since $r$ uses only the digits 4 and 5, its decimal expansion is unambiguous, so differing in a digit really means differing as numbers.)*

Observe that $r_k \ne a_{k,k}$ for every $k$. Hence $r \ne g(k)$ for any $k \in \mathbb{N}$.

Also, observe that $r \in (0, 1) = D$.

Then $g$ is **not surjective**. This contradicts that $g$ is a bijection.

Hence, $D$ is uncountable. $\blacksquare$

**Corollary:** $\mathbb{R}$ is uncountable. *(Because $D \subseteq \mathbb{R}$ and $D$ is uncountable, by Rule 2.)*

---

## 3. Schröder–Bernstein Theorem

If there exists an injective function $f: A \to B$ **and** an injective function $g: B \to A$, then
$$|A| = |B|$$

---

## 4. Theorem — $\mathbb{N} \times \mathbb{N}$ is Countable

**Proof:** Let us first prove that there exists an injective function $g: \mathbb{N} \times \mathbb{N} \to \mathbb{N}$.

Define
$$g(a, b) = \frac{(a+b)(a+b+1)}{2} + b$$

**Well-defined:** Given two fixed values $a$ and $b$, $\dfrac{(a+b)(a+b+1)}{2} + b \in \mathbb{N}$, because $(a+b)(a+b+1)$ is always even *(a product of two consecutive integers)*. Hence $g$ is well-defined.

**Proof of injectivity:** Consider $(x_1, y_1)$ and $(x_2, y_2)$ such that $(x_1, y_1) \ne (x_2, y_2)$. Assume that
$$x_1 + y_1 = p_1, \qquad x_2 + y_2 = p_2$$

**Case (i): $x_1 + y_1 = x_2 + y_2$.**
Therefore $x_1 \ne x_2$ and $y_1 \ne y_2$. Then
$$g(x_1, y_1) = \frac{p_1(p_1+1)}{2} + y_1, \qquad g(x_2, y_2) = \frac{p_2(p_2+1)}{2} + y_2$$
But $p_1 = p_2$, since $x_1 + y_1 = x_2 + y_2$. Then
$$\frac{p_1(p_1+1)}{2} + y_1 \ne \frac{p_2(p_2+1)}{2} + y_2 \quad \text{because } y_1 \ne y_2$$
Then $g(x_1, y_1) \ne g(x_2, y_2)$.

**Case (ii): $x_1 + y_1 \ne x_2 + y_2$, i.e., $p_1 \ne p_2$.**
Then
$$g(x_1, y_1) = \frac{p_1(p_1+1)}{2} + y_1, \qquad g(x_2, y_2) = \frac{p_2(p_2+1)}{2} + y_2$$

Suppose that $g(x_1, y_1) = g(x_2, y_2)$. Then $g(x_1, y_1) - g(x_2, y_2) = 0$:
$$\Rightarrow \frac{p_1^2 + p_1 - p_2^2 - p_2}{2} + y_1 - y_2 = 0$$
$$\Rightarrow \frac{(p_1^2 - p_2^2) + p_1 - p_2}{2} = y_2 - y_1$$
$$\Rightarrow \frac{(p_1 + p_2)(p_1 - p_2) + (p_1 - p_2)}{2} = \frac{(p_1 - p_2)(p_1 + p_2 + 1)}{2} = y_2 - y_1$$

Without loss of generality, assume that $p_1 > p_2$. Then $p_1 \ge p_2 + 1$, so $p_1 - p_2 \ge 1$, and
$$p_1 + p_2 + 1 > p_2 + p_2 + 1 = 2p_2 + 1 > 2p_2$$

Then
$$\frac{(p_1 - p_2)(p_1 + p_2 + 1)}{2} > \frac{1 \cdot 2p_2}{2} = p_2$$

Then $y_2 - y_1 > p_2 = x_2 + y_2$.

Then $-y_1 > x_2$. It implies that $x_2 < 0$ *(as $y_1 \ge 0$)*. This contradicts that $x_2 \in \mathbb{N}$.

Therefore, $g$ is injective. $\blacksquare$

**Concluding step:** There is also an injective function $h: \mathbb{N} \to \mathbb{N} \times \mathbb{N}$, $h(x) = (x, x)$ *(clearly injective: $x \ne y \Rightarrow (x,x) \ne (y,y)$)*. With the injection $g: \mathbb{N} \times \mathbb{N} \to \mathbb{N}$ above, the Schröder–Bernstein theorem gives $|\mathbb{N} \times \mathbb{N}| = |\mathbb{N}|$. Hence $\mathbb{N} \times \mathbb{N}$ is countably infinite, and therefore countable.

*(The board reuses the letter $g$ for $x \mapsto (x,x)$; I named it $h$ here to avoid confusion with the pairing function. This closing paragraph was not photographed as text; it follows from the Schröder–Bernstein statement and the $x \mapsto (x,x)$ scribble on the last photos.)*

---

## Page-order check (for your reference)

- Photos 1–5 are the diagonalization proof, in order.
- Photo 6 is a later shot of the table board: the diagonal entries are boxed, "DIAGONALIZATION" and "$\mathbb{R}$ is uncountable" were added, and the $x \mapsto (x,x)$ map was scribbled at the end of class.
- Photo 7 is the first board extended with the Schröder–Bernstein theorem. Photo 14 is the same board at the end of class.
- Photos 8–13 are the $\mathbb{N} \times \mathbb{N}$ proof. Photo 13 repeats photo 12 with the inequality chain on the right added.
