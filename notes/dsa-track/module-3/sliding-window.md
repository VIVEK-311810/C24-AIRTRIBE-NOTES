# Sliding window

- Track: Master Data Structures & Algorithms  |  Module: Module 3
- Speaker: Prerna Sharma
- Status: PAST
- Scheduled length: 120 min

## Session notes (AI summary from Airtribe)

# Session Overview

This session covers fixed-size sliding windows for finding a permutation of one string inside another, and variable-size windows for counting subarrays by their number of distinct values.  
The central counting technique is **exactly K = at most K − at most (K − 1)**.

## Finding a permutation inside another string

A **permutation** uses the same characters with the same frequencies, but may arrange them differently. To check whether a permutation of `S1` appears as a contiguous substring of `S2`, scan `S2` with a fixed-size window of length `S1.length()`.

Build a frequency map from `S1`. As characters enter and leave the window, update their remaining counts. Maintain `matched`, the number of **distinct required characters** whose counts have reached zero. A window is a match when its length is correct and `matched` equals the number of distinct keys in the map.

> A match needs both the right length and the right character counts. Characters not in the map still occupy space in the window.

### How the frequency map works

For `S1 = "AAB"`, the map starts with `A: 2` and `B: 1`.

- A positive count means the window still needs that many occurrences.
- A count of zero means the window has exactly enough of that character.
- A negative count means the window has extra copies.

When a character enters, decrement its count. If it reaches zero, increment `matched`. If it becomes negative, leave `matched` unchanged: the character is still sufficiently represented.

When a character leaves, increment its count. If its count was zero before removal, the window now needs that character again, so decrement `matched`. If its count was negative, removing an extra copy does not undo the match.

For example, a window `ABB` has enough `B`s but is missing one `A`. Its counts show `A: 1` and `B: -1`, so only `B` is matched. A later window `BAA` has the required two `A`s and one `B`, so it is a permutation of `AAB`.

**Key insight:** `matched` counts distinct requirements that are satisfied—not individual character occurrences. Extra copies do not unmatch a character.

### Java implementation

```java
import java.util.HashMap;
import java.util.Map;

public boolean containsPermutation(String s1, String s2) {
    if (s1.length() > s2.length()) {
        return false;
    }

    Map<Character, Integer> remaining = new HashMap<>();
    for (char ch : s1.toCharArray()) {
        remaining.put(ch, remaining.getOrDefault(ch, 0) + 1);
    }

    int windowStart = 0;
    int matched = 0;
    int windowSize = s1.length();

    for (int windowEnd = 0; windowEnd < s2.length(); windowEnd++) {
        char incoming = s2.charAt(windowEnd);

        if (remaining.containsKey(incoming)) {
            remaining.put(incoming, remaining.get(incoming) - 1);
            if (remaining.get(incoming) == 0) {
                matched++;
            }
        }

        while (windowEnd - windowStart + 1 > windowSize) {
            char outgoing = s2.charAt(windowStart);

            if (remaining.containsKey(outgoing)) {
                if (remaining.get(outgoing) == 0) {
                    matched--;
                }
                remaining.put(outgoing, remaining.get(outgoing) + 1);
            }

            windowStart++;
        }

        if (windowEnd - windowStart + 1 == windowSize
                && matched == remaining.size()) {
            return true;
        }
    }

    return false;
}
```

The frequency map has one entry per distinct character in `S1`. The scan takes `O(|S1| + |S2|)` time, with `O(d)` auxiliary space, where `d` is the number of distinct characters in `S1`.

**Key takeaway:** Track remaining character counts and keep the window exactly `S1.length()`; a match occurs when every distinct requirement is satisfied.

## Subarrays, subsequences, and window length

A **subarray** or **substring** is contiguous: you cannot skip elements in the middle. A **subsequence** may skip elements while preserving their order. Sliding windows apply to contiguous ranges; recursion is often useful when a subsequence problem requires exploring which characters to include or skip.

For a window with inclusive endpoints `windowStart` and `windowEnd`, its length is:

```text
windowEnd - windowStart + 1
```

The `+1` accounts for including both endpoints.

> Use a continuous window for a contiguous range. When the task involves choosing whether to skip elements, you are dealing with a different kind of problem.

**Key takeaway:** Sliding-window reasoning relies on contiguity; do not use it as though it were counting arbitrary subsequences.

## Counting subarrays with at most K distinct values

To count contiguous subarrays containing **at most K distinct values**, use a variable-size window and a frequency map.

Expand the window one element at a time from the right. If the map contains more than `K` distinct values, move the left edge forward, decrementing each outgoing value’s frequency and removing its map entry when that frequency reaches zero. Keep shrinking until the window is valid again.

The map’s **keys** represent the distinct values in the window; frequencies track how often each value occurs. The window itself can be much longer than `K`: `K` limits distinct values, not total elements.

### Why add the window length?

Once the window is valid, every suffix ending at `windowEnd` is also valid. If the window runs from `windowStart` to `windowEnd`, there are `windowEnd - windowStart + 1` such suffixes. Add that number to the running total.

For example, a valid window `[1, 2, 1]` contributes three subarrays ending at its right edge: `[1]`, `[2, 1]`, and `[1, 2, 1]`.

**Key insight:** For each right endpoint, the valid subarrays ending there are exactly the suffixes of the current valid window.

### Java implementation

```java
import java.util.HashMap;
import java.util.Map;

public int countAtMostKDistinct(int[] nums, int k) {
    Map<Integer, Integer> frequency = new HashMap<>();
    int count = 0;
    int windowStart = 0;

    for (int windowEnd = 0; windowEnd < nums.length; windowEnd++) {
        int current = nums[windowEnd];
        frequency.put(current, frequency.getOrDefault(current, 0) + 1);

        while (frequency.size() > k) {
            int outgoing = nums[windowStart];
            frequency.put(outgoing, frequency.get(outgoing) - 1);

            if (frequency.get(outgoing) == 0) {
                frequency.remove(outgoing);
            }

            windowStart++;
        }

        count += windowEnd - windowStart + 1;
    }

    return count;
}
```

The `while` loop is important: removing one value from the left may not be enough to restore the distinct-value limit.

**Key takeaway:** Maintain a valid at-most-K window, then add its length to count all valid subarrays ending at the current right edge.

## Counting subarrays with exactly K distinct values

Count subarrays with exactly `K` distinct values by subtracting two at-most counts:

```text
exactly K = at most K - at most (K - 1)
```

“At most K” includes subarrays with fewer than K distinct values as well as those with exactly K. Subtracting the at-most-(K−1) count removes all the smaller cases.

For `[1, 2, 1, 2, 3]` with `K = 2`, the seven subarrays with exactly two distinct values are:

- Starting at index 0: `[1, 2]`, `[1, 2, 1]`, `[1, 2, 1, 2]`
- Starting at index 1: `[2, 1]`, `[2, 1, 2]`
- Starting at index 2: `[1, 2]`
- Starting at index 3: `[2, 3]`

Subarrays with the same values still count separately if they occur at different positions.

For this example:

- `atMost(2) = 12`
- `atMost(1) = 5`
- `exactly(2) = 12 - 5 = 7`

**Key insight:** Directly enforcing “exactly K” can require more conditions. The difference of two simpler at-most counts is often easier to reason about and implement.

**Key takeaway:** Compute `atMost(K) - atMost(K - 1)` to count subarrays with exactly K distinct values.

## Practice guidance

Build confidence by dry-running the window and map updates on small examples. Medium-labelled sliding-window problems can still take careful reasoning, especially when the window must shrink or when a count is derived from the window length.

A topic-wise problem sheet can help organize practice, but may not include every relevant problem. Use the platform’s problem lists as the main source, and try solving and tracing each problem before looking at a solution.

**Key takeaway:** Practise the window updates by hand first; tracking the map and boundaries exposes mistakes early.

## Quick reference

- **Permutation substring:** Fixed window of length `S1.length()`; update deficits as characters enter and leave.
- **`matched`:** Counts distinct required characters that have reached their required frequency.
- **Negative character count:** An extra copy; it does not undo a match.
- **At most K distinct:** Shrink while the frequency map has more than K keys.
- **Count valid subarrays ending at `right`:** Add `right - left + 1`.
- **Exactly K distinct:** `atMost(K) - atMost(K - 1)`.
- **Subarray/substring:** Contiguous. **Subsequence:** May skip elements.
