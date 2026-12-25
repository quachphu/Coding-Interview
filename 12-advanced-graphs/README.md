# 12. Advanced Graphs

10 problems: 0 Easy, 4 Medium, 6 Hard. [Back to all topics](../README.md)

## 1. Path with Minimum Effort

- **Difficulty:** Medium
- **LeetCode 1631:** <https://leetcode.com/problems/path-with-minimum-effort/>
- **Practice file:** [01_path_with_minimum_effort.py](01_path_with_minimum_effort.py)

**Question:** Travel from the top-left to the bottom-right of a grid of heights, moving in 4 directions. A route's effort is the largest absolute height difference between two consecutive cells. Return the minimum effort needed.

## 2. Network Delay Time

- **Difficulty:** Medium
- **LeetCode 743:** <https://leetcode.com/problems/network-delay-time/>
- **Practice file:** [02_network_delay_time.py](02_network_delay_time.py)

**Question:** Given directed edges with travel times between `n` nodes, a signal is sent from node `k`. Return the time it takes for all nodes to receive it, or `-1` if some node never does.

## 3. Reconstruct Itinerary

- **Difficulty:** Hard
- **LeetCode 332:** <https://leetcode.com/problems/reconstruct-itinerary/>
- **Practice file:** [03_reconstruct_itinerary.py](03_reconstruct_itinerary.py)

**Question:** Given airline tickets `[from, to]`, rebuild an itinerary that starts at `JFK` and uses every ticket exactly once. If several are valid, return the lexicographically smallest one.

## 4. Min Cost to Connect All Points

- **Difficulty:** Medium
- **LeetCode 1584:** <https://leetcode.com/problems/min-cost-to-connect-all-points/>
- **Practice file:** [04_min_cost_to_connect_all_points.py](04_min_cost_to_connect_all_points.py)

**Question:** Given points on a plane, connecting two of them costs their Manhattan distance. Return the minimum total cost to connect all the points so that there is exactly one simple path between any two.

## 5. Swim in Rising Water

- **Difficulty:** Hard
- **LeetCode 778:** <https://leetcode.com/problems/swim-in-rising-water/>
- **Practice file:** [05_swim_in_rising_water.py](05_swim_in_rising_water.py)

**Question:** In an `n x n` grid of elevations, at time `t` you may move between adjacent cells whose elevations are both at most `t`, and swimming itself takes no time. Return the least time needed to get from the top-left to the bottom-right cell.

## 6. Alien Dictionary 🔒

- **Difficulty:** Hard
- **LeetCode 269:** <https://leetcode.com/problems/alien-dictionary/>
- **Free version on NeetCode:** <https://neetcode.io/problems/foreign-dictionary/question>
- **Practice file:** [06_alien_dictionary.py](06_alien_dictionary.py)

**Question:** Given a list of words sorted by the rules of an alien language that uses English letters, return any valid ordering of the letters that appear in it, or an empty string if the ordering is contradictory.

## 7. Cheapest Flights Within K Stops

- **Difficulty:** Medium
- **LeetCode 787:** <https://leetcode.com/problems/cheapest-flights-within-k-stops/>
- **Practice file:** [07_cheapest_flights_within_k_stops.py](07_cheapest_flights_within_k_stops.py)

**Question:** Given `n` cities and flights `[from, to, price]`, return the cheapest price from `src` to `dst` with at most `k` stops in between, or `-1` if there is no such route.

## 8. Find Critical and Pseudo Critical Edges in Minimum Spanning Tree

- **Difficulty:** Hard
- **LeetCode 1489:** <https://leetcode.com/problems/find-critical-and-pseudo-critical-edges-in-minimum-spanning-tree/>
- **Practice file:** [08_find_critical_and_pseudo_critical_edges_in_minimum_spanning_tree.py](08_find_critical_and_pseudo_critical_edges_in_minimum_spanning_tree.py)

**Question:** Given a weighted undirected connected graph, find its critical edges (removing one raises the minimum spanning tree weight) and pseudo-critical edges (they appear in some but not all minimum spanning trees). Return the indices of both groups.

## 9. Build a Matrix With Conditions

- **Difficulty:** Hard
- **LeetCode 2392:** <https://leetcode.com/problems/build-a-matrix-with-conditions/>
- **Practice file:** [09_build_a_matrix_with_conditions.py](09_build_a_matrix_with_conditions.py)

**Question:** Place each number from `1` to `k` exactly once in a `k x k` matrix and `0` elsewhere, satisfying conditions `[above, below]` on rows and `[left, right]` on columns. Return any valid matrix, or an empty one if it is impossible.

## 10. Greatest Common Divisor Traversal

- **Difficulty:** Hard
- **LeetCode 2709:** <https://leetcode.com/problems/greatest-common-divisor-traversal/>
- **Practice file:** [10_greatest_common_divisor_traversal.py](10_greatest_common_divisor_traversal.py)

**Question:** You can move between indices `i` and `j` of `nums` when `gcd(nums[i], nums[j]) > 1`. Return `true` if every pair of indices is connected by some sequence of moves.
