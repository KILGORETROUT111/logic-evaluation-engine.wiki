# Test Coverage and Stress Testing

v1.0 ships with a complete **stress test suite** under `tests/stress`.

---

## ✔️ Status

| Test File                            | Status  |
|-------------------------------------|---------|
| test_alpha_rename.py                | ✅ PASS |
| test_deep_applications.py           | ✅ PASS |
| test_eval.py                        | ✅ PASS |
| test_invalid_expr_safe_failure.py   | ✅ PASS |
| test_lambda_and_scope.py           | ✅ PASS |
| test_lambda_identity_control.py     | ✅ PASS |
| test_large_substitution_set.py      | ✅ PASS |
| test_nested_lambdas.py              | ✅ PASS |
| test_quantifier_and_define.py       | ✅ PASS |
| test_quantifier_universal_failure.py| ✅ PASS |
| test_state_phase_cycling.py         | ✅ PASS |

---

## Trace Helpers

Files in `/utils/` include:

- `trace_helper.py`
- `alpha_rename.py`
- `log_test_template.md`

Use these for readable debug traces, proof validation, and state cycling.
