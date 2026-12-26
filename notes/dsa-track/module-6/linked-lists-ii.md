# Linked lists II 

- Track: Master Data Structures & Algorithms  |  Module: Module 6
- Speaker: Prerna Sharma
- Status: PAST
- Scheduled length: 120 min

## Session notes (AI summary from Airtribe)

# Session Overview

These notes cover doubly linked list structure and pointer updates, then apply those operations to an **LRU cache**.  
The key design combines a hash map for fast lookup with a doubly linked list for tracking recency, so `get` and `put` can run in **O(1) average time**.

## Doubly linked lists

A **doubly linked list** node stores data and links to both its next and previous nodes. In a basic list, the first node’s `previous` link and the last node’s `next` link are `null`. Unlike a singly linked list, you can move through it in either direction.

> Think of the links as two-way navigation: from one song, photo, or browser page, you can move to either the next item or the previous one.

### Insert a node after another node

Suppose the list is `1 ↔ 2 ↔ 3`, and you want to insert `4` after the node referenced by `head` (the node containing `1`). The new node belongs between `1` and `2`.

```text
newNode.previous = head
newNode.next = head.next
head.next.previous = newNode
head.next = newNode
```

The first two assignments connect the new node to its neighbours. The last two update the neighbours’ links so that they point back to the new node.

**Key insight:** Update the old successor’s `previous` pointer before overwriting `head.next`. Otherwise, you lose the direct reference to that successor.

To insert after a different node, use that node in place of `head`.

### Delete a node

If you already have a reference to a node in the middle of a list, remove it by connecting its neighbours directly:

```text
node.previous.next = node.next
node.next.previous = node.previous
```

For `1 ↔ 2 ↔ 3 ↔ 4`, if `node` refers to `3`, these updates produce `1 ↔ 2 ↔ 4`. They unlink `3` from the chain; they do not, by themselves, imply that the node’s memory is freed.

- `node.previous.next` is the `next` link on node `2`.
- `node.next.previous` is the `previous` link on node `4`.

**Key takeaway:** A doubly linked list lets you insert or unlink a known node by updating a small number of links in either direction.

## LRU cache: purpose and recency

A **cache** stores data that may be requested again, so it can be returned without retrieving it from main memory.

- A **cache hit** means the item is present and can be returned from the cache.
- A **cache miss** means the item is absent; retrieve it from main memory, store it in the cache, and return it.

Because a cache has limited capacity, it needs an **eviction policy** to decide which item to remove when it is full:

- **LRU (Least Recently Used):** remove the item that has gone the longest without being accessed.
- **MRU (Most Recently Used):** remove the item accessed most recently.
- **FIFO (First In, First Out):** remove the item that was added earliest.

LRU is not the same as browser history. Browser navigation can illustrate moving between pages, but a page’s place in your history does not tell you whether it is still held in a cache.

> LRU is about which cached item was used least recently—not which item is oldest in an insertion or browsing sequence.

### LRU cache requirements

For a cache with positive capacity:

- `get(key)` returns the value if the key exists; otherwise, it returns `-1`.
- `put(key, value)` updates the value if the key already exists; otherwise, it adds the key-value pair.
- If adding a new key would exceed capacity, evict the least recently used key.
- Both operations should take **O(1) average time**.

An access changes recency. For example, if a cache holds keys `1`, `2`, and `3` in that order, key `1` is initially LRU and key `3` is MRU. Calling `get(1)` returns its value and makes key `1` the MRU item.

**Key takeaway:** An LRU cache must track not just which items are present, but also which item was used least recently.

## Why an LRU cache uses both a map and a list

An array can hold cache entries in recency order, but accessing an item in the middle and moving it to the MRU end requires shifting entries, which takes **O(n)** time. A stack does not solve the problem either: it cannot efficiently remove and reposition an item from the middle.

A doubly linked list can unlink or move a node in **O(1)** time when you already have a reference to it. But a list alone cannot find a node by key without scanning, which takes **O(n)**.

The standard design combines:

- A **hash map** from each key to its linked-list node.
- A **doubly linked list** whose order records recency.

> The hash map gets you to the node; the doubly linked list lets you move or remove that node without searching.

The map must store a reference to the **node**, not just its value. Otherwise, after finding a value in the map, the cache would still have to scan the list to find the node to move.

**Key insight:** The list makes repositioning efficient; the map makes finding the node efficient.

**Key takeaway:** Use the map for direct lookup and the list for recency order—neither structure alone meets the O(1) average-time requirement.

## Sentinel nodes and recency order

A common design uses dummy **sentinel** nodes named `head` and `tail`. Real cache entries sit between them:

```text
head ⇄ least recently used ⇄ ... ⇄ most recently used ⇄ tail
```

The sentinels mark the ends of the list; they are not cache entries. With no real entries, the list is:

```text
head ⇄ tail
```

In this convention:

- `head.next` is the **LRU** node.
- `tail.prev` is the **MRU** node.
- New or recently accessed nodes are inserted immediately before `tail`.

The reverse convention—MRU at the head and LRU at the tail—also works. The important thing is to use the chosen orientation consistently.

### Insert at the MRU end

To insert `node` immediately before `tail`:

```text
node.next = tail
node.prev = tail.prev
tail.prev.next = node
tail.prev = node
```

The old last node is `tail.prev` before the final assignment. Its `next` link must be updated to point to the new node.

An equivalent version saves the old predecessor explicitly:

```text
oldPrevious = tail.prev
node.next = tail
node.prev = oldPrevious
oldPrevious.next = node
tail.prev = node
```

**Watch out:** If you overwrite `tail.prev` before preserving or using its old value, you lose the reference to the node that was previously last.

### Unlink a known node

```text
node.prev.next = node.next
node.next.prev = node.prev
```

This reconnects the node’s neighbours. In an LRU cache, the node can then be reinserted at the MRU end.

**Key takeaway:** Sentinel nodes give stable insertion and removal points, while the list’s order records which entries are LRU and MRU.

## LRU cache operations

### `get(key)`

1. Look up the key in the map.
2. If it is absent, return `-1`.
3. If it is present, use the map’s node reference to reach the node.
4. Unlink the node from its current position.
5. Insert it immediately before `tail`, making it MRU.
6. Return its value.

The map entry remains valid: the same node is moved, so its identity and address do not change.

### `put(key, value)`

Handle an existing key separately from a new key:

- **Key already exists**
  1. Get its node from the map.
  2. Update the node’s value.
  3. Unlink it from its current position.
  4. Insert it before `tail`, since this key was just used.

- **Key is new and the cache has room**
  1. Create a node.
  2. Insert it before `tail`.
  3. Add its key-to-node entry to the map.

- **Key is new and the cache is full**
  1. Save the LRU node, `head.next`.
  2. Remove that node’s **key** from the map.
  3. Unlink the node from the list.
  4. Create the new node, insert it before `tail`, and add it to the map.

**Watch out:** Remove the evicted node’s key from the map as well as unlinking the node. If you unlink first, save the node or its key beforehand: after unlinking, `head.next` refers to a different node.

### Java building blocks

A node stores its key and value as well as its links. The cache initializes the sentinels to point to each other, leaving the list empty.

```java
class Node {
    int key;
    int value;
    Node next;
    Node previous;

    Node(int key, int value) {
        this.key = key;
        this.value = value;
        this.next = null;
        this.previous = null;
    }
}
```

```java
class LRUCache {
    int capacity;
    Node head;
    Node tail;
    Map<Integer, Node> map;

    LRUCache(int capacity) {
        this.capacity = capacity;

        this.head = new Node(-1, -1);
        this.tail = new Node(-1, -1);

        this.head.next = this.tail;
        this.tail.previous = this.head;

        this.map = new HashMap<>();
    }
}
```

With the field names above, the list helpers are:

```java
void deleteNode(Node node) {
    node.previous.next = node.next;
    node.next.previous = node.previous;
}

void addBeforeTail(Node node) {
    Node oldPrevious = tail.previous;

    node.next = tail;
    node.previous = oldPrevious;
    oldPrevious.next = node;
    tail.previous = node;
}
```

The map and list must stay consistent: each real node in the list should have a corresponding map entry, and each map entry should point to its corresponding node.

**Key insight:** A successful `get` is O(1) on average because the map lookup, unlink, and reinsertion are all constant-time. `put` is also O(1) on average when it reuses these list operations and removes the LRU node directly.

**Key takeaway:** `get` and `put` are mostly about applying the same two list operations—unlink and insert at MRU—in the right order while keeping the map in sync.

## Quick reference

- **Basic doubly linked list insertion after a node:** connect the new node to its successor, then update both neighbours’ links.
- **Unlink a known node:** `node.prev.next = node.next`; `node.next.prev = node.prev`.
- **LRU ordering:** `head.next` is LRU; `tail.prev` is MRU.
- **Promote an accessed node:** unlink it, then insert it immediately before `tail`.
- **New key in a full cache:** remove `head.next` from both the list and the map, then insert the new node at MRU.
- **Map contents:** key → node reference, not key → value alone.
- **Complexity:** `get` and `put` are **O(1) average time** with a hash map and doubly linked list.
