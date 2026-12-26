# Linked lists I 

- Track: Master Data Structures & Algorithms  |  Module: Module 6
- Speaker: Prerna Sharma
- Status: PAST
- Scheduled length: 120 min

## Session notes (AI summary from Airtribe)

# Session Overview

These notes cover singly linked-list structure and traversal, appending, deletion, reversal, finding the middle, and adding numbers represented by lists.  
They also distinguish two binary-array problems involving a flip or a zero replacement, and summarize practical approaches to learning and evaluating algorithms.

## Linked-list foundations and traversal

A **linked list** is a linear sequence of nodes that can be stored in different places in memory. Unlike an array, it does not rely on contiguous storage: each node uses a link to identify the next one.

> Arrays rely on contiguous storage; linked lists rely on links between nodes.

In a **singly linked list**, each node has:

- **Data** — its stored value, such as an integer or string.
- **`next`** — a reference to the next node.

The **head** points to the first node. The last node points to `null`.

```text
head
  |
  v
[1 | next] -> [2 | next] -> [3 | next] -> [4 | null]
```

To visit every node, keep `head` unchanged and use a separate pointer such as `current`:

```text
current = head

while current != null:
    process(current.data)
    current = current.next
```

For the example list, traversal processes `1`, `2`, `3`, and `4`, then stops when `current` becomes `null`.

**Key insight:** Check that `current` is not `null` before accessing its data.

**Key takeaway:** A singly linked list is a sequence connected by `next` references; traverse it with a separate pointer so `head` continues to identify the start.

## Appending nodes

If you keep a pointer to the last node, you can append a new node without traversing the list from the head each time.

1. Create a new node. Its `next` is initially `null`.
2. If the list is empty, set both `head` and `current` to the new node.
3. Otherwise, link the new node after `current`, then advance `current`.

```text
if head == null:
    head = newNode
    current = newNode
else:
    current.next = newNode
    current = current.next
```

For example, the first insertion makes both pointers refer to `1`. Appending `2` links it after `1` and advances `current` to `2`; appending `3` does the same from `2`.

**Key insight:** `head` stays at the first node. `current` is the separate pointer used to append at the end.

**Key takeaway:** Keep a tail/current pointer if you need to append efficiently; each append then takes **O(1)** time.

## Deleting a node

In a singly linked list, the usual way to remove a node is to **unlink** it: change its predecessor’s `next` pointer so it skips the target.

```text
Before: 2 -> 3 -> 4
After:  2 ----> 4
```

If you have both the target node and its predecessor, the update is:

```text
previous.next = node.next
```

If you have the head and a reference to the target node, first find its predecessor. Compare node references—not stored values—when the target is given by reference:

```text
while current.next != target:
    current = current.next

current.next = target.next
```

The loop finds the predecessor; the unlinking step happens **after** the loop.

A target can also be specified by its **data** rather than by its reference. In that case, traversal searches for a node whose value matches the requested value. These are different operations: matching a value is not the same as identifying a particular node by reference.

### Special case: only the target node is given

In the common “delete a node when only that node is given” problem, the target is guaranteed not to be the tail. Since you do not have its predecessor, you cannot unlink that exact node in the usual way. Instead, copy the successor’s value into the given node, then bypass the successor:

```text
node.value = node.next.value
node.next = node.next.next
```

For example, given the node containing `3` in `1 → 2 → 3 → 4 → 5`, copy `4` into that node and bypass the original `4`. The list then appears as `1 → 2 → 4 → 5`.

**Watch out:** This does not physically remove the original node object supplied to the function. It removes the given value from the list by changing what that position contains. It cannot be used on a tail node, because there is no successor to copy or bypass.

Unlinking and freeing memory are separate concerns. In a garbage-collected language, a detached node becomes eligible for collection when it is unreachable; in a manually managed language, memory may need to be released explicitly.

**Key takeaway:** Ordinary deletion changes the predecessor’s link. The successor-copy trick is a special workaround when only a non-tail node is available.

## Reversing a singly linked list

Reversing a list means changing each node’s `next` pointer to point to the node that came before it.

```text
Before: 1 -> 2 -> 3 -> 4 -> null
After:  4 -> 3 -> 2 -> 1 -> null
```

Use three pointers:

- `current` — the node being processed.
- `previous` — the node that should come before `current` in the reversed list.
- `forward` — a temporary pointer to save the unprocessed remainder.

```text
previous = null
current = head

while current != null:
    forward = current.next
    current.next = previous
    previous = current
    current = forward

return previous
```

Each iteration saves the original next node before changing the link. Then it points `current.next` backward and advances both `previous` and `current`. When `current` becomes `null`, `previous` points to the new head—the original tail.

> Save `current.next` before changing it; otherwise, the remaining list can become unreachable.

Use the returned head if the surrounding code needs to update its head variable. The routine itself can simply return the new head.

**Watch out:** The loop must process the final node. If it stops when `current.next == null`, the original tail is not processed.

**Complexity:** **O(n)** time and **O(1)** extra space.

**Key takeaway:** Reverse one link at a time, saving the forward link first; when traversal ends, `previous` is the new head.

## Finding the middle node

Use a **slow pointer** that moves one node at a time and a **fast pointer** that moves two nodes at a time. When fast can no longer move two steps, slow is at the middle. For an even-length list, this version returns the **second** middle node.

```text
slow = head
fast = head

while fast != null and fast.next != null:
    slow = slow.next
    fast = fast.next.next

return slow
```

For an odd-length list, fast stops at the last node. For an even-length list, fast moves past the last node, leaving slow at the second of the two middle nodes. A one-node list returns its head without entering the loop.

> Fast covers twice the distance of slow: when fast reaches the end, slow has reached the halfway point.

Both the slow/fast method and a two-pass method that counts nodes take **O(n)** time and **O(1)** extra space. The slow/fast approach finds the middle in one traversal.

A circular list has no `null` at the end, so this loop cannot be used unchanged. Its stopping condition must account for pointers wrapping around the chosen starting point and for how the middle is defined when there are two.

**Key takeaway:** Advance slow by one and fast by two; the slow pointer reaches the middle in a single traversal.

## Adding numbers represented by linked lists

Each node stores one digit. The addition method depends on the digit order: when the least-significant digit comes first, you can add from the heads directly; when the most-significant digit comes first, you need another strategy to reach the units digits.

### Least-significant digit first

With digits in reverse order, the head stores the ones place. Add corresponding digits and the carry, append the result digit, then carry the quotient forward:

- **Digit to append:** `sum % 10`
- **Carry:** integer division `sum / 10`

For example, with lists `[2, 4, 4]` and `[5, 6, 4]`:

- `2 + 5 = 7` → append `7`, carry `0`.
- `4 + 6 + 0 = 10` → append `0`, carry `1`.
- `4 + 4 + 1 = 9` → append `9`.

The result is `[7, 0, 9]`, representing `907`.

Lists may have different lengths. After one list ends, continue adding the remaining digits from the other list together with the carry. If a carry remains after both lists end, append it as a final node. For example, adding `[9, 9, 9]` and `[1]` produces `[0, 0, 0, 1]`, representing `1000`.

A single loop can continue while either input pointer still has a node or the carry is nonzero. Alternatively, use separate loops for shared and remaining digits. Both approaches handle unequal lengths; the single-loop version is more compact.

**Watch out:** Do not store a two-digit sum such as `12` in one node. Each node stores one digit: append `2` and carry `1`.

### Most-significant digit first

With digits in forward order, the units digit is at the tail. Since a singly linked list only traverses forward, a straightforward approach is:

1. Reverse both input lists.
2. Add them using the least-significant-digit-first method.
3. Reverse the result list to restore forward digit order.

For example, adding `7243` and `564` gives `7807`. After reversing the inputs and adding from the units digits, the intermediate result is `7 → 0 → 8 → 7`; reversing it yields `7 → 8 → 0 → 7`.

**Key insight:** Reversing only the result is not enough. You must first bring the units digits to the heads, or the additions and carries will happen at the wrong place values.

**Key takeaway:** Add from the least-significant side, keeping one digit per node and carrying to the next position; reverse lists when their stored order puts the units digit at the tail.

## Binary-array problems: distinguish the operation

Two different problems came up. They should not be confused: one flips a contiguous range and maximizes the **total number of ones**; the other replaces one zero and maximizes a **continuous run of ones**.

### Flip one contiguous range

In this version, choose indices `i` and `j` and flip every bit in the inclusive range. A flipped `0` becomes `1`, while a flipped `1` becomes `0`.

A useful way to reason about a candidate range is to account for both effects: zeros inside it become ones, but ones inside it become zeros. Ones outside the range still contribute to the final total. Prefix sums were considered as a way to count values over ranges, but the approach was not completed.

**Key takeaway:** For a range flip, count both the gains from zeros and the losses from ones inside the range; this is not the same as maximizing a consecutive run.

### Replace one zero to maximize consecutive ones

Here, replace one `0` with `1` and maximize the length of a continuous run of ones. This is equivalent to finding the longest window containing **at most one zero**.

1. Move the right boundary forward and count zeros in the window.
2. If the window contains more than one zero, move the left boundary forward until it contains at most one.
3. Track the widest valid window. If you need the index to replace, record the zero’s index in that best window.

For example, in `1001`, a valid window may contain one of the zeros, but not both. The widest valid window has length `2`.

Both pointers move forward through the array, so the scan takes **O(n)** time and **O(1)** extra space.

**Watch out:** The window condition is “at most one zero.” Shrinking based on whether the window has more ones than zeros does not enforce the one-replacement constraint.

**Key takeaway:** For one replacement, keep a sliding window with at most one zero and maximize its length.

## Learning and evaluating approaches

Revisiting a problem can clarify why an algorithm works, including what each pointer does during an iteration. If revisiting creates more confusion instead of resolving it, pause and identify the underlying uncertainty.

Explaining a concept to someone else can also strengthen your understanding by making gaps in your reasoning more visible.

When considering a proposed algorithm, test it against examples designed to challenge its assumptions. A queue or two-pointer window may be useful, but the condition for shrinking must match the problem’s actual constraint.

Input size and time limits can help you judge whether an approach is practical. For instance, an input size around 100 may allow an **O(n³)** approach depending on the time limit and work per operation. Constraints are a guide, not a substitute for checking correctness.

**Key takeaway:** Revisions, teaching, and adversarial examples help you understand why an approach works; use constraints to judge feasibility, not to excuse an incorrect method.

## Quick reference

- **Traverse:** Use `current = head`; process while `current != null`; advance with `current = current.next`.
- **Append efficiently:** Keep a tail/current pointer; set `current.next = newNode`, then advance.
- **Delete with predecessor:** `previous.next = target.next`.
- **Delete with only a non-tail node:** Copy the successor’s value, then bypass the successor; this does not work for the tail.
- **Reverse:** Save `current.next`, point it to `previous`, then advance. Return `previous`.
- **Find the middle:** Slow advances one step, fast advances two; initialize both at head to get the second middle for even lengths.
- **Add reverse-order digits:** Append `sum % 10`; carry `sum / 10`; keep going while nodes or carry remain.
- **Add forward-order digits:** Reverse inputs, add, then reverse the result.
- **Replace one zero for the longest run:** Sliding window with at most one zero.
- **Flip one contiguous range:** Account for both zeros gained and ones lost inside the range.
