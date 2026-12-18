# Day 07 – LeetCode

## Problem 121: Best Time to Buy and Sell Stock

**Difficulty:** Easy  
**Topics:** Array, Greedy

### Problem Description
You are given an array `prices`, where `prices[i]` represents the stock price on the `i-th` day.

You can buy the stock once and sell it on a future day. Your task is to find the maximum profit.

If no profit is possible, return `0`.

### Example 1

**Input:**
```text
prices = [7,1,5,3,6,4]
```

**Output:**
```text
5
```

**Explanation:** Buy at price `1` and sell at price `6`.

### Example 2

**Input:**
```text
prices = [7,6,4,3,1]
```

**Output:**
```text
0
```

**Explanation:** No profitable transaction is possible.

### Approach
1. Initialize `minPrice` with the first day's price.
2. Initialize `maxProfit = 0`.
3. Traverse the array from left to right.
4. If the current price is lower than `minPrice`, update `minPrice`.
5. Otherwise, calculate the profit by subtracting `minPrice` from the current price.
6. Update `maxProfit` if the current profit is greater.
7. Return `maxProfit`.

### Complexity Analysis
- **Time Complexity:** O(n) – We traverse the array once.
- **Space Complexity:** O(1) – We use only constant extra space.
