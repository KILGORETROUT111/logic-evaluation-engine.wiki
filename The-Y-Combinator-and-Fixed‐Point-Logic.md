# The Y Combinator and Fixed-Point Logic

The `demo_y_combinator.py` file illustrates LEE's capacity for evaluating recursive, fixed-point expressions through combinatory logic.

---

## Purpose

To test whether LEE preserves variable substitution, scope resolution, and symbolic fixpoints — without requiring hardcoded recursion.

---

## Trace Summary

```
(EVAL) Expression: ((λx.xx)(λx.xx))
→ Recursively expands while maintaining identity rules.
→ Will JAM if infinite expansion without base-case.
```

---

## Why It Matters

This test reveals LEE's boundary-handling behavior under recursion. The failure to resolve into `ALIVE` is by design — it shows the system respects the logic of unresolved infinite regress under pure symbolic logic.

> "LEE does not hardcode recursion. It surfaces the *boundary* of logical resolution."
