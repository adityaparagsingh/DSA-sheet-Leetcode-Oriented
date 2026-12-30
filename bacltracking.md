# Backtracking in DSA

## 1. What is Backtracking?

**Backtracking** is an algorithmic technique that explores all possible solutions by making decisions step by step.

Whenever a decision leads to an invalid or unwanted state, we undo that decision and try another possibility.

Think of solving a maze:
- Take a path.
- If it reaches a dead end, go back.
- Try another path.
- Continue until you find the destination.

Backtracking is essentially **DFS + undoing choices**.

### The golden formula

```python
def backtrack(state):
    if base_condition:
        save_answer()
        return

    for choice in choices:
        if is_valid(choice):
            make_choice(choice)
            backtrack(updated_state)
            undo_choice(choice)
```

Remember:

**CHOOSE → EXPLORE → UNCHOOSE**

This is the backbone of almost every backtracking problem.

---

## 2. How Backtracking Works: Decision Tree

Suppose we want to generate all subsets of:

```python
nums = [1, 2]
```

For every element, we have two choices:
1. Include the element.
2. Exclude the element.

Decision tree:

```text
                    []
                  /    \
              Include 1  Exclude 1
                [1]        []
               /  \       /  \
          Include 2 Exclude 2 ...
             [1,2]   [1]
```

Final subsets:

```python
[[], [1], [2], [1, 2]]
```

The decision tree helps us visualize every possible choice.

---

# 3. Subsets

**Problem:** Given an array, return all possible subsets.

Example:

```python
nums = [1, 2, 3]
```

Output:

```python
[
    [],
    [1],
    [2],
    [1, 2],
    [3],
    [1, 3],
    [2, 3],
    [1, 2, 3]
]
```

For every element:
- Include it.
- Do not include it.

### Approach 1: Backtracking with Include / Exclude

```python
def subsets(nums):
    ans = []
    curr = []

    def dfs(i):
        if i == len(nums):
            ans.append(curr.copy())
            return

        # Include
        curr.append(nums[i])
        dfs(i + 1)

        # Exclude (undo)
        curr.pop()
        dfs(i + 1)

    dfs(0)
    return ans
```

### Understanding the code

- `curr` stores the current subset.
- `i` tells us which element we are processing.
- `append()` includes the element.
- `pop()` removes it to undo the decision.
- `curr.copy()` saves an independent snapshot.

**Why use `curr.copy()`?**

Because `curr` is modified repeatedly. Without copying, the answer list would hold references to the same changing list.

### Approach 2: Backtracking with a Loop

Another common template:

```python
def subsets(nums):
    ans = []
    curr = []

    def dfs(start):
        ans.append(curr.copy())

        for i in range(start, len(nums)):
            curr.append(nums[i])
            dfs(i + 1)
            curr.pop()

    dfs(0)
    return ans
```

This version generates subsets by choosing the next element from the remaining elements.

### Complexity

- Time: O(N × 2^N), including copying all subsets.
- Auxiliary recursion space: O(N), excluding the output.

### LeetCode
- 78. Subsets
- 90. Subsets II

---

# 4. Subsets II: Handling Duplicates

**Problem:** Return all unique subsets when the array contains duplicates.

Example:

```python
nums = [1, 2, 2]
```

Output:

```python
[
    [],
    [1],
    [2],
    [1, 2],
    [2, 2],
    [1, 2, 2]
]
```

### Approach

1. Sort the array.
2. Skip duplicate elements at the same recursion level.

```python
def subsetsWithDup(nums):
    nums.sort()
    ans = []
    curr = []

    def dfs(start):
        ans.append(curr.copy())

        for i in range(start, len(nums)):

            if i > start and nums[i] == nums[i - 1]:
                continue

            curr.append(nums[i])
            dfs(i + 1)
            curr.pop()

    dfs(0)
    return ans
```

### Important condition

```python
if i > start and nums[i] == nums[i - 1]:
    continue
```

This prevents us from choosing the same value as the first choice at the same recursion level.

**Remember:** Duplicate skipping at the same level, not at every level.

---

# 5. Combinations

A **combination** selects elements where the order does not matter.

Example:

```python
n = 4
k = 2
```

Output:

```python
[
    [1, 2],
    [1, 3],
    [1, 4],
    [2, 3],
    [2, 4],
    [3, 4]
]
```

Notice:

`[1, 2]` and `[2, 1]` are the same combination.

### LeetCode 77: Combinations

```python
def combine(n, k):
    ans = []
    curr = []

    def dfs(start):
        if len(curr) == k:
            ans.append(curr.copy())
            return

        for i in range(start, n + 1):
            curr.append(i)
            dfs(i + 1)
            curr.pop()

    dfs(1)
    return ans
```

### Why `i + 1`?

Because we do not want to reuse an element or generate the same combination in a different order.

For example, after choosing `1`, we only explore `2, 3, 4`.

### Optimization: Pruning

We can avoid exploring branches that cannot possibly reach size `k`.

```python
def combine(n, k):
    ans = []
    curr = []

    def dfs(start):
        if len(curr) == k:
            ans.append(curr.copy())
            return

        remaining = k - len(curr)

        for i in range(start, n - remaining + 2):
            curr.append(i)
            dfs(i + 1)
            curr.pop()

    dfs(1)
    return ans
```

This reduces unnecessary exploration.

### Complexity

- Number of combinations: C(n, k).
- Time: O(k × C(n, k)) including copying.
- Auxiliary recursion space: O(k), excluding output.

---

# 6. Combination Sum

This is a very important backtracking pattern.

### LeetCode 39: Combination Sum

Given:

```python
candidates = [2, 3, 6, 7]
target = 7
```

Return combinations that add up to the target.

Output:

```python
[
    [2, 2, 3],
    [7]
]
```

Each candidate can be used unlimited times.

### Approach

At every index:
- Choose the current candidate and stay at the same index.
- Or skip it and move to the next index.

```python
def combinationSum(candidates, target):
    ans = []
    curr = []

    def dfs(start, total):
        if total == target:
            ans.append(curr.copy())
            return

        if total > target:
            return

        for i in range(start, len(candidates)):
            curr.append(candidates[i])
            dfs(i, total + candidates[i])
            curr.pop()

    dfs(0, 0)
    return ans
```

### Why `dfs(i, ...)` instead of `dfs(i + 1, ...)`?

Because the same candidate can be reused.

For example, choosing `2` does not prevent us from choosing `2` again.

### LeetCode 40: Combination Sum II

Here, each candidate can only be used once, and duplicates may exist.

```python
def combinationSum2(candidates, target):
    candidates.sort()
    ans = []
    curr = []

    def dfs(start, total):
        if total == target:
            ans.append(curr.copy())
            return

        for i in range(start, len(candidates)):

            if i > start and candidates[i] == candidates[i - 1]:
                continue

            if total + candidates[i] > target:
                break

            curr.append(candidates[i])
            dfs(i + 1, total + candidates[i])
            curr.pop()

    dfs(0, 0)
    return ans
```

Important differences:

| Feature | Combination Sum | Combination Sum II |
|---|---|---|
| Reuse elements | Yes | No |
| Duplicates | Candidates unique | May contain duplicates |
| Next recursion | `dfs(i)` | `dfs(i+1)` |
| Duplicate skipping | Not needed | Needed |

---

# 7. Permutations

A **permutation** is an arrangement of elements where order matters.

Example:

```python
nums = [1, 2, 3]
```

Output:

```python
[
    [1, 2, 3],
    [1, 3, 2],
    [2, 1, 3],
    [2, 3, 1],
    [3, 1, 2],
    [3, 2, 1]
]
```

Unlike combinations:

- `[1, 2]` and `[2, 1]` are different permutations.
- Each element is generally used once.

### LeetCode 46: Permutations

We use a `used` array to track which elements are already selected.

```python
def permute(nums):
    ans = []
    curr = []
    used = [False] * len(nums)

    def dfs():
        if len(curr) == len(nums):
            ans.append(curr.copy())
            return

        for i in range(len(nums)):
            if used[i]:
                continue

            curr.append(nums[i])
            used[i] = True

            dfs()

            used[i] = False
            curr.pop()

    dfs()
    return ans
```

### Understanding `used`

Suppose:

```python
nums = [1, 2, 3]
used = [False, False, False]
```

After choosing `1`:

```python
curr = [1]
used = [True, False, False]
```

Now `1` cannot be selected again.

After returning from recursion:
- Set `used[i] = False`.
- Remove the element using `pop()`.

This makes the element available for another branch.

### Complexity

- Number of permutations: N!
- Time: O(N × N!) including copying.
- Auxiliary space: O(N), excluding output.

---

# 8. Permutations II: Handling Duplicates

### LeetCode 47

Input:

```python
nums = [1, 1, 2]
```

Output:

```python
[
    [1, 1, 2],
    [1, 2, 1],
    [2, 1, 1]
]
```

### Approach

1. Sort the array.
2. Use a `used` array.
3. Skip duplicate choices at the same recursion level.

```python
def permuteUnique(nums):
    nums.sort()

    ans = []
    curr = []
    used = [False] * len(nums)

    def dfs():
        if len(curr) == len(nums):
            ans.append(curr.copy())
            return

        for i in range(len(nums)):

            if used[i]:
                continue

            if i > 0 and nums[i] == nums[i - 1] and not used[i - 1]:
                continue

            curr.append(nums[i])
            used[i] = True

            dfs()

            used[i] = False
            curr.pop()

    dfs()
    return ans
```

### Why `not used[i - 1]`?

It ensures that we do not select an identical value as a separate choice at the same recursion level.

But identical values can still appear in the same permutation because the earlier copy can be selected first.

---

# 9. Maze Problems

Maze problems combine:
- Backtracking.
- DFS.
- Grid traversal.
- Visited tracking.

### Basic idea

You are given a grid and must find a path from the starting cell to the destination.

Example:

```python
maze = [
    [1, 1, 0],
    [0, 1, 0],
    [1, 1, 1]
]
```

Where:
- `1` = Open cell.
- `0` = Blocked cell.

Start: `(0, 0)`

Destination: `(2, 2)`

### Four possible directions

```python
directions = [
    (1, 0),   # Down
    (-1, 0),  # Up
    (0, 1),   # Right
    (0, -1)   # Left
]
```

### Maze Path: Find Any Valid Path

```python
def solveMaze(maze):
    n = len(maze)
    m = len(maze[0])

    path = []
    visited = [[False] * m for _ in range(n)]

    def dfs(r, c):

        if r < 0 or c < 0 or r >= n or c >= m:
            return False

        if maze[r][c] == 0 or visited[r][c]:
            return False

        if r == n - 1 and c == m - 1:
            path.append((r, c))
            return True

        visited[r][c] = True
        path.append((r, c))

        for dr, dc in [(1, 0), (-1, 0), (0, 1), (0, -1)]:
            if dfs(r + dr, c + dc):
                return True

        path.pop()
        visited[r][c] = False

        return False

    if dfs(0, 0):
        return path

    return []
```

### Why use `visited`?

Without it, we might repeatedly visit the same cells and get stuck in cycles.

### Why undo `visited`?

When a path fails, we restore the cell so another path can explore it.

### Find All Possible Maze Paths

If the problem asks for all valid paths, we must continue exploring after reaching the destination.

```python
def allMazePaths(maze):
    n = len(maze)
    m = len(maze[0])

    ans = []
    path = []
    visited = [[False] * m for _ in range(n)]

    def dfs(r, c):

        if r < 0 or c < 0 or r >= n or c >= m:
            return

        if maze[r][c] == 0 or visited[r][c]:
            return

        if r == n - 1 and c == m - 1:
            ans.append(path + [(r, c)])
            return

        visited[r][c] = True
        path.append((r, c))

        for dr, dc in [(1, 0), (-1, 0), (0, 1), (0, -1)]:
            dfs(r + dr, c + dc)

        path.pop()
        visited[r][c] = False

    dfs(0, 0)
    return ans
```

### Important distinction

| Requirement | Technique |
|---|---|
| Find any valid path | DFS with early return |
| Find all valid paths | Backtracking |
| Find shortest path in an unweighted maze | BFS |
| Count all valid paths | DFS + backtracking or DP if the state permits |

### LeetCode / GFG Practice

- Rat in a Maze (GFG)
- 79. Word Search
- 980. Unique Paths III
- 490. The Maze (Premium)
- 1926. Nearest Exit from Entrance in Maze

---

# 10. Tree Backtracking

Trees naturally use recursion, but some tree problems also require backtracking.

### Example: Root-to-Leaf Paths

Given a binary tree, return every root-to-leaf path.

```text
        1
       / \
      2   3
     /
    4
```

Output:

```python
[
    [1, 2, 4],
    [1, 3]
]
```

### Code

```python
def binaryTreePaths(root):
    ans = []
    path = []

    def dfs(node):
        if not node:
            return

        path.append(node.val)

        if not node.left and not node.right:
            ans.append(path.copy())
        else:
            dfs(node.left)
            dfs(node.right)

        path.pop()

    dfs(root)
    return ans
```

### How it works

1. Add the current node to the path.
2. If it is a leaf, save the path.
3. Otherwise, explore the left and right subtrees.
4. Remove the current node before returning.

The `pop()` is the backtracking step.

### Another Example: Path Sum

LeetCode 113 asks for all root-to-leaf paths whose sum equals a target.

```python
def pathSum(root, targetSum):
    ans = []
    path = []

    def dfs(node, total):
        if not node:
            return

        path.append(node.val)
        total += node.val

        if not node.left and not node.right:
            if total == targetSum:
                ans.append(path.copy())
        else:
            dfs(node.left, total)
            dfs(node.right, total)

        path.pop()

    dfs(root, 0)
    return ans
```

### Tree DFS vs Tree Backtracking

| Tree DFS | Tree Backtracking |
|---|---|
| Visits nodes | Explores possible paths or choices |
| May not maintain a path | Often maintains a current path |
| Usually no undo needed | Undo is needed when state is shared |
| Example: maximum depth | Example: all root-to-leaf paths |

**Important:** Not every recursive tree problem is backtracking. Backtracking specifically involves making and undoing choices.

---

# 11. Other Important Backtracking Problems

### A. Generate Parentheses (LeetCode 22)

Given `n` pairs of parentheses, generate all valid combinations.

```python
def generateParenthesis(n):
    ans = []

    def dfs(s, open_count, close_count):
        if len(s) == 2 * n:
            ans.append(s)
            return

        if open_count < n:
            dfs(s + "(", open_count + 1, close_count)

        if close_count < open_count:
            dfs(s + ")", open_count, close_count + 1)

    dfs("", 0, 0)
    return ans
```

Rules:
- Add `(` while opening parentheses are fewer than `n`.
- Add `)` only when closing parentheses are fewer than opening parentheses.

This is an example of **pruning** invalid choices before exploring them.

### B. N-Queens (LeetCode 51)

Place N queens on an N × N chessboard such that no two queens attack each other.

A queen attacks:
- Same row.
- Same column.
- Same diagonal.

Approach:
1. Place one queen in each row.
2. Check whether the column and diagonals are safe.
3. If safe, place the queen.
4. Explore the next row.
5. Remove the queen when backtracking.

### C. Word Search (LeetCode 79)

Find whether a word exists in a grid by moving horizontally or vertically.

Approach:
1. Start from matching characters.
2. Explore neighbouring cells.
3. Mark the current cell as visited.
4. Match the next character.
5. Restore the cell after exploration.

### D. Palindrome Partitioning (LeetCode 131)

Partition a string so every substring is a palindrome.

Approach:
1. Start from an index.
2. Try every possible ending index.
3. Check whether the selected substring is a palindrome.
4. Add it to the current partition.
5. Recursively process the remaining string.
6. Undo the choice.

---

# 12. Combination vs Permutation vs Subsets

This distinction is extremely important.

| Concept | Order matters? | Elements reused? |
|---|---|---|
| Subsets | No | Each element selected at most once |
| Combinations | No | Depends on problem |
| Permutations | Yes | Usually each element once |
| Combination Sum | No | Yes |
| Combination Sum II | No | No |

### Quick example

Given `[1, 2, 3]`:

**Subsets:**

```python
[]
[1]
[2]
[3]
[1, 2]
[1, 3]
[2, 3]
[1, 2, 3]
```

**Combinations of size 2:**

```python
[1, 2]
[1, 3]
[2, 3]
```

**Permutations:**

```python
[1, 2, 3]
[1, 3, 2]
[2, 1, 3]
[2, 3, 1]
[3, 1, 2]
[3, 2, 1]
```

---

# 13. The Three Most Important Backtracking Templates

### Template 1: Include / Exclude

Use when each element has two choices.

```python
def dfs(i):
    if i == len(nums):
        ans.append(curr.copy())
        return

    curr.append(nums[i])
    dfs(i + 1)

    curr.pop()
    dfs(i + 1)
```

Common problems:
- Subsets.
- Subset variations.
- Some decision-based problems.

### Template 2: Start Index + Loop

Use when choosing elements in increasing index order.

```python
def dfs(start):
    ans.append(curr.copy())

    for i in range(start, len(nums)):
        curr.append(nums[i])
        dfs(i + 1)
        curr.pop()
```

Common problems:
- Subsets.
- Combinations.
- Combination Sum II.

### Template 3: Used Array

Use when order matters and elements can be chosen in any order.

```python
def dfs():
    if len(curr) == len(nums):
        ans.append(curr.copy())
        return

    for i in range(len(nums)):
        if used[i]:
            continue

        used[i] = True
        curr.append(nums[i])

        dfs()

        curr.pop()
        used[i] = False
```

Common problems:
- Permutations.
- Permutations II.
- Arrangement problems.

---

# 14. Common Mistakes

| Mistake | Why it is wrong |
|---|---|
| Forgetting `pop()` | Previous choices leak into other branches |
| Forgetting `copy()` | Saved answers get modified |
| Wrong recursion index | Can cause repeated or missing combinations |
| Not sorting before duplicate skipping | Duplicate logic becomes unreliable |
| Incorrect visited handling | Can cause cycles or block valid paths |
| Missing base condition | Recursion may continue unnecessarily |
| Not pruning invalid branches | Causes unnecessary exploration |

### How to debug backtracking

When stuck, ask:

1. What does my current state represent?
2. What choices can I make?
3. What makes a choice invalid?
4. When should I save an answer?
5. What must I undo before returning?

---

# 15. LeetCode Practice Roadmap

Follow this order rather than jumping randomly between problems.

## Level 1: Fundamentals

| Problem | Number |
|---|---:|
| Subsets | 78 |
| Combinations | 77 |
| Permutations | 46 |
| Letter Case Permutation | 784 |

## Level 2: Duplicates and Sum

| Problem | Number |
|---|---:|
| Subsets II | 90 |
| Combination Sum | 39 |
| Combination Sum II | 40 |
| Permutations II | 47 |
| Combination Sum III | 216 |

## Level 3: Strings and Paths

| Problem | Number |
|---|---:|
| Generate Parentheses | 22 |
| Palindrome Partitioning | 131 |
| Word Search | 79 |
| Restore IP Addresses | 93 |

## Level 4: Trees and Grids

| Problem | Number |
|---|---:|
| Binary Tree Paths | 257 |
| Path Sum II | 113 |
| Rat in a Maze | GFG |
| Unique Paths III | 980 |

## Level 5: Advanced

| Problem | Number |
|---|---:|
| N-Queens | 51 |
| N-Queens II | 52 |
| Word Search II | 212 |
| Sudoku Solver | 37 |

---

# 16. Final Cheat Sheet

| If the problem asks for... | Think of... |
|---|---|
| Every possible selection | Subsets |
| Select K elements | Combinations |
| Every possible arrangement | Permutations |
| Repeated selection to reach a target | Combination Sum |
| Unique answers with duplicates | Sorting + duplicate skipping |
| Find paths in a grid | DFS + Backtracking |
| All root-to-leaf paths | Tree DFS + Backtracking |
| Valid arrangements under constraints | Backtracking + Pruning |
| Shortest path in an unweighted maze | BFS |

## The ultimate backtracking mantra

```text
1. CHOOSE a possible option.
2. CHECK whether it is valid.
3. EXPLORE the next state.
4. UNDO the previous choice.
5. TRY the next option.
```

**One thing to remember:** Backtracking does not mean blindly trying everything. Good backtracking eliminates impossible branches early through pruning.

Master the three templates first:
- Include / Exclude
- Start Index + Loop
- Used Array

Once these three click, a huge portion of backtracking problems becomes much easier to recognize.
