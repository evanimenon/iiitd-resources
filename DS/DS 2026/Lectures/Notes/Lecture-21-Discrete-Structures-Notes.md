# Discrete Structures — Lecture 21 (date not available) — Committee-Chairperson Identity and Combinations with Repetition (Stars and Bars)

> **Source:** scanned PDF of board photos (`DS Lec 21.pdf`, 5 pages, no text layer). Page order was checked from the content and differs slightly from the PDF order (see Reconstruction notes).
> **Professor's note:** not available yet, so the title above is taken from the board contents and no date or Rosen reading is given.

## 1. Theorem — Committee-Chairperson Identity

**Theorem (board).** If $n$ and $k$ are two integers such that $n \ge k \ge 1$, then

$$
k\binom{n}{k} = n\binom{n-1}{k-1}.
$$

*(Note: On the board, the condition is written "*$n \ge k$*" (and "*$n \ge k \ge 1$*" on Page 5), and a small note below the statement reads "*$n$ *elements".)*

**Proof (Counting Argument).**

* **LHS:** Represents the number of ways to first choose a team of $k$ members from a set of $n$ members, and subsequently choose a chairperson from the selected $k$ members.

  * Choosing a team of $k$ members can be performed in $\binom{n}{k}$ ways.

  * Subsequently, from each possible choice of a team of $k$ members, a chairperson can be selected in $k$ ways. *(Board note at the bottom of Page 1: "Among those* $k$ *members is* $k$ *ways".)*

  * Hence, the total number of ways to choose a team of $k$ members and a chairperson is $k\binom{n}{k}$.

* **RHS:** Represents the number of ways first a chairperson can be chosen out of all $n$ members.

  * This can be done in $n$ ways.

  * For each possible choice of chairperson, a team of $k$ members can be formed by adding additional $(k-1)$ members from the rest of $(n-1)$ members *(in* $\binom{n-1}{k-1}$ *ways)*.

  * Hence, the total number of ways to choose a team of $k$ members along with a chairperson from the $k$ members is $n\binom{n-1}{k-1}$.

Since both LHS and RHS count the exact same collection of team-and-chairperson selections,

$$
k\binom{n}{k} = n\binom{n-1}{k-1}. \qquad \blacksquare
$$

*(Addition: Notice how the RHS proof starts with the chairperson first and then fills out the rest of the committee, whereas the LHS proof forms the committee first and then designates the chairperson.)*

## 2. Problem — Selecting Fruits (Combinations with Repetition / Stars and Bars)

**Problem (board).** There are $3$ types of fruits: **APPLE**, **ORANGE**, **PEARS**. How many ways can you select $6$ fruits out of them?

*(Example written on the board: "2 apples, 1 orange, 3 pears" is one valid selection.)*

**Set-up and Equation (board).**

Let the number of selected fruits of each type be:

* $\text{apple} = x_1$

* $\text{orange} = x_2$

* $\text{pears} = x_3$

Selecting $6$ fruits in total corresponds to finding the number of non-negative integral solutions to

$$
x_1 + x_2 + x_3 = 6, \qquad \text{where } x_i \ge 0 \text{ (integral solutions)}.
$$

**Variable Substitution for Positive Solutions (board).**

The board also introduces the variant where at least $1$ fruit of each type must be selected *(board note: "at least 1 fruit of each should be selected")*, and relates the two via the change of variables $y_i = x_i + 1$:

$$
y_1 + y_2 + y_3 = 9, \qquad \text{where } y_i \ge 1 \text{ and } y_i = x_i + 1.
$$

*(Addition: Since* $x_i \ge 0$ *for* $i = 1, 2, 3$*, setting* $y_i = x_i + 1$ *gives* $y_i \ge 1$ *and* $y_1 + y_2 + y_3 = (x_1 + 1) + (x_2 + 1) + (x_3 + 1) = 6 + 3 = 9$*. Using the Stars and Bars formula, the number of non-negative integer solutions to* $x_1 + x_2 + x_3 = 6$ *is* $\binom{6 + 3 - 1}{3 - 1} = \binom{8}{2} = 28$*. The full Stars and Bars derivation and final numeric answer are not shown on the photographed board and likely continue in the next lecture.)*

## Reconstruction notes

* **Page order.** The 5 PDF pages follow the lecture progression, with Page 5 capturing the left-hand board alongside preliminary scratch work for the fruit problem:

  * **Page 1 & Page 5:** Both show the statement of the identity $k\binom{n}{k} = n\binom{n-1}{k-1}$ on the left board. Page 1 includes the bottom chalk note ("$n$ elements" / "Among those $k$ members is $k$"), whereas Page 5 is a wider/later shot that also shows scratch notes at the bottom right (`5 + 2 = 7` / $\binom{7}{2}$-style bars/stars scratch work and `1000000`) leading into the fruit selection problem.

  * **Page 2:** LHS counting proof for $k\binom{n}{k}$.

  * **Page 3:** RHS counting proof for $n\binom{n-1}{k-1}$.

  * **Page 4:** Fruit selection problem (apples, oranges, pears), equation $x_1 + x_2 + x_3 = 6$ ($x_i \ge 0$), and transformed equation $y_1 + y_2 + y_3 = 9$ ($y_i \ge 1$).

* **Board slips and faded chalk.**

  * **Page 1 & Page 5:** In the theorem statement, the OCR read $n \ge k$ as `nik`; it is clearly $n \ge k$ (with $\ge 1$ visible on Page 5).

  * **Page 2:** The final line of the LHS proof is slightly cut off at the bottom right ("Hence the total number of ways to choose a team of $k$ members and a chairperson $[= k\binom{n}{k}]$"); completed from context.

  * **Page 3:** The board writes "from the rest of $(n-1)$ ways" instead of "from the rest of $(n-1)$ members in $\binom{n-1}{k-1}$ ways"; the intended meaning is preserved and clarified in italics.

  * **Page 4:** Glare/erasure partially obscures the side note ("at least \[1\] fruit of each should be selected (1 apple, ...)"); reconstructed from the visible words and the $y_i = x_i + 1$ substitution directly below it.

* **Scanner artifacts.** Every page has an "OKEN Scanner" mark at the bottom right, and Page 1 has a small blurred thumbnail/stamp in the top-left corner; neither is part of the lecture.