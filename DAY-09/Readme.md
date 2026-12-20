Day 09 – LeetCode

Problem 136: Single Number

Difficulty: Easy
Topics: Array, Bit Manipulation, XOR

Problem Description

Given a non-empty integer array "nums", every element appears twice except for one element. Find the element that appears only once.

The solution must have linear runtime complexity and use constant extra space.

Example 1

Input:

nums = [2,2,1]

Output:

1

Example 2

Input:

nums = [4,1,2,1,2]

Output:

4

Approach

1. Initialize a variable "ans = 0".
2. Traverse the array using a loop.
3. Perform XOR between "ans" and each array element.
4. Duplicate elements cancel each other because "a ^ a = 0".
5. Since "a ^ 0 = a", only the single element remains.
6. Return "ans".

XOR Properties

- "a ^ a = 0"
- "a ^ 0 = a"
- "a ^ b = b ^ a"

Complexity Analysis

- Time Complexity: O(n) – We traverse the array once.
- Space Complexity: O(1) – We use only one extra variable.
