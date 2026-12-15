# Day 04 – LeetCode

## Problem 1672: Richest Customer Wealth

**Difficulty:** Easy

**Topic:** Array, Matrix

### Problem Description
You are given a 2D integer array `accounts`, where `accounts[i][j]` represents the amount of money the ith customer has in the jth bank account.

The wealth of a customer is the total amount of money in all their bank accounts.

Return the maximum wealth among all customers.

### Example

**Input:**
`accounts = [[1,2,3],[3,2,1]]`

**Output:**
`6`

**Explanation:**
- Customer 1: 1 + 2 + 3 = 6
- Customer 2: 3 + 2 + 1 = 6

The maximum wealth is 6.

### Approach
1. Initialize a variable `max` to store the maximum wealth.
2. Traverse each customer using an outer loop.
3. Initialize `sum = 0` for each customer.
4. Use an inner loop to calculate the total wealth of that customer.
5. Compare the customer's total wealth with `max`.
6. Return the maximum wealth.

### Complexity Analysis
- **Time Complexity:** O(m × n)
- **Space Complexity:** O(1)
