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
