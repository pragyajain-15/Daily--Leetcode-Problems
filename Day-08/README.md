# Day 08 – LeetCode

## Problem 217: Contains Duplicate

**Difficulty:** Easy  
**Topics:** Array, HashSet

### Problem Description
Given an integer array `nums`, return `true` if any value appears at least twice in the array.

Return `false` if every element is distinct.

### Example 1

**Input:**
```text
nums = [1,2,3,1]
```

**Output:**
```text
true
```

**Explanation:** The number `1` appears twice in the array.

### Example 2

**Input:**
```text
nums = [1,2,3,4]
```

**Output:**
```text
false
```

**Explanation:** Every element in the array is unique.

### Approach
1. Create a `HashSet` to store visited elements.
2. Traverse the array using a loop.
3. Check whether the current element is already present in the set.
4. If it is present, return `true` because a duplicate exists.
5. Otherwise, add the element to the set.
6. If the loop finishes without finding a duplicate, return `false`.

### Complexity Analysis
- **Time Complexity:** O(n) – On average, each HashSet insertion and lookup takes O(1).
- **Space Complexity:** O(n) – In the worst case, the HashSet stores all elements.
