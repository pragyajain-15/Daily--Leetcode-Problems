# Day 19 – Missing Number

**LeetCode Problem:** 268. Missing Number  
**Difficulty:** Easy  
**Language:** Java  
**Topics:** Array, Math

## Problem Description

Given an array `nums` containing `n` distinct numbers in the range `[0, n]`, return the only number that is missing from the array.

## Example 1

**Input:**
```text
nums = [3,0,1]
```

**Output:**
```text
2
```

**Explanation:** The numbers should be `[0,1,2,3]`. Therefore, `2` is missing.

## Example 2

**Input:**
```text
nums = [0,1]
```

**Output:**
```text
2
```

**Explanation:** The number `2` is missing from the range `[0,2]`.

## Example 3

**Input:**
```text
nums = [9,6,4,2,3,5,7,0,1]
```

**Output:**
```text
8
```

## Approach: Mathematical Sum

1. Find the length of the array and store it in `n`.
2. Calculate the actual sum of all array elements.
3. Calculate the expected sum using the formula:

   `Sum = n * (n + 1) / 2`

4. Subtract the actual sum from the expected sum.
5. The result is the missing number.

## Complexity Analysis

- **Time Complexity:** O(n) – The array is traversed once to calculate its sum.
- **Space Complexity:** O(1) – Only a few variables are used.

## Key Learning

Learned how to find a missing number using the mathematical sum formula without sorting the array or using an extra data structure.
