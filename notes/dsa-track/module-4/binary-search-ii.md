# Binary search II 

- Track: Master Data Structures & Algorithms  |  Module: Module 4
- Speaker: Prerna Sharma
- Status: PAST
- Scheduled length: 120 min

## Session notes (AI summary from Airtribe)

# Session Overview

- Search a **rotated sorted array** by identifying a sorted half at each step.
- Apply **binary search on the answer** to find a minimum feasible shipping capacity.
- Use the same feasibility pattern to find Koko’s minimum banana-eating speed.
- Review how to practice patterns by focusing on reasoning, not just problem count.

## Search in a Rotated Sorted Array

A **rotated sorted array** was sorted in ascending order, then shifted around a pivot. For example, rotating `[1, 2, 3, 4, 5, 6, 7, 8]` can produce `[6, 7, 8, 1, 2, 3, 4, 5]`. “Shifted” and “rotated” describe the same operation here.

The array is not fully sorted, but—assuming **distinct values**—at least one half of the current search range is sorted. That lets you use binary search without first finding the rotation point.

> **Key insight:** Identify a sorted half, check whether the target could be within its value range, and discard the half that cannot contain it.

### Search procedure

1. Set `low` and `high` to the ends of the current range.
2. Calculate `mid`. If `nums[mid]` is the target, return `mid`.
3. Determine which half is sorted:
   - If `nums[low] <= nums[mid]`, the left half is sorted.
   - Otherwise, the right half is sorted.
4. Check whether the target lies within the sorted half’s value range. Keep that half if it could contain the target; otherwise, search the other half.
5. If the range becomes empty, return `-1`.

```python
def search(nums, target):
    low, high = 0, len(nums) - 1

    while low <= high:
        mid = low + (high - low) // 2

        if nums[mid] == target:
            return mid

        if nums[low] <= nums[mid]:
            # Left half is sorted.
            if nums[low] <= target < nums[mid]:
                high = mid - 1
            else:
                low = mid + 1
        else:
            # Right half is sorted.
            if nums[mid] < target <= nums[high]:
                low = mid + 1
            else:
                high = mid - 1

    return -1
```

The midpoint check comes first. Once `nums[mid] == target`, the answer is known. Otherwise, use the bounds of the sorted half to decide where the target could be.

For a sorted **left** half, its target range is:

```text
nums[low] <= target < nums[mid]
```

For a sorted **right** half, its target range is:

```text
nums[mid] < target <= nums[high]
```

The midpoint is excluded from these range checks because it has already been checked.

**Watch out:** These comparisons rely on distinct values, as specified in the problem. The required time is **O(log n)** because each iteration discards half the remaining search range.

**Key takeaway:** You do not need to find the rotation point; find a sorted half and use its value range to narrow the search.

## Binary Search on the Answer: Shipping Capacity

In ordinary binary search, you search positions in a sorted array. In **binary search on the answer**, you search possible values for the answer itself.

For the shipping problem, packages must be shipped in their original order, and the goal is to find the **smallest ship capacity** that can deliver them within the allowed number of days. Test a proposed capacity by simulating how many days it requires.

> **Key insight:** If a capacity works, any larger capacity works too. If it fails, any smaller capacity fails too. This monotonic relationship makes binary search possible.

### Set the capacity bounds

- **Lower bound:** the heaviest package. Any smaller capacity cannot carry every package.
- **Upper bound:** the sum of all package weights. At that capacity, all packages could be shipped in one day.

For weights `1, 2, 3, ..., 10`, the search range is `[10, 55]`. The weights do not need to be sorted; this example just happens to list them in increasing order.

The largest package is only a lower bound, not necessarily the answer: the capacity must also be large enough to meet the day limit.

### Test a candidate capacity

Process packages in order. Add each package to the current day if it fits. Otherwise, start a new day with that package. A capacity is feasible if the total number of days required is no greater than the limit.

```python
def is_valid(capacity, weights, allowed_days):
    days = 1
    current_load = 0

    for weight in weights:
        if current_load + weight > capacity:
            days += 1
            current_load = weight
        else:
            current_load += weight

    return days <= allowed_days
```

The variable `current_load` tracks the weight assigned to the current day; it is not the candidate capacity itself.

### Worked example

For weights `1` through `10` and a limit of 5 days:

- A capacity of **32** is feasible: ship `1` through `7` on day 1 (total 28), then `8`, `9`, and `10` on day 2 (total 27). Since it works, search for a smaller capacity.
- A capacity of **14** is not feasible. Shipping in order requires six days: `1–4`, `5–6`, then `7`, `8`, `9`, and `10` each need their own day.
- A capacity of **15** works: `1–5` on day 1, `6–7` on day 2, then `8`, `9`, and `10` on days 3–5.

So the minimum feasible capacity is **15**.

The search updates are:

- If `mid` is feasible, try smaller capacities: `high = mid - 1`.
- If `mid` is not feasible, try larger capacities: `low = mid + 1`.
- When the search ends, `low` is the minimum feasible capacity.

```python
def ship_within_days(weights, allowed_days):
    low = max(weights)
    high = sum(weights)

    while low <= high:
        mid = low + (high - low) // 2

        if is_valid(mid, weights, allowed_days):
            high = mid - 1
        else:
            low = mid + 1

    return low
```

**Key takeaway:** For a minimum-capacity problem, search between a guaranteed lower bound and a feasible upper bound, using a simulation to test each candidate.

## Binary Search on the Answer: Koko Eating Bananas

Koko has piles of bananas and `H` hours before the guards return. At speed `k`, she eats up to `k` bananas from one pile per hour. If fewer than `k` bananas remain in that pile, she finishes it but cannot start another pile during that hour.

The goal is to find the **smallest integer speed** that lets her finish all piles within `H` hours.

> **Key insight:** A speed is feasible if the total time across all piles is within the hour limit. If a speed works, every faster speed works too.

### Count the hours for a speed

A pile of size `p` takes `ceil(p / k)` hours at speed `k`. For example, 11 bananas at speed 4 take 3 hours: `4 + 4 + 3`.

For integer arithmetic, ceiling division is:

```python
hours_for_pile = (pile + speed - 1) // speed
```

Add this for every pile. The speed is feasible if the total is at most `H`.

```python
def is_valid_speed(speed, piles, h):
    hours = 0

    for pile in piles:
        hours += (pile + speed - 1) // speed

    return hours <= h
```

### Set the speed bounds and search

- **Lower bound:** `1`, the slowest positive integer speed.
- **Upper bound:** the largest pile. At that speed, every pile takes at most one hour.

If the candidate speed works, search for a slower one. If it does not work, increase the speed.

```python
def min_eating_speed(piles, h):
    low = 1
    high = max(piles)

    while low <= high:
        mid = low + (high - low) // 2

        if is_valid_speed(mid, piles, h):
            high = mid - 1
        else:
            low = mid + 1

    return low
```

### Worked example

For piles `[3, 6, 7, 11]` and `H = 8`:

- Speed **3** takes `1 + 2 + 3 + 4 = 10` hours, so it is too slow.
- Speed **4** takes `1 + 2 + 2 + 3 = 8` hours, so it works. Since speed 3 fails, the minimum speed is **4**.
- For `[30, 11, 23, 4, 20]` with `H = 5`, speed 29 takes 6 hours, while speed 30 takes 5 hours; the minimum speed is **30**.

**Key takeaway:** Convert the candidate speed into a total-hour calculation, then binary-search for the first speed that satisfies the time limit.

## Practice and Pattern Recognition

Confidence comes from understanding why a solution works, not simply counting how many problems you have solved. When reviewing a problem, be able to explain:

- Why binary search applies.
- What the feasibility check does.
- Which parts of a related problem’s approach carry over and which change.

Working through a smaller set of problems carefully, writing out the algorithms, and revisiting them can build stronger pattern recognition than rushing through many problems.

**Watch out:** Median of Two Sorted Arrays also uses binary search, but it was not covered by these patterns. Set it aside for now and focus on the covered material.

**Key takeaway:** Practice explaining the reasoning behind a pattern so you can recognize and adapt it in a new problem.

## Quick Reference

- **Rotated-array search:** Check the midpoint → identify a sorted half → test whether the target is within that half’s bounds → discard half the range. **Time:** `O(log n)`.
- **Shipping capacity:** Search from `max(weights)` to `sum(weights)`. Simulate days for each capacity; feasible means `days <= allowed_days`.
- **Koko speed:** Search from `1` to `max(piles)`. Hours at speed `k` are `sum(ceil(pile / k))`; feasible means total hours `<= H`.
- **Minimum feasible answer:** If a candidate works, search lower; if it fails, search higher. When the bounds cross, return `low`.
