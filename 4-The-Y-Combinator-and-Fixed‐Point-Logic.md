# 🔁 The Y Combinator and Fixed-Point Logic

LEE uses a modified Y combinator to handle recursive rule application and trace closure.

---

## 🎯 Purpose

- Enable reasoning over loops: belief, suspicion, prediction
- Resolve symbolic stability where direct derivation is unavailable

---

## 🧬 Trace Summary

The evaluator tracks whether symbolic chains return to a prior state.  
If so, it enters a fixed-point resolution mode, optionally terminating or recursing again.

---

## ❗ Why It Matters

Recursive structures like medical diagnosis loops or legal conditionality require safe self-reference.

← [Back to Home](Home)