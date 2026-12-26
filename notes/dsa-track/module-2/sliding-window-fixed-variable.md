# Sliding window (fixed + variable)

- Track: Master Data Structures & Algorithms  |  Module: Module 2
- Speaker: Prerna Sharma
- Status: PAST
- Scheduled length: 120 min

## Session notes (AI summary from Airtribe)

# Session Overview

These notes cover how to recognize subarray and substring problems, and how sliding windows reuse work instead of recalculating each window.  
They compare brute force with fixed-size windows, then apply the pattern to counting distinct-character substrings and finding the longest window that limits character frequencies.

## Foundations: contiguous sequences and sliding windows

A **subarray** is a contiguous part of an array. In `[1, 2, 31, 24, 10, 9, 4, 7]`, `[2, 31, 24, 10]` is a subarray, but `[2, 24, 9]` is not: its elements are not contiguous.

A **subsequence** preserves the original left-to-right order but may skip elements. For example, `[1, 10, 7]` is a subsequence of that array; `[4, 24]` is not, because it reverses their order.

For strings, the corresponding terms are **substring** (contiguous characters) and **subsequence** (characters in order, with skips allowed).

> Seeing “subarray” or “substring” is a useful signal to consider sliding window—but it is a heuristic, not a guarantee.

A sliding window tracks a contiguous section of an array or string. Its boundaries are usually represented by a start pointer and an end pointer. As the window moves, you maintain relevant information about the elements inside it, such as a sum or character frequencies.

**Key takeaway:** Sliding window is worth considering for contiguous-sequence problems, especially when neighboring windows overlap.

## Fixed-size windows: maximum subarray sum

The task is to find the largest sum among all contiguous subarrays containing exactly `k` elements.

For `[1, 4, 2, 10, 23, 3, 1, 0, 20]` with `k = 4`, the windows and sums are:

| Window | Sum |
|---|---:|
| `[1, 4, 2, 10]` | 17 |
| `[4, 2, 10, 23]` | 39 |
| `[2, 10, 23, 3]` | 38 |
| `[10, 23, 3, 1]` | 37 |
| `[23, 3, 1, 0]` | 27 |
| `[3, 1, 0, 20]` | 24 |

The maximum is **39**.

### Brute force: recalculate every window

A subarray of fixed length `k` can start at any index from `0` through `n - k`. The outer loop chooses a starting index; the inner loop visits the `k` elements in that window.

```text
best = negative_infinity

for i from 0 through n - k:
    window_sum = 0

    for j from i through i + k - 1:
        window_sum += arr[j]

    best = max(best, window_sum)

return best
```

There are `n - k + 1` possible windows, and each takes `k` additions to sum. The total work is `O(k(n - k + 1))`, commonly written as `O(nk)`. If `k` is fixed independently of `n`, this is linear in `n`.

> Recomputing each window from scratch repeats work, because neighboring windows overlap.

### Sliding window: reuse the previous sum

For example, `[1, 4, 2, 10]` and `[4, 2, 10, 23]` share three elements. To move from one window to the next, subtract the outgoing element and add the incoming one.

A window with inclusive boundaries `windowStart` and `windowEnd` has size:

```text
windowEnd - windowStart + 1
```

The fixed-size algorithm is:

```text
windowStart = 0
sum = 0
maxSum = negative_infinity

for windowEnd from 0 to n - 1:
    sum += arr[windowEnd]

    if windowEnd - windowStart + 1 == k:
        maxSum = max(maxSum, sum)
        sum -= arr[windowStart]
        windowStart += 1

return maxSum
```

For the first window, the running sum grows to `17`. To form the next window, remove the outgoing `1` and add the incoming `23`: `17 - 1 + 23 = 39`.

The sliding-window method runs in **O(n)** time: each element is added once and removed at most once. It uses **O(1)** extra space. Initialize the maximum to negative infinity (or from the first window) if the input can contain negative values; initializing it to zero would give the wrong result when all window sums are negative.

### Related task: maximum average

For a fixed window size `k`, the average is `windowSum / k`. Since every window has the same size, the window with the maximum sum also has the maximum average.

**Key takeaway:** For a fixed-size sum, calculate the first window once, then update each next sum by subtracting the outgoing value and adding the incoming value.

## Fixed-size windows: count substrings with distinct characters

A **good substring** in this problem has length `k` and exactly `k` distinct characters. For `k = 3`, `XYZ` is good, while `ZAZ` is not because `Z` repeats.

Track character frequencies in a **HashMap**. The number of keys in the map is the number of distinct characters in the current window. A window of length `k` is good if the map contains `k` keys.

A set can check whether characters are unique in simple cases, but a frequency map is more useful when characters need to be added and removed as the window moves.

### Walkthrough

For `k = 3` and the string `ABBCA`:

- `ABB` has length 3 but only two distinct characters, so it is not good.
- `BBC` is also not good.
- `BCA` has three distinct characters, so it is good.

After checking each full window, remove its leftmost character from the map: decrement its frequency, delete its key if the frequency becomes zero, and advance the start pointer.

### Java implementation

```java
int count = 0;
int windowStart = 0;
Map<Character, Integer> frequencyMap = new HashMap<>();

for (int windowEnd = 0; windowEnd < s.length(); windowEnd++) {
    char currentCharacter = s.charAt(windowEnd);

    frequencyMap.put(
        currentCharacter,
        frequencyMap.getOrDefault(currentCharacter, 0) + 1
    );

    int windowSize = windowEnd - windowStart + 1;

    if (windowSize == k) {
        if (frequencyMap.size() == k) {
            count++;
        }

        char startCharacter = s.charAt(windowStart);
        int updatedFrequency = frequencyMap.get(startCharacter) - 1;

        if (updatedFrequency == 0) {
            frequencyMap.remove(startCharacter);
        } else {
            frequencyMap.put(startCharacter, updatedFrequency);
        }

        windowStart++;
    }
}

return count;
```

The window length and the map size check different things: the window length verifies there are `k` characters; the map size verifies they are all distinct. Together, these checks ensure the window has exactly `k` distinct characters.

The loop runs in **O(n)** time with expected constant-time HashMap operations. The map holds at most `k` characters, so auxiliary space is **O(k)**.

**Key takeaway:** For a fixed-size substring, use the window length to check its size and the frequency map’s key count to check distinctness.

## Variable-size windows: limit each character’s frequency

Some problems do not specify a fixed window size. Instead, the window grows or shrinks according to a validity condition.

For example, to find the **longest substring in which each character appears at most twice**, maintain a frequency map and expand the right edge one character at a time. If adding a character makes its frequency exceed 2, shrink the window from the left until the condition is satisfied again.

> A substring must remain contiguous, so shrink it from the left—even if the character you need to reduce is farther to the right.

### Walkthrough

Consider `BAABCA`, with a limit of 2 occurrences per character:

- The window `BAABC` is valid: `B` and `A` appear twice, and `C` appears once. Its length is 5.
- Adding the final `A` makes the window invalid because `A` appears three times.
- Remove characters from the left until `A` appears at most twice. Removing `B` is not enough, so remove the next character, `A`.
- The remaining window, `ABCA`, is valid and has length 4. It does not replace the best length of 5.

Track the best length separately from the current window. The current window may shrink, but the best valid length found so far does not decrease.

### Java implementation

```java
int windowStart = 0;
int maxLength = 0;
Map<Character, Integer> frequencyMap = new HashMap<>();

for (int windowEnd = 0; windowEnd < s.length(); windowEnd++) {
    char endCharacter = s.charAt(windowEnd);

    frequencyMap.put(
        endCharacter,
        frequencyMap.getOrDefault(endCharacter, 0) + 1
    );

    while (frequencyMap.get(endCharacter) > 2) {
        char startCharacter = s.charAt(windowStart);

        frequencyMap.put(
            startCharacter,
            frequencyMap.get(startCharacter) - 1
        );

        if (frequencyMap.get(startCharacter) == 0) {
            frequencyMap.remove(startCharacter);
        }

        windowStart++;
    }

    maxLength = Math.max(maxLength, windowEnd - windowStart + 1);
}

return maxLength;
```

The `while` loop checks the newly added character because the window was valid before that addition; only that character’s frequency changed. If its count exceeds 2, removing characters from the left continues until its count is back within the limit.

This generalizes to a limit of `k`: shrink while the newly added character’s frequency is greater than `k`.

**Key takeaway:** For a variable-size window, expand it, shrink it until valid, and update the answer only from valid windows.

## Complexity and data-structure reminders

**Time complexity** describes how an algorithm’s work grows with the input. When analyzing a sliding window, count pointer movement: if both pointers move only forward and each moves at most `n` times, the total work is **O(n)**, even when the code contains a nested `while` loop.

**Space complexity** includes memory used by the algorithm on both the stack and the heap. Analyses often report **auxiliary space**: extra memory beyond the input. A fixed number of variables uses **O(1)** auxiliary space. A map’s space depends on how many entries it can hold: for a fixed-size character set, that is O(1); for a window of size `k`, it can be O(k).

Use a **HashMap** when you need character frequencies. A **HashSet** tracks presence, not multiplicity, so it cannot distinguish one occurrence from several. A **TreeMap** or **TreeSet** keeps values ordered, but is unnecessary when ordering is not needed; sorted-structure insertion and deletion generally take O(log n), while hash-based operations are expected O(1).

**Key takeaway:** Sliding-window time is often linear because each pointer advances only forward; choose a data structure that tracks exactly the information the condition requires.

## Quick reference

- **Subarray / substring:** contiguous; a useful signal to consider sliding window.
- **Fixed-size sum:** initialize the first window; then subtract the outgoing value and add the incoming value.
- **Fixed-size maximum sum:** O(n) time and O(1) extra space with a running sum.
- **Fixed-size all-distinct substring:** window size must be `k`, and the frequency map must have `k` keys.
- **Variable-size frequency limit:** expand right; shrink left until valid; update the best only after the window is valid.
- **Window length:** `windowEnd - windowStart + 1`
- **Map maintenance:** decrement removed characters; delete entries when their frequency reaches zero.
- **Pointer analysis:** if each pointer advances at most `n` times, total traversal is O(n).
