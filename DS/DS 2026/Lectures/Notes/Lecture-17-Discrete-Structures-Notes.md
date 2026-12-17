# Discrete Structures — Lecture 17 (Oct 20) — Combinatorics-I: Introduction to Counting

> **Source:** 3 board photos plus 1 photo of a notebook page (4 images in total). Page order was checked from the content (see Reconstruction notes).
> **Professor's note:** "Understanding various counting techniques from the first principle. Few examples were discussed using PRODUCT RULE."
> **Rosen reading:** Chapter 6, Section 6.1.1. Examples 1, 7, 10 were discussed; please also see Examples 2, 3, 4, 5.

---

## 1. Problem 1 — Assigning offices to two employees

**Problem (board).** A company has 2 employees Sandoz and Patel. The company has rented a floor of a large building. Rented floor has 16 offices. How many ways can the company assign offices to Sandoz and Patel so that both of them are assigned exactly one office each.

**Solution (board).**

- First, an office gets assigned to Sandoz. This can be done in $16$ ways.
- For every possible ($16$ many) choice of office assignment to Sandoz, $15$ offices are remaining.
- There are $15$ ways to assign an office to Patel.

Board diagram: a row of 16 cells labelled $A_1, A_2, \ldots, A_{16}$, with an arrow marked "Sandoz" pointing at one cell and an arrow marked "Patel" pointing at another. Cells $A_6, A_7, A_8, A_9, A_{10}$ are labelled underneath. Two boxed assignments show that swapping the two offices gives a different assignment:

| Assignment 1 | Assignment 2 |
|---|---|
| Sandoz — $A_6$ | Sandoz — $A_{10}$ |
| Patel — $A_{10}$ | Patel — $A_6$ |

Hence, the total number of ways to assign office is $16 \times 15 = 240$.

*(The board photo cuts off the result after "$16\times15 =$" because the professor is standing in front of it. The value $240$ is taken from the notebook page, and $16\cdot 15 = 240$ checks.)*

Notebook version of the same example: "how many ways can Comp. assign offices to S and P so that both are assigned exactly one office. 16 ways for first & 15 for other → 240".

---

## 2. Problem 2 — Counting $n$-bit binary strings

**Examples (board).** $010010$ and $001101$, each written as a **6-bit binary string**.

**Problem (board).** There are $n$ bits. How many ways can we construct an $n$-bit binary string?

**Solution (board).**

- The first bit (leftmost) can be constructed in $2$ different ways.
- For every choice of the first bit, the second bit can be constructed in $2$ different ways.
- For every possible choice of the first $k$ bits, the $(k+1)$-th bit can be assigned in $2$ different ways.

Notebook: the answer is $2^n$.

*(The board photo does not show the final line. The count is $\underbrace{2\cdot 2\cdots 2}_{n\text{ times}} = 2^n$, which agrees with the notebook.)*

---

## 3. Theorem — The Product Rule (two subtasks)

**Theorem (notebook).** If a task contains 2 subtasks, Subtask-1 and Subtask-2, such that

1. Subtask-1 can be done in $n_1$ ways,
2. Subtask-2 can be done in $n_2$ ways,

then the task can be done in $n_1 \times n_2$ ways.

*(Addition: the notebook wording does not say that Subtask-2 has $n_2$ ways for every way of doing Subtask-1. That is the condition used in Problems ① and ② above: $15$ offices remain for Patel after each of Sandoz's $16$ choices, and $2$ choices remain for bit $k+1$ after each choice of the first $k$ bits. Rosen states it that way.)*

*(Addition: the name "Product Rule" comes from the professor's note, not from the photos.)*

---

## Reconstruction notes

- **Page order.** The files are ordered as follows.
  1. Board photo 1: the office problem statement.
  2. Board photo 2: the office solution.
  3. Board photo 3: the $n$-bit string example.
  4. Notebook page: a summary of both examples plus the theorem.

  The notebook page repeats the problems and answers, so it was used to fill gaps rather than merged line by line. No conflicts were found between the sources. The only source for the **theorem** is the notebook page. The only source for the answers **$240$** (partly) and **$2^n$** is the notebook page.
- **Hidden result.** In board photo 2 the professor blocks the end of "Hence, the total number of wa[ys to] assign office is $16\times15 =$". The board text is partly hidden at "wa…". I guessed "ways to".
- **Erased text.** The top of board photo 3 has leftover marks: "The ∫" and "How" in the left half, apparently remnants of erased text. I did not transcribe them as content.
- **Board slips transcribed as written.** Photo 1 originally had "both of them is are assigned", which looks like a grammar correction made on the board; I kept the corrected "are". Photo 2 has "This is can be done in 16 ways", where "is" looks like a slip. I wrote "This can be done". Photo 3 ends with "2 different way" (singular), and I wrote "ways". Photo 2 has "(16 many)", kept as written.
- **Notebook details.** The first line of the notebook page is cut off by the photo edge, so the problem statement there starts mid-sentence. The marker for the first example is cut off. The circled number before "If a task contains…" is scribbled over and I could not read it. The notebook writes the result as "$n_1 < n_2$ ways", which is clearly a slip for $n_1 \times n_2$ ways, so I corrected it. The "16 ways for first ? 15 for other → 240" line has an unclear symbol between "first" and "15"; I read it as "&".
- **Rosen examples.** The professor's note lists Examples 1, 7 and 10. The photos show only two examples (offices, $n$-bit strings). I could not reliably match them to Rosen's numbers, and a third example does not appear in the photos. If it was discussed in class, a page may be missing.
