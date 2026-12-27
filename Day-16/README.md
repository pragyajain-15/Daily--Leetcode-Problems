# Day 16 – Remove Element

**LeetCode Problem:** 27. Remove Element  
**Difficulty:** Easy  
**Language:** Java  
**Topics:** Array, Two Pointers

## Problem Description

Given an integer array `nums` and an integer `val`, remove all occurrences of `val` in-place.

Return the number of elements that are not equal to `val`.

The relative order of the remaining elements may be changed.

## Example 1

**Input:**
```text
nums = [3,2,2,3]
val = 3
```

**Output:**
```text
2
```

**Explanation:** The modified array starts with `[2,2]`.

## Example 2

**Input:**
```text
nums = [0,1,2,2,3,0,4,2]
val = 2
```

**Output:**
```text
5
```

**Explanation:** The modified array starts with `[0,1,3,0,4]`.

## Approach: Two Pointers

1. Initialize `k = 0`.
2. Traverse the array using a loop.
3. Check whether the current element is different from `val`.
4. If it is different, place it at index `k`.
5. Increment `k`.
6. Return `k` as the number of valid elements.

## Complexity Analysis

- **Time Complexity:** O(n) – The array is traversed once.
- **Space Complexity:** O(1) – No extra array is used.

## Key Learning

Learned how to remove specific elements from an array in-place using the Two Pointers technique without using extra space.
