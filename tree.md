# Trees in DSA: Complete Notes

# 1. What is a Tree?

A Tree is a non-linear hierarchical data structure consisting of nodes connected by edges.

Unlike arrays and linked lists, trees represent hierarchical relationships.

Example:

```text
              1
            /   \
           2     3
          / \   / \
         4   5 6   7
```

Here:
- `1` is the Root.
- `2, 3` are children of `1`.
- `4, 5, 6, 7` are leaf nodes.
- `1 → 2` is an edge.
- Nodes connected through a path form a hierarchy.

## Important Terminology

| Term | Meaning |
|---|---|
| Root | Topmost node |
| Parent | Node having children |
| Child | Node directly below another node |
| Leaf | Node with no children |
| Sibling | Nodes having the same parent |
| Edge | Connection between two nodes |
| Ancestor | Any node on the path towards the root |
| Descendant | Any node below a particular node |
| Subtree | A node and all its descendants |
| Depth | Number of edges from root to node |
| Height | Longest downward path to a leaf |
| Level | Nodes grouped by their distance from the root |

**Convention:** Root depth is 0. Height of a leaf is 0. Some resources define height differently, so always check the convention.

---

# 2. Types of Trees

## A. General Tree

A node can have any number of children.

## B. Binary Tree

Each node can have at most two children:

- Left child
- Right child

```text
        10
       /  \
      20   30
     / \
    40  50
```

## C. Full Binary Tree

Every node has either:
- Exactly 2 children.
- 0 children.

No node has only one child.

## D. Complete Binary Tree

All levels are completely filled except possibly the last, and the last level is filled from left to right.

## E. Perfect Binary Tree

Every internal node has exactly two children, and all leaf nodes are at the same level.

## F. Balanced Binary Tree

A tree whose height remains approximately logarithmic relative to the number of nodes.

For an AVL tree, the height difference between left and right subtrees of every node is at most 1.

## G. Skewed Binary Tree

Every node has only one child.

```text
    1
     \
      2
       \
        3
         \
          4
```

Its height becomes O(n), similar to a linked list.

---

# 3. Creating a Binary Tree in Python

A binary tree node contains:

1. Value
2. Left pointer
3. Right pointer

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right
```

Creating a tree manually:

```python
root = TreeNode(1)

root.left = TreeNode(2)
root.right = TreeNode(3)

root.left.left = TreeNode(4)
root.left.right = TreeNode(5)
```

Structure:

```text
        1
       / \
      2   3
     / \
    4   5
```

**Important:** `root` is the reference to the starting node. All other nodes are accessible by following the left and right references.

---

# 4. Binary Tree Traversal

Traversal means visiting every node in a specific order.

There are two major traversal categories:

1. DFS (Depth First Search)
2. BFS (Breadth First Search)

## 4.1 DFS: Depth First Search

DFS explores one branch as deeply as possible before moving to another branch.

There are three major DFS traversals:

- Preorder
- Inorder
- Postorder

Consider:

```text
          1
        /   \
       2     3
      / \   / \
     4   5 6   7
```

### A. Preorder Traversal

**Root → Left → Right**

Output:

```text
1 2 4 5 3 6 7
```

Recursive implementation:

```python
def preorder(root):
    if not root:
        return

    print(root.val)
    preorder(root.left)
    preorder(root.right)
```

Use cases:
- Copying a tree.
- Serializing a tree.
- Processing parent nodes before children.

### B. Inorder Traversal

**Left → Root → Right**

Output:

```text
4 2 5 1 6 3 7
```

```python
def inorder(root):
    if not root:
        return

    inorder(root.left)
    print(root.val)
    inorder(root.right)
```

Important property:

**Inorder traversal of a Binary Search Tree produces values in sorted order**, assuming the usual BST ordering rules.

### C. Postorder Traversal

**Left → Right → Root**

Output:

```text
4 5 2 6 7 3 1
```

```python
def postorder(root):
    if not root:
        return

    postorder(root.left)
    postorder(root.right)
    print(root.val)
```

Use cases:
- Deleting a tree.
- Calculating subtree properties.
- Processing children before parents.

### DFS Comparison

| Traversal | Order |
|---|---|
| Preorder | Root, Left, Right |
| Inorder | Left, Root, Right |
| Postorder | Left, Right, Root |

All three take O(n) time and O(h) auxiliary space for recursion, where h is tree height.

---

# 5. Iterative DFS Using Stack

Recursive DFS internally uses the call stack.

We can implement DFS explicitly using a stack.

**Why use iterative DFS?**

- Avoid recursion-depth limitations.
- Have direct control over traversal.
- Useful in large or deeply skewed trees.

## 5.1 Iterative Preorder

Order: Root → Left → Right.

```python
def preorder(root):
    if not root:
        return []

    stack = [root]
    ans = []

    while stack:
        node = stack.pop()
        ans.append(node.val)

        if node.right:
            stack.append(node.right)

        if node.left:
            stack.append(node.left)

    return ans
```

**Why push right before left?**

Because Stack follows LIFO (Last In, First Out).

The left child must be processed first, so push the right child first.

## 5.2 Iterative Inorder

```python
def inorder(root):
    stack = []
    ans = []
    curr = root

    while curr or stack:
        while curr:
            stack.append(curr)
            curr = curr.left

        curr = stack.pop()
        ans.append(curr.val)

        curr = curr.right

    return ans
```

### Intuition

1. Keep moving left and pushing nodes.
2. When no left child remains, pop a node.
3. Process it.
4. Move to its right subtree.
5. Repeat.

## 5.3 Iterative Postorder

A convenient approach uses two stacks.

```python
def postorder(root):
    if not root:
        return []

    stack1 = [root]
    stack2 = []
    ans = []

    while stack1:
        node = stack1.pop()
        stack2.append(node)

        if node.left:
            stack1.append(node.left)

        if node.right:
            stack1.append(node.right)

    while stack2:
        ans.append(stack2.pop().val)

    return ans
```

Time: O(n)

Space: O(n)

---

# 6. BFS: Breadth First Search

BFS explores the tree level by level.

It uses a Queue (FIFO: First In, First Out).

Example:

```text
          1
        /   \
       2     3
      / \   / \
     4   5 6   7
```

BFS output:

```text
1 2 3 4 5 6 7
```

## Level Order Traversal

LeetCode 102: Binary Tree Level Order Traversal.

```python
from collections import deque

def levelOrder(root):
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

Output:

```python
[
    [1],
    [2, 3],
    [4, 5, 6, 7]
]
```

### Why use `size = len(q)`?

It captures the number of nodes at the current level.

This ensures that children added during the current iteration are processed at the next level.

### BFS Complexity

- Time: O(n)
- Space: O(w), where w is maximum tree width. Worst case O(n).

---

# 7. DFS vs BFS

| DFS | BFS |
|---|---|
| Goes deep before exploring siblings | Explores level by level |
| Uses Stack | Uses Queue |
| Often implemented recursively | Usually iterative |
| Useful for subtree problems | Useful for level-based problems |
| O(h) recursive auxiliary space | O(w) queue space |

### How to recognize the pattern?

Use DFS when the question involves:
- Maximum depth.
- Tree height.
- Path sums.
- Ancestors.
- Subtree calculations.
- Tree validation.

Use BFS when the question involves:
- Level order.
- Minimum depth.
- Nodes at a certain level.
- Nearest node or shortest unweighted path.
- Level averages.

---

# 8. Binary Search Tree (BST)

A Binary Search Tree is a Binary Tree with an ordering property.

For every node:

- All values in the left subtree are smaller.
- All values in the right subtree are greater.

This assumes unique keys. Duplicate-key handling depends on the implementation.

Example:

```text
          8
        /   \
       3     10
      / \      \
     1   6      14
        / \     /
       4   7   13
```

Every node follows the BST ordering rule.

### Why BST?

A BST makes searching, insertion, and deletion efficient when the tree is balanced.

| Operation | Balanced BST | Skewed BST |
|---|---:|---:|
| Search | O(log n) | O(n) |
| Insert | O(log n) | O(n) |
| Delete | O(log n) | O(n) |
| Inorder traversal | O(n) | O(n) |

**Important:** An ordinary BST does not automatically remain balanced.

---

# 9. BST Search

LeetCode 700: Search in a Binary Search Tree.

Example: Find 7.

```python
def searchBST(root, val):
    if not root:
        return None

    if root.val == val:
        return root

    if val < root.val:
        return searchBST(root.left, val)

    return searchBST(root.right, val)
```

### Iterative Search

```python
def searchBST(root, val):
    while root:
        if root.val == val:
            return root
        elif val < root.val:
            root = root.left
        else:
            root = root.right

    return None
```

### Intuition

At every node:
- If equal, return the node.
- If smaller, move left.
- If larger, move right.

You eliminate half of the possible search directions at each step in a balanced BST.

---

# 10. BST Insertion

Insert a new value while maintaining the BST property.

Example: Insert 5.

Original:

```text
        8
       / \
      3   10
     / \
    1   6
```

Result:

```text
        8
       / \
      3   10
     / \
    1   6
       /
      5
```

### Recursive Insertion

```python
def insert(root, val):
    if not root:
        return TreeNode(val)

    if val < root.val:
        root.left = insert(root.left, val)
    elif val > root.val:
        root.right = insert(root.right, val)

    return root
```

### Iterative Insertion

```python
def insert(root, val):
    if not root:
        return TreeNode(val)

    curr = root

    while True:
        if val < curr.val:
            if not curr.left:
                curr.left = TreeNode(val)
                break
            curr = curr.left

        elif val > curr.val:
            if not curr.right:
                curr.right = TreeNode(val)
                break
            curr = curr.right

        else:
            break

    return root
```

This implementation ignores duplicates.

Time: O(h), where h is tree height.

---

# 11. BST Deletion (Remove)

LeetCode 450: Delete Node in a BST.

This is one of the most important BST operations.

There are three cases.

## Case 1: Node is a Leaf

A leaf has no children.

Simply remove it.

```text
Before:       After:

    8             8
   / \           /
  3   10        3
```

## Case 2: Node Has One Child

Replace the node with its only child.

```text
Before:       After:

    8             8
   /             /
  3             4
   \
    4
```

## Case 3: Node Has Two Children

This is the tricky one.

Replace the node with either:
- Inorder successor: Smallest value in the right subtree.
- Inorder predecessor: Largest value in the left subtree.

Then delete that replacement value from its original position.

### Finding Inorder Successor

```python
def findMin(root):
    while root.left:
        root = root.left

    return root
```

### Complete Recursive Deletion

```python
def deleteNode(root, key):
    if not root:
        return None

    if key < root.val:
        root.left = deleteNode(root.left, key)

    elif key > root.val:
        root.right = deleteNode(root.right, key)

    else:
        # Case 1 and Case 2
        if not root.left:
            return root.right

        if not root.right:
            return root.left

        # Case 3: Two children
        successor = findMin(root.right)
        root.val = successor.val
        root.right = deleteNode(root.right, successor.val)

    return root
```

### Why does this work?

The inorder successor is the smallest value greater than the node being deleted.

Therefore, replacing the deleted node with the successor preserves the BST ordering property.

Time: O(h)

---

# 12. BST Inorder Traversal

One of the most useful BST properties:

**Inorder traversal produces sorted values.**

Example:

```text
          8
        /   \
       3     10
      / \      \
     1   6      14
```

Inorder:

```text
1 3 6 8 10 14
```

Implementation:

```python
def inorder(root):
    if not root:
        return []

    return inorder(root.left) + [root.val] + inorder(root.right)
```

This recursive version creates intermediate lists. For better efficiency, append to a shared result list:

```python
def inorder(root):
    ans = []

    def dfs(node):
        if not node:
            return

        dfs(node.left)
        ans.append(node.val)
        dfs(node.right)

    dfs(root)
    return ans
```

Time: O(n)

Space: O(n) including the result.

---

# 13. BST Set and Map

These are important concepts in tree-based data structures.

## A. BST Set

A Set stores unique keys.

Example:

```python
s = {10, 20, 30}
```

Operations:
- Insert a value.
- Remove a value.
- Check whether a value exists.

A BST Set stores keys following BST ordering.

Conceptually:

```text
        20
       /  \
      10   30
```

If we insert 20 again, the set does not create a duplicate.

### BST Set Operations

| Operation | Balanced BST |
|---|---:|
| Add | O(log n) |
| Remove | O(log n) |
| Contains | O(log n) |
| Minimum | O(log n) |
| Maximum | O(log n) |
| Inorder traversal | O(n) |

## B. BST Map

A Map stores key-value pairs.

Example:

```python
students = {
    101: "Aditya",
    102: "Rahul",
    103: "Aman"
}
```

A BST Map organizes nodes by key.

```text
             102
           /     \
         101     103
          |       |
       Aditya    Aman
```

Each node stores:
- Key
- Value
- Left child
- Right child

### Example BST Map Node

```python
class MapNode:
    def __init__(self, key, value):
        self.key = key
        self.value = value
        self.left = None
        self.right = None
```

### BST Map Search

```python
def get(root, key):
    while root:
        if key == root.key:
            return root.value
        elif key < root.key:
            root = root.left
        else:
            root = root.right

    return None
```

### BST Map Insert / Update

```python
def put(root, key, value):
    if not root:
        return MapNode(key, value)

    if key < root.key:
        root.left = put(root.left, key, value)

    elif key > root.key:
        root.right = put(root.right, key, value)

    else:
        root.value = value

    return root
```

If the key already exists, update its value instead of creating another node.

### BST Set vs BST Map

| BST Set | BST Map |
|---|---|
| Stores unique keys | Stores key-value pairs |
| No separate value associated with a key | Each key has an associated value |
| `add(key)` | `put(key, value)` |
| `remove(key)` | `remove(key)` |
| `contains(key)` | `get(key)` |

### Important Python distinction

Python's built-in:
- `set` is hash-table based.
- `dict` is hash-table based.

They are not automatically implemented as BSTs.

Their typical average lookup, insertion, and deletion are O(1), while a balanced BST offers O(log n) operations and maintains sorted key order.

---

# 14. Important Binary Tree Problems

## A. Maximum Depth

LeetCode 104.

Find the maximum number of nodes along a root-to-leaf path.

```python
def maxDepth(root):
    if not root:
        return 0

    return 1 + max(maxDepth(root.left), maxDepth(root.right))
```

Time: O(n)

## B. Same Tree

LeetCode 100.

Check whether two trees have identical structure and values.

```python
def isSameTree(p, q):
    if not p and not q:
        return True

    if not p or not q:
        return False

    if p.val != q.val:
        return False

    return isSameTree(p.left, q.left) and isSameTree(p.right, q.right)
```

## C. Invert Binary Tree

LeetCode 226.

Swap the left and right children at every node.

```python
def invertTree(root):
    if not root:
        return None

    root.left, root.right = root.right, root.left

    invertTree(root.left)
    invertTree(root.right)

    return root
```

## D. Diameter of Binary Tree

LeetCode 543.

The diameter is the longest path between any two nodes. It does not necessarily pass through the root.

```python
def diameterOfBinaryTree(root):
    ans = 0

    def height(node):
        nonlocal ans

        if not node:
            return 0

        left = height(node.left)
        right = height(node.right)

        ans = max(ans, left + right)

        return 1 + max(left, right)

    height(root)
    return ans
```

This calculates diameter in edges.

Time: O(n)

## E. Balanced Binary Tree

LeetCode 110.

```python
def isBalanced(root):
    def height(node):
        if not node:
            return 0

        left = height(node.left)
        if left == -1:
            return -1

        right = height(node.right)
        if right == -1:
            return -1

        if abs(left-right) > 1:
            return -1

        return 1 + max(left, right)

    return height(root) != -1
```

Time: O(n)

## F. Path Sum

LeetCode 112.

Determine whether there is a root-to-leaf path whose sum equals the target.

```python
def hasPathSum(root, targetSum):
    if not root:
        return False

    if not root.left and not root.right:
        return targetSum == root.val

    remaining = targetSum - root.val

    return (
        hasPathSum(root.left, remaining) or
        hasPathSum(root.right, remaining)
    )
```

## G. Lowest Common Ancestor in a BST

LeetCode 235.

```python
def lowestCommonAncestor(root, p, q):
    while root:
        if p.val < root.val and q.val < root.val:
            root = root.left
        elif p.val > root.val and q.val > root.val:
            root = root.right
        else:
            return root
```

The first node where the paths diverge is the LCA.

---

# 15. BST Validation

LeetCode 98: Validate Binary Search Tree.

A common mistake is checking only:

```python
root.left.val < root.val < root.right.val
```

This is insufficient because the entire left subtree must be smaller and the entire right subtree must be larger.

### Correct Approach: Range Checking

```python
def isValidBST(root):
    def check(node, low, high):
        if not node:
            return True

        if not low < node.val < high:
            return False

        return (
            check(node.left, low, node.val) and
            check(node.right, node.val, high)
        )

    return check(root, float('-inf'), float('inf'))
```

### Intuition

Every node has an allowed range.

- Left subtree: values must be less than the current node.
- Right subtree: values must be greater than the current node.
- The range gets narrower as we move down.

---

# 16. Kth Smallest Element in a BST

LeetCode 230.

Since inorder traversal gives sorted values, the kth visited node is the answer.

```python
def kthSmallest(root, k):
    stack = []
    curr = root

    while curr or stack:
        while curr:
            stack.append(curr)
            curr = curr.left

        curr = stack.pop()
        k -= 1

        if k == 0:
            return curr.val

        curr = curr.right
```

Time: O(h + k) in the typical traversal analysis.

Space: O(h).

---

# 17. Construct a Tree from Traversals

Two common problems:

- LeetCode 105: Construct Binary Tree from Preorder and Inorder Traversal.
- LeetCode 106: Construct Binary Tree from Inorder and Postorder Traversal.

Important observations:

| Traversal | First / Last Element |
|---|---|
| Preorder | First element is root |
| Inorder | Root separates left and right subtrees |
| Postorder | Last element is root |

For unique node values, preorder + inorder or postorder + inorder uniquely determines the binary tree.

---

# 18. Tree vs BST vs Heap

| Feature | Binary Tree | BST | Heap |
|---|---|---|---|
| Children | At most 2 | At most 2 | At most 2 |
| Ordering | None | Left < Root < Right | Parent ordered relative to children |
| Search | O(n) | O(log n) if balanced | O(n) generally |
| Insert | Depends on strategy | O(log n) if balanced | O(log n) |
| Minimum | O(n) generally | O(log n) if balanced | O(1) in min-heap |

A heap is not a BST. A min-heap only guarantees that each parent is smaller than or equal to its children.

---

# 19. Pattern Recognition Cheat Sheet

| Problem clue | Pattern |
|---|---|
| Visit root before children | Preorder DFS |
| Get sorted BST values | Inorder DFS |
| Process children before parent | Postorder DFS |
| Process nodes level by level | BFS |
| Avoid recursion | Iterative DFS + Stack |
| Find tree height | DFS recursion |
| Find maximum path / diameter | Postorder DFS |
| Check BST validity | Min-Max Range |
| Find kth smallest | Inorder + Stack |
| Insert into BST | Compare and move left/right |
| Delete BST node | 3 deletion cases |
| Find LCA in BST | BST property |
| Find nearest node by level | BFS |
| Build tree from traversals | Recursive divide and conquer |
| Maintain sorted unique keys | BST Set |
| Maintain sorted key-value pairs | BST Map |

---

# 20. LeetCode Practice Roadmap

## Beginner

1. 144 - Binary Tree Preorder Traversal
2. 94 - Binary Tree Inorder Traversal
3. 145 - Binary Tree Postorder Traversal
4. 102 - Binary Tree Level Order Traversal
5. 104 - Maximum Depth of Binary Tree
6. 100 - Same Tree
7. 226 - Invert Binary Tree
8. 700 - Search in a Binary Search Tree
9. 701 - Insert into a Binary Search Tree

## Intermediate

10. 98 - Validate Binary Search Tree
11. 450 - Delete Node in a BST
12. 235 - Lowest Common Ancestor of a BST
13. 230 - Kth Smallest Element in a BST
14. 543 - Diameter of Binary Tree
15. 110 - Balanced Binary Tree
16. 112 - Path Sum
17. 199 - Binary Tree Right Side View
18. 236 - Lowest Common Ancestor of a Binary Tree
19. 105 - Construct Binary Tree from Preorder and Inorder

## Advanced

20. 124 - Binary Tree Maximum Path Sum
21. 297 - Serialize and Deserialize Binary Tree
22. 99 - Recover Binary Search Tree
23. 173 - Binary Search Tree Iterator
24. 114 - Flatten Binary Tree to Linked List
25. 968 - Binary Tree Cameras

---

# 21. Final Complexity Cheat Sheet

Let n = number of nodes, h = tree height, w = maximum width.

| Operation | Complexity |
|---|---|
| DFS traversal | O(n) |
| BFS traversal | O(n) |
| Search in Binary Tree | O(n) |
| Search in balanced BST | O(log n) |
| Search in skewed BST | O(n) |
| Insert in BST | O(h) |
| Delete in BST | O(h) |
| Find minimum in BST | O(h) |
| Find maximum in BST | O(h) |
| Recursive DFS space | O(h) |
| BFS queue space | O(w) |

---

# 22. The Ultimate Tree Mental Model

Think of every tree problem in terms of three questions:

**1. Where am I?**
- Current node.
- Left subtree.
- Right subtree.

**2. What do I need to do?**
- Process the current node.
- Search for a value.
- Calculate a property.
- Compare subtrees.
- Modify pointers.

**3. When should I process the node?**
- Before children: Preorder.
- Between children: Inorder.
- After children: Postorder.
- Level by level: BFS.

### The most important patterns to master

1. Recursive DFS.
2. Iterative DFS using Stack.
3. BFS using Queue.
4. BST Search, Insert and Delete.
5. Tree Height and Diameter.
6. BST Validation.
7. Inorder traversal for sorted values.
8. Lowest Common Ancestor.

**Golden rule:** A tree is naturally recursive. Every node can be treated as the root of its own smaller subtree. Once you understand that, many tree problems become much easier to reason about.
