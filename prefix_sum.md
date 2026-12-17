

# Prefix Sum: LeetCode Problem-Solving Notes

## 1. Core Idea

**Prefix Sum** is a technique in which we store the cumulative (running) sum of array elements.

Instead of repeatedly calculating the sum of a subarray, we preprocess the array once and answer range-sum queries efficiently.

Example:

```python
nums = [2, 4, 1, 3, 5]
```

Prefix sum:

```text
nums:   [2, 4, 1, 3, 5]
prefix: [2, 6, 7, 10, 15]
```

How?

```text
prefix[0] = 2
prefix[1] = 2 + 4 = 6
prefix[2] = 2 + 4 + 1 = 7
prefix[3] = 2 + 4 + 1 + 3 = 10
prefix[4] = 2 + 4 + 1 + 3 + 5 = 15
```

Formula:

[
prefix[i] = prefix[i-1] + nums[i]
]

The prefix sum at index `i` represents the sum of all elements from index `0` to `i`.

---

## 2. Why Do We Need Prefix Sum?

Suppose we have:

```python
nums = [2, 4, 1, 3, 5]
```

We want the sum from index `1` to `3`.

That means:

```text
4 + 1 + 3 = 8
```

### Normal approach

```python
total = 0

for i in range(1, 4):
    total += nums[i]
```

Time complexity: `O(n)` per query in the worst case.

### Prefix Sum approach

We already have:

```text
prefix = [2, 6, 7, 10, 15]
```

Calculate:

```text
prefix[3] - prefix[0]
= 10 - 2
= 8
```

Only one subtraction!

Time complexity: `O(1)` per query.

---

## 3. The Most Important Formula

For the sum of elements from index `left` to `right`:

[
\boxed{sum(left,right)=prefix[right]-prefix[left-1]}
]

But what if `left = 0`?

There is no previous prefix to subtract.

So:

```python
if left > 0:
    ans = prefix[right] - prefix[left-1]
else:
    ans = prefix[right]
```

This is the most important formula in basic Prefix Sum problems.

---

## 4. Pattern 1: Building a Prefix Sum Array

Template:

```python
prefix = []
total = 0

for num in nums:
    total += num
    prefix.append(total)
```

Example:

```python
nums = [1, 2, 3, 4]
```

Result:

```python
prefix = [1, 3, 6, 10]
```

Alternative using an extra zero:

```python
prefix = [0]

for num in nums:
    prefix.append(prefix[-1] + num)
```

Result:

```python
prefix = [0, 1, 3, 6, 10]
```

This second representation is especially useful because it removes the `left == 0` special case.

### Formula with extra zero

[
\boxed{sum(left,right)=prefix[right+1]-prefix[left]}
]

This is often the cleaner implementation.

---

## 5. Pattern 2: Range Sum Query

Problem:

Given an array, answer multiple queries asking for the sum between two indices.

Example:

```python
nums = [1, 2, 3, 4, 5]
```

Queries:

```text
left = 1, right = 3
left = 0, right = 2
```

Solution:

```python
class NumArray:

    def __init__(self, nums: list[int]):
        self.prefix = [0]

        for num in nums:
            self.prefix.append(self.prefix[-1] + num)

    def sumRange(self, left: int, right: int) -> int:
        return self.prefix[right + 1] - self.prefix[left]
```

Complexity:

```text
Preprocessing: O(n)
Each query:    O(1)
Space:         O(n)
```

LeetCode: **Range Sum Query - Immutable (303)**

---

## 6. Pattern 3: Prefix Sum + Hash Map

\<badge color="success">Very important pattern\</badge>

This is where Prefix Sum becomes extremely powerful.

Used in problems like:

- Subarray Sum Equals K
- Count subarrays with a given sum
- Longest subarray with a given sum
- Count subarrays with equal 0s and 1s

### Understand the mathematics first

Suppose:

```python
nums = [1, 2, 3, 4]
```

We want to find a subarray whose sum is `5`.

Let:

```text
prefix_sum = sum of elements from index 0 to current index
```

Suppose the current prefix sum is `8`.

If an earlier prefix sum was `3`, then:

```text
8 - 3 = 5
```

Therefore, the subarray between those two prefix positions has sum `5`.

### The important equation

[
\boxed{currentPrefix - previousPrefix = k}
]

Rearrange:

[
\boxed{previousPrefix = currentPrefix-k}
]

This gives us the key lookup:

```python
if prefix - k in hashmap:
```

That's the core of Prefix Sum + Hash Map.

---

## 7. Subarray Sum Equals K

LeetCode 560.

Problem:

Find the number of continuous subarrays whose sum equals `k`.

Example:

```python
nums = [1, 1, 1]
k = 2
```

Valid subarrays:

```text
[1, 1] → indices 0 to 1
[1, 1] → indices 1 to 2
```

Answer:

```text
2
```

### Code

```python
class Solution:
    def subarraySum(self, nums: list[int], k: int) -> int:

        mp = {0: 1}
        prefix = 0
        count = 0

        for num in nums:

            prefix += num

            if prefix - k in mp:
                count += mp[prefix - k]

            mp[prefix] = mp.get(prefix, 0) + 1

        return count
```

### Explanation

```python
mp = {0: 1}
```

Stores the frequency of previous prefix sums.

We initialize with `{0: 1}` because a subarray starting at index `0` may itself have sum `k`.

```python
prefix += num
```

Update the current prefix sum.

```python
if prefix - k in mp:
```

Check whether an earlier prefix sum exists that would make the current subarray sum equal to `k`.

```python
count += mp[prefix - k]
```

Add the number of previous occurrences.

```python
mp[prefix] = mp.get(prefix, 0) + 1
```

Store the current prefix sum for future elements.

### Complexity

```text
Time:  O(n)
Space: O(n)
```

**Important:** We store frequencies, not just whether a prefix sum exists, because the same prefix sum can occur multiple times.

---

## 8. Pattern 4: Longest Subarray With Sum K

Instead of counting subarrays, suppose the problem asks for the longest subarray whose sum is `k`.

The logic is similar, but we store the **first occurrence of each prefix sum**.

Why first occurrence?

Because an earlier index gives us a longer subarray.

### Code

```python
class Solution:
    def longestSubarray(self, nums: list[int], k: int) -> int:

        mp = {0: -1}
        prefix = 0
        ans = 0

        for i in range(len(nums)):

            prefix += nums[i]

            if prefix - k in mp:
                ans = max(ans, i - mp[prefix - k])

            if prefix not in mp:
                mp[prefix] = i

        return ans
```

### Important difference

| Problem asks for  | What to store                                                |
| ----------------- | ------------------------------------------------------------ |
| Count subarrays   | Prefix sum → frequency                                       |
| Longest subarray  | Prefix sum → first index                                     |
| Shortest subarray | Often needs a different technique, such as a monotonic deque |

---

## 9. Pattern 5: Prefix Sum + Two Pointers / Sliding Window

For arrays containing only positive numbers, some subarray-sum problems can be solved using a sliding window.

Example:

```python
nums = [1, 2, 3, 4, 5]
target = 9
```

Find a continuous subarray with sum `9`.

Use:

```python
left = 0
total = 0

for right in range(len(nums)):

    total += nums[right]

    while total > target:
        total -= nums[left]
        left += 1

    if total == target:
        return True

return False
```

Why does it work?

Because all numbers are positive:

- If sum is too large, shrink the window.
- If sum is too small, expand the window.

**Important:** This sliding-window logic is not generally valid for arrays containing negative numbers.

---

## 10. Pattern 6: Difference Array

Difference arrays are useful when a problem asks you to perform multiple range updates.

Example:

Initially:

```python
nums = [0, 0, 0, 0, 0]
```

Add `3` to every element from index `1` to `3`.

Instead of updating every element immediately:

```text
[0, 3, 3, 3, 0]
```

Use a difference array:

```python
diff = [0] * (len(nums) + 1)

diff[1] += 3
diff[4] -= 3
```

Then calculate the running prefix sum of `diff` to reconstruct the updated array.

General range update:

Add `x` from `left` to `right`:

```python
diff[left] += x
diff[right + 1] -= x
```

Reconstruct:

```python
total = 0
ans = []

for i in range(len(nums)):
    total += diff[i]
    ans.append(nums[i] + total)
```

This technique is useful when there are many range updates.

---

## 11. Pattern 7: 2D Prefix Sum

Prefix Sum also works on matrices.

Example:

```python
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]
```

A 2D prefix sum stores the sum of the rectangle from the top-left corner to each cell.

Formula:

[
P[i][j] = M[i][j]+P[i-1][j]+P[i][j-1]-P[i-1][j-1]
]

Why subtract the diagonal?

Because the top-left rectangle gets counted twice when adding the upper and left regions.

### Building a 2D Prefix Sum

Using an extra row and column of zeros:

```python
m, n = len(matrix), len(matrix[0])

prefix = [[0] * (n + 1) for _ in range(m + 1)]

for i in range(m):
    for j in range(n):

        prefix[i+1][j+1] = (
            matrix[i][j]
            + prefix[i][j+1]
            + prefix[i+1][j]
            - prefix[i][j]
        )
```

For a rectangle from `(r1, c1)` to `(r2, c2)`:

[
\begin{aligned}
sum ={}& P[r2+1][c2+1]\\
&-P[r1][c2+1]\\
&-P[r2+1][c1]\\
&+P[r1][c1]
\end{aligned}
]

This answers rectangle-sum queries in `O(1)` after preprocessing.

---

## 12. Pattern 8: Prefix Sum With Binary Array

Some problems ask for equal numbers of `0`s and `1`s.

Trick:

Convert:

```text
0 → -1
1 → +1
```

Now a subarray has equal zeros and ones if its sum is zero.

Example:

```python
nums = [0, 1, 0, 1]
```

Convert:

```text
[-1, 1, -1, 1]
```

Now the problem becomes:

```text
Find a subarray with sum = 0.
```

Use Prefix Sum + Hash Map.

This is a powerful transformation.

---

## 13. Pattern 9: Prefix Sum for Multiple Queries

Suppose you have an array and many queries.

Instead of recalculating sums for every query:

1. Build prefix sum once.
2. Answer each query using subtraction.

Without prefix sum:

```text
q queries × O(n) = O(qn)
```

With prefix sum:

```text
Build:   O(n)
Queries: O(1) each
Total:   O(n + q)
```

This is why prefix sums are useful when there are many range queries.

---

## 14. Prefix Sum Recognition Checklist

Look for these phrases:

```text
subarray
continuous subarray
range sum
sum between indices
number of subarrays
subarray equals k
longest subarray
equal number of 0s and 1s
multiple range queries
rectangle sum
range updates
```

Think:

| Problem clue                      | Technique                |
| --------------------------------- | ------------------------ |
| Range sum queries                 | Prefix Sum               |
| Count subarrays with sum K        | Prefix Sum + Hash Map    |
| Longest subarray with sum K       | Prefix Sum + first index |
| Positive numbers, target subarray | Sliding Window           |
| Many range updates                | Difference Array         |
| Matrix rectangle sum              | 2D Prefix Sum            |
| Equal 0s and 1s                   | Prefix Sum + Hash Map    |
| Multiple queries                  | Prefix Sum               |

---

## 15. Prefix Sum vs Sliding Window

Both can solve certain subarray problems, but their use cases differ.

| Prefix Sum                           | Sliding Window                                  |
| ------------------------------------ | ----------------------------------------------- |
| Can handle negative numbers          | Basic sum window usually needs positive numbers |
| Often uses an extra array or hashmap | Often uses O(1) extra space                     |
| Useful for range queries             | Useful for expandable/shrinkable windows        |
| Can count many subarrays             | Often finds a qualifying window                 |

Remember:

**Negative numbers present?** Prefix Sum + Hash Map is often a strong candidate.

**All positive numbers?** Sliding Window may be simpler for target-sum subarray problems.

---

## 16. Common Python Syntax

### Create prefix array

```python
prefix = []
total = 0

for num in nums:
    total += num
    prefix.append(total)
```

### Create prefix with leading zero

```python
prefix = [0]

for num in nums:
    prefix.append(prefix[-1] + num)
```

### Range sum

```python
prefix[right + 1] - prefix[left]
```

### Frequency map

```python
mp[x] = mp.get(x, 0) + 1
```

### Store first occurrence

```python
if x not in mp:
    mp[x] = i
```

### Check previous prefix

```python
if prefix - k in mp:
```

---

## 17. Common Mistakes

### Mistake 1: Wrong index

Wrong:

```python
prefix[right] - prefix[left]
```

This excludes the element at `left` in the standard prefix representation.

Correct:

```python
prefix[right + 1] - prefix[left]
```

when using a leading zero.

### Mistake 2: Forgetting `{0: 1}`

For counting subarrays with sum `k`, initialize:

```python
mp = {0: 1}
```

Otherwise, subarrays starting at index `0` may be missed.

### Mistake 3: Overwriting frequency

Wrong:

```python
mp[prefix] = 1
```

Correct:

```python
mp[prefix] = mp.get(prefix, 0) + 1
```

When counting subarrays, repeated prefix sums matter.

### Mistake 4: Updating the map too early

For the standard Subarray Sum Equals K algorithm:

1. Update current prefix.
2. Check `prefix - k`.
3. Add current prefix to the map.

This ordering prevents the current prefix from being used as its own previous prefix.

### Mistake 5: Using sliding window with negative values

The usual expand/shrink rule relies on positive numbers. Negative numbers can make the sum increase or decrease unpredictably.

---

## 18. Complexity

| Technique                   |     Time |    Extra Space |
| --------------------------- | -------: | -------------: |
| Build 1D prefix sum         |     O(n) |           O(n) |
| Range sum query             |     O(1) | O(1) per query |
| Subarray Sum Equals K       |     O(n) |           O(n) |
| Longest subarray with sum K |     O(n) |           O(n) |
| Sliding window              |     O(n) |           O(1) |
| Build 2D prefix sum         | O(m × n) |       O(m × n) |
| 2D rectangle query          |     O(1) | O(1) per query |

---

## 19. Brute Force → Prefix Sum

Suppose you want to calculate the sum of every possible subarray.

Brute force:

```python
for i in range(n):
    for j in range(i, n):

        total = 0

        for k in range(i, j + 1):
            total += nums[k]
```

Time complexity:

```text
O(n³)
```

With a running sum inside the two loops:

```python
for i in range(n):

    total = 0

    for j in range(i, n):

        total += nums[j]
```

Time complexity:

```text
O(n²)
```

With Prefix Sum, each subarray sum can be calculated in `O(1)`:

```python
prefix[right + 1] - prefix[left]
```

This reduces repeated calculations.

For problems asking for the number of subarrays with a target sum, Prefix Sum + Hash Map can often reduce the entire solution to `O(n)`.

---

## 20. LeetCode Problems to Practice

### Beginner

1. [1480. Running Sum of 1D Array](https://leetcode.com/problems/running-sum-of-1d-array/)
2. [303. Range Sum Query - Immutable](https://leetcode.com/problems/range-sum-query-immutable/)
3. [1732. Find the Highest Altitude](https://leetcode.com/problems/find-the-highest-altitude/)

### Intermediate

4. [724. Find Pivot Index](https://leetcode.com/problems/find-pivot-index/)
5. [560. Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/)
6. [525. Contiguous Array](https://leetcode.com/problems/contiguous-array/)
7. [238. Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/)

### Advanced

8. [1074. Number of Submatrices That Sum to Target](https://leetcode.com/problems/number-of-submatrices-that-sum-to-target/)
9. [304. Range Sum Query 2D - Immutable](https://leetcode.com/problems/range-sum-query-2d-immutable/)
10. [327. Count of Range Sum](https://leetcode.com/problems/count-of-range-sum/)

---

## 21. Final Cheat Sheet

```text
PREFIX SUM
    |
    |-- Running sum
    |      → prefix[i] = prefix[i-1] + nums[i]
    |
    |-- Range sum
    |      → prefix[r+1] - prefix[l]
    |
    |-- Count subarrays with sum K
    |      → Prefix Sum + Hash Map (frequency)
    |
    |-- Longest subarray with sum K
    |      → Prefix Sum + Hash Map (first index)
    |
    |-- Positive numbers + target sum
    |      → Sliding Window
    |
    |-- Multiple range updates
    |      → Difference Array
    |
    |-- Matrix rectangle sum
    |      → 2D Prefix Sum
    |
    |-- Equal 0s and 1s
           → Convert 0 to -1, then Prefix Sum
```

## 22. Final Mental Model

Prefix Sum is about **remembering previous cumulative sums** so you don't have to calculate them repeatedly.

The three most important formulas:

**1. Building prefix sum**

[
P[i+1]=P[i]+nums[i]
]

**2. Range sum**

[
sum(l,r)=P[r+1]-P[l]
]

**3. Target subarray**

[
previousPrefix=currentPrefix-k
]

Remember these three and you have the foundation of Prefix Sum problems.

> **Prefix Sum remembers the past. Hash Maps help find the right past. Together, they turn many subarray problems into O(n) solutions.**
