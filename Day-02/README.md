# Day 02 – LeetCode

## Problem 1920: Build Array from Permutation

**Difficulty:** Easy

**Topic:** Array

### Problem Description
Given a zero-indexed permutation array `nums`, build an array `ans` of the same length where:

`ans[i] = nums[nums[i]]`

Return the resulting array.

### Example

**Input:**
`nums = [0, 2, 1, 5, 3, 4]`

**Output:**
`[0, 1, 2, 4, 5, 3]`

### Approach
1. Find the length of the original array.
2. Create a new array `ans` of the same length.
3. Traverse the original array using a loop.
4. Store `nums[nums[i]]` in `ans[i]`.
5. Return the resulting array.

### Complexity Analysis
- **Time Complexity:** O(n) – We traverse the array once.
- **Space Complexity:** O(n) – We create a new array of size n.
