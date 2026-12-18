# Hash Tables & Hashing

## 1. Core Idea

A **Hash Table** stores data in a way that allows very fast lookup.

In Python, the two main hash-table structures are:

```python
dict
set
```

Average-case operations are approximately:

```text
Insert   → O(1)
Search   → O(1)
Delete   → O(1)
```

The main advantage is:

> **Convert repeated searching into fast lookup.**

---

# 2. Set vs Dictionary

## Set

Use a `set` when you only care about **whether something exists**.

```python
seen = set()

seen.add(5)

if 5 in seen:
    print("Found")
```

Think:

```text
SET → "Have I seen this?"
```

Typical problems:

- Contains Duplicate
- Longest Consecutive Sequence
- Happy Number
- Duplicate detection

---

## Dictionary

Use a `dict` when you want to store **information associated with a key**.

```python
mp = {}

mp[5] = 10
```

Think:

```text
DICT → "What information do I know about this?"
```

Examples:

```text
number → frequency
number → index
character → frequency
value → previous occurrence
key → list of values
```

---

# 3. The Most Important Question

When solving a hash-table problem, ask:

> **"What information do I wish I could instantly look up?"**

That information usually becomes the key in your hash table.

Example:

```text
Problem:
Find two numbers whose sum is target.

Current number = 7
Target = 10

What do I need?
10 - 7 = 3

Question:
Have I seen 3 before?
```

So:

```python
if 3 in mp:
```

This is the fundamental hash-table mindset.

---

# 4. Pattern 1: Existence / Seen Before

### Recognition

If the problem asks:

- Is there a duplicate?
- Have I seen this before?
- Does this value exist?
- Is this element repeated?
- Is this unique?

Think:

```python
set()
```

### Example

```python
seen = set()

for num in nums:

    if num in seen:
        return True

    seen.add(num)

return False
```

### Mental model

```text
Current value
      ↓
Have I seen it?
      ↓
YES → problem condition satisfied
NO  → add it
```

---

# 5. Pattern 2: Frequency Counting

### Recognition

If the problem asks:

- How many times?
- Frequency?
- Occurrences?
- Most frequent?
- Unique character?
- Count duplicates?

Think:

```python
dict
```

or:

```python
Counter
```

### Manual dictionary

```python
freq = {}

for num in nums:

    if num not in freq:
        freq[num] = 1
    else:
        freq[num] += 1
```

Example:

```python
nums = [1, 2, 2, 3, 3, 3]
```

Result:

```text
1 → 1
2 → 2
3 → 3
```

### Using Counter

```python
from collections import Counter

freq = Counter(nums)
```

---

# 6. Pattern 3: Value → Index

Sometimes you need to know **where** a value appeared.

Store:

```python
mp[value] = index
```

Example:

```python
mp = {}

for i, num in enumerate(nums):
    mp[num] = i
```

For:

```text
nums = [5, 8, 2]
```

Map:

```text
5 → 0
8 → 1
2 → 2
```

### Recognition

Look for:

- index
- position
- previous occurrence
- distance
- nearest duplicate

---

# 7. Pattern 4: Two Sum / Complement

This is one of the most important hash-table patterns.

Suppose:

```text
nums = [2, 7, 11, 15]
target = 9
```

For every number:

```text
needed = target - current
```

For `2`:

```text
needed = 9 - 2
       = 7
```

Ask:

```text
Have I seen 7?
```

Use a hash table.

```python
mp = {}

for i in range(len(nums)):

    needed = target - nums[i]

    if needed in mp:
        return [mp[needed], i]

    mp[nums[i]] = i
```

### Pattern

```text
Current
   ↓
Calculate what is needed
   ↓
Look for needed value in HashMap
   ↓
Found → answer
Not found → store current
```

### General formula

```python
needed = target - current
```

Whenever you see:

> Find two values satisfying some mathematical condition

think about **complements**.

---

# 8. Pattern 5: Last Seen Index

Sometimes the question is:

> When did I last see this value?

Use:

```python
mp[value] = index
```

Example:

```python
mp = {}

for i, num in enumerate(nums):

    if num in mp:
        previous_index = mp[num]

    mp[num] = i
```

For:

```text
[5, 2, 5, 7]
```

The map changes:

```text
5 → 0
2 → 1

5 appears again
previous index = 0

5 → 2
```

Useful for:

- Duplicate distance
- Longest substring
- Previous occurrence
- Nearest occurrence

---

# 9. Pattern 6: Grouping

A dictionary can also group multiple values under the same key.

General pattern:

```python
mp[key].append(value)
```

Example:

```python
mp = {}

for word in words:

    key = some_property(word)

    if key not in mp:
        mp[key] = []

    mp[key].append(word)
```

---

# 10. Group Anagrams

Example:

```text
eat
tea
ate
tan
nat
```

Words that are anagrams should belong to the same group.

Find a common key.

```python
key = ''.join(sorted(word))
```

Then:

```text
eat → aet
tea → aet
ate → aet

tan → ant
nat → ant
```

So:

```python
mp["aet"] = ["eat", "tea", "ate"]
mp["ant"] = ["tan", "nat"]
```

Code:

```python
mp = {}

for word in words:

    key = ''.join(sorted(word))

    if key not in mp:
        mp[key] = []

    mp[key].append(word)
```

### Important idea

The key doesn't have to be the original value.

It can be a **signature** representing some property.

```text
OBJECT
  ↓
PROPERTY / SIGNATURE
  ↓
HASH TABLE KEY
```

---

# 11. Pattern 7: Prefix Sum + HashMap

This is an extremely important combination.

Used when the problem involves:

- Subarrays
- Target sum
- Number of subarrays
- Zero-sum subarrays
- Continuous ranges

Suppose:

```text
nums = [1, 2, 3]
```

Prefix sums:

```text
1
3
6
```

Suppose:

```text
target = 3
```

Current prefix:

```text
6
```

We ask:

```text
current - target
= 6 - 3
= 3
```

If prefix sum `3` appeared earlier, then the elements between those two positions have sum `3`.

So the pattern becomes:

```python
prefix += nums[i]

if prefix - target in mp:
    ...
```

---

# 12. Why Prefix Sum + HashMap Works

Suppose:

```text
prefix[i] = sum from 0 to i
prefix[j] = sum from 0 to j
```

Then:

```text
prefix[j] - prefix[i]
```

gives the sum between them.

Therefore, if:

```text
prefix[j] - prefix[i] = target
```

then:

```text
prefix[i] = prefix[j] - target
```

So instead of searching for every possible starting point, we simply check the hash table.

---

# 13. Pattern 8: HashSet + Mathematical Relationship

Sometimes you need to know whether a **related value** exists.

Example:

```text
Does num + 1 exist?
Does num - 1 exist?
Does target - num exist?
```

Convert the array to a set:

```python
seen = set(nums)
```

Then:

```python
if num + 1 in seen:
```

or:

```python
if num - 1 in seen:
```

Because lookup is approximately `O(1)`.

---

# 14. Longest Consecutive Sequence

Example:

```text
[100, 4, 200, 1, 3, 2]
```

Set:

```python
seen = set(nums)
```

Now check whether a number is the **start** of a sequence.

A number starts a sequence if:

```python
num - 1 not in seen
```

For:

```text
1
```

`0` does not exist.

Therefore `1` is a starting point.

Then:

```python
current = 1

while current + 1 in seen:
    current += 1
```

We get:

```text
1 → 2 → 3 → 4
```

Length:

```text
4
```

### Important pattern

```text
Find starting point
        ↓
Check related values
        ↓
Continue while they exist
```

---

# 15. Pattern 9: Frequency + Condition

Sometimes frequency is calculated first, then used to solve the problem.

Example:

```python
freq = Counter(nums)
```

Then:

```python
for num, count in freq.items():
    ...
```

This is useful when the problem asks:

- Most frequent element
- Elements appearing exactly K times
- Frequency comparison
- Majority element
- Top K elements

---

# 16. Pattern 10: Character Hashing

Hash tables aren't only for numbers.

You can hash:

```text
characters
strings
tuples
```

Example:

```python
freq = {}

for char in s:

    if char not in freq:
        freq[char] = 1
    else:
        freq[char] += 1
```

For:

```text
"hello"
```

Result:

```text
h → 1
e → 1
l → 2
o → 1
```

---

# 17. Useful Python Hashing Syntax

## Set

```python
seen = set()
```

Add:

```python
seen.add(x)
```

Check:

```python
if x in seen:
```

Remove:

```python
seen.remove(x)
```

---

## Dictionary

Create:

```python
mp = {}
```

Insert:

```python
mp[key] = value
```

Check:

```python
if key in mp:
```

Get:

```python
mp[key]
```

Delete:

```python
del mp[key]
```

---

## Dictionary `.get()`

Instead of:

```python
if num not in freq:
    freq[num] = 1
else:
    freq[num] += 1
```

You can write:

```python
freq[num] = freq.get(num, 0) + 1
```

Meaning:

```text
If num exists → get its value
If it doesn't → use 0
Then add 1
```

---

# 18. `Counter`

Python provides:

```python
from collections import Counter
```

Example:

```python
nums = [1, 1, 2, 2, 2, 3]

freq = Counter(nums)
```

Result:

```text
1 → 2
2 → 3
3 → 1
```

Useful methods:

```python
freq.most_common()
freq.most_common(2)
```

---

# 19. Tuple as a Hash Key

Tuples can be dictionary keys because they are hashable.

Example:

```python
mp = {}

key = (1, 2)

mp[key] = 5
```

This is useful for:

- Pair tracking
- Coordinates
- Graph problems
- Grid problems
- Frequency of pairs

Example:

```python
freq[(x, y)] += 1
```

---

# 20. The Brute Force → Hashing Transformation

This is perhaps the **most important skill**.

Suppose you write:

```python
for i in range(n):

    for j in range(n):

        if nums[i] == nums[j]:
            ...
```

Ask:

> Why am I using the second loop?

Usually:

> I'm searching for something.

Then replace the search with a hash lookup.

Instead of:

```text
Search entire array
```

use:

```text
HashMap / HashSet lookup
```

---

# 21. Example: Contains Duplicate

### Brute force

```python
for i in range(len(nums)):

    for j in range(i + 1, len(nums)):

        if nums[i] == nums[j]:
            return True
```

Complexity:

```text
O(n²)
```

### HashSet

```python
seen = set()

for num in nums:

    if num in seen:
        return True

    seen.add(num)

return False
```

Complexity:

```text
O(n)
```

---

# 22. Example: Two Sum

### Brute force

```python
for i in range(n):

    for j in range(i + 1, n):

        if nums[i] + nums[j] == target:
            return [i, j]
```

Complexity:

```text
O(n²)
```

### HashMap

Transform:

```text
nums[i] + nums[j] = target
```

into:

```text
nums[j] = target - nums[i]
```

Then:

```python
needed = target - nums[i]
```

Check:

```python
if needed in mp:
```

Complexity:

```text
O(n)
```

---

# 23. Hash Table Problem Recognition Cheat Sheet

```text
PROBLEM LANGUAGE
        ↓
WHAT TO THINK

"Have I seen this?"
        ↓
SET

"Is there a duplicate?"
        ↓
SET

"How many times?"
        ↓
DICT / COUNTER

"Most frequent?"
        ↓
COUNTER / DICT

"Where did I see it?"
        ↓
DICT → value:index

"Last occurrence?"
        ↓
DICT → value:last_index

"Find two values..."
        ↓
COMPLEMENT + HASHMAP

"Find target sum subarray"
        ↓
PREFIX SUM + HASHMAP

"Group similar things"
        ↓
KEY / SIGNATURE + DICT

"Does x + 1 exist?"
        ↓
SET

"Does x - 1 exist?"
        ↓
SET

"Previous prefix sum?"
        ↓
PREFIX SUM + HASHMAP
```

---

# 24. The Hash Table Decision Tree

When you open a new LeetCode problem:

### Step 1

Ask:

> **Am I repeatedly searching for something?**

If NO:

Don't force hashing.

If YES:

Continue.

### Step 2

Ask:

> **Do I only need existence?**

Yes:

```python
set()
```

### Step 3

Ask:

> **Do I need additional information?**

Yes:

```python
dict
```

### Step 4

Ask what information:

```text
Count?
    → value:frequency

Index?
    → value:index

Previous position?
    → value:last_index

Group?
    → key:list

Complement?
    → needed value

Prefix sum?
    → prefix_sum:information
```

---

# 25. Common Mistakes

## Mistake 1: Using a list for repeated lookup

Bad:

```python
seen = []

if x in seen:
```

For large data, lookup is `O(n)`.

Better:

```python
seen = set()
```

Average lookup:

```text
O(1)
```

---

## Mistake 2: Using a dictionary when a set is enough

If you only need:

```text
Does x exist?
```

Use:

```python
set()
```

Don't unnecessarily create:

```python
{x: True}
```

---

## Mistake 3: Storing the wrong information

Always ask:

> What will I need later?

For Two Sum:

Wrong:

```python
mp[num] = num
```

Usually you need the index:

```python
mp[num] = i
```

---

## Mistake 4: Checking before storing vs storing before checking

This matters.

For Two Sum:

```python
if needed in mp:
    ...
mp[num] = i
```

Check first.

Why?

Because you don't want to use the **same element twice**.

---

# 26. Hash Table Complexity

Average case:

```text
Search → O(1)
Insert → O(1)
Delete → O(1)
```

Worst case can degrade because of hash collisions, but for normal LeetCode analysis we generally use average-case `O(1)`.

Therefore:

```text
n hash lookups
×
O(1) lookup

= O(n)
```

---

# 27. The Most Important Mental Model

Don't memorize:

```text
"Two Sum uses HashMap."
"Contains Duplicate uses Set."
"Group Anagrams uses Dictionary."
```

Instead understand **why**.

Think:

```text
Repeated search
      ↓
Can I store previous information?
      ↓
What information?
      ↓
Store it in HashMap/Set
      ↓
Replace expensive search with lookup
```

---

# 28. Your Hash Table Problem-Solving Formula

Use this whenever you are stuck:

```text
1. What am I looking for?

2. Can I store information from previous elements?

3. What should my KEY be?

4. What should my VALUE be?

5. What do I need to check before inserting?

6. What information should I update after processing the element?
```

For example, Two Sum:

```text
What am I looking for?
→ Complement

KEY?
→ Number

VALUE?
→ Index

Check?
→ Is complement already present?

Update?
→ Store current number and index
```

---

# 29. Final Cheat Sheet

```text
HASH TABLE
│
├── SET
│   └── Existence
│       ├── Duplicate
│       ├── Seen before
│       ├── Unique
│       └── Related value exists
│
└── DICT
    │
    ├── Frequency
    │   └── value → count
    │
    ├── Index
    │   └── value → index
    │
    ├── Last Seen
    │   └── value → last index
    │
    ├── Complement
    │   └── needed → lookup
    │
    ├── Grouping
    │   └── key → list
    │
    └── Prefix Sum
        └── prefix → information
```

## The one sentence to remember

> **Hashing is mainly about remembering useful information from the past so you don't have to search for it again.**

Once you can identify **what information needs to be remembered**, the actual `set`/`dict` code becomes almost mechanical.
