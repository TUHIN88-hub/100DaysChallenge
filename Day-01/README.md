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

## Java String Tokens

### Problem Summary
Given a string `s`, split it into contiguous segments of English alphabetic characters (`[A-Za-z]+`), print the total number of tokens on the first line, and print each token on a new line in order of appearance.

## Pattern Syntax Checker

### Problem Summary
Given $N$ test cases, each containing a string representing a regular expression pattern, determine whether each pattern has valid regex syntax (`Valid` or `Invalid`).

### Approach
1. Read the number of test cases $N$ using `Integer.parseInt(in.nextLine())`.
2. For each pattern string, call `Pattern.compile(pattern)` inside a `try-catch` block.
3. If `Pattern.compile()` succeeds without throwing an exception, print `Valid`.
4. Catch `PatternSyntaxException` and print `Invalid` if the regex syntax is malformed.
5. Decrement `testCases` on each iteration until all test cases are processed.

### Complexity
- **Time Complexity:** $\mathcal{O}(N \cdot M)$, where $N$ is the number of test cases and $M$ is the length of each regex pattern.
- **Space Complexity:** $\mathcal{O}(M)$ to compile and store the `Pattern` object per test case.
### Approach
1. Trim leading and trailing whitespace using `s.trim()`.
2. Handle the edge case where the trimmed string is empty by printing `0` and returning early.
3. Split the string using the regular expression `"[^A-Za-z]+"` to treat any sequence of non-alphabetic characters (spaces, punctuation, apostrophes) as delimiters.
4. Print `tokens.length` followed by each token in the resulting array.

### Complexity
- **Time Complexity:** $\mathcal{O}(n)$, where $n$ is the length of string `s`.
- **Space Complexity:** $\mathcal{O}(n)$ to store the array of extracted tokens.
