# 3842. Toggle Light Bulbs

- **Difficulty:** Easy
- **Link:** https://leetcode.com/problems/toggle-light-bulbs/description/
- **Time Complexity:** `O(n + M)` where `M = 100`
- **Space Complexity:** `O(M)`

## Approach

Maintain a boolean array `on[101]` initialized to `false`. For each bulb index `b` in `bulbs`, toggle `on[b] = !on[b]`. Finally, iterate `i` from `1` to `100` in ascending order and collect all indices where `on[i]` is `true`.
