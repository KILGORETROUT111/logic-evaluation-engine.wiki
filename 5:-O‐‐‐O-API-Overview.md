# 🧰 O---O API Overview

LEE exposes a modular API framework for symbolic logic pipelines. This is called the `O---O` API.

---

## 📡 Interfaces

- `ExpressionInterface` – Handles creation and manipulation of symbolic expressions
- `EvaluationInterface` – Applies rules and traces evaluation paths
- `SubstitutionInterface` – Resolves memory-bound substitutions and variable anchoring
- `PhaseControlInterface` – Manages phase transitions (A→B, B→B, etc.)
- `ExportInterface` – For trace exports, visualizers, and external system bindings

---

## 📈 Future Exposure

- Planned REST/CLI endpoints
- API tokens for secured phase evaluation
- Open format for symbolic trace exchange (LEE-TX)

← [Back to Home](Home)