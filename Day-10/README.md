# Day 10 – LeetCode

## Problem 268: Missing Number

**Difficulty:** Easy  
**Topics:** Array, Math, Bit Manipulation

### Problem Description
Given an array `nums` containing `n` distinct numbers in the range `[0, n]`, return the only number that is missing from the array.

### Example 1

**Input:**
```text
nums = [3,0,1]
```

**Output:**
```text
2
```

**Explanation:** The numbers in the range `[0, 3]` are `0, 1, 2, 3`. The number `2` is missing.

### Example 2

**Input:**
```text
nums = [0,1]
```

**Output:**
```text
2
```

**Explanation:** The number `2` is missing from the range `[0, 2]`.

### Approach
1. Find the length of the array and store it in `n`.
2. Calculate the expected sum using the formula `n * (n + 1) / 2`.
3. Calculate the actual sum of all array elements using a loop.
4. Subtract the actual sum from the expected sum.
5. Return the result as the missing number.

### Complexity Analysis
- **Time Complexity:** O(n) – We traverse the array once.
- **Space Complexity:** O(1) – We use only a constant amount of extra space.
