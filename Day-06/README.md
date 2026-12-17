# Day 06 – LeetCode

## Problem 26: Remove Duplicates from Sorted Array

**Difficulty:** Easy  
**Topics:** Array, Two Pointers

### Problem Description
Given a sorted integer array `nums`, remove the duplicates in-place so that each unique element appears only once.

Return the number of unique elements `k`. The first `k` elements of `nums` should contain the unique elements in sorted order.

### Example

**Input:**
```text
nums = [1,1,2]
```

**Output:**
```text
k = 2
nums = [1,2,...]
```

### Approach
1. If the array is empty, return `0`.
2. Initialize `k = 1` because the first element is already unique.
3. Traverse the array from index `1`.
4. Compare the current element with the last unique element (`nums[k-1]`).
5. If they are different, place the current element at `nums[k]` and increment `k`.
6. Return `k`.

### Complexity Analysis
- **Time Complexity:** O(n) – We traverse the array once.
- **Space Complexity:** O(1) – No extra array is used.
