# Day 05 – LeetCode

## Problem 283: Move Zeroes

**Difficulty:** Easy

**Topic:** Array, Two Pointers

### Problem Description
Given an integer array `nums`, move all zeroes to the end of the array while maintaining the relative order of the non-zero elements.

You must do this in-place without making a copy of the array.

### Example

**Input:**
`nums = [0,1,0,3,12]`

**Output:**
`[1,3,12,0,0]`

**Explanation:**
All non-zero elements are moved to the beginning of the array while maintaining their original order. All zeroes are moved to the end.

### Approach
1. Traverse the array to identify non-zero elements.
2. Move all non-zero elements towards the beginning.
3. Fill the remaining positions with zeroes.
4. Maintain the relative order of non-zero elements.

### Complexity Analysis
- **Time Complexity:** O(n)
- **Space Complexity:** O(1)
