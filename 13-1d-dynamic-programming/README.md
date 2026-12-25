# 13. 1-D Dynamic Programming

17 problems: 3 Easy, 13 Medium, 1 Hard. [Back to all topics](../README.md)

## 1. Climbing Stairs

- **Difficulty:** Easy
- **LeetCode 70:** <https://leetcode.com/problems/climbing-stairs/>
- **Practice file:** [01_climbing_stairs.py](01_climbing_stairs.py)

**Question:** A staircase has `n` steps, and you can climb 1 or 2 steps at a time. Return the number of distinct ways to reach the top.

## 2. Min Cost Climbing Stairs

- **Difficulty:** Easy
- **LeetCode 746:** <https://leetcode.com/problems/min-cost-climbing-stairs/>
- **Practice file:** [02_min_cost_climbing_stairs.py](02_min_cost_climbing_stairs.py)

**Question:** `cost[i]` is the price of stepping on stair `i`, after which you may climb one or two stairs. You may start from stair `0` or stair `1`. Return the minimum cost to reach the top, just past the last stair.

## 3. N-th Tribonacci Number

- **Difficulty:** Easy
- **LeetCode 1137:** <https://leetcode.com/problems/n-th-tribonacci-number/>
- **Practice file:** [03_n_th_tribonacci_number.py](03_n_th_tribonacci_number.py)

**Question:** The Tribonacci sequence has `T0 = 0`, `T1 = 1`, `T2 = 1`, and each later term is the sum of the previous three. Given `n`, return `Tn`.

## 4. House Robber

- **Difficulty:** Medium
- **LeetCode 198:** <https://leetcode.com/problems/house-robber/>
- **Practice file:** [04_house_robber.py](04_house_robber.py)

**Question:** Given the amount of money in each house along a street, return the maximum you can rob without robbing two adjacent houses.

## 5. House Robber II

- **Difficulty:** Medium
- **LeetCode 213:** <https://leetcode.com/problems/house-robber-ii/>
- **Practice file:** [05_house_robber_ii.py](05_house_robber_ii.py)

**Question:** The houses are now arranged in a circle, so the first and last are neighbors. Return the maximum amount you can rob without robbing two adjacent houses.

## 6. Longest Palindromic Substring

- **Difficulty:** Medium
- **LeetCode 5:** <https://leetcode.com/problems/longest-palindromic-substring/>
- **Practice file:** [06_longest_palindromic_substring.py](06_longest_palindromic_substring.py)

**Question:** Given a string `s`, return the longest contiguous substring that is a palindrome.

## 7. Palindromic Substrings

- **Difficulty:** Medium
- **LeetCode 647:** <https://leetcode.com/problems/palindromic-substrings/>
- **Practice file:** [07_palindromic_substrings.py](07_palindromic_substrings.py)

**Question:** Given a string `s`, return how many of its substrings are palindromes. Substrings at different positions count separately.

## 8. Decode Ways

- **Difficulty:** Medium
- **LeetCode 91:** <https://leetcode.com/problems/decode-ways/>
- **Practice file:** [08_decode_ways.py](08_decode_ways.py)

**Question:** Letters are encoded as `A` -> `1`, `B` -> `2`, ..., `Z` -> `26`. Given a string of digits, return the number of ways to decode it. A code with a leading zero, such as `06`, is not valid.

## 9. Coin Change

- **Difficulty:** Medium
- **LeetCode 322:** <https://leetcode.com/problems/coin-change/>
- **Practice file:** [09_coin_change.py](09_coin_change.py)

**Question:** Given coin denominations and an `amount`, return the fewest coins needed to make that amount, or `-1` if it cannot be made. You have an unlimited number of each coin.

## 10. Maximum Product Subarray

- **Difficulty:** Medium
- **LeetCode 152:** <https://leetcode.com/problems/maximum-product-subarray/>
- **Practice file:** [10_maximum_product_subarray.py](10_maximum_product_subarray.py)

**Question:** Given an integer array, return the largest product of any contiguous non-empty subarray.

## 11. Word Break

- **Difficulty:** Medium
- **LeetCode 139:** <https://leetcode.com/problems/word-break/>
- **Practice file:** [11_word_break.py](11_word_break.py)

**Question:** Given a string `s` and a dictionary of words, return `true` if `s` can be split into a sequence of one or more dictionary words. Words may be reused.

## 12. Longest Increasing Subsequence

- **Difficulty:** Medium
- **LeetCode 300:** <https://leetcode.com/problems/longest-increasing-subsequence/>
- **Practice file:** [12_longest_increasing_subsequence.py](12_longest_increasing_subsequence.py)

**Question:** Given an integer array, return the length of its longest strictly increasing subsequence. Follow-up: do it in O(n log n) time.

## 13. Partition Equal Subset Sum

- **Difficulty:** Medium
- **LeetCode 416:** <https://leetcode.com/problems/partition-equal-subset-sum/>
- **Practice file:** [13_partition_equal_subset_sum.py](13_partition_equal_subset_sum.py)

**Question:** Given an array of positive integers, return `true` if it can be split into two subsets with equal sums.

## 14. Combination Sum IV

- **Difficulty:** Medium
- **LeetCode 377:** <https://leetcode.com/problems/combination-sum-iv/>
- **Practice file:** [14_combination_sum_iv.py](14_combination_sum_iv.py)

**Question:** Given an array of distinct positive integers and a `target`, return the number of ordered sequences of its elements, with reuse allowed, that add up to `target`. Different orders count as different.

## 15. Perfect Squares

- **Difficulty:** Medium
- **LeetCode 279:** <https://leetcode.com/problems/perfect-squares/>
- **Practice file:** [15_perfect_squares.py](15_perfect_squares.py)

**Question:** Given an integer `n`, return the least number of perfect squares (`1`, `4`, `9`, ...) that add up to `n`.

## 16. Integer Break

- **Difficulty:** Medium
- **LeetCode 343:** <https://leetcode.com/problems/integer-break/>
- **Practice file:** [16_integer_break.py](16_integer_break.py)

**Question:** Given an integer `n`, break it into a sum of at least two positive integers and return the maximum product those integers can have.

## 17. Stone Game III

- **Difficulty:** Hard
- **LeetCode 1406:** <https://leetcode.com/problems/stone-game-iii/>
- **Practice file:** [17_stone_game_iii.py](17_stone_game_iii.py)

**Question:** Alice and Bob take turns, Alice first, taking 1, 2 or 3 stones from the front of a row and scoring their values, which may be negative. Both play optimally. Return `"Alice"`, `"Bob"` or `"Tie"` for the result.
