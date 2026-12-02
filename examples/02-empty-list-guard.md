# Example: small guard clause (real output, trimmed)

This is real output from testing the skill in v0.1.0. It was accurate but too long for a 3-line change, which led to the proportionality rule added in v0.1.1.

## Input diff

```diff
--- a/src/utils.py
+++ b/src/utils.py
@@ def get_average(numbers):
-    return sum(numbers) / len(numbers)
+    if not numbers:
+        return 0
+    return sum(numbers) / len(numbers)
```

## What the skill caught

- **Should fix:** no regression test. Add `assert get_average([]) == 0`.
- **Should fix:** `if not numbers` raises `ValueError` for NumPy arrays; `len(numbers) == 0` is safer and consistent with the next line.
- **Design question:** returning `0` is ambiguous because the average of an empty list is undefined. `None` or a `ValueError` would be more explicit. Pick one and document it.
- **Behavior change:** code that caught `ZeroDivisionError` for this case will no longer reach its `except`.

## Commit message

```
fix(utils): return 0 from get_average on empty input

get_average([]) raised ZeroDivisionError because it divided by
len(numbers) == 0. Return 0 for empty input instead.
```
