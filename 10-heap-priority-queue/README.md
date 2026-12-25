# 10. Heap / Priority Queue

12 problems: 2 Easy, 8 Medium, 2 Hard. [Back to all topics](../README.md)

## 1. Kth Largest Element in a Stream

- **Difficulty:** Easy
- **LeetCode 703:** <https://leetcode.com/problems/kth-largest-element-in-a-stream/>
- **Practice file:** [01_kth_largest_element_in_a_stream.py](01_kth_largest_element_in_a_stream.py)

**Question:** Design a class that is created with an integer `k` and an initial array. Its `add(val)` appends a value to the stream and returns the `k`th largest element seen so far, counting duplicates.

## 2. Last Stone Weight

- **Difficulty:** Easy
- **LeetCode 1046:** <https://leetcode.com/problems/last-stone-weight/>
- **Practice file:** [02_last_stone_weight.py](02_last_stone_weight.py)

**Question:** Repeatedly smash the two heaviest stones together: equal stones are both destroyed; otherwise the lighter is destroyed and the heavier loses the lighter's weight. Return the weight of the last stone, or `0` if none are left.

## 3. K Closest Points to Origin

- **Difficulty:** Medium
- **LeetCode 973:** <https://leetcode.com/problems/k-closest-points-to-origin/>
- **Practice file:** [03_k_closest_points_to_origin.py](03_k_closest_points_to_origin.py)

**Question:** Given an array of points on the plane and an integer `k`, return the `k` points closest to the origin by Euclidean distance, in any order.

## 4. Kth Largest Element in an Array

- **Difficulty:** Medium
- **LeetCode 215:** <https://leetcode.com/problems/kth-largest-element-in-an-array/>
- **Practice file:** [04_kth_largest_element_in_an_array.py](04_kth_largest_element_in_an_array.py)

**Question:** Given an integer array and an integer `k`, return the `k`th largest element in sorted order (not the `k`th distinct element). Can you do it without sorting?

## 5. Task Scheduler

- **Difficulty:** Medium
- **LeetCode 621:** <https://leetcode.com/problems/task-scheduler/>
- **Practice file:** [05_task_scheduler.py](05_task_scheduler.py)

**Question:** Each CPU task takes one interval, and two tasks with the same label must be at least `n` intervals apart. Tasks may run in any order and the CPU may idle. Return the minimum number of intervals needed to finish all the tasks.

## 6. Design Twitter

- **Difficulty:** Medium
- **LeetCode 355:** <https://leetcode.com/problems/design-twitter/>
- **Practice file:** [06_design_twitter.py](06_design_twitter.py)

**Question:** Design a small Twitter. Support `postTweet(userId, tweetId)`, `follow`, `unfollow`, and `getNewsFeed(userId)`, which returns the 10 most recent tweet IDs from the user and everyone they follow, newest first.

## 7. Single Threaded CPU

- **Difficulty:** Medium
- **LeetCode 1834:** <https://leetcode.com/problems/single-threaded-cpu/>
- **Practice file:** [07_single_threaded_cpu.py](07_single_threaded_cpu.py)

**Question:** Each task has an enqueue time and a processing time. An idle single-threaded CPU picks the available task with the shortest processing time (lowest index on a tie) and runs it to completion. Return the order in which the tasks are processed.

## 8. Reorganize String

- **Difficulty:** Medium
- **LeetCode 767:** <https://leetcode.com/problems/reorganize-string/>
- **Practice file:** [08_reorganize_string.py](08_reorganize_string.py)

**Question:** Rearrange the characters of a string so that no two adjacent characters are the same. Return any valid arrangement, or an empty string if it is impossible.

## 9. Longest Happy String

- **Difficulty:** Medium
- **LeetCode 1405:** <https://leetcode.com/problems/longest-happy-string/>
- **Practice file:** [09_longest_happy_string.py](09_longest_happy_string.py)

**Question:** Return the longest possible string that uses at most `a` letters `a`, `b` letters `b` and `c` letters `c`, and never contains the same letter three times in a row. Any longest answer is accepted.

## 10. Car Pooling

- **Difficulty:** Medium
- **LeetCode 1094:** <https://leetcode.com/problems/car-pooling/>
- **Practice file:** [10_car_pooling.py](10_car_pooling.py)

**Question:** A car drives only in one direction with `capacity` empty seats. Each trip gives a number of passengers, a pick-up point and a drop-off point. Return `true` if every trip can be completed without exceeding the capacity.

## 11. Find Median From Data Stream

- **Difficulty:** Hard
- **LeetCode 295:** <https://leetcode.com/problems/find-median-from-data-stream/>
- **Practice file:** [11_find_median_from_data_stream.py](11_find_median_from_data_stream.py)

**Question:** Design a structure with `addNum(num)`, which adds an integer from a stream, and `findMedian()`, which returns the median of all numbers so far (the mean of the two middle values when the count is even).

## 12. IPO

- **Difficulty:** Hard
- **LeetCode 502:** <https://leetcode.com/problems/ipo/>
- **Practice file:** [12_ipo.py](12_ipo.py)

**Question:** You start with capital `w` and may finish at most `k` distinct projects. Each has a minimum capital needed to start it and a pure profit that is added to your capital when it is done. Return the maximum final capital.
