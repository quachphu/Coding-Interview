# 5. Linked List

14 problems: 3 Easy, 8 Medium, 3 Hard. [Back to all topics](../README.md)

## 1. Reverse Linked List

- **Difficulty:** Easy
- **LeetCode 206:** <https://leetcode.com/problems/reverse-linked-list/>
- **Practice file:** [01_reverse_linked_list.py](01_reverse_linked_list.py)

**Question:** Given the head of a singly linked list, reverse the list and return the new head.

## 2. Merge Two Sorted Lists

- **Difficulty:** Easy
- **LeetCode 21:** <https://leetcode.com/problems/merge-two-sorted-lists/>
- **Practice file:** [02_merge_two_sorted_lists.py](02_merge_two_sorted_lists.py)

**Question:** Given the heads of two sorted linked lists, splice their nodes together into one sorted list and return its head.

## 3. Linked List Cycle

- **Difficulty:** Easy
- **LeetCode 141:** <https://leetcode.com/problems/linked-list-cycle/>
- **Practice file:** [03_linked_list_cycle.py](03_linked_list_cycle.py)

**Question:** Given the head of a linked list, determine whether the list contains a cycle. Follow-up: use O(1) memory.

## 4. Reorder List

- **Difficulty:** Medium
- **LeetCode 143:** <https://leetcode.com/problems/reorder-list/>
- **Practice file:** [04_reorder_list.py](04_reorder_list.py)

**Question:** Given a list `L0 -> L1 -> ... -> Ln`, reorder it in place to `L0 -> Ln -> L1 -> Ln-1 -> L2 -> ...`. You may change the links between nodes but not the node values.

## 5. Remove Nth Node From End of List

- **Difficulty:** Medium
- **LeetCode 19:** <https://leetcode.com/problems/remove-nth-node-from-end-of-list/>
- **Practice file:** [05_remove_nth_node_from_end_of_list.py](05_remove_nth_node_from_end_of_list.py)

**Question:** Given the head of a linked list, remove the `n`th node from the end and return the head. Follow-up: do it in one pass.

## 6. Copy List With Random Pointer

- **Difficulty:** Medium
- **LeetCode 138:** <https://leetcode.com/problems/copy-list-with-random-pointer/>
- **Practice file:** [06_copy_list_with_random_pointer.py](06_copy_list_with_random_pointer.py)

**Question:** Each node of a linked list has a `next` pointer and a `random` pointer to any node in the list or `null`. Return a deep copy made entirely of new nodes.

## 7. Add Two Numbers

- **Difficulty:** Medium
- **LeetCode 2:** <https://leetcode.com/problems/add-two-numbers/>
- **Practice file:** [07_add_two_numbers.py](07_add_two_numbers.py)

**Question:** Two non-negative integers are stored as linked lists with one digit per node, least significant digit first. Return their sum as a linked list in the same format.

## 8. Find the Duplicate Number

- **Difficulty:** Medium
- **LeetCode 287:** <https://leetcode.com/problems/find-the-duplicate-number/>
- **Practice file:** [08_find_the_duplicate_number.py](08_find_the_duplicate_number.py)

**Question:** An array of `n + 1` integers holds values from `1` to `n`, and exactly one value is repeated (two or more times). Return the repeated value without modifying the array and using constant extra space.

## 9. Reverse Linked List II

- **Difficulty:** Medium
- **LeetCode 92:** <https://leetcode.com/problems/reverse-linked-list-ii/>
- **Practice file:** [09_reverse_linked_list_ii.py](09_reverse_linked_list_ii.py)

**Question:** Given the head of a linked list and positions `left <= right` (1-indexed), reverse only the nodes from position `left` to position `right` and return the head.

## 10. Design Circular Queue

- **Difficulty:** Medium
- **LeetCode 622:** <https://leetcode.com/problems/design-circular-queue/>
- **Practice file:** [10_design_circular_queue.py](10_design_circular_queue.py)

**Question:** Design a fixed-size circular queue without using a built-in queue. Support `enQueue`, `deQueue`, `Front`, `Rear`, `isEmpty` and `isFull`.

## 11. LRU Cache

- **Difficulty:** Medium
- **LeetCode 146:** <https://leetcode.com/problems/lru-cache/>
- **Practice file:** [11_lru_cache.py](11_lru_cache.py)

**Question:** Design a cache with a fixed `capacity` that evicts the least recently used key when it overflows. Both `get(key)` (return `-1` if missing) and `put(key, value)` count as use and must run in O(1) average time.

## 12. LFU Cache

- **Difficulty:** Hard
- **LeetCode 460:** <https://leetcode.com/problems/lfu-cache/>
- **Practice file:** [12_lfu_cache.py](12_lfu_cache.py)

**Question:** Design a cache with a fixed `capacity` that evicts the least frequently used key when full, breaking ties by evicting the least recently used of them. `get` and `put` must run in O(1) average time.

## 13. Merge K Sorted Lists

- **Difficulty:** Hard
- **LeetCode 23:** <https://leetcode.com/problems/merge-k-sorted-lists/>
- **Practice file:** [13_merge_k_sorted_lists.py](13_merge_k_sorted_lists.py)

**Question:** Given an array of `k` sorted linked lists, merge them all into one sorted linked list and return its head.

## 14. Reverse Nodes in k-Group

- **Difficulty:** Hard
- **LeetCode 25:** <https://leetcode.com/problems/reverse-nodes-in-k-group/>
- **Practice file:** [14_reverse_nodes_in_k_group.py](14_reverse_nodes_in_k_group.py)

**Question:** Given the head of a linked list, reverse the nodes `k` at a time and return the new head. If fewer than `k` nodes are left at the end, leave them as they are. Change links only, not node values.
