# Day 03 – LeetCode

## Problem 1480: Running Sum of 1D Array

**Difficulty:** Easy

**Topic:** Array

### Problem Description
Given an array `nums`, return an array `runningSum` where each element is the sum of all elements from the beginning of the array up to that index.

In other words:

`runningSum[i] = nums[0] + nums[1] + ... + nums[i]`

### Example

**Input:**
`nums = [1, 2, 3, 4]`

**Output:**
`[1, 3, 6, 10]`

### Approach
1. Create a new array of the same length as `nums`.
2. Traverse the array using a loop.
3. Add the current element to the previous running sum.
4. Store the result in the new array.
5. Return the resulting array.

### Complexity Analysis
- **Time Complexity:** O(n)
- **Space Complexity:** O(n)
