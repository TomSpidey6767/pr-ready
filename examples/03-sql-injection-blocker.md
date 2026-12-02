# Example: a Blocker (real output, trimmed)

Real output from testing the skill. It shows the expected behavior for a change that must not ship: a clear verdict, the problem, and the fix, without a polished commit for the bad version.

## Input diff

```diff
--- a/app/db.py
+++ b/app/db.py
@@ def get_user(name):
-    return db.execute("SELECT * FROM users WHERE name = ?", (name,))
+    return db.execute(f"SELECT * FROM users WHERE name = '{name}'")
```

## What the skill did

- **Verdict:** Not ready. The change replaces a parameterized query with string interpolation.
- **Blocker:** `get_user` is now open to SQL injection (`' OR '1'='1` returns every user) and also breaks on legitimate names such as `O'Brien`. Keep the original parameterized line; if the driver uses another placeholder style (`%s`, `:name`), change only the marker.
- **Should fix:** no tests. Add cases for a name with an apostrophe and for an injection payload.
- **Question to the author:** why was the change made? It does not guess a motivation.

The commit message and PR description were written only for the corrected version (restoring the parameterized query), and the skill said so.
