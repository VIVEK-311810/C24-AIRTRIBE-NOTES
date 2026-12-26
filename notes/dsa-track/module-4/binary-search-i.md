# Binary search I  

- Track: Master Data Structures & Algorithms  |  Module: Module 4
- Speaker: Prerna Sharma
- Status: PAST
- Scheduled length: 120 min

## Session notes (AI summary from Airtribe)

# Session Overview

These notes cover binary search on sorted arrays, safe midpoint calculation, and the use of binary search to find boundaries in monotonic conditions. They also cover first/last occurrences, first bad versions, and peak finding in mountain arrays, plus complexity and common interview considerations.

## Binary search fundamentals

**Binary search** finds a target in a sorted array by repeatedly discarding the portion that cannot contain it. Each comparison cuts the remaining search range roughly in half.

> Binary search works by narrowing the range in which the target could still be found.

The array must be sorted because the middle value tells you which side can be ruled out. If the middle value is smaller than the target, for example, every value to its left is also too small.

### Inclusive search range

Use two pointers to represent the current range:

- `low` starts at index `0`.
- `high` starts at the last index, `nums.length - 1`.
- Both endpoints are included, so continue while `low <= high`.

At each step, compare the middle element with the target:

1. If it equals the target, return its index.
2. If it is smaller, search to the right: `low = mid + 1`.
3. If it is larger, search to the left: `high = mid - 1`.

The `+ 1` and `- 1` exclude the midpoint because it has already been checked.

### Walkthrough: finding a target

Search for `9`:

```text
Array:  [1, 4, 7, 9, 10, 11]
Index:   0  1  2  3   4   5
```

1. Start with `low = 0`, `high = 5`. The midpoint is index `2`, containing `7`.
2. Since `7 < 9`, search right: `low = 3`.
3. Now the midpoint of indices `3` through `5` is index `4`, containing `10`.
4. Since `10 > 9`, search left: `high = 3`.
5. Now `low = high = 3`. Check the remaining element: it is `9`.

Return index `3`, or `true` if the question asks only whether the value exists.

### Walkthrough: target absent

Search for `4` in `[1, 2, 5, 6]`:

| Step | `low` | `high` | `mid` | Value | Action |
|---|---:|---:|---:|---:|---|
| 1 | 0 | 3 | 1 | 2 | `2 < 4`, so set `low = 2` |
| 2 | 2 | 3 | 2 | 5 | `5 > 4`, so set `high = 1` |

Now `low > high`: the search range is empty, so the target is absent. For an index-returning search, return `-1`.

### Java implementation

```java
int low = 0;
int high = nums.length - 1;

while (low <= high) {
    int mid = low + (high - low) / 2;

    if (nums[mid] == target) {
        return mid;
    } else if (nums[mid] < target) {
        low = mid + 1;
    } else {
        high = mid - 1;
    }
}

return -1;
```

**Key insight:** The range remains valid while `low <= high`; once the pointers cross, there are no possible indices left to check.

**Key takeaway:** For a standard search, compare the midpoint, discard it and the impossible half, and return `-1` when the inclusive range becomes empty.

## Midpoint safety and logarithmic complexity

A common midpoint formula is `(low + high) / 2`. If `low` and `high` are large, their sum can exceed the largest integer the type can represent. This is **integer overflow**, which can produce an invalid midpoint even when both bounds are valid.

Use this instead:

```java
int mid = low + (high - low) / 2;
```

For nonnegative array indices, `high - low` is the distance between the bounds. Halving that distance and adding it to `low` gives the same midpoint without first adding the two bounds.

> `low + (high - low) / 2` is mathematically equivalent to `(low + high) / 2`, but avoids the potentially overflowing sum.

Binary search takes **O(log n)** time because each iteration reduces the remaining range by about half:

\[
n,\ \frac{n}{2},\ \frac{n}{4},\ \frac{n}{8},\ \ldots
\]

After \(k\) halvings, the remaining range is about \(n / 2^k\). Setting that to 1 gives \(k \approx \log_2 n\). The base is usually omitted in Big-O notation.

The same reasoning applies to a loop that repeatedly multiplies a counter by a fixed factor:

```text
i = 1
while i <= N:
    i *= 2
```

The values grow as powers of 2, so the loop also takes logarithmically many iterations. A different fixed factor changes the logarithm’s base, not the Big-O class.

**Key takeaway:** Use the overflow-safe midpoint formula; when each step shrinks a range or grows a counter by a fixed factor, the number of steps is logarithmic.

## Boundary searches and monotonic conditions

Binary search can find more than an exact value. It also works when a condition changes monotonically across an ordered search space—for example, a sequence of good versions followed by bad versions.

> When a condition changes only once across an ordered search space, binary search can find the transition efficiently.

Three broad patterns are:

1. **Standard binary search:** You know the value you are looking for.
2. **Boundary search:** You know a condition changes monotonically and want to find where it changes.
3. **Binary search on the answer:** A separate pattern name; it was not developed here.

For boundary searches, make the invariant explicit: what does each pointer represent, and which side contains the answer? The return value depends on that invariant, not just on whether you happen to call a pointer `low` or `high`.

**Key takeaway:** A sorted array is not required if the problem gives you another ordered search space with a monotonic condition.

## Finding the first bad version

Versions are numbered from `1` to `n`. Once a version is bad, every later version is bad too, creating this pattern:

```text
good, good, ..., good, bad, bad, ..., bad
```

The task is to find the **first** bad version using as few calls as possible to `isBadVersion`.

At each midpoint:

- If `mid` is bad, the first bad version is at `mid` or earlier. Search left: `high = mid - 1`.
- If `mid` is good, the first bad version must be later. Search right: `low = mid + 1`.

With an inclusive range and these updates, when the pointers cross, `low` is the first bad version—assuming at least one bad version exists.

### Walkthrough

Suppose the first bad version is `4`:

- Test `6`: it is bad, so set `high = 5`.
- Test `3`: it is good, so set `low = 4`.
- Test `4`: it is bad, so set `high = 3`.
- Now `low = 4` and `high = 3`; return `low`, or version `4`.

A linear scan could take up to `n` API calls. Binary search takes **O(log n)** calls because each result eliminates about half the remaining versions.

**Watch out:** If the problem allows every version to be good, this implementation can finish with `low = n + 1`. Clarify whether a bad version is guaranteed, or handle that case explicitly.

**Key takeaway:** To find the first bad version, move left when the midpoint is bad, right when it is good, and return `low` for this inclusive-range implementation.

## Finding the first and last occurrence

In a sorted array with duplicates, finding any matching value is not enough if the task asks for the first or last occurrence. Treat a match as a **candidate** and keep searching toward the desired boundary.

### First occurrence

- If `nums[mid] >= target`, search left with `high = mid - 1`.
- If `nums[mid] < target`, search right with `low = mid + 1`.
- If the target was found, return `low` after the pointers cross.

The `>=` comparison includes a match: there might be an earlier one to the left.

### Last occurrence

- If `nums[mid] <= target`, search right with `low = mid + 1`.
- If `nums[mid] > target`, search left with `high = mid - 1`.
- If the target was found, return `high` after the pointers cross.

The `<=` comparison includes a match: there might be a later one to the right.

### Java implementation

```java
public int[] searchRange(int[] nums, int target) {
    int first = findFirstOccurrence(nums, target);

    if (first == -1) {
        return new int[] {-1, -1};
    }

    int last = findLastOccurrence(nums, target);
    return new int[] {first, last};
}

private int findFirstOccurrence(int[] nums, int target) {
    int low = 0;
    int high = nums.length - 1;
    boolean exists = false;

    while (low <= high) {
        int mid = low + (high - low) / 2;

        if (nums[mid] >= target) {
            if (nums[mid] == target) {
                exists = true;
            }
            high = mid - 1;
        } else {
            low = mid + 1;
        }
    }

    return exists ? low : -1;
}

private int findLastOccurrence(int[] nums, int target) {
    int low = 0;
    int high = nums.length - 1;
    boolean exists = false;

    while (low <= high) {
        int mid = low + (high - low) / 2;

        if (nums[mid] <= target) {
            if (nums[mid] == target) {
                exists = true;
            }
            low = mid + 1;
        } else {
            high = mid - 1;
        }
    }

    return exists ? high : -1;
}
```

For `[5, 7, 7, 8, 8, 10]` with target `7`, the first-occurrence search finishes with `low = 1`; the last-occurrence search finishes with `high = 2`. The result is `[1, 2]`.

The `exists` flag matters because a boundary search can finish at an index even if the target was never found. The flag prevents an insertion position from being mistaken for a valid match.

**Key takeaway:** For the first occurrence, keep moving left after a match and return `low`; for the last, keep moving right and return `high`.

## Finding a peak in a mountain array

A **mountain array** increases to a peak and then decreases. Under the standard mountain-array definition, it has at least three elements and one internal peak. A peak is greater than both neighbors.

The key idea is to follow the slope:

- If `arr[mid] < arr[mid + 1]`, values are rising to the right, so search right.
- Otherwise, search left.
- If the midpoint is greater than both neighbors, it is the peak.

### Endpoint handling

For a general peak-finding problem where an endpoint may be a peak, check the endpoints first: each has only one neighbor. Then search the interior, where both neighbors are valid indices.

For a guaranteed mountain array, the peak is internal, so separate endpoint checks are unnecessary.

```python
def find_peak(arr):
    n = len(arr)

    # Check endpoints first; this version assumes n >= 2.
    if arr[0] > arr[1]:
        return 0

    if arr[n - 1] > arr[n - 2]:
        return n - 1

    low = 1
    high = n - 2

    while low <= high:
        mid = low + (high - low) // 2

        if arr[mid] > arr[mid - 1] and arr[mid] > arr[mid + 1]:
            return mid
        elif arr[mid] < arr[mid + 1]:
            low = mid + 1
        else:
            high = mid - 1

    return -1
```

A linear scan that checks each element against its neighbors takes **O(n)** time. Following the slope lets binary search discard roughly half the range at each step, taking **O(log n)** time.

**Watch out:** The binary-search reasoning depends on the array’s structure. Clarify whether there is one peak or possibly multiple peaks; multiple local peaks do not form the standard mountain-array pattern.

### Searching for a target in a mountain array

Once you know the peak, the array splits into two sorted sections:

1. An increasing section from the start through the peak.
2. A decreasing section after the peak.

Check the peak, then binary-search each section with comparison logic appropriate to its direction. Return the target’s index if found, or the required not-found result.

**Key takeaway:** The slope tells you which half could contain the peak; after locating it, search the increasing and decreasing sides as separate ordered ranges.

## Practice and performance context

Useful binary-search practice problems include:

- Find the **floor** in a sorted array.
- Find the **ceiling** in a sorted array.
- Implement **lower bound** and **upper bound**.
- Find the peak in a mountain array.

LeetCode “Beats” percentages are comparative runtime or memory statistics, not a verdict on correctness or whether an algorithm is optimal. A built-in string search is not automatically constant-time: converting an array to a string and searching it can add work, and a string scan generally takes **O(n)** time.

**Competitive programming** involves solving algorithmic or mathematical problems, often in contests and under time constraints. It is not tied to one language: C++, Java, and others can be used, though C++ is commonly preferred.

**Key takeaway:** Practise the boundary variations, but prioritize understanding the algorithm and its complexity over chasing a runtime percentage.

## Quick reference

- **Exact target:** Search while `low <= high`; return `mid` on a match; otherwise move to `mid + 1` or `mid - 1`; return `-1` if absent.
- **Safe midpoint:** `low + (high - low) / 2` in Java, or `low + (high - low) // 2` in Python.
- **First bad version:** Bad midpoint → search left; good midpoint → search right; with inclusive bounds and excluding `mid`, return `low`.
- **First occurrence:** On `nums[mid] >= target`, move left; return `low` if found.
- **Last occurrence:** On `nums[mid] <= target`, move right; return `high` if found.
- **Peak in a mountain array:** Rising toward the right → search right; otherwise → search left.
- **Complexity:** Halving the search range gives **O(log n)** time; standard iterative binary search uses **O(1)** extra space.
- **Before applying binary search:** Confirm that the array is sorted or the condition is monotonic, and clarify assumptions such as whether an answer is guaranteed to exist.
