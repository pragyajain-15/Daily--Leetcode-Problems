# Day 12 – LeetCode

## Problem 448: Find All Numbers Disappeared in an Array

**Difficulty:** Easy  
**Topics:** Array, Hash Table

### Problem Description
Given an array `nums` of `n` integers where every integer is in the range `[1, n]`, some elements appear twice and others appear once.

Return a list of all integers in the range `[1, n]` that do not appear in the array.

### Example 1

**Input:**
```text
nums = [4,3,2,7,8,2,3,1]
```

**Output:**
```text
[5,6]
```

**Explanation:** The numbers `5` and `6` are missing from the array.

### Example 2

**Input:**
```text
nums = [1,1]
```

**Output:**
```text
[2]
```

**Explanation:** The number `2` is missing from the array.

### Approach
1. Create a `HashSet` to store the elements present in the array.
2. Traverse the array and add each element to the set.
3. Run another loop from `1` to `n`.
4. Check whether each number is present in the HashSet.
5. If a number is not present, add it to the result list.
6. Return the result list.

### Complexity Analysis
- **Time Complexity:** O(n) – We traverse the array and check numbers from `1` to `n`.
- **Space Complexity:** O(n) – The HashSet and result list may store up to n elements.
