# 6. Stack

14 problems: 4 Easy, 8 Medium, 2 Hard. [Back to all topics](../README.md)

## 1. Baseball Game

- **Difficulty:** Easy
- **LeetCode 682:** <https://leetcode.com/problems/baseball-game/>
- **Practice file:** [01_baseball_game.py](01_baseball_game.py)

**Question:** Process a list of score operations: an integer records a new score, `+` records the sum of the previous two scores, `D` records double the previous score, and `C` removes the previous score. Return the sum of all scores on the record at the end.

## 2. Valid Parentheses

- **Difficulty:** Easy
- **LeetCode 20:** <https://leetcode.com/problems/valid-parentheses/>
- **Practice file:** [02_valid_parentheses.py](02_valid_parentheses.py)

**Question:** Given a string containing only `()[]{}`, determine whether every opening bracket is closed by the same type of bracket in the correct order.

## 3. Implement Stack Using Queues

- **Difficulty:** Easy
- **LeetCode 225:** <https://leetcode.com/problems/implement-stack-using-queues/>
- **Practice file:** [03_implement_stack_using_queues.py](03_implement_stack_using_queues.py)

**Question:** Implement a last-in-first-out stack using only standard queue operations. Support `push`, `pop`, `top` and `empty`.

## 4. Implement Queue using Stacks

- **Difficulty:** Easy
- **LeetCode 232:** <https://leetcode.com/problems/implement-queue-using-stacks/>
- **Practice file:** [04_implement_queue_using_stacks.py](04_implement_queue_using_stacks.py)

**Question:** Implement a first-in-first-out queue using only two stacks. Support `push`, `pop`, `peek` and `empty`. Follow-up: make every operation amortized O(1).

## 5. Min Stack

- **Difficulty:** Medium
- **LeetCode 155:** <https://leetcode.com/problems/min-stack/>
- **Practice file:** [05_min_stack.py](05_min_stack.py)

**Question:** Design a stack that supports `push`, `pop`, `top` and `getMin` (retrieve the minimum element), all in O(1) time.

## 6. Evaluate Reverse Polish Notation

- **Difficulty:** Medium
- **LeetCode 150:** <https://leetcode.com/problems/evaluate-reverse-polish-notation/>
- **Practice file:** [06_evaluate_reverse_polish_notation.py](06_evaluate_reverse_polish_notation.py)

**Question:** Evaluate an arithmetic expression given as tokens in Reverse Polish Notation. The operators are `+`, `-`, `*` and `/`, and integer division truncates toward zero.

## 7. Asteroid Collision

- **Difficulty:** Medium
- **LeetCode 735:** <https://leetcode.com/problems/asteroid-collision/>
- **Practice file:** [07_asteroid_collision.py](07_asteroid_collision.py)

**Question:** Each integer is an asteroid: its absolute value is its size, and its sign is its direction (positive moves right, negative moves left), all at the same speed. When two meet, the smaller one explodes, and if they are equal both explode. Return the state after all collisions.

## 8. Daily Temperatures

- **Difficulty:** Medium
- **LeetCode 739:** <https://leetcode.com/problems/daily-temperatures/>
- **Practice file:** [08_daily_temperatures.py](08_daily_temperatures.py)

**Question:** Given an array of daily temperatures, return an array where position `i` is the number of days after day `i` until a warmer temperature, or `0` if there is none.

## 9. Online Stock Span

- **Difficulty:** Medium
- **LeetCode 901:** <https://leetcode.com/problems/online-stock-span/>
- **Practice file:** [09_online_stock_span.py](09_online_stock_span.py)

**Question:** Design a class whose `next(price)` receives each day's stock price and returns its span: the number of consecutive days, ending today and including today, with a price less than or equal to today's.

## 10. Car Fleet

- **Difficulty:** Medium
- **LeetCode 853:** <https://leetcode.com/problems/car-fleet/>
- **Practice file:** [10_car_fleet.py](10_car_fleet.py)

**Question:** Cars start at different positions on a one-lane road and drive toward `target` at given speeds. A car cannot pass another; when it catches up, it joins that car's fleet and moves at the slower speed. Return how many fleets reach the target. A car that catches a fleet exactly at the target counts as part of it.

## 11. Simplify Path

- **Difficulty:** Medium
- **LeetCode 71:** <https://leetcode.com/problems/simplify-path/>
- **Practice file:** [11_simplify_path.py](11_simplify_path.py)

**Question:** Given an absolute Unix-style path, return its simplified canonical form: resolve `.` and `..`, collapse repeated slashes, and drop any trailing slash. Names such as `...` are ordinary directory names.

## 12. Decode String

- **Difficulty:** Medium
- **LeetCode 394:** <https://leetcode.com/problems/decode-string/>
- **Practice file:** [12_decode_string.py](12_decode_string.py)

**Question:** Decode a string in which `k[encoded]` means the text in the brackets is repeated exactly `k` times. Brackets may be nested, and the input is always valid.

## 13. Maximum Frequency Stack

- **Difficulty:** Hard
- **LeetCode 895:** <https://leetcode.com/problems/maximum-frequency-stack/>
- **Practice file:** [13_maximum_frequency_stack.py](13_maximum_frequency_stack.py)

**Question:** Design a stack-like structure where `push(val)` adds a value and `pop()` removes and returns the most frequent value. On a tie, remove the tied value closest to the top.

## 14. Largest Rectangle in Histogram

- **Difficulty:** Hard
- **LeetCode 84:** <https://leetcode.com/problems/largest-rectangle-in-histogram/>
- **Practice file:** [14_largest_rectangle_in_histogram.py](14_largest_rectangle_in_histogram.py)

**Question:** Given the bar heights of a histogram where every bar has width 1, return the area of the largest rectangle that fits inside it.
