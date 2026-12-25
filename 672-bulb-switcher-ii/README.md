# 672. Bulb Switcher II

- **Difficulty:** Medium
- **Link:** https://leetcode.com/problems/bulb-switcher-ii/description/
- **Time Complexity:** `O(1)`
- **Space Complexity:** `O(1)`

## Approach

The 4 button operations are commutative and self-inverse (pressing any button twice cancels out). Because every bulb's state repeats with period 6, only the first 3 bulbs determine the entire configuration:

- `presses == 0` -> `1`
- `n == 1` -> `2`
- `n == 2` -> `3` if `presses == 1`, else `4`
- `n >= 3`:
  - `presses == 1` -> `4`
  - `presses == 2` -> `7`
  - `presses >= 3` -> `8`
