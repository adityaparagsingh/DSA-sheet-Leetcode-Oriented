# Sliding Window in DSA

## 1. What is Sliding Window?

Sliding Window is an algorithmic technique used to process a continuous (contiguous) portion of an array or string by maintaining a window and moving it across the input.

Instead of recalculating everything for every subarray, we update the window by:
- Adding new elements when the window expands.
- Removing old elements when the window shrinks.

**Main objective:** Reduce unnecessary repeated calculations.

### Time Complexity

| Approach | Complexity |
|---|---|
| Brute force | Usually O(n²) |
| Sliding Window | Usually O(n) |
| Space | O(1) to O(n), depending on the problem |

---

## 2. Understanding the Window

Consider:

```python
nums = [2, 1, 5, 1, 3, 2]
k = 3
```

Find the maximum sum of any subarray of size 3.

Windows:

```text
[2, 1, 5]  1, 3, 2  → sum = 8
 2, [1, 5, 1] 3, 2  → sum = 7
 2, 1, [5, 1, 3] 2  → sum = 9
 2, 1, 5, [1, 3, 2] → sum = 6
```

Answer = `9`.

Instead of calculating every window from scratch, subtract the outgoing element and add the incoming element.

```python
new_sum = old_sum - outgoing + incoming
```

This is the fundamental idea.

---

# 3. Types of Sliding Window

There are two major types:

1. Fixed Size Sliding Window
2. Variable Size Sliding Window

A third useful category is frequency-based sliding windows, which commonly use dictionaries or Counters.

---

# 4. Fixed Size Sliding Window

The window size `k` remains constant throughout the process.

### When to use it

Look for:
- Maximum sum of a subarray of size K.
- Minimum sum of K consecutive elements.
- Average of every K consecutive elements.
- Maximum number of vowels in a substring of length K.

### General Template

```python
l = 0
window = 0

for r in range(len(nums)):
    window += nums[r]

    if r-l+1 == k:
        # Process current window

        window -= nums[l]
        l += 1
```

### Example 1: Maximum Sum of Subarray of Size K

```python
nums = [2, 1, 5, 1, 3, 2]
k = 3
```

```python
class Solution:
    def maxSum(self, nums, k):
        l = 0
        total = 0
        ans = 0

        for r in range(len(nums)):
            total += nums[r]

            if r-l+1 == k:
                ans = max(ans, total)
                total -= nums[l]
                l += 1

        return ans
```

Output: `9`

Time: O(n)

Space: O(1)

### Example 2: Maximum Number of Vowels in a Substring of Given Length

LeetCode 1456.

```python
class Solution:
    def maxVowels(self, s, k):
        vowels = set("aeiou")
        l = 0
        count = ans = 0

        for r in range(len(s)):
            if s[r] in vowels:
                count += 1

            if r-l+1 > k:
                if s[l] in vowels:
                    count -= 1
                l += 1

            ans = max(ans, count)

        return ans
```

Time: O(n)

Space: O(1)

---

# 5. Variable Size Sliding Window

Here, the window size changes dynamically depending on a condition.

We:
1. Expand the window by moving `r`.
2. Update the window's information.
3. Shrink the window by moving `l` while the condition is violated.
4. Update the answer when the window is valid.

### General Template

```python
l = 0

for r in range(len(nums)):
    # Add nums[r] to window

    while condition_is_invalid:
        # Remove nums[l] from window
        l += 1

    # Update answer
```

**Important:** The exact position of answer updates depends on whether the problem asks for the longest or shortest valid window.

---

## 6. Longest Subarray With Sum At Most K

For non-negative numbers, find the longest subarray whose sum is at most K.

Example:

```python
nums = [2, 1, 3, 1, 1, 1, 2]
k = 5
```

```python
class Solution:
    def longestSubarray(self, nums, k):
        l = 0
        total = 0
        ans = 0

        for r in range(len(nums)):
            total += nums[r]

            while total > k:
                total -= nums[l]
                l += 1

            ans = max(ans, r-l+1)

        return ans
```

Time: O(n)

Space: O(1)

**Important:** This standard sum-based shrinking technique relies on non-negative numbers. Negative numbers can break its monotonic behavior.

---

## 7. Longest Substring Without Repeating Characters

LeetCode 3.

Find the longest substring containing no repeated characters.

Example:

```python
s = "abcabcbb"
```

Output: `3`

The longest valid substring is `"abc"`.

### Approach: Set + Sliding Window

```python
class Solution:
    def lengthOfLongestSubstring(self, s):
        seen = set()
        l = 0
        ans = 0

        for r in range(len(s)):
            while s[r] in seen:
                seen.remove(s[l])
                l += 1

            seen.add(s[r])
            ans = max(ans, r-l+1)

        return ans
```

### Intuition

- `r` expands the window.
- If a duplicate appears, shrink from the left.
- Continue until the window contains unique characters.
- Update the maximum length.

Time: O(n)

Space: O(min(n, alphabet size))

---

# 8. Frequency-Based Sliding Window

This pattern combines:
- Sliding Window
- HashMap / Dictionary
- Counter

Use it when the question involves character frequencies, anagrams, or matching patterns.

### Example: Find All Anagrams in a String

LeetCode 438.

Given two strings `s` and `p`, find all starting indices of anagrams of `p` in `s`.

Example:

```python
s = "cbaebabacd"
p = "abc"
```

Output:

```python
[0, 6]
```

### Code

```python
from collections import Counter

class Solution:
    def findAnagrams(self, s, p):
        need = Counter(p)
        window = Counter()
        ans = []
        k = len(p)
        l = 0

        for r in range(len(s)):
            window[s[r]] += 1

            if r-l+1 > k:
                window[s[l]] -= 1

                if window[s[l]] == 0:
                    del window[s[l]]

                l += 1

            if window == need:
                ans.append(l)

        return ans
```

Time: O(n × alphabet size) in the worst case for Counter comparisons, where the alphabet size is bounded by the character set. For a fixed alphabet, this is effectively O(n).

---

# 9. Minimum Window Substring

LeetCode 76.

Find the smallest substring of `s` that contains every character of `t`, including required frequencies.

Example:

```python
s = "ADOBECODEBANC"
t = "ABC"
```

Output:

```python
"BANC"
```

### Code

```python
from collections import Counter

class Solution:
    def minWindow(self, s, t):
        if not t or not s:
            return ""

        need = Counter(t)
        window = {}
        have = 0
        required = len(need)

        l = 0
        ans = ""
        min_len = float('inf')

        for r in range(len(s)):
            char = s[r]
            window[char] = window.get(char, 0) + 1

            if char in need and window[char] == need[char]:
                have += 1

            while have == required:
                if r-l+1 < min_len:
                    min_len = r-l+1
                    ans = s[l:r+1]

                left = s[l]
                window[left] -= 1

                if left in need and window[left] < need[left]:
                    have -= 1

                l += 1

        return ans
```

### Intuition

- Expand until all required characters are present.
- Shrink from the left while the window remains valid.
- Record the smallest valid window.
- Continue until no valid window remains.

This is a classic **expand → validate → shrink → update** pattern.

---

# 10. Sliding Window + At Most K

A very important trick:

Sometimes a problem asks for exactly K distinct elements or exactly K occurrences.

We can use:

**Exactly K = At Most K - At Most (K-1)**

For example, LeetCode 992: Subarrays with K Different Integers.

### At Most K Distinct Elements

```python
def atMostK(nums, k):
    l = 0
    count = {}
    ans = 0

    for r in range(len(nums)):
        count[nums[r]] = count.get(nums[r], 0) + 1

        while len(count) > k:
            count[nums[l]] -= 1

            if count[nums[l]] == 0:
                del count[nums[l]]

            l += 1

        ans += r-l+1

    return ans
```

### Exactly K Distinct Elements

```python
def subarraysWithKDistinct(nums, k):
    return atMostK(nums, k) - atMostK(nums, k-1)
```

Why `ans += r-l+1`?

When the window `[l, r]` is valid, every subarray ending at `r` and starting between `l` and `r` is also valid.

There are exactly `r-l+1` such subarrays.

---

# 11. Sliding Window + Monotonic Deque

This pattern is used when we need the maximum or minimum element inside every moving window.

### Example: Sliding Window Maximum

LeetCode 239.

```python
from collections import deque

class Solution:
    def maxSlidingWindow(self, nums, k):
        q = deque()
        ans = []

        for r in range(len(nums)):
            while q and q[0] <= r-k:
                q.popleft()

            while q and nums[q[-1]] < nums[r]:
                q.pop()

            q.append(r)

            if r >= k-1:
                ans.append(nums[q[0]])

        return ans
```

### Intuition

- Store indices, not values.
- Remove expired indices from the front.
- Remove smaller elements from the back.
- The front always stores the index of the maximum element.

Time: O(n)

Space: O(k)

Each index enters and leaves the deque at most once.

---

# 12. Sliding Window vs Two Pointers

| Sliding Window | Two Pointers |
|---|---|
| Maintains a continuous window | Uses two indices for a relationship |
| Usually works on contiguous subarrays/substrings | Can work on sorted arrays, linked lists, strings, etc. |
| Often expands and shrinks a window | Pointers may move independently |
| Example: Longest substring without repeats | Example: Two Sum II |

**Remember:** Sliding Window is a specialized form of the Two Pointers technique.

---

# 13. Sliding Window vs Prefix Sum

| Sliding Window | Prefix Sum |
|---|---|
| Maintains a moving range | Stores cumulative sums |
| Useful for contiguous windows | Useful for range-sum queries |
| Often O(n) | Preprocessing O(n), range query O(1) |
| Commonly relies on monotonic conditions for variable windows | Works with negative and positive values |

For example:
- Positive numbers + longest subarray under a sum limit: Sliding Window.
- Arbitrary positive and negative numbers + subarray sum K: Prefix Sum + HashMap.

---

# 14. Common Mistakes

1. Forgetting to remove the outgoing element.
2. Moving `l` before updating the answer.
3. Using `if` instead of `while` when the window may need multiple removals.
4. Confusing `r-l+1` with `r-l`.
5. Using variable-size sum windows with negative numbers without proving correctness.
6. Forgetting to remove zero-frequency keys from a dictionary when counting distinct elements.
7. Storing values instead of indices in a monotonic deque when expiration depends on position.
8. Updating the answer before the window becomes valid.
9. Forgetting to handle empty strings or arrays.
10. Confusing fixed-size and variable-size templates.

---

# 15. Pattern Recognition Cheat Sheet

| Problem clue | Pattern |
|---|---|
| Subarray of size K | Fixed Window |
| Maximum sum of K consecutive elements | Fixed Window |
| Maximum vowels in substring of size K | Fixed Window |
| Longest substring without duplicates | Variable Window + Set |
| Longest subarray satisfying a condition | Variable Window |
| Minimum length subarray satisfying a condition | Expand + Shrink |
| Character frequency matching | Window + HashMap |
| Find all anagrams | Fixed Window + Counter |
| Minimum window containing characters | Variable Window + Counter |
| Exactly K distinct elements | At Most K - At Most K-1 |
| Maximum in every window | Monotonic Deque |
| Count valid subarrays ending at each index | Add `r-l+1` |

---

# 16. LeetCode Practice Roadmap

## Beginner

1. 643 - Maximum Average Subarray I
2. 1456 - Maximum Number of Vowels in a Substring of Given Length
3. 121 - Best Time to Buy and Sell Stock
4. 3 - Longest Substring Without Repeating Characters
5. 209 - Minimum Size Subarray Sum

## Intermediate

6. 567 - Permutation in String
7. 438 - Find All Anagrams in a String
8. 1004 - Max Consecutive Ones III
9. 904 - Fruit Into Baskets
10. 424 - Longest Repeating Character Replacement
11. 713 - Subarray Product Less Than K
12. 239 - Sliding Window Maximum

## Advanced

13. 76 - Minimum Window Substring
14. 992 - Subarrays with K Different Integers
15. 1248 - Count Number of Nice Subarrays
16. 930 - Binary Subarrays With Sum
17. 1493 - Longest Subarray of 1's After Deleting One Element
18. 2302 - Count Subarrays With Score Less Than K

---

# 17. Final Sliding Window Checklist

Before solving a problem, ask:

1. Am I dealing with a contiguous subarray or substring?
2. Is the window size fixed or variable?
3. What information must I maintain inside the window?
4. When should I expand the window?
5. When should I shrink the window?
6. Should I update the answer before or after shrinking?
7. Can the window condition be maintained efficiently?

## The Golden Rule

**Expand → Maintain → Shrink → Update**

- Fixed window: Maintain a constant size.
- Variable window: Maintain a valid condition.
- Frequency window: Maintain character or element counts.
- Monotonic deque: Maintain the maximum or minimum efficiently.

Master these patterns and you'll recognize Sliding Window problems much faster.
