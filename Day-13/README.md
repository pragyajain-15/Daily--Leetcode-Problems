# Day 13 – Majority Element

**LeetCode Problem:** [169. Majority Element](https://leetcode.com/problems/majority-element/)  
**Difficulty:** Easy  
**Language:** Java  
**Topic:** Array, Boyer-Moore Voting Algorithm

## Problem Description
Given an array `nums` of size `n`, find the majority element.

The majority element is the element that appears more than `n / 2` times.

It is guaranteed that a majority element exists.

## Example 1
**Input:**
```text
nums = [3,2,3]
```
**Output:**
```text
3
```

## Example 2
**Input:**
```text
nums = [2,2,1,1,1,2,2]
```
**Output:**
```text
2
```

## Approach: Boyer-Moore Voting Algorithm

1. Initialize `candidate = 0` and `count = 0`.
2. Traverse the array.
3. If `count == 0`, select the current element as the candidate.
4. If the current element equals the candidate, increment `count`.
5. Otherwise, decrement `count`.
6. Return the final candidate.

## Complexity Analysis

- **Time Complexity:** O(n) – The array is traversed once.
- **Space Complexity:** O(1) – Only two extra variables are used.

## Key Learning
Learned how the Boyer-Moore Voting Algorithm finds the majority element efficiently without using an extra data structure.
