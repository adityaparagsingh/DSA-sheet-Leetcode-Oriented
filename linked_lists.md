# Linked Lists in DSA

## 1. What is a Linked List?

A Linked List is a linear data structure in which elements are stored in separate objects called **nodes**. Each node contains data and a reference (pointer) to another node.

Unlike arrays, linked list nodes do not need to occupy consecutive memory locations.

### Structure of a Node

A basic node contains:

1. Data: Stores the actual value.
2. Next: Stores the reference to the next node.

```text
Head
 |
 v
[10 | next] → [20 | next] → [30 | None]
                                  |
                                 NULL
```

### Creating a Node in Python

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None
```

Creating nodes:

```python
a = Node(10)
b = Node(20)
c = Node(30)

a.next = b
b.next = c

head = a
```

Now the linked list is:

```text
10 → 20 → 30 → None
```

**Important:** `head` stores the reference to the first node. We use it to access the entire linked list.

---

## 2. Types of Linked Lists

### A. Singly Linked List

Each node points to the next node.

```text
10 → 20 → 30 → None
```

- Traversal is forward only.
- Each node stores data and one next reference.
- Less memory than a doubly linked list.

### B. Doubly Linked List

Each node contains:
- Previous reference.
- Data.
- Next reference.

```text
None ← 10 ⇄ 20 ⇄ 30 → None
```

Advantages:
- Forward and backward traversal.
- Easier deletion when a node reference is available.

Disadvantage:
- Requires extra memory for the previous reference.

### C. Circular Singly Linked List

The last node points back to the first node.

```text
     ┌─────────────────┐
     ↓                 |
10 → 20 → 30 ──────────┘
```

There is no `None` at the end.

### D. Circular Doubly Linked List

Each node has previous and next references, and the first and last nodes are connected.

```text
10 ⇄ 20 ⇄ 30
↑          ↓
└──────────┘
```

---

## 3. Linked List vs Array

| Feature | Array / Python List | Linked List |
|---|---|---|
| Memory | Contiguous logical storage | Nodes can be scattered |
| Access by index | O(1) | O(n) |
| Search | O(n) | O(n) |
| Insert at beginning | O(n) | O(1) |
| Delete at beginning | O(n) | O(1) |
| Insert after known node | O(n) in a Python list | O(1) |
| Extra memory | Usually less | References required |

**Key takeaway:** Arrays are excellent for random access, while linked lists are useful when frequent insertions and deletions are performed through known node references.

---

# 4. Traversing a Linked List

Traversal means visiting every node from the head until the end.

```python
def traverse(head):
    curr = head

    while curr:
        print(curr.data)
        curr = curr.next
```

### Understanding the code

- `curr = head`: Start at the first node.
- `while curr`: Continue while the current node exists.
- `curr.data`: Access its value.
- `curr = curr.next`: Move to the next node.

Time: O(n)

Space: O(1)

**Important:** Use a temporary pointer like `curr` instead of modifying `head`. Otherwise, you may lose your starting reference.

---

# 5. Insertion in a Linked List

### A. Insert at Beginning

```python
def insertBeginning(head, data):
    newNode = Node(data)
    newNode.next = head
    return newNode
```

Example:

```text
Before:  20 → 30 → None
After:   10 → 20 → 30 → None
```

Time: O(1)

### B. Insert at End

```python
def insertEnd(head, data):
    newNode = Node(data)

    if not head:
        return newNode

    curr = head

    while curr.next:
        curr = curr.next

    curr.next = newNode
    return head
```

Time: O(n), because we traverse to the last node.

### C. Insert at a Given Position

Assume positions start from zero.

```python
def insertAtPosition(head, pos, data):
    newNode = Node(data)

    if pos == 0:
        newNode.next = head
        return newNode

    curr = head

    for _ in range(pos-1):
        if not curr:
            return head
        curr = curr.next

    if not curr:
        return head

    newNode.next = curr.next
    curr.next = newNode

    return head
```

Time: O(n)

---

# 6. Deletion in a Linked List

### A. Delete First Node

```python
def deleteBeginning(head):
    if not head:
        return None

    return head.next
```

Time: O(1)

### B. Delete Last Node

```python
def deleteEnd(head):
    if not head or not head.next:
        return None

    curr = head

    while curr.next.next:
        curr = curr.next

    curr.next = None
    return head
```

Time: O(n)

### C. Delete a Node by Value

Delete the first occurrence of the given value.

```python
def deleteValue(head, key):
    if not head:
        return None

    if head.data == key:
        return head.next

    curr = head

    while curr.next:
        if curr.next.data == key:
            curr.next = curr.next.next
            break

        curr = curr.next

    return head
```

Time: O(n)

### Important pointer concept

```python
curr.next = curr.next.next
```

This skips the next node, effectively removing it from the linked list.

---

# 7. Searching in a Linked List

```python
def search(head, target):
    curr = head
    index = 0

    while curr:
        if curr.data == target:
            return index

        curr = curr.next
        index += 1

    return -1
```

Time: O(n)

Space: O(1)

---

# 8. Reverse a Linked List

**LeetCode 206: Reverse Linked List**

This is one of the most important linked list problems.

Original:

```text
10 → 20 → 30 → 40 → None
```

Reversed:

```text
40 → 30 → 20 → 10 → None
```

### Iterative Approach

```python
class Solution:
    def reverseList(self, head):
        prev = None
        curr = head

        while curr:
            nxt = curr.next
            curr.next = prev
            prev = curr
            curr = nxt

        return prev
```

### Understanding the three pointers

- `prev`: Previous node.
- `curr`: Current node.
- `nxt`: Saves the next node before changing the link.

The order matters:

```python
nxt = curr.next
curr.next = prev
prev = curr
curr = nxt
```

If you change `curr.next` before saving it, you lose access to the remaining list.

Time: O(n)

Space: O(1)

### Recursive Approach

```python
class Solution:
    def reverseList(self, head):
        if not head or not head.next:
            return head

        newHead = self.reverseList(head.next)

        head.next.next = head
        head.next = None

        return newHead
```

Time: O(n)

Space: O(n) due to recursion.

---

# 9. Slow and Fast Pointer Technique

Also called **Tortoise and Hare**.

Two pointers move at different speeds:

- Slow pointer moves one step.
- Fast pointer moves two steps.

This technique is used to:
- Find the middle node.
- Detect a cycle.
- Find the starting point of a cycle.
- Find the intersection of linked lists.

### A. Find Middle of Linked List

**LeetCode 876: Middle of the Linked List**

```python
class Solution:
    def middleNode(self, head):
        slow = fast = head

        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next

        return slow
```

Why does it work?

When the fast pointer reaches the end, the slow pointer has travelled half the distance.

For an even number of nodes, this returns the second middle node.

Time: O(n)

Space: O(1)

### B. Detect Cycle

**LeetCode 141: Linked List Cycle**

A cycle exists when a node points back to a previously visited node.

```text
1 → 2 → 3 → 4
        ↑   |
        └───┘
```

```python
class Solution:
    def hasCycle(self, head):
        slow = fast = head

        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next

            if slow == fast:
                return True

        return False
```

Time: O(n)

Space: O(1)

### C. Find Starting Point of Cycle

**LeetCode 142: Linked List Cycle II**

```python
class Solution:
    def detectCycle(self, head):
        slow = fast = head

        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next

            if slow == fast:
                slow = head

                while slow != fast:
                    slow = slow.next
                    fast = fast.next

                return slow

        return None
```

After the two pointers meet:
1. Move slow back to the head.
2. Keep fast at the meeting point.
3. Move both one step at a time.
4. Their next meeting point is the cycle's starting node.

---

# 10. Merge Two Sorted Linked Lists

**LeetCode 21: Merge Two Sorted Lists**

Example:

```text
List 1: 1 → 3 → 5
List 2: 2 → 4 → 6

Result: 1 → 2 → 3 → 4 → 5 → 6
```

### Code

```python
class Solution:
    def mergeTwoLists(self, list1, list2):
        dummy = ListNode(-1)
        curr = dummy

        while list1 and list2:
            if list1.val < list2.val:
                curr.next = list1
                list1 = list1.next
            else:
                curr.next = list2
                list2 = list2.next

            curr = curr.next

        curr.next = list1 or list2

        return dummy.next
```

### What is a Dummy Node?

A dummy node is an extra starting node used to simplify linked list operations.

Instead of handling the first node separately, we build the result after the dummy node.

```text
dummy → 1 → 2 → 3 → ...
```

Return `dummy.next` to skip the extra node.

Time: O(n + m)

Space: O(1) auxiliary space.

---

# 11. Remove Nth Node From End

**LeetCode 19: Remove Nth Node From End of List**

Example:

```text
1 → 2 → 3 → 4 → 5
n = 2

Output: 1 → 2 → 3 → 5
```

### Two Pointer Approach

```python
class Solution:
    def removeNthFromEnd(self, head, n):
        dummy = ListNode(0, head)
        slow = fast = dummy

        for _ in range(n):
            fast = fast.next

        while fast.next:
            slow = slow.next
            fast = fast.next

        slow.next = slow.next.next

        return dummy.next
```

### Intuition

- Move fast pointer `n` steps ahead.
- Move both pointers together.
- When fast reaches the last node, slow is just before the node to delete.
- Skip that node.

Time: O(n)

Space: O(1)

---

# 12. Palindrome Linked List

**LeetCode 234: Palindrome Linked List**

A palindrome reads the same forward and backward.

Example:

```text
1 → 2 → 2 → 1
```

Output: `True`

### Efficient Approach

1. Find the middle.
2. Reverse the second half.
3. Compare both halves.

```python
class Solution:
    def isPalindrome(self, head):
        slow = fast = head

        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next

        prev = None

        while slow:
            nxt = slow.next
            slow.next = prev
            prev = slow
            slow = nxt

        left = head
        right = prev

        while right:
            if left.val != right.val:
                return False

            left = left.next
            right = right.next

        return True
```

Time: O(n)

Space: O(1)

Note: This implementation modifies the second half of the original list. Restore it if the problem requires preserving the input structure.

---

# 13. Intersection of Two Linked Lists

**LeetCode 160: Intersection of Two Linked Lists**

Two linked lists intersect when they share the same node in memory, not merely a node with the same value.

```text
A: 1 → 2 ─────┐
              ↓
              8 → 9
              ↑
B: 4 → 5 ─────┘
```

### Code

```python
class Solution:
    def getIntersectionNode(self, headA, headB):
        a, b = headA, headB

        while a != b:
            a = a.next if a else headB
            b = b.next if b else headA

        return a
```

### Intuition

- Pointer A traverses list A, then list B.
- Pointer B traverses list B, then list A.
- Both travel the same combined distance.
- If an intersection exists, they meet at the shared node.
- If not, both eventually become `None`.

Time: O(n + m)

Space: O(1)

---

# 14. Add Two Numbers

**LeetCode 2: Add Two Numbers**

Numbers are represented in reverse order.

Example:

```text
342 = 2 → 4 → 3
465 = 5 → 6 → 4

Result: 7 → 0 → 8
```

Because 342 + 465 = 807.

```python
class Solution:
    def addTwoNumbers(self, l1, l2):
        dummy = ListNode(0)
        curr = dummy
        carry = 0

        while l1 or l2 or carry:
            total = carry

            if l1:
                total += l1.val
                l1 = l1.next

            if l2:
                total += l2.val
                l2 = l2.next

            carry = total // 10
            curr.next = ListNode(total % 10)
            curr = curr.next

        return dummy.next
```

Time: O(max(n, m))

Space: O(max(n, m)) for the resulting list.

---

# 15. Reorder List

**LeetCode 143: Reorder List**

Rearrange:

```text
1 → 2 → 3 → 4 → 5
```

Into:

```text
1 → 5 → 2 → 4 → 3
```

### Approach

1. Find the middle.
2. Reverse the second half.
3. Merge the two halves alternately.

```python
class Solution:
    def reorderList(self, head):
        if not head or not head.next:
            return

        slow = fast = head

        while fast.next and fast.next.next:
            slow = slow.next
            fast = fast.next.next

        second = slow.next
        slow.next = None

        prev = None

        while second:
            nxt = second.next
            second.next = prev
            prev = second
            second = nxt

        first = head
        second = prev

        while second:
            n1 = first.next
            n2 = second.next

            first.next = second
            second.next = n1

            first = n1
            second = n2
```

Time: O(n)

Space: O(1)

---

# 16. Doubly Linked List Implementation

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.prev = None
        self.next = None
```

### Insert at Beginning

```python
def insertBeginning(head, data):
    newNode = Node(data)

    if head:
        head.prev = newNode

    newNode.next = head
    return newNode
```

### Delete a Given Node

```python
def deleteNode(head, node):
    if node.prev:
        node.prev.next = node.next
    else:
        head = node.next

    if node.next:
        node.next.prev = node.prev

    return head
```

Time: O(1) when the node reference is already available.

---

# 17. Important Linked List Patterns

| Problem clue | Pattern |
|---|---|
| Reverse a list | Three pointers |
| Find middle | Slow and Fast |
| Detect cycle | Floyd's Cycle Detection |
| Find cycle starting point | Floyd's Algorithm |
| Find nth node from end | Two pointers |
| Merge sorted lists | Dummy node + Two pointers |
| Remove nodes | Pointer manipulation |
| Check palindrome | Middle + Reverse |
| Find intersection | Two pointer switching |
| Reorder list | Middle + Reverse + Merge |
| Add numbers | Carry + Dummy node |
| Sort linked list | Merge Sort |
| Reverse in groups | Pointer manipulation + Recursion/Iteration |

---

# 18. Common Mistakes

1. Forgetting to save `curr.next` before changing links.
2. Accidentally losing the head reference.
3. Returning `head` instead of `prev` after iterative reversal.
4. Forgetting to handle an empty list.
5. Forgetting to handle a single-node list.
6. Confusing `curr` with `curr.next`.
7. Comparing node values instead of node references when detecting intersections or cycles.
8. Forgetting to return the new head after insertion or deletion.
9. Creating a cycle accidentally by incorrect pointer assignment.
10. Accessing `fast.next.next` without checking `fast` and `fast.next`.

---

# 19. LeetCode Practice Roadmap

## Beginner

1. 206 - Reverse Linked List
2. 876 - Middle of the Linked List
3. 21 - Merge Two Sorted Lists
4. 141 - Linked List Cycle
5. 203 - Remove Linked List Elements
6. 83 - Remove Duplicates from Sorted List
7. 234 - Palindrome Linked List

## Intermediate

8. 19 - Remove Nth Node From End of List
9. 160 - Intersection of Two Linked Lists
10. 142 - Linked List Cycle II
11. 2 - Add Two Numbers
12. 143 - Reorder List
13. 24 - Swap Nodes in Pairs
14. 92 - Reverse Linked List II
15. 328 - Odd Even Linked List

## Advanced

16. 25 - Reverse Nodes in k-Group
17. 23 - Merge k Sorted Lists
18. 148 - Sort List
19. 138 - Copy List with Random Pointer
20. 146 - LRU Cache

---

# 20. Final Complexity Cheat Sheet

| Operation | Singly Linked List |
|---|---|
| Access by index | O(n) |
| Search | O(n) |
| Insert at head | O(1) |
| Insert at tail | O(n) without tail pointer |
| Delete at head | O(1) |
| Delete by value | O(n) |
| Reverse | O(n) |
| Find middle | O(n) |
| Detect cycle | O(n) |

## Final Mental Model

Think of a linked list as a chain of nodes.

- `head` gives you access to the chain.
- `next` moves you forward.
- `prev` helps you reverse or navigate backward in a doubly linked list.
- `dummy` simplifies insertion and deletion.
- `slow` and `fast` solve middle and cycle problems.
- `nxt` protects the remaining chain when changing links.

**Golden rule: Before changing a pointer, ask yourself whether you have saved the reference you might lose.**

Master these four patterns first:

1. Three-pointer reversal.
2. Slow and fast pointers.
3. Dummy node.
4. Two-pointer gap technique.

These patterns unlock a huge portion of Linked List problems.
