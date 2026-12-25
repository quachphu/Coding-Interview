# 16. Intervals

7 problems: 1 Easy, 4 Medium, 2 Hard. [Back to all topics](../README.md)

## 1. Insert Interval

- **Difficulty:** Medium
- **LeetCode 57:** <https://leetcode.com/problems/insert-interval/>
- **Practice file:** [01_insert_interval.py](01_insert_interval.py)

**Question:** Given non-overlapping intervals sorted by start, insert a new interval, merging where necessary, so the list stays sorted and non-overlapping. Return the result.

## 2. Merge Intervals

- **Difficulty:** Medium
- **LeetCode 56:** <https://leetcode.com/problems/merge-intervals/>
- **Practice file:** [02_merge_intervals.py](02_merge_intervals.py)

**Question:** Given an array of intervals, merge all that overlap and return the resulting non-overlapping intervals.

## 3. Non Overlapping Intervals

- **Difficulty:** Medium
- **LeetCode 435:** <https://leetcode.com/problems/non-overlapping-intervals/>
- **Practice file:** [03_non_overlapping_intervals.py](03_non_overlapping_intervals.py)

**Question:** Given an array of intervals, return the minimum number you must remove so that the rest do not overlap. Intervals that only touch at an endpoint do not overlap.

## 4. Meeting Rooms 🔒

- **Difficulty:** Easy
- **LeetCode 252:** <https://leetcode.com/problems/meeting-rooms/>
- **Free version on NeetCode:** <https://neetcode.io/problems/meeting-schedule/question>
- **Practice file:** [04_meeting_rooms.py](04_meeting_rooms.py)

**Question:** Given the start and end times of meetings, return `true` if one person could attend all of them, meaning no two overlap.

## 5. Meeting Rooms II 🔒

- **Difficulty:** Medium
- **LeetCode 253:** <https://leetcode.com/problems/meeting-rooms-ii/>
- **Free version on NeetCode:** <https://neetcode.io/problems/meeting-schedule-ii/question>
- **Practice file:** [05_meeting_rooms_ii.py](05_meeting_rooms_ii.py)

**Question:** Given the start and end times of meetings, return the minimum number of rooms needed to hold them all.

## 6. Meeting Rooms III

- **Difficulty:** Hard
- **LeetCode 2402:** <https://leetcode.com/problems/meeting-rooms-iii/>
- **Practice file:** [06_meeting_rooms_iii.py](06_meeting_rooms_iii.py)

**Question:** There are `n` rooms, and each meeting goes to the lowest-numbered free room. If none is free, it is delayed until one is, keeping its duration, and delayed meetings with earlier original start times go first. Return the room that held the most meetings (lowest number on a tie).

## 7. Minimum Interval to Include Each Query

- **Difficulty:** Hard
- **LeetCode 1851:** <https://leetcode.com/problems/minimum-interval-to-include-each-query/>
- **Practice file:** [07_minimum_interval_to_include_each_query.py](07_minimum_interval_to_include_each_query.py)

**Question:** Given intervals `[left, right]`, whose size is `right - left + 1`, and an array of queries, return for each query the size of the smallest interval that contains it, or `-1` if there is none.
