# 2b - Contradiction Ring Buffer (CRB)

## Overview

The **Contradiction Ring Buffer (CRB)** is a bounded, cyclical data structure designed to hold unresolved contradictions that arise within the Logic Evaluation Engine (LEE). Rather than treat contradictions as terminal failures, the CRB treats them as epistemic structures in flux — capable of resolution, decay, or permanent contradiction.

It aligns tightly with the phase-space loop:  
**[JAM] → MEM → ALIVE → JAM**

## Motivation

- In **diagnostic logic**, not all contradictions should halt the system.
- In **symbolic AI**, maintaining tension without collapse increases resilience.
- In **medical inference**, contradictory symptoms must be retained, not discarded.

## Conceptual Model

### Ring Structure

Contradictions are stored in a `CRBBuffer`, a bounded circular queue that:
- Holds contradictions with metadata
- Cycles them through phase transitions
- Allows for entropy, decay, or breakthrough

### ContradictionObject Fields

- `id`: Unique hash or symbolic identifier
- `origin_phase`: Phase when contradiction occurred (e.g., ALIVE, MEM)
- `fidelity`: Signal strength or logical integrity
- `timestamp`: When contradiction was first logged
- `attempts`: Number of resolution attempts

## Operational Loop

Contradictions cycle:

```text
[JAM] → MEM (record attempt) → ALIVE (reactivate) → JAM (re-jammed if unresolved)
```

Each step:
- Tries resolution if fidelity is high
- Low-fidelity contradictions degrade over time
- Archived if fully degraded

## Sample Scaffolding

```python
from collections import deque
from datetime import datetime

class ContradictionObject:
    def __init__(self, cid, origin, fidelity):
        self.id = cid
        self.origin_phase = origin
        self.fidelity = fidelity
        self.timestamp = datetime.now()
        self.attempts = 0

    def decay(self, factor=0.1):
        self.fidelity -= factor
        self.attempts += 1
        return self.fidelity <= 0

class CRBBuffer:
    def __init__(self, max_len=64):
        self.buffer = deque(maxlen=max_len)

    def add(self, contradiction_obj):
        self.buffer.append(contradiction_obj)

    def process(self):
        for c in list(self.buffer):
            if c.decay():
                self.archive(c)
            elif c.fidelity > 0.7:
                self.resolve(c)

    def resolve(self, c):
        # Phase-switch or logic rewrite
        print(f"Resolved {c.id}")

    def archive(self, c):
        print(f"Archived {c.id}")
        self.buffer.remove(c)
```

## Uses

- Model **long-term unresolved inference**
- Integrate **contradiction recovery** into JAM → MEM loop
- Support **probabilistic logic systems** where confidence degrades

## Future Ideas

- Integrate `fidelity` into PhaseRotationEngine
- Visualize contradiction decay over time (graph)
- Layer CRB atop existing PhaseStateEvaluator hooks

---

✳️ License: GPL 3.0  
© LEE Project 2025 — [logic-evaluation-engine](https://github.com/KILGORETROUT111/logic-evaluation-engine)