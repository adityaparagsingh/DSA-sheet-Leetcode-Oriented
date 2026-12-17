
# Stacks and Queues: LeetCode Problem-Solving Notes

# PART 1: STACKS

## 1. Core Idea

A **Stack** is a linear data structure that follows:

**LIFO = Last In, First Out**

The element inserted last is removed first.

Think of a stack of plates:

- You place a new plate on top.
- You remove the top plate first.

Example:

```text
Push 10
Push 20
Push 30

Stack:

    30  ← TOP
    20
    10
```

If we perform `pop()`, 30 is removed first.

---

## 2. Basic Stack Operations

| Operation | Meaning | Python |
|---|---|---|
| Push | Insert element | `stack.append(x)` |
| Pop | Remove top element | `stack.pop()` |
| Peek | View top element | `stack[-1]` |
| Is Empty | Check whether empty | `not stack` |
| Size | Number of elements | `len(stack)` |

Example:

```python
stack = []

stack.append(10)
stack.append(20)
stack.append(30)

print(stack[-1])  # 30

stack.pop()

print(stack)      # [10, 20]
```

### Complexity

| Operation | Time |
|---|---:|
| Push | O(1) amortized |
| Pop | O(1) |
| Peek | O(1) |
| Search | O(n) |

---

## 3. Pattern 1: Matching and Validating

Whenever you see:

- Balanced parentheses
- Matching brackets
- Nested expressions
- Opening and closing symbols

Think:

**STACK**

Example:

```text
Input: "{[()]}"
Output: True
```

### Code

```python
class Solution:
    def isValid(self, s: str) -> bool:

        stack = []
        pairs = {
            ')': '(',
            ']': '[',
            '}': '{'
        }

        for char in s:

            if char in "([{":
                stack.append(char)

            else:
                if not stack:
                    return False

                if stack[-1] != pairs[char]:
                    return False

                stack.pop()

        return not stack
```

### Mental model

```text
Opening bracket → PUSH

Closing bracket → CHECK TOP → POP
```

LeetCode: **20. Valid Parentheses**

---

## 4. Pattern 2: Monotonic Stack

<badge color="success">Very important pattern</badge>

A **Monotonic Stack** is a stack that maintains elements in a particular order.

There are two main types:

### A. Monotonically Increasing Stack

Elements are maintained in increasing order from bottom to top.

Example:

```text
Stack:

    7
    5
    2
```

Before inserting a new element, remove elements that violate the increasing order.

```python
stack = []

for num in nums:

    while stack and stack[-1] > num:
        stack.pop()

    stack.append(num)
```

### B. Monotonically Decreasing Stack

Elements are maintained in decreasing order from bottom to top.

Example:

```text
Stack:

    2
    5
    7
```

Implementation:

```python
stack = []

for num in nums:

    while stack and stack[-1] < num:
        stack.pop()

    stack.append(num)
```

**Important:** The comparison condition depends on the exact problem and whether equal elements should remain.

### Why do we need it?

It helps solve problems involving:

- Next Greater Element
- Next Smaller Element
- Previous Greater Element
- Previous Smaller Element
- Daily Temperatures
- Largest Rectangle in Histogram

---

## 5. Pattern 3: Next Greater Element

Problem:

For every element, find the next greater element on its right.

Example:

```python
nums = [2, 1, 4, 3]
```

Answer:

```python
[4, 4, -1, -1]
```

Explanation:

```text
2 → 4
1 → 4
4 → No greater element
3 → No greater element
```

### Code

```python
class Solution:
    def nextGreaterElement(self, nums: list[int]) -> list[int]:

        stack = []
        ans = [-1] * len(nums)

        for i in range(len(nums)):

            while stack and nums[i] > nums[stack[-1]]:
                index = stack.pop()
                ans[index] = nums[i]

            stack.append(i)

        return ans
```

### Why store indices instead of values?

Because we need to know which position in the answer array should be updated.

```python
stack.append(i)
```

The stack stores indices of elements whose next greater element hasn't been found yet.

### Complexity

```text
Time:  O(n)
Space: O(n)
```

Each index is pushed and popped at most once.

---

## 6. Pattern 4: Daily Temperatures

LeetCode 739.

Problem:

For every day, calculate how many days you must wait until a warmer temperature.

Example:

```python
temperatures = [73, 74, 75, 71, 69, 72, 76, 73]
```

Output:

```python
[1, 1, 4, 2, 1, 1, 0, 0]
```

### Approach

Use a decreasing monotonic stack.

Store indices of days whose warmer day hasn't been found.

```python
class Solution:
    def dailyTemperatures(self, temperatures: list[int]) -> list[int]:

        stack = []
        ans = [0] * len(temperatures)

        for i in range(len(temperatures)):

            while stack and temperatures[i] > temperatures[stack[-1]]:

                prev = stack.pop()
                ans[prev] = i - prev

            stack.append(i)

        return ans
```

### Key idea

When today's temperature is higher than a previous day's temperature, we have found the next warmer day for that previous day.

```python
ans[prev] = i - prev
```

This calculates the number of days between the two indices.

---

## 7. Pattern 5: Previous Greater / Smaller Element

Sometimes the problem asks for the nearest greater or smaller element on the left instead of the right.

For previous smaller element:

```python
stack = []
ans = []

for num in nums:

    while stack and stack[-1] >= num:
        stack.pop()

    if stack:
        ans.append(stack[-1])
    else:
        ans.append(-1)

    stack.append(num)
```

For previous greater element, change the comparison:

```python
while stack and stack[-1] <= num:
    stack.pop()
```

The stack maintains only useful candidates.

---

## 8. Pattern 6: Minimum Stack

LeetCode 155.

Problem:

Design a stack that supports:

- Push
- Pop
- Top
- Get minimum element

All in O(1) time.

### Approach

Maintain two stacks:

```text
Main stack → Stores all elements

Min stack → Stores minimum values
```

### Code

```python
class MinStack:

    def __init__(self):
        self.stack = []
        self.minStack = []

    def push(self, val: int) -> None:

        self.stack.append(val)

        if not self.minStack or val <= self.minStack[-1]:
            self.minStack.append(val)

    def pop(self) -> None:

        if self.stack[-1] == self.minStack[-1]:
            self.minStack.pop()

        self.stack.pop()

    def top(self) -> int:
        return self.stack[-1]

    def getMin(self) -> int:
        return self.minStack[-1]
```

### Why two stacks?

The main stack stores everything.

The minimum stack remembers the minimum element at each relevant point.

This avoids scanning the entire stack whenever we need the minimum.

---

## 9. Pattern 7: Expression Evaluation

Stacks are useful when evaluating expressions.

Examples:

```text
2 + 3
(2 + 3) * 4
3 * (4 + 5)
```

Problems may involve:

- Infix expressions
- Postfix expressions
- Prefix expressions
- Reverse Polish Notation

For Reverse Polish Notation:

```text
["2", "1", "+", "3", "*"]
```

Calculation:

```text
2 + 1 = 3

3 * 3 = 9
```

Answer:

```text
9
```

### Code

```python
class Solution:
    def evalRPN(self, tokens: list[str]) -> int:

        stack = []

        for token in tokens:

            if token in "+-*/":

                b = stack.pop()
                a = stack.pop()

                if token == '+':
                    stack.append(a + b)
                elif token == '-':
                    stack.append(a - b)
                elif token == '*':
                    stack.append(a * b)
                else:
                    stack.append(int(a / b))

            else:
                stack.append(int(token))

        return stack[-1]
```

**Important:** For division, the problem may require truncation toward zero. `int(a / b)` implements that for ordinary LeetCode integer constraints.

LeetCode: **150. Evaluate Reverse Polish Notation**

---

## 10. Pattern 8: Stack for Undo Operations

Whenever a problem involves:

- Undo
- Backtracking through actions
- Browser history
- Previous state
- Reversing operations

A stack may be useful.

Example:

```python
history = []

history.append("Page 1")
history.append("Page 2")
history.append("Page 3")

history.pop()
```

Now the latest page is removed from history.

The same LIFO principle powers undo operations.

---

# PART 2: QUEUES

## 11. Core Idea

A **Queue** is a linear data structure that follows:

**FIFO = First In, First Out**

The element inserted first is removed first.

Think of a queue at a ticket counter.

The first person to arrive gets served first.

Example:

```text
FRONT                  REAR

 10       20       30
  ↑                 ↑
Remove             Insert
```

If we remove an element, 10 leaves first.

---

## 12. Basic Queue Operations

| Operation | Meaning |
|---|---|
| Enqueue | Insert at rear |
| Dequeue | Remove from front |
| Front / Peek | View first element |
| Rear | View last element |
| Is Empty | Check whether queue is empty |

### Python Implementation

Use `deque` from the `collections` module.

```python
from collections import deque

q = deque()

q.append(10)
q.append(20)
q.append(30)

print(q[0])       # 10

q.popleft()

print(q)          # deque([20, 30])
```

### Why use deque instead of a list?

With a Python list:

```python
q.pop(0)
```

takes O(n) time because the remaining elements need to shift.

With deque:

```python
q.popleft()
```

takes O(1) time.

### Complexity

| Operation | Deque |
|---|---:|
| Append | O(1) |
| Popleft | O(1) |
| Peek front | O(1) |
| Peek rear | O(1) |

---

## 13. Pattern 1: Basic Queue Processing

Whenever a problem involves processing elements in arrival order, think:

**QUEUE**

Example:

```python
from collections import deque

q = deque([1, 2, 3])

while q:

    current = q.popleft()

    print(current)
```

Output:

```text
1
2
3
```

The first inserted element is processed first.

---

## 14. Pattern 2: Breadth-First Search (BFS)

<badge color="success">Extremely important</badge>

BFS is a graph/tree traversal technique that uses a queue.

It explores nodes level by level.

Example tree:

```text
        1
       / \
      2   3
     / \   \
    4   5   6
```

BFS traversal:

```text
1 → 2 → 3 → 4 → 5 → 6
```

### Code

```python
from collections import deque

q = deque([root])

while q:

    node = q.popleft()

    print(node.val)

    if node.left:
        q.append(node.left)

    if node.right:
        q.append(node.right)
```

### Why a queue?

Because we process the oldest discovered node first.

That ensures we explore the tree level by level.

Common applications:

- Binary Tree Level Order Traversal
- Shortest path in an unweighted graph
- Grid traversal
- Rotten Oranges
- Word Ladder

---

## 15. Pattern 3: Level Order Traversal

LeetCode 102.

Problem:

Return the nodes of a binary tree level by level.

Example:

```text
        3
       / \
      9   20
         /  \
        15   7
```

Output:

```python
[[3], [9, 20], [15, 7]]
```

### Code

```python
from collections import deque

class Solution:
    def levelOrder(self, root):

        if not root:
            return []

        q = deque([root])
        ans = []

        while q:

            size = len(q)
            level = []

            for _ in range(size):

                node = q.popleft()
                level.append(node.val)

                if node.left:
                    q.append(node.left)

                if node.right:
                    q.append(node.right)

            ans.append(level)

        return ans
```

### Important line

```python
size = len(q)
```

This records how many nodes belong to the current level.

We process exactly that many nodes before moving to the next level.

---

## 16. Pattern 4: Shortest Path Using BFS

BFS can find the shortest path in an **unweighted graph**.

Why?

Because it explores all nodes at distance:

```text
0 → 1 → 2 → 3 → ...
```

It visits nodes in increasing order of the number of edges from the starting node.

Example:

```text
A -- B -- D
 \   |
  \  C -- E
```

Starting from A, BFS explores:

```text
Distance 0: A
Distance 1: B, C
Distance 2: D, E
```

The first time we reach a node gives its shortest distance in an unweighted graph.

### Template

```python
from collections import deque

q = deque([(start, 0)])
visited = {start}

while q:

    node, distance = q.popleft()

    if node == target:
        return distance

    for neighbour in graph[node]:

        if neighbour not in visited:

            visited.add(neighbour)
            q.append((neighbour, distance + 1))
```

**Important:** Ordinary BFS guarantees shortest paths when all edges have equal cost. For weighted graphs, algorithms such as Dijkstra's are generally needed.

---

## 17. Pattern 5: Grid BFS

BFS is extremely common in matrix problems.

Example:

```python
grid = [
    [0, 0, 1],
    [0, 0, 0],
    [1, 0, 0]
]
```

You may need to:

- Find the shortest path
- Count connected regions
- Spread something across cells
- Find minimum steps
- Visit all reachable cells

### Direction array

```python
directions = [
    (0, 1),
    (0, -1),
    (1, 0),
    (-1, 0)
]
```

These represent:

```text
Right
Left
Down
Up
```

### Template

```python
from collections import deque

q = deque([(0, 0)])
visited = {(0, 0)}

while q:

    r, c = q.popleft()

    for dr, dc in directions:

        nr = r + dr
        nc = c + dc

        if (nr, nc) not in visited:
            if 0 <= nr < rows and 0 <= nc < cols:

                visited.add((nr, nc))
                q.append((nr, nc))
```

Remember to include any problem-specific obstacle and boundary conditions.

---

## 18. Pattern 6: Multi-Source BFS

Sometimes there are multiple starting points.

Example:

Rotten Oranges (LeetCode 994).

All rotten oranges spread simultaneously to adjacent fresh oranges.

Instead of starting BFS separately from each rotten orange, insert all rotten oranges into the queue initially.

```python
q = deque()

for r in range(rows):
    for c in range(cols):

        if grid[r][c] == 2:
            q.append((r, c))
```

Then perform BFS.

This is called **Multi-Source BFS**.

The queue starts with multiple sources, and all spread together.

---

## 19. Pattern 7: Sliding Window Using Deque

A deque can also be used in advanced sliding-window problems.

Example:

LeetCode 239: Sliding Window Maximum.

Given:

```python
nums = [1, 3, -1, -3, 5, 3, 6, 7]
k = 3
```

Output:

```python
[3, 3, 5, 5, 6, 7]
```

We need the maximum in every window of size `k`.

### Approach

Use a **monotonic decreasing deque** of indices.

The front always stores the index of the maximum element in the current window.

```python
from collections import deque

class Solution:
    def maxSlidingWindow(self, nums: list[int], k: int) -> list[int]:

        q = deque()
        ans = []

        for i in range(len(nums)):

            while q and q[0] <= i - k:
                q.popleft()

            while q and nums[q[-1]] <= nums[i]:
                q.pop()

            q.append(i)

            if i >= k - 1:
                ans.append(nums[q[0]])

        return ans
```

### Important operations

```python
q.popleft()
```

Removes an expired index from the front.

```python
q.pop()
```

Removes smaller or equal elements from the rear.

```python
q.append(i)
```

Adds the current index.

### Complexity

```text
Time:  O(n)
Space: O(k)
```

---

# PART 3: STACK VS QUEUE

## 20. Main Difference

| Stack | Queue |
|---|---|
| LIFO | FIFO |
| Last In, First Out | First In, First Out |
| Insert at top | Insert at rear |
| Remove from top | Remove from front |
| Python list works well | Use `deque` |
| `append()` | `append()` |
| `pop()` | `popleft()` |

Visual:

```text
STACK:

       TOP
        ↓
      [30]
      [20]
      [10]

Last inserted = First removed
```

```text
QUEUE:

FRONT                 REAR
  ↓                     ↓
[10]  [20]  [30]

First inserted = First removed
```

---

## 21. Stack vs Queue: When to Use Which?

| Problem clue | Data structure |
|---|---|
| Last opened, first closed | Stack |
| Balanced brackets | Stack |
| Undo operation | Stack |
| Next greater element | Monotonic Stack |
| Next smaller element | Monotonic Stack |
| Expression evaluation | Stack |
| Process in arrival order | Queue |
| Level-by-level traversal | Queue |
| Shortest path in unweighted graph | Queue + BFS |
| Grid traversal | Queue + BFS |
| Sliding window maximum | Monotonic Deque |

---

## 22. Python Syntax Cheat Sheet

### Stack

```python
stack = []

stack.append(x)  # Push
stack.pop()      # Pop
stack[-1]        # Peek
not stack        # Check empty
```

### Queue

```python
from collections import deque

q = deque()

q.append(x)      # Enqueue
q.popleft()      # Dequeue
q[0]             # Front
q[-1]            # Rear
not q            # Check empty
```

### Monotonic Stack

```python
while stack and stack[-1] > current:
    stack.pop()
```

### Monotonic Deque

```python
while q and nums[q[-1]] <= current:
    q.pop()
```

---

## 23. Common Mistakes

### Mistake 1: Using `pop(0)` for a queue

Avoid:

```python
q = []
q.pop(0)
```

This takes O(n).

Use:

```python
from collections import deque

q = deque()
q.popleft()
```

### Mistake 2: Accessing an empty stack

Avoid:

```python
stack[-1]
```

before checking:

```python
if stack:
```

Otherwise, you may get an `IndexError`.

### Mistake 3: Confusing `pop()` and `popleft()`

```python
q.pop()
```

Removes the rear element.

```python
q.popleft()
```

Removes the front element.

For normal FIFO queue behavior, use `popleft()`.

### Mistake 4: Storing values instead of indices

In problems such as Daily Temperatures and Sliding Window Maximum, indices are often more useful because they help calculate distances and identify expired elements.

### Mistake 5: Forgetting to maintain monotonic order

For monotonic stack problems, always check whether the new element violates the required order before pushing it.

---

## 24. Complexity Summary

| Data Structure / Pattern | Time | Space |
|---|---:|---:|
| Stack push/pop | O(1) amortized | O(n) |
| Queue append/popleft | O(1) | O(n) |
| Next Greater Element | O(n) | O(n) |
| Daily Temperatures | O(n) | O(n) |
| Min Stack operations | O(1) | O(n) |
| BFS | O(V + E) | O(V) |
| Grid BFS | O(m × n) | O(m × n) |
| Sliding Window Maximum | O(n) | O(k) |

Here:

- `V` = number of vertices
- `E` = number of edges
- `m` = matrix rows
- `n` = matrix columns
- `k` = sliding-window size

---

## 25. LeetCode Problems to Practice

### Beginner

1. [20. Valid Parentheses](https://leetcode.com/problems/valid-parentheses/)
2. [225. Implement Stack Using Queues](https://leetcode.com/problems/implement-stack-using-queues/)
3. [232. Implement Queue Using Stacks](https://leetcode.com/problems/implement-queue-using-stacks/)
4. [933. Number of Recent Calls](https://leetcode.com/problems/number-of-recent-calls/)
5. [1047. Remove All Adjacent Duplicates In String](https://leetcode.com/problems/remove-all-adjacent-duplicates-in-string/)

### Intermediate

6. [155. Min Stack](https://leetcode.com/problems/min-stack/)
7. [496. Next Greater Element I](https://leetcode.com/problems/next-greater-element-i/)
8. [739. Daily Temperatures](https://leetcode.com/problems/daily-temperatures/)
9. [102. Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/)
10. [994. Rotting Oranges](https://leetcode.com/problems/rotting-oranges/)
11. [150. Evaluate Reverse Polish Notation](https://leetcode.com/problems/evaluate-reverse-polish-notation/)

### Advanced

12. [84. Largest Rectangle in Histogram](https://leetcode.com/problems/largest-rectangle-in-histogram/)
13. [239. Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/)
14. [42. Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/)
15. [127. Word Ladder](https://leetcode.com/problems/word-ladder/)

---

## 26. Final Pattern Recognition Cheat Sheet

```text
STACK
  |
  |-- Matching brackets
  |      → Push, Check, Pop
  |
  |-- Next Greater Element
  |      → Monotonic Stack
  |
  |-- Next Smaller Element
  |      → Monotonic Stack
  |
  |-- Daily Temperatures
  |      → Monotonic Stack + Indices
  |
  |-- Minimum Stack
  |      → Two Stacks
  |
  |-- Expression Evaluation
  |      → Stack
  |
  |-- Undo / History
         → Stack


QUEUE
  |
  |-- Process in arrival order
  |      → Queue
  |
  |-- Tree Level Order
  |      → BFS + Queue
  |
  |-- Shortest Path (Unweighted)
  |      → BFS + Queue
  |
  |-- Grid Traversal
  |      → BFS + Queue
  |
  |-- Multiple Starting Points
  |      → Multi-Source BFS
  |
  |-- Sliding Window Maximum
         → Monotonic Deque
```

---

## 27. Final Mental Model

Remember these four concepts:

**1. Stack = LIFO**

Last inserted element comes out first.

**2. Queue = FIFO**

First inserted element comes out first.

**3. Monotonic Stack**

Maintains an increasing or decreasing order to efficiently find previous or next greater/smaller elements.

**4. BFS + Queue**

Explores a graph, tree, or grid level by level.

### The ultimate recognition trick

```text
Need to remember the most recent element?
       → STACK

Need to process the oldest element first?
       → QUEUE

Need the next greater/smaller element?
       → MONOTONIC STACK

Need level-by-level traversal or shortest
path in an unweighted graph?
       → BFS + QUEUE
```

> **A stack remembers what happened most recently. A queue remembers what happened first. Once you understand what order a problem needs, choosing the data structure becomes much easier.**
