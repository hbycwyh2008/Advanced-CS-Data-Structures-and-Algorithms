# 01 — Algorithm Analysis and Big O

## Objectives

Distinguish input size, operation count, time complexity and auxiliary space complexity. Recognize constant, logarithmic, linear and quadratic growth.

## Study

- [Interactive textbook](https://runestone.academy/ns/books/published/pythonds3/index.html?mode=browsing): Algorithm Analysis.
- [Stanford Algorithms Specialization](https://www.coursera.org/specializations/algorithms): selected introductory analysis videos.

## Worked example

```python
def contains_pair(values, target):
    seen = set()
    for x in values:
        if target - x in seen:
            return True
        seen.add(x)
    return False
```

For `values = [4, 7, 2, 9]` and `target = 11`, trace `seen` before each iteration and stop when the answer is found. With ordinary hash-table assumptions, expected time is O(n) and auxiliary space is O(n). Compare with checking all distinct index pairs: O(n²) worst-case time and O(1) auxiliary space.

A complexity bound describes growth with input size, not the precise runtime on a particular machine.

Continue with [practice](../Practice/01-Complexity-Practice.md).
