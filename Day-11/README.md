# Day 11 – LeetCode

## Problem 242: Valid Anagram

**Difficulty:** Easy  
**Topics:** String, HashMap, Sorting

### Problem Description
Given two strings `s` and `t`, return `true` if `t` is an anagram of `s`, otherwise return `false`.

An anagram means both strings contain exactly the same characters with the same frequencies, but in a different order.

### Example 1

**Input:**
```text
s = "anagram"
t = "nagaram"
```

**Output:**
```text
true
```

**Explanation:** Both strings contain the same characters with the same frequencies.

### Example 2

**Input:**
```text
s = "rat"
t = "car"
```

**Output:**
```text
false
```

**Explanation:** Both strings contain different characters.

### Approach
1. First, check whether both strings have equal lengths. If not, return `false`.
2. Create an integer array of size 26 to store character frequencies.
3. Traverse string `s` and increment the frequency of each character.
4. Traverse string `t` and decrement the frequency of each character.
5. If all frequency values are zero, both strings are anagrams.
6. Return `true` if the frequencies match; otherwise, return `false`.

### Complexity Analysis
- **Time Complexity:** O(n) – Both strings are traversed once.
- **Space Complexity:** O(1) – A fixed-size array of 26 elements is used.
