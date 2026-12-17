# Two Pointers: LeetCode Problem-Solving Notes

## 1. Core Idea

**Two Pointers** is a technique where we use **two variables to track positions** in an array or string instead of repeatedly scanning the same elements.

Usually:

```python
left = 0
right = len(nums) - 1
```

Then:

```python
while left < right:
    ...
```

The main goal is to reduce unnecessary work.

Instead of:

```text
O(n²)
```

we can often achieve:

```text
O(n)
```

---

# 2. The Basic Pattern

For an array:

```python
left = 0
right = len(nums) - 1

while left < right:

    # use nums[left] and nums[right]

    left += 1
    right -= 1
```

Visual:

```text
[ 1  2  3  4  5  6 ]
  ↑                 ↑
left              right
```

Move them toward each other:

```text
[ 1  2  3  4  5  6 ]
     ↑           ↑
   left        right
```

Then:

```text
[ 1  2  3  4  5  6 ]
        ↑   ↑
      left right
```

---

# 3. The Most Important Question

When you see a problem, ask:

> **Can I make progress by keeping track of two positions instead of checking every pair?**

If yes, Two Pointers may be useful.

Typical clues:

```text
sorted array
pair
two elements
opposite ends
left/right
remove duplicates
palindrome
reverse
target sum
closest sum
move elements
```

---

# 4. Pattern 1: Opposite-End Pointers

This is the classic Two Pointer pattern.

```python
left = 0
right = len(nums) - 1

while left < right:

    # compare nums[left] and nums[right]

    if something:
        left += 1
    else:
        right -= 1
```

Pointers start from opposite ends:

```text
[ 1  2  3  4  5 ]
  ↑           ↑
left        right
```

---

# 5. Example: Palindrome

Problem:

> Determine whether a string is a palindrome.

Example:

```text
"racecar"
```

Compare:

```text
r           r
 a         a
  c       c
   e
```

Use:

```python
left = 0
right = len(s) - 1

while left < right:

    if s[left] != s[right]:
        return False

    left += 1
    right -= 1

return True
```

### Why does this work?

We compare:

```text
first ↔ last
second ↔ second-last
third ↔ third-last
```

If any pair doesn't match:

```text
False
```

If every pair matches:

```text
True
```

### Complexity

```text
Time:  O(n)
Space: O(1)
```

---

# 6. Pattern 2: Two Sum on a Sorted Array

Suppose:

```python
nums = [1, 2, 3, 4, 6]
target = 6
```

Start:

```text
[1, 2, 3, 4, 6]
 ↑           ↑
 L           R
```

Calculate:

```text
1 + 6 = 7
```

Too large.

So move `right`:

```text
[1, 2, 3, 4, 6]
 ↑        ↑
 L        R
```

Now:

```text
1 + 4 = 5
```

Too small.

Move `left`:

```text
[1, 2, 3, 4, 6]
    ↑     ↑
    L     R
```

Now:

```text
2 + 4 = 6
```

Found it.

---

# 7. Why Do We Know Which Pointer to Move?

This is the most important part of Two Pointers.

For a **sorted ascending array**:

```text
left value ≤ right value
```

If:

```text
nums[left] + nums[right] > target
```

The sum is too large.

Moving `left` right would make the number larger or equal.

So that's useless.

Therefore:

```python
right -= 1
```

If:

```text
sum < target
```

we need a larger sum.

Move:

```python
left += 1
```

This is the fundamental reasoning behind sorted-array Two Pointers.

---

# 8. Two Sum II Template

```python
class Solution:
    def twoSum(self, numbers: list[int], target: int) -> list[int]:

        left = 0
        right = len(numbers) - 1

        while left < right:

            total = numbers[left] + numbers[right]

            if total == target:
                return [left + 1, right + 1]

            elif total < target:
                left += 1

            else:
                right -= 1
```

Because the array is sorted, we can eliminate many possibilities without checking them individually.

---

# 9. The Golden Rule for Sorted Arrays

Memorize this:

```text
sum < target
    ↓
move LEFT right
```

Because we need a larger value.

And:

```text
sum > target
    ↓
move RIGHT left
```

Because we need a smaller value.

So:

```text
Too small → left++

Too large → right--
```

🔥 This appears everywhere.

---

# 10. Pattern 3: Slow and Fast Pointers

Not all Two Pointer problems use opposite ends.

Another major pattern is:

```text
slow
fast
```

Both start from the beginning.

Example:

```text
[1, 2, 3, 4, 5]
 ↑
slow
 ↑
fast
```

Then:

```python
slow += 1
fast += 1
```

or:

```python
fast += 2
```

This is commonly called the **slow-fast pointer pattern**.

---

# 11. Pattern 4: Remove Duplicates

A classic example is:

> Remove duplicates from a sorted array.

Example:

```text
[1,1,2,2,3]
```

We want:

```text
[1,2,3,...]
```

Use:

```text
slow → position where next unique value goes
fast → scans the array
```

Visual:

```text
[1, 1, 2, 2, 3]
 ↑  ↑
 S  F
```

The `fast` pointer explores.

The `slow` pointer maintains the valid portion.

Template:

```python
slow = 0

for fast in range(1, len(nums)):

    if nums[fast] != nums[slow]:

        slow += 1
        nums[slow] = nums[fast]

return slow + 1
```

Mental model:

```text
fast = SEARCH
slow = STORE
```

This is extremely useful.

---

# 12. Pattern 5: Move Zeroes

Problem:

```text
[0,1,0,3,12]
```

Move zeroes to the end:

```text
[1,3,12,0,0]
```

Use:

```text
slow = position for next non-zero
fast = scans array
```

```python
slow = 0

for fast in range(len(nums)):

    if nums[fast] != 0:

        nums[slow], nums[fast] = nums[fast], nums[slow]

        slow += 1
```

Again:

```text
fast → SEARCH
slow → STORE
```

---

# 13. Pattern 6: Partitioning

Two pointers can divide an array based on a condition.

Example:

```text
move negative numbers to one side
move positive numbers to another side
move zeroes
separate even/odd
```

General idea:

```python
left = 0
right = len(nums) - 1

while left < right:

    if left element belongs on left:
        left += 1

    elif right element belongs on right:
        right -= 1

    else:
        # swap
        left += 1
        right -= 1
```

This is essentially **partitioning**.

---

# 14. Pattern 7: Opposite Pointers + Condition

Example:

> Find whether there are two numbers whose sum equals target.

General:

```python
left = 0
right = len(nums) - 1

while left < right:

    total = nums[left] + nums[right]

    if total == target:
        return True

    if total < target:
        left += 1
    else:
        right -= 1

return False
```

The key is not the code.

The key is:

> **Use the current values to decide which pointer can safely move.**

---

# 15. Pattern 8: 3Sum

Two Pointers become even more powerful in **3Sum**.

Problem:

```text
Find three numbers whose sum is 0.
```

Example:

```text
[-1, 0, 1, 2, -1, -4]
```

First:

```python
nums.sort()
```

becomes:

```text
[-4, -1, -1, 0, 1, 2]
```

Then fix one number:

```text
-4
```

and use Two Pointers for the remaining part.

```text
[-4, -1, -1, 0, 1, 2]
 ↑    ↑              ↑
 i   left           right
```

Calculate:

```text
nums[i] + nums[left] + nums[right]
```

Then:

```text
sum < 0 → left++

sum > 0 → right--

sum == 0 → found
```

This converts:

```text
O(n³)
```

brute force into:

```text
O(n²)
```

after sorting.

---

# 16. Why 3Sum Uses Two Pointers

Brute force:

```python
for i:
    for j:
        for k:
```

This is:

```text
O(n³)
```

Instead:

```python
for i:
    left = i + 1
    right = n - 1

    while left < right:
```

Now:

```text
O(n²)
```

The Two Pointer technique effectively replaces an entire nested loop.

🔥 That's one of its biggest powers.

---

# 17. Pattern 9: Container With Most Water

Another famous Two Pointer problem.

Example:

```text
[1,8,6,2,5,4,8,3,7]
```

Start:

```text
[1,8,6,2,5,4,8,3,7]
 ↑                       ↑
 L                       R
```

Area:

```text
width × minimum height
```

```python
area = (right - left) * min(height[left], height[right])
```

Then the important question:

> Which pointer should move?

Move the pointer with the **smaller height**.

Why?

The smaller height is limiting the area.

If you move the taller one, the limiting height doesn't improve, while width decreases.

So:

```python
if height[left] < height[right]:
    left += 1
else:
    right -= 1
```

---

# 18. Pattern 10: Comparing From Both Ends

Sometimes the problem simply asks you to compare elements from opposite sides.

Example:

```text
"abcba"
```

Use:

```python
left = 0
right = len(s) - 1

while left < right:

    if s[left] != s[right]:
        return False

    left += 1
    right -= 1

return True
```

Common applications:

```text
Palindrome
Reverse comparison
Symmetry
Matching ends
```

---

# 19. Two Pointers vs Hash Table

This is an important LeetCode decision.

Suppose:

```text
nums = [2,7,11,15]
target = 9
```

### Hash Map

Works on an unsorted array:

```text
O(n)
```

Store:

```text
value → index
```

### Two Pointers

Usually requires a **sorted array**:

```text
O(n)
```

after sorting, but sorting itself costs:

```text
O(n log n)
```

So:

```text
Unsorted + need original indices
→ Hash Map

Sorted + pair relationship
→ Two Pointers
```

---

# 20. The Two Major Two-Pointer Patterns

There are two patterns you should recognize immediately.

## Pattern A: Opposite Ends

```text
left →       ← right
```

Usually:

```python
left = 0
right = len(nums) - 1
```

Used for:

```text
Palindrome
Two Sum II
Container With Most Water
3Sum
Pair problems
Sorted arrays
```

---

## Pattern B: Same Direction

```text
slow →
fast →
```

Usually:

```python
slow = 0

for fast in range(len(nums)):
```

Used for:

```text
Remove duplicates
Move zeroes
Remove elements
Partitioning
Filtering
Compacting arrays
```

Mental model:

```text
fast = SEARCH
slow = STORE
```

---

# 21. How to Recognize Two Pointers

Look for these clues:

```text
sorted array
pair of elements
two numbers
from both ends
palindrome
remove duplicates
remove elements
move zeroes
partition
3Sum
closest pair
```

Especially when you see:

```text
"find two..."
"compare left and right..."
"sorted..."
"remove in-place..."
```

Think:

```text
TWO POINTERS
```

---

# 22. The Most Important Question

Don't blindly write:

```python
left = 0
right = n - 1
```

First ask:

> **What does each pointer represent?**

Examples:

### Palindrome

```text
left  = beginning
right = end
```

### Two Sum

```text
left  = smaller candidate
right = larger candidate
```

### Remove Duplicates

```text
slow = position for next unique value
fast = current element being examined
```

### Move Zeroes

```text
slow = next position for non-zero
fast = current element
```

Understanding the pointer's **role** is more important than memorizing the syntax.

---

# 23. Common Mistakes

### Mistake 1: Moving the wrong pointer

For sorted Two Sum:

```text
sum < target
```

Don't move `right`.

You need a bigger value:

```python
left += 1
```

For:

```text
sum > target
```

use:

```python
right -= 1
```

---

### Mistake 2: Wrong loop condition

Usually:

```python
while left < right:
```

not:

```python
while left <= right:
```

For pair problems, when:

```text
left == right
```

you are using the same element twice.

---

### Mistake 3: Forgetting sorting

Two Pointers based on:

```text
sum < target
sum > target
```

usually depends on sorted order.

Without sorting:

```text
[7,2,9,1]
```

you cannot safely conclude which pointer to move.

---

### Mistake 4: Confusing pointer roles

Don't assume:

```text
left = answer
right = answer
```

Define what each pointer represents before coding.

---

# 24. Complexity

Typical Two Pointer solution:

```text
Time:  O(n)
Space: O(1)
```

For example:

```python
while left < right:
```

Each pointer generally moves only forward or inward.

Therefore, even though there is a loop inside the algorithm, the total number of pointer movements is approximately `O(n)`.

---

# 25. Two Pointers Cheat Sheet

```text
┌─────────────────────────────────────────┐
│         TWO POINTERS CHEAT SHEET        │
├─────────────────────────────────────────┤
│ Opposite ends                           │
│ left=0, right=n-1                       │
│                                         │
│ → Palindrome                            │
│ → Two Sum II                            │
│ → Container With Most Water             │
│ → 3Sum                                   │
│ → Pair problems                          │
│                                         │
│ Same direction                          │
│ slow → fast                             │
│                                         │
│ → Remove duplicates                      │
│ → Move zeroes                            │
│ → Remove elements                        │
│ → Partitioning                           │
└─────────────────────────────────────────┘
```

---

# 26. Decision Tree

```text
              ARRAY / STRING
                    ↓
        Can two positions help?
                    ↓
                  YES
                    ↓
          ┌─────────┴─────────┐
          ↓                   ↓
    Opposite ends?      Same direction?
          ↓                   ↓
        YES                  YES
          ↓                   ↓
   left + right          slow + fast
          ↓                   ↓
   Pair / palindrome     Search + store
          ↓                   ↓
   Sorted pair problems  Remove/filter
```

For sorted pair problems:

```text
sum < target → left++

sum > target → right--

sum == target → found
```

---

# 27. Brute Force → Two Pointers

This is one of the most useful transformations.

Suppose you write:

```python
for i in range(n):
    for j in range(i + 1, n):
        if nums[i] + nums[j] == target:
            ...
```

That's:

```text
O(n²)
```

Ask:

> Is the array sorted?

If yes, you may be able to replace the nested loops with:

```python
left = 0
right = n - 1

while left < right:

    total = nums[left] + nums[right]

    if total == target:
        ...
    elif total < target:
        left += 1
    else:
        right -= 1
```

Now:

```text
O(n)
```

This is the key optimization mindset.

---

# 28. Final Mental Model

Two Pointers is basically:

> **Use two positions to eliminate unnecessary possibilities.**

### Opposite ends:

```text
LEFT  →       ←  RIGHT
```

Think:

```text
Compare
Decide
Move one pointer
```

### Same direction:

```text
SLOW →
FAST →
```

Think:

```text
FAST = SEARCH
SLOW = STORE
```

### Sorted pair:

```text
Too small → LEFT moves right
Too large → RIGHT moves left
```

### Most important rule:

> **Don't move a pointer randomly. Move it because the current information proves that an entire set of possibilities can be discarded.**

That is the real power of Two Pointers. 🧠⚡

## Quick Recall

```text
Palindrome
    → left + right

Sorted Two Sum
    → left + right

3Sum
    → fix one + left + right

Container With Most Water
    → left + right

Remove Duplicates
    → slow + fast

Move Zeroes
    → slow + fast

Remove Elements
    → slow + fast

Partition
    → left + right
```
