# Day 01 – LeetCode

## Problem 1929: Concatenation of Array

**Difficulty:** Easy

**Topic:** Array

### Problem Description
Given an integer array `nums` of length `n`, create an array `ans` of length `2n` where `ans` consists of two copies of `nums`.

In simple words, concatenate the original array with itself.

### Example

**Input:**
`nums = [1, 2, 1]`

**Output:**
`[1, 2, 1, 1, 2, 1]`

### Approach
1. Find the length of the original array.
2. Create a new array of size `2*n`.
3. Use a loop to copy elements into the first half.
4. Copy the same elements into the second half using index `i+n`.

### Complexity Analysis
- Time Complexity: O(n)
- Space Complexity: O(n)
