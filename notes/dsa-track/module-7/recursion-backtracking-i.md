# Recursion & backtracking I

- Track: Master Data Structures & Algorithms  |  Module: Module 7
- Speaker: Prerna Sharma
- Status: PAST
- Scheduled length: 120 min

## Session notes (AI summary from Airtribe)

# Session Overview

- Recursion fundamentals: base cases, termination conditions, call-stack behavior, and recursive state.
- Generating subsets by making a take-or-skip decision for each element.
- Generating well-formed parentheses by pruning choices that would make a partial string invalid.
- Complexity, copying versus backtracking, and a repeatable way to approach recursive problems.

## Recursion fundamentals

**Recursion** is when a function calls itself on a smaller part of a problem. Every recursive solution needs a clear stopping point; otherwise, calls would continue indefinitely.

Two related ideas help define that stopping point:

- A **base case** is a subproblem small enough to solve directly. In a Fibonacci definition whose first terms are 0 and 1, those terms can be returned without further calls.
- A **termination condition** tells the function when it cannot or should not continue. For example, when processing an array, reaching an index equal to its length means there are no more elements to process.

When a recursive call reaches its stopping condition, it returns. Control resumes in the parent call, which may still have more work to do.

> A return ends the current call—not necessarily the whole algorithm.

For problems with choices, it can help to sketch a **recursive tree**. Each node is a state in the problem; each branch is one choice from that state. Recursive calls are explored one at a time: a call follows its path until it returns, then its parent continues to the next branch.

**Key takeaway:** Identify when a call should stop, what state it carries, and what choices it should explore next.

## Generating subsets with take-or-skip recursion

A subset can include any selection of the input elements, including the empty selection and the entire input. Unlike a **subarray**, a subset does not need to be contiguous. A take-or-skip algorithm processes elements in input order, so the elements within each generated list preserve that order.

For each element, make one of two choices:

1. **Take** it: include it in the current subset.
2. **Skip** it: leave it out.

A complete path through these choices produces one subset. For `[1, 2, 3]`, taking `1`, skipping `2`, and taking `3` produces `[1, 3]`. Skipping every element produces `[]`.

> At every element: take it or skip it.

### Recursive state and base case

The helper needs:

- `index`: the position of the next element to consider
- `current`: the subset built along this path
- `result`: the collection of completed subsets

When `index == nums.length`, every element has had a decision. The current subset is complete, so add it to `result` and return.

```java
import java.util.ArrayList;
import java.util.List;

public List<List<Integer>> subsets(int[] nums) {
    List<List<Integer>> result = new ArrayList<>();
    solve(0, nums, new ArrayList<>(), result);
    return result;
}

private void solve(
        int index,
        int[] nums,
        List<Integer> current,
        List<List<Integer>> result
) {
    if (index == nums.length) {
        // Store a snapshot of the completed subset.
        result.add(new ArrayList<>(current));
        return;
    }

    // Take nums[index]: make a separate list for this branch.
    List<Integer> withCurrent = new ArrayList<>(current);
    withCurrent.add(nums[index]);
    solve(index + 1, nums, withCurrent, result);

    // Skip nums[index]: pass the current subset on unchanged.
    solve(index + 1, nums, current, result);
}
```

The wrapper method creates the result collection, starts at index `0` with an empty subset, and returns the completed results. The helper is `void` because it adds each finished subset to the shared result collection rather than returning one subset at a time.

For `[1, 2, 3]`, the eight subsets are:

```text
[]
[1]
[2]
[3]
[1, 2]
[1, 3]
[2, 3]
[1, 2, 3]
```

### Why copy the list?

In Java, passing a list to a method passes a reference to the same list object. If two recursive branches share a list and one branch adds an element, that change can affect the other branch.

The take branch therefore creates a new list before adding the current element. The skip branch passes the current list along unchanged. At the base case, another copy stores a snapshot in the results.

**Key takeaway:** Each path must have independent subset state; copy before adding so one branch cannot contaminate another.

## Generating well-formed parentheses

Given `n` pairs of parentheses, generate all strings that use exactly `n` opening and `n` closing parentheses and remain valid at every prefix. A string cannot close a parenthesis before there is an unmatched opening parenthesis to close.

Track the number of opening and closing parentheses still available:

- `open` starts at `n`.
- `close` starts at `n`.

A closing parenthesis is allowed only when there are more closings remaining than openings remaining. Equivalently, you can add `)` only if the partial string already contains an unmatched `(`.

### Choice rules

- If `open > 0`, you may add `(`.
- If `close > open`, you may add `)`.
- When both counts reach zero, the string is complete and can be added to the results.

When `open == close`, no opening parenthesis is currently unmatched, so the only valid next choice is `(`. When `open == 0`, any remaining choices must be `)`.

```java
import java.util.ArrayList;
import java.util.List;

public List<String> generateParenthesis(int n) {
    List<String> result = new ArrayList<>();
    StringBuilder path = new StringBuilder();
    solve(n, n, path, result);
    return result;
}

private void solve(
        int open,
        int close,
        StringBuilder path,
        List<String> result
) {
    if (open == 0 && close == 0) {
        result.add(path.toString());
        return;
    }

    if (open > 0) {
        path.append('(');
        solve(open - 1, close, path, result);
        path.deleteCharAt(path.length() - 1); // undo the choice
    }

    if (close > open) {
        path.append(')');
        solve(open, close - 1, path, result);
        path.deleteCharAt(path.length() - 1); // undo the choice
    }
}
```

For `n = 3`, the valid strings are:

```text
((()))
(()())
(())()
()(())
()()()
```

The algorithm does not generate every possible arrangement and then test it. It **prunes** invalid choices before making recursive calls. For example, it never adds `)` when no unmatched opening parenthesis is available.

**Key takeaway:** Build only prefixes that can still lead to a valid answer; pruning prevents entire invalid branches from being explored.

## Backtracking, state, and implementation choices

**Backtracking** explores a choice, recursively follows its consequences, and then either tries another choice or undoes the first one. The subset solution above isolates branches by copying lists. The parentheses solution instead reuses one `StringBuilder` and undoes each appended character after the recursive call returns.

The call stack holds the active path through the recursion. When a child call returns, execution resumes in the parent at the next statement. That is how the parent can explore its other branch.

> Finish one recursive call, return to its parent, and continue from where the parent left off.

For example, if a method first explores a take branch and then has a skip call afterward, the skip call runs only after the take branch has completed and returned.

Local variables belong to their method call. A parameter name inside a helper—such as `current`—is simply the local name for the value passed by its caller. A shared result collection can be created by the wrapper and passed into the helper; it does not need to be a global variable.

**Key takeaway:** Decide whether branches should use separate copies or a shared mutable structure that you carefully undo.

## Complexity and problem-solving approach

For `n` input elements, subset generation makes two choices at each index, so it produces **2ⁿ** subsets. The output itself contains up to `n × 2ⁿ` elements.

- **Subset generation:** O(n × 2ⁿ) time when accounting for building and storing the subsets.
- **Subset recursion depth:** O(n) stack space.
- **Subset output:** O(n × 2ⁿ) space. With the copying approach shown, working copies can also be retained along an active path; the call stack alone is not the full memory cost.

For parentheses, the number of valid strings is the Catalan number **Cₙ**. Since each output has length `2n`, generating and storing all valid strings takes O(n × Cₙ) time and O(n × Cₙ) output space. The recursion depth is O(n). The `StringBuilder` avoids repeatedly copying the entire partial string at each step; each completed answer is still copied into the result.

When approaching a recursive problem:

1. Identify the choices available at each state.
2. Decide what information each call needs to track.
3. Write the base case: when is one path complete, or unable to continue?
4. Determine which choices are valid before making recursive calls.
5. Trace a small example to verify how calls and returns progress.

Recursion is especially useful when a problem involves branching possibilities and a loop-based version would require many conditions to manage those branches.

**Key takeaway:** Count the work across all recursive paths, but separately account for recursion depth, temporary data, and stored output.

## Quick reference

- **Base case:** The condition that makes a call stop and return.
- **Subset choices:** Take or skip each element; `index == nums.length` records a completed subset.
- **List safety:** Copy before changing branch-specific state; snapshot results at the base case.
- **Valid parentheses:** Add `(` if `open > 0`; add `)` only if `close > open`.
- **Backtracking:** Make a choice, recurse, then undo it—or use a separate copy for that branch.
- **Subset count:** `2ⁿ`; output size can be O(n × 2ⁿ).
- **Parentheses count:** Catalan number `Cₙ`; output size is O(n × Cₙ).
- **Call-stack space:** Tracks the active recursive path, not all calls ever made.
