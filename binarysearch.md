# Binary Search in DSA

## 1. What is Binary Search?

Binary Search is an efficient searching algorithm that repeatedly divides a search space into two halves to find a target or determine an optimal answer.

**Prerequisite:** The search space must have a property that allows us to eliminate half of the remaining possibilities at each step. A sorted array is the classic example.

### Time and Space Complexity

| Complexity | Value |
|---|---|
| Best case | O(1) |
| Average case | O(log n) |
| Worst case | O(log n) |
| Iterative space | O(1) |
| Recursive space | O(log n) |

Why O(log n)?

The search space keeps halving:

`n → n/2 → n/4 → n/8 → ... → 1`

Number of divisions required is approximately `log₂(n)`.

---

## 2. Basic Binary Search

### When to use it

- Array is sorted.
- Need to find a particular element.
- Need to find an element's index.
- Need to reduce a search space by half.

### Standard template: Iterative

```python
def binarySearch(nums, target):
    l, r = 0, len(nums) - 1

    while l <= r:
        mid = (l + r) // 2

        if nums[mid] == target:
            return mid
        elif nums[mid] < target:
            l = mid + 1
        else:
            r = mid - 1

    return -1
```

### How it works

Example:

`nums = [1, 3, 5, 7, 9, 11, 13]`

`target = 9`

1. `l = 0`, `r = 6`, `mid = 3`, value = 7.
2. 7 is smaller than 9, so eliminate the left half.
3. `l = 4`, `r = 6`, `mid = 5`, value = 11.
4. 11 is greater than 9, so eliminate the right half.
5. `l = 4`, `r = 4`, `mid = 4`, value = 9.
6. Target found at index 4.

### Important conditions

- `while l <= r`: Use when searching within a closed interval `[l, r]`.
- `l = mid + 1`: Target must be on the right.
- `r = mid - 1`: Target must be on the left.
- `mid = (l + r) // 2`: Finds the middle index.

LeetCode: **704. Binary Search**

---

## 3. Binary Search Using Recursion

```python
def binarySearch(nums, l, r, target):
    if l > r:
        return -1

    mid = (l + r) // 2

    if nums[mid] == target:
        return mid
    elif nums[mid] < target:
        return binarySearch(nums, mid + 1, r, target)
    else:
        return binarySearch(nums, l, mid - 1, target)
```

Usage:

```python
binarySearch(nums, 0, len(nums)-1, target)
```

Iterative binary search is generally preferred because it uses O(1) auxiliary space.

---

## 4. Lower Bound

**Lower Bound = First index where the element is greater than or equal to the target.**

Example:

```python
nums = [1, 2, 2, 2, 4, 5]
target = 2
```

Lower bound = `1`, because index 1 is the first position containing a value >= 2.

If the target is absent, lower bound gives the insertion position that maintains sorted order.

### Python implementation

```python
def lowerBound(nums, target):
    l, r = 0, len(nums)

    while l < r:
        mid = (l + r) // 2

        if nums[mid] < target:
            l = mid + 1
        else:
            r = mid

    return l
```

Notice:
- `r = len(nums)` rather than `len(nums)-1`.
- `while l < r`, not `l <= r`.
- We do not return immediately when the target is found. We continue searching for the first valid position.

LeetCode: **35. Search Insert Position**

---

## 5. Upper Bound

**Upper Bound = First index where the element is strictly greater than the target.**

Example:

```python
nums = [1, 2, 2, 2, 4, 5]
target = 2
```

Upper bound = `4`, because index 4 contains the first element greater than 2.

### Python implementation

```python
def upperBound(nums, target):
    l, r = 0, len(nums)

    while l < r:
        mid = (l + r) // 2

        if nums[mid] <= target:
            l = mid + 1
        else:
            r = mid

    return l
```

### Lower Bound vs Upper Bound

| Concept | Condition |
|---|---|
| Lower Bound | First element >= target |
| Upper Bound | First element > target |
| First occurrence | Lower Bound, then verify |
| Last occurrence | Upper Bound - 1, then verify |
| Count of target | Upper Bound - Lower Bound |

---

## 6. First and Last Occurrence

Problem: Find the first and last positions of a target in a sorted array containing duplicates.

Example:

```python
nums = [1, 2, 2, 2, 3, 4]
target = 2
```

Output: `[1, 3]`

### Code

```python
def searchRange(nums, target):
    def lower():
        l, r = 0, len(nums)
        while l < r:
            mid = (l+r)//2
            if nums[mid] < target:
                l = mid+1
            else:
                r = mid
        return l

    def upper():
        l, r = 0, len(nums)
        while l < r:
            mid = (l+r)//2
            if nums[mid] <= target:
                l = mid+1
            else:
                r = mid
        return l

    first = lower()

    if first == len(nums) or nums[first] != target:
        return [-1, -1]

    return [first, upper()-1]
```

LeetCode: **34. Find First and Last Position of Element in Sorted Array**

---

## 7. Binary Search on Answer

This is one of the most important advanced patterns.

Sometimes the question does not ask you to search for an element. Instead, it asks you to find the minimum or maximum possible answer.

### How to recognize it

Look for phrases such as:

- Minimum possible maximum.
- Maximum possible minimum.
- Smallest capacity that works.
- Minimum time required.
- Maximum distance possible.
- Find the minimum speed.
- Find the largest feasible value.

### Core idea

Suppose we want the minimum value satisfying a condition.

If a value works, every larger value might also work.

This creates a monotonic search space:

`False False False True True True`

We binary-search for the first `True`.

### Template: Find minimum feasible answer

```python
def binarySearchAnswer(low, high):
    while low < high:
        mid = (low + high) // 2

        if isPossible(mid):
            high = mid
        else:
            low = mid + 1

    return low
```

### Template: Find maximum feasible answer

```python
def binarySearchAnswer(low, high):
    while low < high:
        mid = (low + high + 1) // 2

        if isPossible(mid):
            low = mid
        else:
            high = mid - 1

    return low
```

Notice the `+1` in the second midpoint formula. It prevents an infinite loop when `low` and `high` differ by 1.

---

## 8. Important Binary Search on Answer Problems

### A. Koko Eating Bananas (LeetCode 875)

Find the minimum eating speed required to finish all bananas within `h` hours.

Search space: `1` to `max(piles)`.

For a speed `k`, required hours:

```python
hours = sum((p+k-1)//k for p in piles)
```

If `hours <= h`, speed is feasible. Try a smaller speed.

```python
class Solution:
    def minEatingSpeed(self, piles, h):
        l, r = 1, max(piles)

        while l < r:
            mid = (l+r)//2
            hours = sum((p+mid-1)//mid for p in piles)

            if hours <= h:
                r = mid
            else:
                l = mid+1

        return l
```

### B. Capacity To Ship Packages Within D Days (LeetCode 1011)

Find the minimum ship capacity needed to ship all packages within `days`.

Search space:
- Minimum capacity = `max(weights)`.
- Maximum capacity = `sum(weights)`.

For each capacity, simulate how many days are required.

### C. Split Array Largest Sum (LeetCode 410)

Split an array into `k` non-empty continuous subarrays while minimizing the largest subarray sum.

Search over the possible largest sum.

### D. Magnetic Force Between Two Balls (LeetCode 1552)

Place balls so that the minimum distance between any two balls is maximized.

Search for the maximum feasible minimum distance.

### E. Aggressive Cows

A classic competitive programming problem.

Place cows in stalls while maximizing the minimum distance between any two cows.

Same pattern as Magnetic Force Between Two Balls.

---

## 9. Binary Search in Rotated Sorted Arrays

A sorted array can be rotated:

```python
nums = [4, 5, 6, 7, 0, 1, 2]
```

The array is no longer globally sorted, but at least one half around the midpoint is sorted.

### Search in Rotated Sorted Array

LeetCode: **33**

```python
class Solution:
    def search(self, nums, target):
        l, r = 0, len(nums)-1

        while l <= r:
            mid = (l+r)//2

            if nums[mid] == target:
                return mid

            if nums[l] <= nums[mid]:
                if nums[l] <= target < nums[mid]:
                    r = mid-1
                else:
                    l = mid+1
            else:
                if nums[mid] < target <= nums[r]:
                    l = mid+1
                else:
                    r = mid-1

        return -1
```

### Key observation

Check which half is sorted.

- If left half is sorted, check whether target lies inside it.
- Otherwise, the right half is sorted. Check whether target lies inside it.

If it does not, discard that half.

### Other problems

- 81. Search in Rotated Sorted Array II
- 153. Find Minimum in Rotated Sorted Array
- 154. Find Minimum in Rotated Sorted Array II

---

## 10. Find Minimum in Rotated Sorted Array

Example:

```python
nums = [3, 4, 5, 1, 2]
```

Output: `1`

```python
class Solution:
    def findMin(self, nums):
        l, r = 0, len(nums)-1

        while l < r:
            mid = (l+r)//2

            if nums[mid] > nums[r]:
                l = mid+1
            else:
                r = mid

        return nums[l]
```

Why compare with `nums[r]`?

- If `nums[mid] > nums[r]`, the minimum must be to the right of mid.
- Otherwise, the minimum is at mid or to its left.

---

## 11. Peak Element

A peak element is greater than its neighbouring elements.

Example:

```python
nums = [1, 2, 3, 1]
```

Output: `2`

LeetCode: **162. Find Peak Element**

```python
class Solution:
    def findPeakElement(self, nums):
        l, r = 0, len(nums)-1

        while l < r:
            mid = (l+r)//2

            if nums[mid] < nums[mid+1]:
                l = mid+1
            else:
                r = mid

        return l
```

### Intuition

- If the slope is rising, a peak exists to the right.
- If the slope is falling, a peak exists at mid or to the left.

We keep narrowing the search space until one index remains.

---

## 12. Binary Search in 2D Matrices

### Search a 2D Matrix (LeetCode 74)

The matrix has the property that:
- Each row is sorted.
- The first element of each row is greater than the last element of the previous row.

Treat the matrix as a flattened sorted array.

For `m` rows and `n` columns:

- Convert index to coordinates: `row = mid // n`, `col = mid % n`.
- Total elements = `m * n`.

```python
class Solution:
    def searchMatrix(self, matrix, target):
        m, n = len(matrix), len(matrix[0])
        l, r = 0, m*n-1

        while l <= r:
            mid = (l+r)//2
            val = matrix[mid//n][mid%n]

            if val == target:
                return True
            elif val < target:
                l = mid+1
            else:
                r = mid-1

        return False
```

Time complexity: O(log(m*n)).

For matrices where only rows and columns are individually sorted, a different staircase-search approach is often more appropriate.

---

## 13. Binary Search with Floating-Point Values

Binary search can also find approximate numerical answers, such as square roots.

Example: Find the square root of a number without using `sqrt()`.

```python
def mySqrt(x):
    l, r = 0, x

    while l <= r:
        mid = (l+r)//2

        if mid*mid == x:
            return mid
        elif mid*mid < x:
            l = mid+1
        else:
            r = mid-1

    return r
```

For a decimal approximation, use a fixed number of iterations or stop when the interval is sufficiently small.

---

## 14. Python's Built-in Binary Search

Python provides the `bisect` module.

```python
import bisect

nums = [1, 2, 2, 2, 4, 5]

bisect.bisect_left(nums, 2)   # 1
bisect.bisect_right(nums, 2)  # 4
```

| Function | Meaning |
|---|---|
| `bisect_left()` | Lower bound |
| `bisect_right()` | Upper bound |
| `insort()` | Insert while maintaining sorted order |

Searching takes O(log n). Inserting into a Python list still takes O(n) because elements may need to shift.

---

## 15. Common Binary Search Mistakes

1. Using `while l < r` when your closed-interval template requires `while l <= r`.
2. Forgetting `+1` or `-1` when updating boundaries.
3. Calculating `mid` incorrectly.
4. Getting stuck in an infinite loop when using the upper midpoint incorrectly.
5. Returning immediately when searching for the first occurrence.
6. Forgetting to verify a lower-bound result before treating it as a match.
7. Applying binary search without a monotonic property.
8. Using the wrong search boundaries in Binary Search on Answer.
9. Forgetting that duplicate elements may require special handling.
10. Confusing the minimum feasible answer with the maximum feasible answer.

---

## 16. Pattern Recognition Cheat Sheet

| Problem statement | Pattern |
|---|---|
| Find target in sorted array | Basic Binary Search |
| Find insertion position | Lower Bound |
| Find first occurrence | Lower Bound |
| Find last occurrence | Upper Bound - 1 |
| Count occurrences | Upper Bound - Lower Bound |
| Find minimum feasible value | First True |
| Find maximum feasible value | Last True |
| Rotated sorted array | Modified Binary Search |
| Find minimum in rotated array | Compare midpoint with right |
| Find peak element | Compare midpoint with next |
| Search sorted matrix | 2D Binary Search |
| Find square root | Numerical Binary Search |
| Minimize maximum | Binary Search on Answer |
| Maximize minimum | Binary Search on Answer |

---

## 17. LeetCode Practice Roadmap

### Beginner

1. 704 - Binary Search
2. 35 - Search Insert Position
3. 34 - Find First and Last Position
4. 69 - Sqrt(x)
5. 278 - First Bad Version
6. 367 - Valid Perfect Square

### Intermediate

7. 33 - Search in Rotated Sorted Array
8. 153 - Find Minimum in Rotated Sorted Array
9. 162 - Find Peak Element
10. 74 - Search a 2D Matrix
11. 875 - Koko Eating Bananas
12. 1011 - Capacity To Ship Packages Within D Days
13. 540 - Single Element in a Sorted Array
14. 981 - Time Based Key-Value Store

### Advanced

15. 4 - Median of Two Sorted Arrays
16. 410 - Split Array Largest Sum
17. 1552 - Magnetic Force Between Two Balls
18. 1283 - Find the Smallest Divisor Given a Threshold
19. 2187 - Minimum Time to Complete Trips
20. 240 - Search a 2D Matrix II

---

## 18. Final Mental Model

Before applying Binary Search, ask yourself:

1. What is my search space?
2. Is it sorted or monotonic?
3. What condition tells me to move left or right?
4. Am I searching for an exact value, first valid value, or last valid value?
5. Am I minimizing or maximizing an answer?

**The golden rule:**

Binary Search is not just about finding an element in a sorted array. It is about eliminating half of a search space using a reliable decision rule.

Master these three patterns first:

1. Basic Binary Search
2. Lower Bound and Upper Bound
3. Binary Search on Answer

These three form the foundation for most Binary Search problems on LeetCode.
