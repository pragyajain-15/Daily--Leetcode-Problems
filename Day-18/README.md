# Day 18 – Max Consecutive Ones

**LeetCode Problem:** 485. Max Consecutive Ones  
**Difficulty:** Easy  
**Language:** Java  
**Topic:** Array

## Problem Description

Given a binary array `nums`, return the maximum number of consecutive `1`s in the array.

## Example 1

**Input:**
```text
nums = [1,1,0,1,1,1]
```

**Output:**
```text
3
```

**Explanation:** The last three elements are consecutive `1`s, so the answer is `3`.

## Example 2

**Input:**
```text
nums = [1,0,1,1,0,1]
```

**Output:**
```text
2
```

**Explanation:** The maximum consecutive `1`s are found in the middle of the array.

## Approach: Counting Consecutive Ones

1. Initialize `count = 0` and `maxCount = 0`.
2. Traverse the array using a loop.
3. If the current element is `1`, increment `count`.
4. If the current element is `0`, reset `count = 0`.
5. Update `maxCount` whenever `count` becomes greater.
6. Return `maxCount`.

## Complexity Analysis

- **Time Complexity:** O(n) – The array is traversed once.
- **Space Complexity:** O(1) – Only two variables are used.

## Key Learning

Learned how to find the maximum number of consecutive ones in a binary array using simple counting logic and a single traversal.
