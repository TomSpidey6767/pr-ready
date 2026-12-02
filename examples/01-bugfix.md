# Example: bug fix

## Input diff

```diff
--- a/src/pricing.py
+++ b/src/pricing.py
@@ def apply_discount(total, percent):
-    return total - total * percent / 10
+    return total - total * percent / 100
```

## Output

**Commit message**

```
fix(pricing): compute discount as a percentage of 100

apply_discount divided by 10, so a 10% discount removed the entire
total. Divide by 100 to match the documented percent semantics.
```

**Review findings**

- Should fix: no regression test. Add a test asserting `apply_discount(200, 10) == 180`.
- Nit: none.

**Docs to update**

None needed.

**PR description**

```markdown
## What
Fixes the discount calculation in `apply_discount`.

## Why
Discounts were ten times too large (10% removed 100% of the total).

## Testing
Not verified yet. A regression test is recommended before merging.
```
