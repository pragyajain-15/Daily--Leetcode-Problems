# Day 17 – Rotate Array

**LeetCode Problem:** 189. Rotate Array  
**Difficulty:** Medium  
**Language:** Java  
**Topics:** Array, Math, Two Pointers

## Problem Description

Given an integer array `nums`, rotate the array to the right by `k` steps, where `k` is non-negative.

## Example 1

**Input:**
```text
nums = [1,2,3,4,5,6,7]
k = 3
```

**Output:**
```text
[5,6,7,1,2,3,4]
```

## Example 2

**Input:**
```text
nums = [-1,-100,3,99]
k = 2
```

**Output:**
```text
[3,99,-1,-100]
```

## Approach: Reversal Algorithm

1. Calculate `k = k % n` to handle cases where `k` is greater than the array length.
2. Reverse the entire array.
3. Reverse the first `k` elements.
4. Reverse the remaining `n-k` elements.
5. The array is now rotated to the right by `k` steps.

## Complexity Analysis

- **Time Complexity:** O(n) – The array is reversed in three passes.
- **Space Complexity:** O(1) – The rotation is performed in-place without using an extra array.

## Key Learning

Learned how to rotate an array efficiently using the Reversal Algorithm and a helper `reverse()` method.

Also understood how the modulo operator (`%`) helps handle rotations greater than the array length.
