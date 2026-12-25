# 4. Binary Search

14 problems: 4 Easy, 7 Medium, 3 Hard. [Back to all topics](../README.md)

## 1. Binary Search

- **Difficulty:** Easy
- **LeetCode 704:** <https://leetcode.com/problems/binary-search/>
- **Practice file:** [01_binary_search.py](01_binary_search.py)

**Question:** Given an integer array sorted in ascending order and a `target`, return the index of `target`, or `-1` if it is not present. Run in O(log n) time.

## 2. Search Insert Position

- **Difficulty:** Easy
- **LeetCode 35:** <https://leetcode.com/problems/search-insert-position/>
- **Practice file:** [02_search_insert_position.py](02_search_insert_position.py)

**Question:** Given a sorted array of distinct integers and a `target`, return the index of `target` if found; otherwise return the index where it would be inserted to keep the order. Run in O(log n) time.

## 3. Guess Number Higher or Lower

- **Difficulty:** Easy
- **LeetCode 374:** <https://leetcode.com/problems/guess-number-higher-or-lower/>
- **Practice file:** [03_guess_number_higher_or_lower.py](03_guess_number_higher_or_lower.py)

**Question:** A number between `1` and `n` has been picked. Find it by calling `guess(num)`, which returns `-1` if your guess is too high, `1` if it is too low, and `0` if it is correct.

## 4. Sqrt(x)

- **Difficulty:** Easy
- **LeetCode 69:** <https://leetcode.com/problems/sqrtx/>
- **Practice file:** [04_sqrtx.py](04_sqrtx.py)

**Question:** Given a non-negative integer `x`, return its square root rounded down to the nearest integer, without using any built-in exponent function or operator.

## 5. Search a 2D Matrix

- **Difficulty:** Medium
- **LeetCode 74:** <https://leetcode.com/problems/search-a-2d-matrix/>
- **Practice file:** [05_search_a_2d_matrix.py](05_search_a_2d_matrix.py)

**Question:** Each row of an `m x n` matrix is sorted, and the first number of each row is greater than the last number of the previous row. Determine whether `target` is in the matrix in O(log(m * n)) time.

## 6. Koko Eating Bananas

- **Difficulty:** Medium
- **LeetCode 875:** <https://leetcode.com/problems/koko-eating-bananas/>
- **Practice file:** [06_koko_eating_bananas.py](06_koko_eating_bananas.py)

**Question:** Koko eats bananas at a fixed speed of `k` per hour, working on only one pile each hour even if that pile runs out early. Given the `piles` and a limit of `h` hours, return the minimum integer `k` that lets Koko finish all the bananas in time.

## 7. Capacity to Ship Packages Within D Days

- **Difficulty:** Medium
- **LeetCode 1011:** <https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/>
- **Practice file:** [07_capacity_to_ship_packages_within_d_days.py](07_capacity_to_ship_packages_within_d_days.py)

**Question:** Packages with the given `weights` must be loaded in order onto one ship that makes one trip per day. Return the least ship capacity that gets every package shipped within `days` days.

## 8. Find Minimum in Rotated Sorted Array

- **Difficulty:** Medium
- **LeetCode 153:** <https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/>
- **Practice file:** [08_find_minimum_in_rotated_sorted_array.py](08_find_minimum_in_rotated_sorted_array.py)

**Question:** A sorted array of unique integers has been rotated some number of times. Return its minimum element in O(log n) time.

## 9. Search in Rotated Sorted Array

- **Difficulty:** Medium
- **LeetCode 33:** <https://leetcode.com/problems/search-in-rotated-sorted-array/>
- **Practice file:** [09_search_in_rotated_sorted_array.py](09_search_in_rotated_sorted_array.py)

**Question:** A sorted array of distinct integers may have been rotated at an unknown pivot. Return the index of `target`, or `-1` if it is not present, in O(log n) time.

## 10. Search in Rotated Sorted Array II

- **Difficulty:** Medium
- **LeetCode 81:** <https://leetcode.com/problems/search-in-rotated-sorted-array-ii/>
- **Practice file:** [10_search_in_rotated_sorted_array_ii.py](10_search_in_rotated_sorted_array_ii.py)

**Question:** A sorted array that may contain duplicates has been rotated at an unknown pivot. Return `true` if `target` is in it, using as few steps as possible.

## 11. Time Based Key Value Store

- **Difficulty:** Medium
- **LeetCode 981:** <https://leetcode.com/problems/time-based-key-value-store/>
- **Practice file:** [11_time_based_key_value_store.py](11_time_based_key_value_store.py)

**Question:** Design a store that keeps several values for the same key at different times. `set(key, value, timestamp)` stores a value, and `get(key, timestamp)` returns the value with the largest stored time that is at most `timestamp`, or an empty string if there is none.

## 12. Split Array Largest Sum

- **Difficulty:** Hard
- **LeetCode 410:** <https://leetcode.com/problems/split-array-largest-sum/>
- **Practice file:** [12_split_array_largest_sum.py](12_split_array_largest_sum.py)

**Question:** Given an array of non-negative integers and an integer `k`, split the array into `k` non-empty contiguous subarrays so that the largest subarray sum is as small as possible. Return that sum.

## 13. Median of Two Sorted Arrays

- **Difficulty:** Hard
- **LeetCode 4:** <https://leetcode.com/problems/median-of-two-sorted-arrays/>
- **Practice file:** [13_median_of_two_sorted_arrays.py](13_median_of_two_sorted_arrays.py)

**Question:** Given two sorted arrays of sizes `m` and `n`, return the median of all their elements combined. Run in O(log(m + n)) time.

## 14. Find in Mountain Array

- **Difficulty:** Hard
- **LeetCode 1095:** <https://leetcode.com/problems/find-in-mountain-array/>
- **Practice file:** [14_find_in_mountain_array.py](14_find_in_mountain_array.py)

**Question:** A mountain array strictly increases to a peak and then strictly decreases. Using only its `get(index)` and `length()` methods, return the smallest index where the value equals `target`, or `-1` if there is none. You may make at most 100 calls to `get`.
