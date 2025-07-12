# O---O API Overview

The `O---O API` defines LEE's modular architecture. It offers a clean interface for interacting with logical expressions, transformations, and traceable evaluation.

---

## Interfaces

- **ExpressionInterface** – Define & manipulate logical expressions
- **EvaluationInterface** – Core recursive evaluation logic
- **SubstitutionInterface** – Handles logical substitution maps
- **PhaseControlInterface** – State-phase encoding & transitions
- **ExportInterface** – Output traces & log proof steps

Each interface is **pure**, **composable**, and designed for **fidelity in logical inference**.

---

## Future Exposure

Plans for CLI, REST API, and symbolic microservices via this core interface are anticipated in later releases.
