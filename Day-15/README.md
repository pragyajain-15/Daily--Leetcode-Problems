# Day 15 – Merge Sorted Array

**LeetCode Problem:** 88. Merge Sorted Array  
**Difficulty:** Easy  
**Language:** Java  
**Topics:** Array, Two Pointers, Sorting

## Problem Description

You are given two integer arrays, `nums1` and `nums2`, sorted in non-decreasing order.

Merge `nums2` into `nums1` as one sorted array.

The first array has enough extra space at the end to hold all elements of the second array.

## Example 1

**Input:**
```text
nums1 = [1,2,3,0,0,0]
m = 3
nums2 = [2,5,6]
n = 3
```

**Output:**
```text
[1,2,2,3,5,6]
```

## Approach: Three Pointers

1. Initialize three pointers:
   - `i = m - 1` → Last valid element of `nums1`.
   - `j = n - 1` → Last element of `nums2`.
   - `k = m + n - 1` → Last position of `nums1`.
2. Compare the elements at `i` and `j`.
3. Place the larger element at position `k`.
4. Move the corresponding pointer backward.
5. Continue until one array is completely processed.
6. Copy the remaining elements of `nums2` into `nums1`.

## Complexity Analysis

- **Time Complexity:** O(m + n) – Each element is processed at most once.
- **Space Complexity:** O(1) – Merging is done in-place without using an extra array.

## Key Learning

Learned how to merge two sorted arrays efficiently using the Three Pointers technique and how to avoid overwriting existing elements by starting from the end.
