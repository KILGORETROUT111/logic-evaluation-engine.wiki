## 🔁 Diagnostic Logic Engine: System Overview

### 1. Live Observation Stream

- Incoming symptom or event observations (e.g., `{"patient_id": "P003", "symptom": "fever", "phase": "initial"}`) are timestamped and assigned a confidence level.
- These are routed through a `symptom_feed.py` parser or CLI ingestion into the evaluation pipeline.

### 2. Memory Model

- Each patient has a unique record (`/jam_store/memdb/P003.json`), storing past observations in a chronological memory stack.
- Observations are written using `memory_push()` and retrieved with `memory_lookup()`.
- This enables stateful diagnostic evaluation — context-sensitive to prior events.

### 3. Evaluation Logic

- Core logic resides in `diagnostic_phase_engine.py` and its logic module.
- It resolves the new input against memory using symbolic reasoning.
- Outcomes:
  - `{"status": "resolved", "diagnosis": "Likely measles"}`
  - `{"status": "jammed", "trace": {"contradiction": True, "conflict": ("fever", "hypothermia")}}`

### 4. JAM Detection and Archive

- Contradictory logic states (e.g., hypothermia after fever in same phase vector) are JAMMED.
- JAMs are stored as JSON files with rich metadata in `/jam_store/jam_dump/`.
- Each JAM has a unique file ID (e.g., `JAM_P003_hypothermia_2025-07-28T16-32-01.840375.json`).
- Archive includes:
  ```json
  {
    "patient_id": "P003",
    "symptom": "hypothermia",
    "phase": "recall",
    "result": {
      "contradiction": true,
      "conflict": ["fever", "hypothermia"]
    },
    "timestamp": "2025-07-28T16:32:01.840375"
  }
  ```

### 5. SVG Rendering

- The JAM is visually rendered using `visualize_archive.py` and `render_patient_phase_flow.py`.
- Diagrams include directional arrows, color-coded regions (MEM → ALIVE → JAM), and patient flows.
- Phase lattices are saved as SVGs into `/evaluation/jam_store/svg_out/`.
- CLI-trigger or hybrid modes supported.

### 6. Upcoming: Timeline Replay + Re-evaluation

- We are now wiring the ability to:
  - Reconstruct a patient’s timeline from memory.
  - Replay it step-by-step into the diagnostic engine.
  - Trigger reevaluation for future hypothetical/retrospective analysis.

This capability will enable advanced use in medical, legal, and defense verticals.

---
