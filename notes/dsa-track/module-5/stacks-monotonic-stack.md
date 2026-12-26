# Stacks + monotonic stack

- Track: Master Data Structures & Algorithms  |  Module: Module 5
- Speaker: Prerna Sharma
- Status: PAST
- Scheduled length: 120 min

## Session notes (AI summary from Airtribe)

# Session Overview

These notes cover stack fundamentals and how stacks support bracket validation, longest-valid-parentheses, next-greater-element, and expression-evaluation problems.  
They also include an integer sliding-window update for fixed-width digit substrings, plus a practical routine for solving and revising problems.

## Stack fundamentals

A **stack** is a linear data structure that follows **last in, first out (LIFO)**: the most recently added item is the first one removed.

Its common operations are:

- **Push:** add an item to the top.
- **Pop:** remove the top item.
- **Top/peek:** inspect the top item without removing it.
- **Size/length:** find how many items are stored.

These operations typically take **O(1)** time.

> With a stack, you work with the newest item first—not an arbitrary item in the middle.

A stack is a natural fit when you need to reverse a sequence of actions or track items that must be handled in reverse order. Common examples include undo operations, browser Back history, expression processing, and bracket matching.

A regular bank line is a **queue**, not a stack: people are generally served in the order they arrive. That is **first in, first out (FIFO)**.

Consider a stack when a problem involves matching brackets, evaluating or simplifying expressions, or finding an element in relation to elements that appear later. These are clues, not guarantees. For palindromes, a stack can be used, but a two-pointer approach is often simpler and uses less extra space.

**Key takeaway:** A stack is useful when the most recently added, unmatched, or relevant item must be handled first.

## Valid parentheses and balanced brackets

A bracket string is **valid** when every opening bracket has a closing bracket of the same type, the brackets close in the correct order, and no closing bracket lacks a matching opening bracket. For example, three closing brackets cannot be matched by only two opening brackets.

A stack works because the most recently opened bracket must be the first one closed.

### Algorithm

Scan the string from left to right:

1. Push each opening bracket onto the stack.
2. For each closing bracket:
   - If the stack is empty, return `false`: there is no opening bracket to match it.
   - Check whether the top of the stack is the matching opening bracket.
   - If it is not, return `false`.
   - If it matches, pop it.
3. After processing the string, return `true` only if the stack is empty. Any remaining opening brackets are unmatched.

For multiple bracket types, a map from each closing bracket to its required opening bracket makes the matching check straightforward.

> A closing bracket must match the **top** of the stack—not just an opening bracket somewhere in it. That is what enforces correct nesting.

You can pop the opening bracket and compare it with the closing bracket, rather than first peeking and then popping. A mismatch can return `false` immediately; the remaining stack contents are no longer needed.

**Watch out:** Check for an empty stack before popping. A closing bracket with no unmatched opening bracket is invalid.

**Key takeaway:** Push openings; each closing bracket must match and remove the most recent unmatched opening bracket; the stack must be empty at the end.

## Longest valid parentheses substring

The **longest valid parentheses substring** problem asks for the length of the longest contiguous well-formed substring. The entire input does not need to be valid: invalid parentheses can appear before, after, or between valid regions.

For this problem, store **indices** rather than bracket characters. The stack top acts as the boundary immediately before the valid substring being measured.

### Algorithm

- Initialize the stack with `-1`, a virtual boundary just before index `0`.
- Scan from left to right:
  - On `(`, push its index.
  - On `)`:
    1. Pop the stack.
    2. If the stack is now empty, the current `)` is unmatched. Push its index as a new invalid boundary.
    3. Otherwise, calculate the candidate length as:

       `current index - stack top`

       Update the longest length if this candidate is larger.

The boundary index is excluded from the substring. For example, if the boundary is `4` and a valid substring ends at index `6`, its length is `6 - 4 = 2`.

### Walkthrough: `()())`

| Index | Character | Stack after processing | Length considered |
|---:|:---:|:---|---:|
| — | — | `[-1]` | — |
| 0 | `(` | `[-1, 0]` | — |
| 1 | `)` | `[-1]` | `1 - (-1) = 2` |
| 2 | `(` | `[-1, 2]` | — |
| 3 | `)` | `[-1]` | `3 - (-1) = 4` |
| 4 | `)` | `[4]` | Stack emptied; reset boundary |

The longest valid substring has length **4**. At index `4`, the unmatched closing bracket becomes a boundary so a later valid substring cannot incorrectly extend across it.

The algorithm takes **O(n)** time and **O(n)** space in the worst case.

**Watch out:** Calculate a length only when the stack is non-empty after popping. If it becomes empty, push the current index as the new boundary instead.

**Key takeaway:** The stack’s top after a matched closing bracket marks the index just before the valid suffix ending there.

## Next greater element

The **next greater element** for a value is the nearest value to its right that is **strictly greater**. If no such value exists, the answer is `-1`.

For example:

```text
Input:  [9, 7, 2, 5, 7, 1, 6, 8, 2]
Output: [-1, 8, 5, 7, 8, 6, 8, -1, -1]
```

A **monotonic stack** keeps candidates in an order that makes it easy to discard values that can no longer be answers. Scan from right to left so the stack contains values to the current element’s right. The top is the nearest remaining candidate.

### Algorithm

For each element, moving right to left:

1. Pop values that are **less than or equal to** the current value. They cannot be its next *strictly greater* element.
2. If the stack is empty, store `-1`; otherwise, store the top value as the answer.
3. Push the current element so it can be a candidate for elements farther left.

You can store indices instead of values; this is useful if the problem asks for the **index** of the next greater element rather than its value. Store the required output for each original position.

> A larger value acts like a wall: smaller values behind it cannot be the next-greater answer for elements farther left, because the larger value is closer and greater.

Each element is pushed once and popped at most once, so the algorithm takes **O(n)** time and **O(n)** space.

**Watch out:** For a strictly greater answer, remove equal values too. The correct condition is “less than or equal to,” not merely “less than.”

**Key takeaway:** Scan from the side where candidate answers are already known, and pop candidates that cannot be the nearest qualifying value.

## Evaluating postfix and prefix expressions

In **postfix notation** (Reverse Polish notation), each operator comes after its operands. In **prefix notation**, the operator comes before its operands. Both can be evaluated with a stack, without first converting to infix notation.

### Postfix

Scan from left to right:

- Push each number.
- When an operator appears, pop two numbers, apply the operator, and push the result.
- For subtraction and division, the **first value popped is the right operand**; the second is the left operand.

Example:

```text
2 3 1 * + 9 -
```

| Token | Action | Stack (bottom → top) |
|---|---|---|
| `2` | Push | `2` |
| `3` | Push | `2, 3` |
| `1` | Push | `2, 3, 1` |
| `*` | Calculate `3 × 1`; push result | `2, 3` |
| `+` | Calculate `2 + 3`; push result | `5` |
| `9` | Push | `5, 9` |
| `-` | Calculate `5 − 9`; push result | `−4` |

The result is **−4**.

### Prefix

Scan from right to left:

- Push each number.
- When an operator appears, pop two numbers, apply the operator, and push the result.
- The **first value popped is the left operand**; the second is the right operand.

For example, the prefix expression for the same calculation is:

```text
- + 2 * 3 1 9
```

Scanning right to left, `*` combines `3` and `1`, then `+` combines `2` with that result, and `-` subtracts `9` from the result of the addition. The final result is **−4**.

The placement of operators determines the grouping; postfix evaluation does not apply a separate multiplication-priority rule. If a problem specifies a particular integer-division convention, follow that convention.

**Key takeaway:** Push operands; when an operator appears, pop two values, preserve the notation’s operand order, and push the result.

## K-beauty and fixed-width digit windows

The **K-beauty** of an integer is the number of its length-`k` substrings that are nonzero divisors of the original integer. A substring is a contiguous sequence of digits; `0` cannot be a divisor.

For example, with `num = 240` and `k = 2`, the length-2 substrings are `24` and `40`. Both divide `240`, so its K-beauty is **2**.

A fixed-width digit window can be updated using integer arithmetic instead of converting the number to a string. To remove the leftmost digit from a `k`-digit window, take the current window modulo \(10^{k-1}\). Then shift the remaining digits left one decimal place and add the incoming digit:

\[
\text{next window}
=
(\text{current window} \bmod 10^{k-1}) \times 10
+
\text{incoming digit}
\]

For a two-digit window:

- Current window: `43`; incoming digit: `1`
- `43 % 10 = 3` removes the leading digit.
- `3 × 10 + 1 = 31`, so the next window is `31`.

For a four-digit window:

- Current window: `4315`; incoming digit: `6`
- `4315 % 1000 = 315` removes the leading digit.
- `315 × 10 + 6 = 3156`, so the next window is `3156`.

**Key takeaway:** For a fixed-width digit window, discard the leading digit with modulo, shift the remainder left, and add the next digit.

## Practice and revision routine

A practical routine for building fluency:

- Solve at least **one problem a day**.
- Revise at least **one topic each weekend**.
- Try coding a problem at least twice. Re-solving makes later review faster: revisiting the problem statement and your code may be enough to recall the approach.
- If useful, note why you made important decisions in your solution.
- Test edge cases that could break your approach; doing so is a useful way to check an algorithm.

**Key takeaway:** Frequent practice builds recall; deliberate re-solving and edge-case checks help make your solutions more reliable.

## Quick reference

- **Stack:** LIFO; push, pop, and peek are typically **O(1)**.
- **Valid brackets:** Push openings; each closing bracket must match and remove the stack top; finish with an empty stack.
- **Longest valid parentheses:** Store indices; initialize with `-1`; after a matched close, length is `current index - stack top`.
- **Next greater to the right:** Scan right to left; pop candidates `<= current`; use the top or `-1`.
- **Postfix evaluation:** Scan left to right; first popped operand is the right operand.
- **Prefix evaluation:** Scan right to left; first popped operand is the left operand.
- **Fixed-width digit window:** `(current % 10^(k−1)) × 10 + incoming digit`.
- **Practice:** One problem daily; revise one topic weekly; re-solve and test edge cases.
