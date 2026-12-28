# Trie (Prefix Tree) in DSA

## 1. What is a Trie?

A **Trie** is a tree-based data structure used to store and search strings efficiently, especially when multiple strings share common prefixes.

It is also called a **Prefix Tree**.

Example: Insert these words:

`apple`, `app`, `ape`, `bat`, `ball`

```text
                 root
                /    \
               a      b
               |      |
               p      a
              / \    / \
             p   e  t   l
             |       \  |
             l        * l
             |           |
             e           *
```

`*` represents the end of a word.

The important idea: common prefixes are stored only once.

For example:
- `app` and `apple` share the prefix `app`.
- `bat` and `ball` share the prefix `ba`.

## 2. Why use a Trie?

Consider storing 10,000 words and checking whether a word exists.

With a normal list:
- Searching may take O(N × L), where N is the number of words and L is the word length.

With a Trie:
- Searching takes O(L), where L is the length of the search word.

Tries are especially useful for:
- Prefix searching.
- Autocomplete suggestions.
- Spell checkers.
- Dictionary implementations.
- Word search problems.
- IP routing and longest-prefix matching.

## 3. Trie Node Structure

Each Trie node stores:
1. Children: references to the next characters.
2. End marker: whether a complete word ends at this node.

For lowercase English letters, we can use an array of size 26.

```python
class TrieNode:
    def __init__(self):
        self.children = [None] * 26
        self.isEnd = False
```

Character mapping:

```python
index = ord(char) - ord('a')
```

For example:
- `a` → 0
- `b` → 1
- `z` → 25

## 4. Implementing a Trie

### A. Initialize Trie

```python
class Trie:
    def __init__(self):
        self.root = TrieNode()
```

The root represents the beginning of every word. It does not store a character.

### B. Insert a Word

**Logic:**
1. Start from the root.
2. Convert each character into an index.
3. Create a node if it does not exist.
4. Move to that node.
5. Mark the final node as the end of a word.

```python
def insert(self, word):
    curr = self.root

    for char in word:
        index = ord(char) - ord('a')

        if not curr.children[index]:
            curr.children[index] = TrieNode()

        curr = curr.children[index]

    curr.isEnd = True
```

Time: O(L)

### C. Search a Word

**Logic:**
1. Start from the root.
2. Follow the character path.
3. If a required node does not exist, return False.
4. After processing every character, check `isEnd`.

```python
def search(self, word):
    curr = self.root

    for char in word:
        index = ord(char) - ord('a')

        if not curr.children[index]:
            return False

        curr = curr.children[index]

    return curr.isEnd
```

Important: Finding the path is not enough. The final node must mark the end of a complete word.

For example, if only `apple` is inserted:
- `search("apple")` → True
- `search("app")` → False

The path `app` exists, but it is not marked as a complete word.

### D. Search for a Prefix

Unlike normal search, prefix search does not require `isEnd` to be True.

```python
def startsWith(self, prefix):
    curr = self.root

    for char in prefix:
        index = ord(char) - ord('a')

        if not curr.children[index]:
            return False

        curr = curr.children[index]

    return True
```

Example, after inserting `apple`:

- `startsWith("app")` → True
- `startsWith("ap")` → True
- `startsWith("bat")` → False

### E. Delete a Word

Deletion is slightly more complicated because nodes may be shared by multiple words.

Example:
- Insert `app`
- Insert `apple`
- Delete `app`

We must preserve the nodes used by `apple`.

```python
def delete(self, word):
    def remove(node, word, depth):
        if not node:
            return False

        if depth == len(word):
            if not node.isEnd:
                return False

            node.isEnd = False
            return all(child is None for child in node.children)

        index = ord(word[depth]) - ord('a')
        child = node.children[index]

        should_delete = remove(child, word, depth + 1)

        if should_delete:
            node.children[index] = None

        return not node.isEnd and all(
            child is None for child in node.children
        )

    remove(self.root, word, 0)
```

Time: O(L)

The recursive function removes a node only when:
- It does not mark the end of another word.
- It has no remaining children.

## 5. Complete Trie Implementation

```python
class TrieNode:
    def __init__(self):
        self.children = [None] * 26
        self.isEnd = False


class Trie:

    def __init__(self):
        self.root = TrieNode()

    def insert(self, word):
        curr = self.root

        for char in word:
            index = ord(char) - ord('a')

            if not curr.children[index]:
                curr.children[index] = TrieNode()

            curr = curr.children[index]

        curr.isEnd = True

    def search(self, word):
        curr = self.root

        for char in word:
            index = ord(char) - ord('a')

            if not curr.children[index]:
                return False

            curr = curr.children[index]

        return curr.isEnd

    def startsWith(self, prefix):
        curr = self.root

        for char in prefix:
            index = ord(char) - ord('a')

            if not curr.children[index]:
                return False

            curr = curr.children[index]

        return True

    def delete(self, word):
        def remove(node, depth):
            if depth == len(word):
                if not node.isEnd:
                    return False

                node.isEnd = False
                return all(child is None for child in node.children)

            index = ord(word[depth]) - ord('a')
            child = node.children[index]

            if not child:
                return False

            should_delete = remove(child, depth + 1)

            if should_delete:
                node.children[index] = None

            return not node.isEnd and all(
                child is None for child in node.children
            )

        remove(self.root, 0)
```

## 6. Trie Complexity

Let:
- N = number of words.
- L = length of the word being processed.
- Σ = alphabet size.

| Operation | Time Complexity |
|---|---|
| Insert | O(L) |
| Search | O(L) |
| Prefix Search | O(L) |
| Delete | O(L) |

Space complexity: O(total number of characters inserted × Σ) in the worst case with fixed-size child arrays, though actual node storage depends on shared prefixes.

## 7. Trie vs HashMap vs BST

| Feature | Trie | HashMap | BST |
|---|---|---|---|
| Search | O(L) | O(L) average for string hashing | O(L × h) for string comparisons |
| Prefix search | Efficient | Not directly efficient | Possible with traversal |
| Ordered traversal | Yes, with ordered children | Not inherently | Yes |
| Main use | Prefixes and strings | Key-value lookup | Ordered data |

A Trie is particularly useful when prefix queries are frequent.

## 8. Important Trie Patterns

### Pattern 1: Prefix Matching
Check whether a word begins with a given prefix.

### Pattern 2: Autocomplete
Find all words sharing a given prefix.

Approach:
1. Traverse the Trie to the prefix node.
2. Run DFS from that node.
3. Collect words whenever `isEnd` is True.

### Pattern 3: Word Dictionary with Wildcards
A wildcard `.` can match any character.

Approach:
- Normal character: follow its corresponding child.
- Wildcard: recursively explore all existing children.

### Pattern 4: Word Search II
Find multiple dictionary words inside a character grid.

Approach:
- Build a Trie from all dictionary words.
- Run DFS on the grid.
- Follow Trie edges instead of checking every word independently.
- Mark found words to avoid duplicate results.

### Pattern 5: Longest Common Prefix
Insert words into a Trie or compare their paths to identify the shared prefix.

### Pattern 6: Maximum XOR
Use a binary Trie containing bits instead of alphabet characters.

For every number, greedily choose the opposite bit to maximize XOR.

## 9. Common LeetCode Problems

| Problem | LeetCode | Difficulty |
|---|---:|---|
| Implement Trie | 208 | Medium |
| Design Add and Search Words | 211 | Medium |
| Longest Word in Dictionary | 720 | Medium |
| Replace Words | 648 | Medium |
| Search Suggestions System | 1268 | Medium |
| Word Search II | 212 | Hard |
| Maximum XOR of Two Numbers | 421 | Medium |
| Map Sum Pairs | 677 | Medium |
| Prefix and Suffix Search | 745 | Hard |
| Stream of Characters | 1032 | Hard |

## 10. How to Recognize a Trie Problem

Look for these clues:

- Many strings need to be stored.
- You need to search words by prefixes.
- Autocomplete or search suggestions are involved.
- Multiple words share common prefixes.
- You need efficient dictionary lookups.
- A problem involves maximum XOR using binary bits.

If you see repeated prefix queries, consider a Trie.

## 11. Trie vs Other Data Structures

| Problem requirement | Best candidate |
|---|---|
| Check if an element exists | Set |
| Store key-value pairs | Dictionary |
| Search words by prefix | Trie |
| Find sorted elements | BST |
| Find shortest path in an unweighted graph | BFS |
| Find maximum XOR pair | Binary Trie |

## 12. Recommended Learning Order

1. Understand TrieNode and character indexing.
2. Implement insert.
3. Implement search.
4. Implement startsWith.
5. Understand deletion and shared prefixes.
6. Learn DFS-based autocomplete.
7. Solve wildcard search.
8. Learn Trie + backtracking.
9. Learn Binary Trie and XOR.

### Final Mental Model

A Trie is a tree where **each edge represents a character and each path represents a prefix or word**.

Remember these three operations:

- `insert()` → Build the path.
- `search()` → Follow the path and check the end marker.
- `startsWith()` → Follow the path without checking the end marker.

**Golden rule:** A path existing does not necessarily mean a complete word exists.
