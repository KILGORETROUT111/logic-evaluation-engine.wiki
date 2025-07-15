
# 🩺 Medical Use Case – v1.1 Diagnostic Logic Engine

This page outlines the symbolic design, evaluation logic, and counterfactual reasoning used in the medical use case of the Logic Evaluation Engine (LEE), scheduled for formal release in **v1.1**.

---

## 🔍 Purpose

To create a phase-aware, symbolic diagnostic inference engine that:
- Accepts symptom input in symbolic form
- Infers potential diagnoses based on configured rule sets
- Applies counterfactual reasoning for enhanced differential logic
- Suggests testable actions for further investigation

---

## 📥 Symbolic Input Feed (Phase A)

A typical input is structured like this:

```python
{
  "phase": "A",
  "input": {
    "symptoms": [
      Functor("Symptom", ["fever"]),
      Functor("Symptom", ["dry_cough"]),
      Functor("Symptom", ["shortness_of_breath"]),
    ],
    "patient_meta": [
      Functor("Age", [65]),
      Functor("SmokingHistory", [True])
    ]
  },
  "ruleset": "RespiratoryCluster1"
}
```

---

## 🧠 Evaluation Logic

### ✅ If `Symptom(fever)` is present:

```python
DiagnosisCandidate(COVID19)
SuggestTest(PCR)
```

### ✅ If smoking history and age match:

```python
DiagnosisCandidate(COPD)
SuggestTest(ChestXRay)
```

---

## 🔁 Counterfactual Handling

When `¬Symptom(fever)` is asserted:

- `COVID19` is **excluded** from candidate diagnoses
- A `Flag(Run_InfluenzaCheck)` is triggered

This reflects the counterfactual engine working in **Phase A → A** transformations.

---

## 🔬 Example Rule (A → B):

```python
Rule(
    premise=[
        Functor("Symptom", ["fever"]),
        Functor("Symptom", ["dry_cough"]),
        Functor("Symptom", ["shortness_of_breath"]),
    ],
    conclusion=Functor("DiagnosisCandidate", ["COVID19"]),
    phase="A→B"
)
```

---

## 🧪 Test Coverage

Tests are defined in `tests/test_diagnostic_engine.py` and validate:
- Normal flow (`Symptom(fever)` present)
- Counterfactual flow (`¬Symptom(fever)` present)
- Result correctness and action suggestions

---

## 🧬 Future Directions

- Additional modules: Pulmonary, Neurological, GI
- Phase recursion for multi-stage inference
- Temporal traces for progressive diagnosis
- Quantifier integration (v1.2+)

---

← [Back to Medical Use Case – v1.1 Roadmap](7:-LEE-Medical-Use-Case-–-v1.1-Roadmap)
