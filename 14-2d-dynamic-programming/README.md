# 14. 2-D Dynamic Programming

16 problems: 0 Easy, 12 Medium, 4 Hard. [Back to all topics](../README.md)

## 1. Unique Paths

- **Difficulty:** Medium
- **LeetCode 62:** <https://leetcode.com/problems/unique-paths/>
- **Practice file:** [01_unique_paths.py](01_unique_paths.py)

**Question:** A robot starts at the top-left of an `m x n` grid and can only move right or down. Return the number of distinct paths to the bottom-right corner.

## 2. Unique Paths II

- **Difficulty:** Medium
- **LeetCode 63:** <https://leetcode.com/problems/unique-paths-ii/>
- **Practice file:** [02_unique_paths_ii.py](02_unique_paths_ii.py)

**Question:** A robot starts at the top-left of a grid and can only move right or down. Some cells contain obstacles (`1`) that cannot be entered. Return the number of distinct paths to the bottom-right corner.

## 3. Minimum Path Sum

- **Difficulty:** Medium
- **LeetCode 64:** <https://leetcode.com/problems/minimum-path-sum/>
- **Practice file:** [03_minimum_path_sum.py](03_minimum_path_sum.py)

**Question:** Given a grid of non-negative numbers, find a path from the top-left to the bottom-right, moving only right or down, with the smallest sum of cell values. Return that sum.

## 4. Longest Common Subsequence

- **Difficulty:** Medium
- **LeetCode 1143:** <https://leetcode.com/problems/longest-common-subsequence/>
- **Practice file:** [04_longest_common_subsequence.py](04_longest_common_subsequence.py)

**Question:** Given two strings, return the length of the longest subsequence that appears in both, or `0` if there is none. A subsequence keeps the order but need not be contiguous.

## 5. Last Stone Weight II

- **Difficulty:** Medium
- **LeetCode 1049:** <https://leetcode.com/problems/last-stone-weight-ii/>
- **Practice file:** [05_last_stone_weight_ii.py](05_last_stone_weight_ii.py)

**Question:** Repeatedly smash any two stones together: equal stones are both destroyed; otherwise the lighter is destroyed and the heavier loses the lighter's weight. Return the smallest possible weight of the stone left at the end, or `0` if none are left.

## 6. Best Time to Buy and Sell Stock with Cooldown

- **Difficulty:** Medium
- **LeetCode 309:** <https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown/>
- **Practice file:** [06_best_time_to_buy_and_sell_stock_with_cooldown.py](06_best_time_to_buy_and_sell_stock_with_cooldown.py)

**Question:** Given daily stock `prices`, trade as many times as you like, holding at most one share, but after selling you must wait one day before buying again. Return the maximum profit.

## 7. Coin Change II

- **Difficulty:** Medium
- **LeetCode 518:** <https://leetcode.com/problems/coin-change-ii/>
- **Practice file:** [07_coin_change_ii.py](07_coin_change_ii.py)

**Question:** Given coin denominations and an `amount`, return the number of different combinations of coins that make up that amount, with an unlimited number of each coin. Order does not matter.

## 8. Target Sum

- **Difficulty:** Medium
- **LeetCode 494:** <https://leetcode.com/problems/target-sum/>
- **Practice file:** [08_target_sum.py](08_target_sum.py)

**Question:** Put a `+` or `-` in front of every integer in `nums` and evaluate the resulting expression. Return the number of sign choices whose result equals `target`.

## 9. Interleaving String

- **Difficulty:** Medium
- **LeetCode 97:** <https://leetcode.com/problems/interleaving-string/>
- **Practice file:** [09_interleaving_string.py](09_interleaving_string.py)

**Question:** Given strings `s1`, `s2` and `s3`, return `true` if `s3` can be formed by interleaving `s1` and `s2` while keeping the characters of each in their original order.

## 10. Stone Game

- **Difficulty:** Medium
- **LeetCode 877:** <https://leetcode.com/problems/stone-game/>
- **Practice file:** [10_stone_game.py](10_stone_game.py)

**Question:** There is an even number of piles in a row and the total number of stones is odd. Alice and Bob take turns, Alice first, taking a whole pile from either end. Both play optimally. Return `true` if Alice wins.

## 11. Stone Game II

- **Difficulty:** Medium
- **LeetCode 1140:** <https://leetcode.com/problems/stone-game-ii/>
- **Practice file:** [11_stone_game_ii.py](11_stone_game_ii.py)

**Question:** Alice and Bob take turns, Alice first, taking all the stones in the first `X` remaining piles, where `1 <= X <= 2M`; then `M = max(M, X)`, starting from `M = 1`. Both play optimally. Return the maximum number of stones Alice can get.

## 12. Longest Increasing Path in a Matrix

- **Difficulty:** Hard
- **LeetCode 329:** <https://leetcode.com/problems/longest-increasing-path-in-a-matrix/>
- **Practice file:** [12_longest_increasing_path_in_a_matrix.py](12_longest_increasing_path_in_a_matrix.py)

**Question:** Given an integer matrix, return the length of the longest strictly increasing path, moving in 4 directions without wrapping around the edges.

## 13. Distinct Subsequences

- **Difficulty:** Hard
- **LeetCode 115:** <https://leetcode.com/problems/distinct-subsequences/>
- **Practice file:** [13_distinct_subsequences.py](13_distinct_subsequences.py)

**Question:** Given strings `s` and `t`, return the number of distinct ways to choose positions in `s` whose characters, in order, spell `t`.

## 14. Edit Distance

- **Difficulty:** Medium
- **LeetCode 72:** <https://leetcode.com/problems/edit-distance/>
- **Practice file:** [14_edit_distance.py](14_edit_distance.py)

**Question:** Given two words, return the minimum number of operations to turn the first into the second. An operation inserts, deletes or replaces one character.

## 15. Burst Balloons

- **Difficulty:** Hard
- **LeetCode 312:** <https://leetcode.com/problems/burst-balloons/>
- **Practice file:** [15_burst_balloons.py](15_burst_balloons.py)

**Question:** Bursting balloon `i` earns `left * nums[i] * right` coins, where `left` and `right` are the values of its current neighbors (a missing neighbor counts as `1`). Return the maximum coins you can collect by bursting all the balloons.

## 16. Regular Expression Matching

- **Difficulty:** Hard
- **LeetCode 10:** <https://leetcode.com/problems/regular-expression-matching/>
- **Practice file:** [16_regular_expression_matching.py](16_regular_expression_matching.py)

**Question:** Implement matching for a pattern where `.` matches any single character and `*` matches zero or more of the element before it. The match must cover the entire string.
