# Backtracking II + pruning

- Track: Master Data Structures & Algorithms  |  Module: Module 7
- Speaker: Prerna Sharma
- Status: PAST
- Scheduled length: 120 min

## Session notes (AI summary from Airtribe)

# Session Overview

This guide covers Sudoku constraints, recursive solving, and how backtracking undoes choices that lead to dead ends. It then applies the same ideas to Combination Sum, including candidate reuse, duplicate avoidance, and pruning.  
It also summarizes how to reason about search complexity and how to practise recursion and backtracking.

## Sudoku rules and candidate checks

A standard Sudoku is a **9 × 9 grid**. Each empty cell must be filled while keeping the given digits unchanged. A completed grid must contain each digit from 1 to 9 exactly once in every **row**, **column**, and **3 × 3 box**.

A convenient representation is a two-dimensional character array: `'.'` marks an empty cell, and digit characters mark filled cells.

Before placing a candidate digit in an empty cell, check all three constraints:

1. The digit does not already appear in the cell’s row.
2. The digit does not already appear in the cell’s column.
3. The digit does not already appear in the cell’s 3 × 3 box.

Passing the row and column checks is not enough: the candidate must also be absent from its box.

> A candidate is allowed only if it satisfies all three constraints: row, column, and box.

### Finding the relevant 3 × 3 box

With zero-based indexing, calculate the top-left cell of the box containing `(row, col)`:

```text
boxStartRow = row - (row % 3)
boxStartCol = col - (col % 3)
```

From that starting point, use row and column offsets `0`, `1`, and `2` to visit all nine cells in the box. For example, cell `(4, 8)` belongs to the box whose top-left cell is `(3, 6)`, so that box spans rows `3–5` and columns `6–8`.

```text
for i = 0 to 2:
    for j = 0 to 2:
        check cell (boxStartRow + i, boxStartCol + j)
```

The modulo calculation works because the remainder tells you how far the index is from the start of its group of three. Subtracting it returns that group’s starting index. An equivalent form is `(row / 3) * 3` and `(col / 3) * 3`, using integer division.

Here is the validity check shown in Java:

```java
private boolean isValid(char[][] board, int row, int col, char number) {
    for (int i = 0; i < 9; i++) {
        if (board[row][i] == number) {
            return false;
        }
        if (board[i][col] == number) {
            return false;
        }
    }

    // Find the top-left cell of the candidate's 3×3 box.
    row = row - row % 3;
    col = col - col % 3;

    for (int i = 0; i < 3; i++) {
        for (int j = 0; j < 3; j++) {
            int newRow = row + i;
            int newCol = col + j;

            if (board[newRow][newCol] == number) {
                return false;
            }
        }
    }

    return true;
}
```

A row or column scan examines nine cells, and the box scan examines nine cells. So a validity check involves about 27 cell checks per candidate—a small amount of work for a standard Sudoku.

**Watch out:** A standard row’s valid zero-based indices are `0` through `8`, not `0` through `9`.

**Key takeaway:** To validate a candidate, scan its row and column, then find and scan its one corresponding 3 × 3 box.

## Solving Sudoku with recursion and backtracking

A candidate that fits the current cell may still lead to a dead end later. The solver therefore treats each placement as **provisional**: it keeps the digit only if the rest of the puzzle can also be completed.

The solver visits cells row by row, from left to right:

1. If the cell is already filled, leave it unchanged and move on.
2. If it is empty, try digits from `1` through `9`.
3. Place a digit only if it passes the row, column, and box checks.
4. Recursively try to solve the next cell.
5. If that recursive attempt fails, restore the cell to `'.'` and try another digit.

> Treat each placement as a choice you may need to revisit. If it prevents completing the puzzle, back up and try another candidate.

Here is the core control flow in pseudocode:

```text
solve(board, row, col):
    if row == 9:
        return true

    if col == 9:
        return solve(board, row + 1, 0)

    if board[row][col] is not '.':
        return solve(board, row, col + 1)

    for each digit from 1 to 9:
        if digit is valid at board[row][col]:
            board[row][col] = digit

            if solve(board, row, col + 1):
                return true

            board[row][col] = '.'

    return false
```

The helper starts at `(0, 0)`. When it passes column `8`, it moves to the next row at column `0`. Reaching `row == 9` means it has passed the final row, so the board has been completed.

A filled cell is a given or a previous choice, so the solver does not need to test it as a new candidate. It simply advances to the next cell.

### How success and failure travel through the calls

If a recursive call returns `true`, a complete solution has been found. That success propagates back through earlier calls; the solver does **not** undo choices on this path.

If a recursive call returns `false`, the current choice did not lead to a solution. The solver clears that cell and lets the candidate loop try another digit. If every candidate fails, the current call returns `false` to its parent, which can then reconsider its own choice.

For example, if a solver places `5` and a later cell has no valid candidate, the solver returns to the cell containing `5`, removes it, and tries the next candidate. If that cell has no alternatives either, it backs up further.

**Key insight:** A failed recursive call means “this choice did not work,” not necessarily “this cell has no solution.” Try the cell’s other candidates before returning failure to the parent.

**Key takeaway:** Sudoku backtracking follows **try → recurse → undo if needed**; success returns `true`, while exhausted choices return `false` to trigger further backtracking.

## General backtracking, search size, and practice

**Backtracking** explores possible choices step by step. When a partial path cannot lead to a valid answer, the solver stops exploring that path, returns to an earlier decision, and tries another option. Stopping a hopeless branch early is called **pruning**.

A simple way to estimate a search space is to consider the number of choices at each step. If there are \(n\) positions and each position has two options—such as include or skip—the search may explore up to:

\[
2^n
\]

For example, deciding whether to include or skip each of three values gives up to \(2^3\) subsets.

For Sudoku, each empty cell has at most nine candidate digits. Treating all 81 cells as if they had all nine choices gives the loose bound:

\[
9^{81}
\]

This is an intentionally crude upper bound: filled cells do not branch, and Sudoku constraints eliminate many choices. For a standard 9 × 9 Sudoku, the board size is fixed, so this is best understood as an illustration of a potentially large search tree rather than a bound that grows with input size. A useful general rule for search trees is approximately \(b^d\), where \(b\) is the number of choices per step and \(d\) is the search depth.

For a Combination Sum search, the exact time complexity depends on the implementation and input constraints. It is not simply \(O(n^2)\): candidates may be reused, and the search can explore many branches.

### Building intuition through practice

Recursion and backtracking can take time to understand. Useful ways to practise include:

- Rewrite iterative binary search recursively, then trace the calls.
- Study recursive algorithms such as merge sort and quicksort.
- Work through problems by tracking each choice, recursive call, return value, and undo step.
- Practise related problems such as **Valid Sudoku**, which checks whether a filled board obeys the Sudoku rules without completing it.

The discussion also compared backtracking examples: N-Queens may be easier to visualize on a small board, while Sudoku’s trial-and-undo process may feel familiar. Tower of Hanoi was suggested as an optional course exercise, but not considered necessary for interview preparation. A rough practice suggestion was to work through around ten problems per topic.

**Key takeaway:** Backtracking can explore a large search tree, so practise tracing choices and returns, and prune a branch as soon as it cannot lead to an answer.

## Combination Sum: reuse and duplicate avoidance

In the Combination Sum variant discussed, the candidate values are distinct, but a value may be used more than once. This differs from the variant where each candidate may be used only once.

At each step, choose a candidate and subtract it from the remaining target. For instance, with target `7`, choosing `2` leaves `5`; because reuse is allowed, `2` can be chosen again.

When the remaining target reaches `0`, the current temporary combination is a valid answer. Save a **copy** of it, then return to the previous choice and continue exploring.

### Example: target 7 with candidates `[2, 3, 6, 7]`

One path is:

1. Choose `2`; the remaining target is `5`.
2. Choose `2` again; the remaining target is `3`.
3. Choose `3`; the remaining target is `0`.
4. Save `[2, 2, 3]`.

Another valid answer is `[7]`. Finding `[2, 2, 3]` does not end the search, because the goal is to find all valid combinations.

To avoid treating `[2, 3]` and `[3, 2]` as different answers, the search should move **forward** through the candidate list. Pass the current candidate’s index into the recursive call: this allows reuse of that candidate without revisiting earlier candidates. When the search returns, remove the last choice from the temporary combination before trying another.

Here is the Java structure:

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

public List<List<Integer>> combinationSum(int[] candidates, int target) {
    Arrays.sort(candidates);

    List<List<Integer>> result = new ArrayList<>();
    List<Integer> temp = new ArrayList<>();

    solve(candidates, target, 0, temp, result);
    return result;
}

private void solve(
        int[] candidates,
        int target,
        int index,
        List<Integer> temp,
        List<List<Integer>> result) {

    if (target == 0) {
        // Save a copy: temp will continue to change during backtracking.
        result.add(new ArrayList<>(temp));
        return;
    }

    for (int i = index; i < candidates.length; i++) {
        if (candidates[i] > target) {
            break;
        }

        temp.add(candidates[i]);
        solve(candidates, target - candidates[i], i, temp, result);
        temp.remove(temp.size() - 1);
    }
}
```

The search passes `i`—not `i + 1`—so the candidate can be reused. Because the next call starts at `i`, rather than at the beginning of the array, combinations are explored in a consistent order without duplicate permutations.

Sorting also enables pruning: if a candidate exceeds the remaining target, stop checking candidates on that branch because all later candidates are at least as large.

**Watch out:** This pruning relies on candidates being sorted and positive. The code also assumes the candidate values are distinct, as in the variant discussed.

An alternative way to think about the search is to consider how many times each candidate could be used. For example, with target `7`, candidate `2` could be used at most three times. The key challenge is still to cover all valid combinations.

**Key takeaway:** For reusable candidates, recurse from the current index; this allows reuse while avoiding duplicate orderings, and undo each choice after its recursive call.

## Quick reference

- **Sudoku validity:** a digit must be absent from its row, column, and 3 × 3 box.
- **Box start, zero-based:** `row - row % 3`, `col - col % 3`.
- **Sudoku search:** skip filled cells; try valid digits in empty cells; undo a placement when the recursive path fails.
- **Backtracking pattern:** choose → recurse → undo.
- **Success and failure:** propagate `true` when the full solution is found; return `false` only after exhausting the choices at that point.
- **Combination Sum with reuse:** recurse from the current candidate index; save a copy when the target reaches zero; remove the last choice when returning.
- **Pruning:** with sorted positive candidates, stop when the next candidate is greater than the remaining target.
- **Search-size intuition:** a branching factor \(b\) and depth \(d\) give a rough upper bound of \(b^d\).
