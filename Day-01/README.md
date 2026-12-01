# Day 1 - #100DaysOfCode (Java)

## Focus
Java Strings, Substring Manipulation, Lexicographical Comparison, and Currency Formatting on HackerRank.

## Problems Solved
| # | Problem | Key Concepts | Solution |
|---|---------|--------------|----------|
| 1 | Java Currency Formatter | `NumberFormat`, `Locale` | [JavaCurrencyFormatter.java](./JavaCurrencyFormatter.java) |
| 2 | Java Strings Introduction | `length()`, `compareTo()`, `substring()`, `toUpperCase()` | [JavaStringsIntroduction.java](./JavaStringsIntroduction.java) |
| 3 | Java Substring | `substring(start, end)` | [JavaSubstring.java](./JavaSubstring.java) |
| 4 | Java Substring Comparisons | Sliding Window, `compareTo()` | [JavaSubstringComparisons.java](./JavaSubstringComparisons.java) |

## Key Takeaways
- `String.substring(start, end)` includes `start` and excludes `end`.
- `String.compareTo()` returns a negative integer if the calling string comes alphabetically before the argument string, and a positive integer if it comes after.
- Initializing `smallest` and `largest` to the first valid substring (`s.substring(0, k)`) prevents empty-string comparison bugs.

- ## Java String Reverse (Palindrome Check)

### Problem Summary
Given a lowercase string `A` (at most 50 characters), determine whether it is a palindrome (reads the same forward and backward) and print `Yes` or `No`.

### Approach
1. Wrap the input string `A` in a `StringBuilder` and call `.reverse().toString()` to create a reversed copy.
2. Compare the original string and reversed string using `.equals()` (never `==`, which compares object references).
3. Print `Yes` if they match, otherwise print `No`.

### Complexity
- **Time Complexity:** $\mathcal{O}(n)$, where $n$ is the length of string `A`.
- **Space Complexity:** $\mathcal{O}(n)$ to store the reversed string.

## Java Anagrams

### Problem Summary
Given two strings `a` and `b` consisting of English alphabetic characters, determine whether they are case-insensitive anagrams (contain the exact same characters with the same frequencies).

### Constraints
- $1 \le \text{length}(a), \text{length}(b) \le 50$
- Comparison is case-insensitive

### Approach
1. Return `false` immediately if `a.length() != b.length()`.
2. Normalize both strings to lowercase using `.toLowerCase()`.
3. Use a 26-element integer frequency array (`int[26]`) to increment counts for characters in `a` and decrement counts for characters in `b`.
4. Verify that every element in the array equals `0`.

### Complexity
- **Time Complexity:** $\mathcal{O}(n)$, where $n$ is the length of the strings.
- **Space Complexity:** $\mathcal{O}(1)$ using a fixed-size 26-element integer array.
