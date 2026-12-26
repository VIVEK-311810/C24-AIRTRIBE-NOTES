# Queues, deques & windowed processing

- Track: Master Data Structures & Algorithms  |  Module: Module 5
- Speaker: Prerna Sharma
- Status: PAST
- Scheduled length: 120 min

## Session notes (AI summary from Airtribe)

# Session Overview

These notes cover FIFO queues and how to implement a fixed-capacity circular queue using an array, front/rear indices, and a size counter.  
They then apply deque-based reasoning to the sliding-window maximum problem, including why a single running maximum is not enough.

## Queue fundamentals

A **queue** is a linear data structure that follows **FIFO**: first in, first out. You add elements at the rear and remove them from the front.

The core operations are:

- **Enqueue**: insert an item at the rear.
- **Dequeue**: remove the item at the front.
- **Front/peek**: inspect the front item without removing it.
- **Length** and **isEmpty**: check the queue’s size and status.

With a suitable implementation, these operations take **O(1)** time.

> Add at the rear; remove from the front.

For example, enqueueing `1`, then `2`, then `3` gives the front-to-rear order `1, 2, 3`. A dequeue removes `1`, leaving `2, 3`.

Queues model tasks handled in arrival order, such as customer-service calls, print jobs, and audio or video processing. They are also used in **level-order traversal** of trees and in graph algorithms.

**Key takeaway:** A queue preserves arrival order: enqueue at the rear, dequeue from the front.

## Circular queue implementation

A **circular queue** is a fixed-capacity FIFO queue stored in an array. When an index advances past the last array position, it wraps back to index `0`. This lets the queue reuse slots freed by dequeues.

> When you finish at the end, you come back to zero.

For a queue of capacity `3`, valid indices are `0`, `1`, and `2`. Advancing from index `2` wraps around:

```text
(2 + 1) % 3 = 0
```

### State to track

A common setup uses:

- **Capacity**: the array’s fixed length, `k`
- **Size**: the number of elements currently in the queue
- **Front**: the index of the next element to remove
- **Rear**: the index of the most recently inserted element
- **Array**: storage for the queue values

One consistent initialization is:

```text
size = 0
front = 0
rear = -1
```

With this convention, an enqueue advances `rear` before storing the new value. Other initializations are possible, but the pointer-update logic must match them.

**Key insight:** Capacity and size are different. Capacity is how many elements the queue *can* hold; size is how many it *currently* holds.

### Operations

The queue is **empty** when `size == 0` and **full** when `size == capacity`. The rear index alone cannot identify the queue’s size because it can wrap around.

- **`enQueue(value)`**
  1. If the queue is full, return `false`.
  2. Advance `rear` with wraparound: `rear = (rear + 1) % capacity`.
  3. Store `value` at `queue[rear]`.
  4. Increment `size` and return `true`.

- **`deQueue()`**
  1. If the queue is empty, return `false`.
  2. Advance `front` with wraparound: `front = (front + 1) % capacity`.
  3. Decrement `size` and return `true`.

- **`Front()` and `Rear()`** return the values at their respective indices, or `-1` if the queue is empty.
- **`isEmpty()`** checks whether `size == 0`.
- **`isFull()`** checks whether `size == capacity`.

The array value at a dequeued position does not need to be erased. Moving the front index and updating `size` is enough to make that slot available for reuse.

### Walkthrough: reusing a slot

Suppose a capacity-3 queue is full. After a dequeue, `size` falls from `3` to `2`, so a later enqueue can succeed. If the rear is at index `2`, advancing it for that enqueue wraps it to index `0`. The freed array position can now be reused.

**Watch out:** A rear index that wraps to `0` does not mean the queue contains one element. Use `size` to determine whether it is empty or full.

The required interface for the `MyCircularQueue` problem includes a constructor with capacity `k`, `enQueue`, `deQueue`, `Front`, `Rear`, `isEmpty`, and `isFull`. The task is to implement the queue without using the language’s built-in queue.

**Key takeaway:** Track size separately and advance both indices with modulo so the queue can reuse freed array slots.

## Sliding-window maximum

Given an array and a window size `k`, return the maximum value in every contiguous subarray of length `k`.

For `nums = [1, 3, -1, -3, 5, 3, 6, 7]` and `k = 3`, the windows and maxima are:

| Window | Maximum |
|---|---:|
| `[1, 3, -1]` | 3 |
| `[3, -1, -3]` | 3 |
| `[-1, -3, 5]` | 5 |
| `[-3, 5, 3]` | 5 |
| `[5, 3, 6]` | 6 |
| `[3, 6, 7]` | 7 |

The output is `[3, 3, 5, 5, 6, 7]`.

### Why a simple scan or single maximum is insufficient

A brute-force approach scans all `k` values in each window. There are `n - k + 1` windows, so the time complexity is **O((n - k + 1) × k)**, commonly written as **O(nk)**.

Tracking only one running maximum also fails when that maximum leaves the window. You then need to find the largest value among the elements that remain; without keeping candidates, that means scanning again.

> If the current maximum leaves the window, you need a way to find the next maximum among the remaining elements.

### Maintain candidates with a monotonic deque

Use a **deque of indices**, keeping the corresponding values in decreasing order from front to back. The front index points to the maximum for the current window.

For each new index `i`:

1. Remove indices from the front if they have fallen outside the window.
2. Remove indices from the back while their values are less than or equal to `nums[i]`. The newer value is at least as large and will remain in the window longer, so those older candidates are no longer useful.
3. Add `i` at the back.
4. Once the window has reached size `k`, record the value at the front.

Indices—not just values—let you identify when an element has expired. Equal values can be handled by removing the older one: the newer equal value remains eligible for more future windows.

```java
int[] maxSlidingWindow(int[] nums, int k) {
    int n = nums.length;
    int[] result = new int[n - k + 1];
    Deque<Integer> deque = new ArrayDeque<>();

    for (int i = 0; i < n; i++) {
        // Remove indices that are outside the current window.
        while (!deque.isEmpty() && deque.peekFirst() <= i - k) {
            deque.pollFirst();
        }

        // Remove candidates dominated by the new value.
        while (!deque.isEmpty() && nums[deque.peekLast()] <= nums[i]) {
            deque.pollLast();
        }

        deque.offerLast(i);

        // Record the maximum once a full window is formed.
        if (i >= k - 1) {
            result[i - k + 1] = nums[deque.peekFirst()];
        }
    }

    return result;
}
```

Relevant Java `Deque` operations include:

- `offerFirst`, `offerLast` — insert at either end
- `peekFirst`, `peekLast` — inspect either end
- `pollFirst`, `pollLast` — remove from either end

The deque is not a **priority queue**: it is kept in a specific decreasing order of candidate values, rather than prioritizing elements through a heap.

Each index is added once and removed at most once, so the algorithm takes **O(n)** time. The deque uses **O(k)** auxiliary space; the result array uses **O(n)** space.

**Key insight:** The deque does not keep every value in the window. It keeps only candidates that could still become a window maximum.

**Key takeaway:** Store indices in a decreasing monotonic deque to get each window maximum in O(n) total time.

## Quick reference

- **Queue:** enqueue at the rear; dequeue from the front.
- **Circular queue:** `size == 0` means empty; `size == capacity` means full.
- **Wraparound:** `index = (index + 1) % capacity`.
- **Circular queue space:** fixed array; `size` tracks current occupancy.
- **Sliding-window maximum:** store indices in a decreasing deque; read the maximum at the front.
- **Sliding-window complexity:** brute force is **O(nk)**; the monotonic deque method is **O(n)**.
- **Related practice:** implement a queue using stacks; implement a stack using queues.
