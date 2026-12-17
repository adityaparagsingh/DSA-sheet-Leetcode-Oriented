# Bracket Sequences: LeetCode Problem-Solving Notes

## 1. Core Idea

Bracket problems mainly involve:

```text
()
{}
[]
```

The most important concept is **matching brackets in the correct order**.

The key data structure is usually:

```text
STACK
```

Why?

Because brackets follow **LIFO**:

> Last Opened → First Closed

Example:

```text
({[]})
```

The last bracket opened is `[`, so it must be closed first.

```text
( → push
{ → push
[ → push
] → pop
} → pop
) → pop
```

---

# 2. Stack Basics

A stack follows:

```text
LIFO = Last In, First Out
```

Important Python operations:

```python
stack.append(x)   # PUSH
stack.pop()       # REMOVE TOP
stack[-1]         # VIEW TOP
len(stack)        # SIZE
```

Example:

```python
stack = []

stack.append('(')
stack.append('[')

print(stack[-1])   # [
stack.pop()        # removes [
```

---

# 3. The Main Bracket Pattern

Whenever you see multiple types of brackets:

```text
()
{}
[]
```

think:

```text
Opening bracket → PUSH

Closing bracket → CHECK TOP → POP
```

Basic structure:

```python
stack = []

for char in s:

    if char in "([{":
        stack.append(char)

    else:
        # check top
        # then pop
```

---

# 4. Pattern 1: Valid Parentheses

Classic problem:

```text
Input:  "()[]{}"
Output: True
```

Invalid:

```text
"([)]"
```

because `)` does not match the most recently opened `[`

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

                if len(stack) == 0:
                    return False

                if stack[-1] != pairs[char]:
                    return False

                stack.pop()

        return len(stack) == 0
```

### Process

For:

```text
"{[()]}"
```

Stack changes:

```text
{       → [{]
[       → ['{', '[']
(       → ['{', '[', '(']
)       → ['{', '[']
]       → ['{']
}       → []
```

Empty stack at the end:

```text
[]
```

Therefore:

```text
Valid
```

---

# 5. Why `pairs` is Used

```python
pairs = {
    ')': '(',
    ']': '[',
    '}': '{'
}
```

This tells us:

```text
')' requires '('
']' requires '['
'}' requires '{'
```

So:

```python
pairs[char]
```

gives the opening bracket that should be at the top of the stack.

Example:

```python
char = ']'

pairs[char]
```

gives:

```python
'['
```

Therefore:

```python
if stack[-1] != pairs[char]:
    return False
```

means:

> The most recently opened bracket must match the current closing bracket.

---

# 6. Why `stack[-1]`?

```python
stack[-1]
```

means:

> Top element of the stack.

Example:

```python
stack = ['(', '{', '[']
```

Then:

```python
stack[-1]
```

is:

```text
[
```

Because `[` was opened most recently, it must be closed first.

This is the entire reason a stack works for nested brackets.

---

# 7. Pattern 2: Nested Brackets

Whenever you see words like:

```text
nested
properly nested
balanced
matching
well-formed
```

think:

```text
STACK
```

Example:

```text
((()))
```

Processing:

```text
( → PUSH
( → PUSH
( → PUSH
) → POP
) → POP
) → POP
```

At the end:

```text
stack = []
```

Valid.

---

# 8. Pattern 3: Parentheses Only

If the problem contains only:

```text
(
)
```

you often don't need a stack.

A counter is enough.

```python
count = 0

for char in s:

    if char == '(':
        count += 1

    else:
        count -= 1

    if count < 0:
        return False

return count == 0
```

### What does `count` represent?

```text
count = number of unmatched '('
```

Example:

```text
(()())
```

Process:

```text
( → 1
( → 2
) → 1
( → 2
) → 1
) → 0
```

Final:

```text
count = 0
```

Valid.

---

# 9. Why `count < 0` Means Invalid

Consider:

```text
")("
```

First character is:

```text
)
```

There is no opening bracket before it.

So:

```python
count -= 1
```

gives:

```text
count = -1
```

Therefore:

```python
if count < 0:
    return False
```

A valid sequence can never have more closing brackets than opening brackets at any point.

---

# 10. Stack vs Counter

This distinction is extremely important.

### Only `()`:

```text
Counter
```

Example:

```text
(()())
```

You only need to know:

```text
How many '(' are currently unmatched?
```

### Multiple types:

```text
Stack
```

Example:

```text
{[()]}
```

You need to know exactly:

```text
{
[
(
```

A counter only tells you:

```text
3 brackets are open
```

A stack tells you:

```text
{ [ (
```

Therefore, use a stack.

---

# 11. Pattern 4: Ignore Non-Bracket Characters

Some problems contain:

```text
letters
numbers
spaces
brackets
```

Example:

```text
a(b[c]d)e
```

Only brackets matter.

Pattern:

```python
for char in s:

    if char in "([{":
        stack.append(char)

    elif char in ")]}":
        # process closing bracket

    else:
        continue
```

Recognition:

> Brackets + irrelevant characters → focus only on brackets.

---

# 12. Pattern 5: Bracket Cancellation

Some problems involve repeatedly removing matching pairs.

The general stack pattern is:

```python
stack = []

for char in s:

    if stack and something_matches(stack[-1], char):
        stack.pop()
    else:
        stack.append(char)
```

The idea is:

```text
ADD → CHECK → REMOVE
```

Example concept:

```text
()
```

When `)` arrives:

```text
stack[-1] == '('
```

so:

```python
stack.pop()
```

The pair cancels.

This pattern appears beyond brackets too.

---

# 13. Pattern 6: Count Unmatched Brackets

Sometimes the question is not:

> Is the sequence valid?

Instead:

> How many brackets are unmatched?

Example:

```text
"(()"
```

Process:

```text
( → push
( → push
) → pop
```

Remaining:

```text
(
```

Therefore:

```text
1 unmatched bracket
```

For simple `()` problems, a counter can also track this.

---

# 14. Pattern 7: Generate Parentheses

This is a major LeetCode pattern.

Problem:

```text
n = 3
```

Generate all valid combinations:

```text
((()))
(()())
(())()
()(())
()()()
```

This uses:

```text
BACKTRACKING
```

rather than simply checking an existing string.

---

# 15. Backtracking Rules for Parentheses

Maintain:

```python
open
close
```

where:

```text
open  = number of '(' used
close = number of ')' used
```

### Rule 1: Can add `(`?

```python
if open < n:
```

Because we cannot use more than `n` opening brackets.

### Rule 2: Can add `)`?

```python
if close < open:
```

Because we cannot close something that hasn't been opened.

This is the most important rule:

```text
close < open
```

---

# 16. Bracket Invariant

An **invariant** is a condition that must remain true while solving the problem.

For valid parentheses:

```text
closing brackets ≤ opening brackets
```

or:

```text
close <= open
```

at every point.

Example:

```text
(())
```

Counts:

```text
( → open=1 close=0
( → open=2 close=0
) → open=2 close=1
) → open=2 close=2
```

Valid.

But:

```text
())(
```

at one point becomes:

```text
open=1
close=2
```

Therefore:

```text
close > open
```

Invalid.

---

# 17. Pattern 8: Longest Valid Parentheses

Example:

```text
Input:  ")()())"
Output: 4
```

The longest valid section is:

```text
()()
```

Possible techniques include:

```text
Stack
Dynamic Programming
Two pointers / counters
```

Recognition:

> "Longest valid parentheses" → think beyond simple validation.

Do not automatically use the basic valid-parentheses solution.

---

# 18. Pattern 9: Remove Invalid Brackets

Example:

```text
Input:
"a)b(c)d"
```

Remove the invalid:

```text
)
```

Result:

```text
"ab(c)d"
```

A common technique is:

```text
STACK + INDICES
```

Instead of storing only:

```python
stack.append(char)
```

store:

```python
stack.append(i)
```

where `i` is the position of the bracket.

Then you know exactly which characters are invalid.

---

# 19. Important: A Stack Can Store Indices

A stack doesn't have to store brackets.

It can store:

### Characters

```python
stack.append(char)
```

### Indices

```python
stack.append(i)
```

### Pairs

```python
stack.append((char, i))
```

Ask:

> What information will I need later?

This is an important LeetCode skill.

---

# 20. Pattern Recognition

When you see:

### "Valid parentheses"

```text
→ Stack
```

### "Balanced brackets"

```text
→ Stack
```

### "Nested brackets"

```text
→ Stack
```

### "Only '(' and ')'"

```text
→ Counter often works
```

### "Generate all valid parentheses"

```text
→ Backtracking
```

### "Minimum removals"

```text
→ Stack + indices
```

### "Longest valid parentheses"

```text
→ Stack / DP / Two-pointer
```

### "Matching pair"

```text
→ Stack
```

### "Cancel adjacent pairs"

```text
→ Stack
```

---

# 21. Universal Bracket Checklist

When you get a bracket problem, ask:

### Step 1

What types of brackets exist?

```text
()
```

or:

```text
()
{}
[]
```

### Step 2

Do I need to remember which bracket was opened?

```text
YES → Stack
```

### Step 3

Are there only `(` and `)`?

```text
YES → Counter may work
```

### Step 4

Am I validating?

```text
PUSH → CHECK → POP
```

### Step 5

Am I generating possibilities?

```text
BACKTRACKING
```

### Step 6

Do I need positions?

```text
Store indices in the stack
```

### Step 7

Is the problem asking for the longest/minimum?

Don't immediately use basic validation.

Look for:

```text
Stack
DP
Two pointers
```

depending on the exact problem.

---

# 22. Most Important Python Syntax

### Create stack

```python
stack = []
```

### Push

```python
stack.append(x)
```

### Peek

```python
stack[-1]
```

### Pop

```python
stack.pop()
```

### Check empty

```python
if len(stack) == 0:
```

or:

```python
if not stack:
```

### Check non-empty

```python
if stack:
```

---

# 23. Common Mistakes

### Mistake 1: Checking only counts

This is wrong for multiple bracket types.

```text
([)]
```

Number of opening and closing brackets is equal, but the order is wrong.

You need a stack.

---

### Mistake 2: Forgetting empty stack

Don't do:

```python
if stack[-1] != pairs[char]:
```

without checking whether the stack is empty.

Otherwise:

```text
IndexError
```

Use:

```python
if not stack:
    return False
```

---

### Mistake 3: Forgetting to pop

After a successful match:

```python
stack.pop()
```

Otherwise the bracket remains unmatched.

---

### Mistake 4: Returning too early

Wrong idea:

```python
for char in s:
    if something_is_correct:
        return True
```

One correct pair doesn't mean the entire sequence is valid.

Usually:

```text
Return False when a violation occurs.
Return True only after checking everything.
```

---

# 24. Complexity

### Valid Parentheses

For `n` characters:

```text
Time:  O(n)
Space: O(n)
```

Every character is processed once.

The stack can contain up to `n` characters.

---

### Parentheses Counter

```text
Time:  O(n)
Space: O(1)
```

Because we only maintain one counter.

---

### Generate Parentheses

The number of valid answers is the `n`th **Catalan number**.

Therefore the output itself grows rapidly.

Approximate number of valid sequences:

```text
O(4^n / √n)
```

So this problem is inherently expensive because we have to generate all valid answers.

---

# 25. Bracket Cheat Sheet

```text
┌──────────────────────────────────────┐
│       BRACKET PROBLEM CHEAT SHEET    │
├──────────────────────────────────────┤
│ Valid brackets       → Stack         │
│ Nested brackets      → Stack         │
│ Matching brackets    → Stack         │
│ Only ()              → Counter       │
│ Generate brackets    → Backtracking  │
│ Remove invalid       → Stack + index │
│ Longest valid        → Stack / DP    │
│ Cancel pairs         → Stack         │
└──────────────────────────────────────┘
```

---

# 26. Universal Mental Model

Remember this:

```text
OPENING BRACKET
       ↓
     PUSH
       ↓
REMEMBER IT
       ↓
CLOSING BRACKET
       ↓
CHECK TOP
       ↓
MATCH?
  ↙         ↘
YES         NO
 ↓           ↓
POP        FALSE
```

For only `()`:

```text
( → count + 1
) → count - 1

count < 0 → invalid

end:
count == 0 → valid
```

For generation:

```text
ADD
 ↓
RECURSE
 ↓
REMOVE
 ↓
TRY NEXT
```

---

# 27. Final Mental Model

The entire topic can be compressed into three ideas:

```text
1. MATCHING
   → Stack

2. COUNTING
   → Counter

3. GENERATING
   → Backtracking
```

And the most important question is:

> **"What information about the brackets do I need to remember?"**

If you need the **actual previous bracket**:

```text
STACK
```

If you only need **how many are open**:

```text
COUNTER
```

If you need to **construct every valid sequence**:

```text
BACKTRACKING
```

### Final Cheat Code 🧠

```text
Bracket appears
      ↓
What is the task?
      ↓
Check existing sequence?
      ↓
Stack / Counter
      ↓
Generate sequences?
      ↓
Backtracking
      ↓
Need positions?
      ↓
Store indices
```

> **Bracket problems are basically about maintaining the correct order of opening and closing. The stack remembers the past, the counter tracks balance, and backtracking explores possibilities.**
