> **ARCHIVAL CASE STUDY (LEE → Grieg lineage)**  
> Historical record of a 2025 field use of LEE.  
> Purpose: document **technical lessons** that informed Grieg’s design.  
> Names and sensitive details may be redacted; no allegations or evaluations of individuals.  
> For the current engine/spec, see Grieg: https://github.com/KILGORETROUT111/Grieg


**TL;DR (for funders):**
• Problem: production decision logic produced inconsistent outcomes under uncertainty.
• Intervention: LEE’s four-fold (basis5) phases exposed boundary/jam states and witness absence.
• Outcome: fewer silent failures; clearer “why” trail; next-step: formalized in Grieg.
• Evidence: minimal expressions + before/after traces (redacted).
• Relevance: motivates Grieg’s conservativity-on-F and sink bookkeeping for →-chains.
• Limitations: single-case; non-experimental; anonymized.


# LEE CaseGraph: Mat / C Praha (2025)

Neutral **CaseGraph** demo for evaluating Czech-law obligations vs. observed acts in the Mat / C Praha matter.
This is a working, self-contained code sample with CLI and example JSON output.

---
## Python module
```python
# LEE / CaseGraph – Case: Matula_CSSPraha_2025
# Purpose: Evaluate Czech-law obligations vs. observed acts using a graph of norms ↔ events.
# Output: structured verdict with breach-likelihood scores and traceable justifications.

from dataclasses import dataclass, field
from typing import List, Dict, Optional
from hashlib import sha256
import argparse, json

# ---------- Core types ----------

@dataclass
class Actor:
    id: str
    label: str
    kind: str  # "person", "org", "authority"

@dataclass
class Norm:
    id: str
    source: str   # e.g., "Act 108/2006 Coll.; Istanbul Conv. Art. 18, 22"
    citation: str # short legal pointer
    duty: str     # machine-brief duty statement
    scope: str    # who the duty binds
    weight: float # normative weight 0–1

@dataclass
class Evidence:
    id: str
    kind: str   # "doc", "email", "judgment", "ack"
    title: str
    date: str   # ISO or placeholder
    hash_hex: Optional[str] = None
    notes: str = ""

@dataclass
class Event:
    id: str
    date: str       # ISO or placeholder
    actor_id: str
    act: str        # short verb phrase
    content: str    # salient excerpt / paraphrase
    evidence_ids: List[str] = field(default_factory=list)

@dataclass
class Link:
    # directed edge linking norms to events (supports contradiction detection)
    id: str
    src_norm: str
    dst_event: str
    relation: str   # "requires", "contradicted_by", "supported_by"

# ---------- Case graph ----------

class CaseGraph:
    def __init__(self, case_id: str):
        self.case_id = case_id
        self.actors: Dict[str, Actor] = {}
        self.norms: Dict[str, Norm] = {}
        self.events: Dict[str, Event] = {}
        self.evidence: Dict[str, Evidence] = {}
        self.links: List[Link] = []

    # Builders
    def add_actor(self, a: Actor): self.actors[a.id] = a
    def add_norm(self, n: Norm): self.norms[n.id] = n
    def add_event(self, e: Event): self.events[e.id] = e
    def add_evidence(self, ev: Evidence): self.evidence[ev.id] = ev
    def add_link(self, l: Link): self.links.append(l)

    # Utilities
    def evidence_hash(self, content_bytes: bytes) -> str:
        return sha256(content_bytes).hexdigest()

# ---------- Instantiate case ----------

G = CaseGraph(case_id="Matula_CSSPraha_2025")

# Actors
G.add_actor(Actor("A1", "Mgr. et Mgr. Martin Matula", "person"))
G.add_actor(Actor("A2", "CSS Praha – Intervenční centrum", "org"))
G.add_actor(Actor("A3", "Complainant (W.A.P.)", "person"))

# Norms (Czech law + Istanbul Convention)
G.add_norm(Norm(
    id="N1",
    source="Act No. 108/2006 Coll.; Istanbul Convention Art. 18, 22",
    citation="—",
    duty="Provide DV intervention without arbitrary withdrawal; act on risk; avoid downgrading verified abuse to ‘conflict’.",
    scope="DV service providers & their agents",
    weight=0.95
))

G.add_norm(Norm(
    id="N2",
    source="Czech Criminal Code",
    citation="§ 329 TZ",
    duty="Avoid abuse of authority by omission when a bound duty to act exists.",
    scope="Persons entrusted with public-interest protective functions",
    weight=0.90
))

G.add_norm(Norm(
    id="N3",
    source="Czech Criminal Code",
    citation="§ 345 (křivé obvinění) / § 184 (pomluva)",
    duty="Do not knowingly assert false incriminating facts (e.g., fabricated recording).",
    scope="Any person",
    weight=0.70
))

# Evidence (placeholders: replace <...> with your real hashes/dates)
G.add_evidence(Evidence(
    id="E_MUNO",
    kind="judgment",
    title="Civil judgment (MUNO) against spouse",
    date="<YYYY-MM-DD>",
    hash_hex="<MUNO_DOC_HASH>",
    notes="Binding civil finding; anchor for ‘grounded abuse’"
))

G.add_evidence(Evidence(
    id="E_EMAIL1",
    kind="email",
    title="Email: commitment to assess grounds for preliminary measure",
    date="<YYYY-MM-DD>",  # Monday email
    hash_hex="<HASH_EMAIL1>",
    notes="Acknowledges duty to assess"
))

G.add_evidence(Evidence(
    id="E_EMAIL2",
    kind="email",
    title="Email: termination; reframes as ‘conflictual relationship’; requests deletion of alleged recording",
    date="<YYYY-MM-DD>",
    hash_hex="<HASH_EMAIL2>",
    notes="Euphemism + withdrawal; adds recording allegation"
))

# Events
G.add_event(Event(
    id="EV_ACK_DUTY",
    date="<YYYY-MM-DD>",
    actor_id="A1",
    act="acknowledges_duty_to_assess",
    content="“I agreed to go through the files… to assess if there are grounds for preliminary measure.”",
    evidence_ids=["E_EMAIL1"]
))

G.add_event(Event(
    id="EV_TERMINATE",
    date="<YYYY-MM-DD>",
    actor_id="A1",
    act="terminates_services_with_euphemism",
    content="Labels situation ‘conflictual relationship’; refuses further services; redirects to other NGO.",
    evidence_ids=["E_EMAIL2"]
))

G.add_event(Event(
    id="EV_BINDING_JUDGMENT",
    date="<YYYY-MM-DD>",
    actor_id="A3",
    act="presents_binding_civil_judgment",
    content="Civil judgment (MUNO) confirming liability in a civil DV matter.",
    evidence_ids=["E_MUNO"]
))

G.add_event(Event(
    id="EV_FALSE_RECORDING_ACCUSATION",
    date="<YYYY-MM-DD>",
    actor_id="A1",
    act="alleges_unauthorized_recording",
    content="Requests deletion of a recording said to be made without consent; complainant states no such recording was made.",
    evidence_ids=["E_EMAIL2"]
))

# Links (normative expectations vs. factual behavior)
G.add_link(Link("L1", "N1", "EV_ACK_DUTY", "supported_by"))        # duty acknowledged
G.add_link(Link("L2", "N1", "EV_BINDING_JUDGMENT", "supported_by")) # objective grounds exist
G.add_link(Link("L3", "N1", "EV_TERMINATE", "contradicted_by"))     # withdrawal + euphemism
G.add_link(Link("L4", "N2", "EV_TERMINATE", "contradicted_by"))     # omission where duty exists
G.add_link(Link("L5", "N3", "EV_FALSE_RECORDING_ACCUSATION", "requires"))  # will check falsity

# ---------- Evaluation rules ----------

def behavioural_alibi_present(G: CaseGraph) -> bool:
    """Pattern: acknowledge duty -> later euphemistic downgrade + withdrawal."""
    ack = G.events.get("EV_ACK_DUTY")
    term = G.events.get("EV_TERMINATE")
    if not (ack and term):
        return False
    return "conflictual" in term.content.lower()

def binding_judgment_ignored(G: CaseGraph) -> bool:
    """True if a binding civil judgment is in evidence but later communications downgrade to ‘conflict’."""
    j = G.events.get("EV_BINDING_JUDGMENT")
    term = G.events.get("EV_TERMINATE")
    if not (j and term):
        return False
    return "conflictual" in term.content.lower()

def score_breach_omission(G: CaseGraph) -> float:
    """Composite for omission (§329) + service-duty breach (Act 108/2006 + Istanbul)."""
    s = 0.0
    s += 0.35 if "EV_ACK_DUTY" in G.events else 0.0
    s += 0.35 if "EV_BINDING_JUDGMENT" in G.events else 0.0
    s += 0.30 if behavioural_alibi_present(G) else 0.0
    return round(s, 3)

def score_behavioural_alibi(G: CaseGraph) -> float:
    s = 0.0
    if behavioural_alibi_present(G): s += 0.5
    if binding_judgment_ignored(G): s += 0.5
    return round(s, 3)

def score_false_accusation(G: CaseGraph, recording_exists: Optional[bool]) -> float:
    if "EV_FALSE_RECORDING_ACCUSATION" not in G.events:
        return 0.0
    if recording_exists is None:
        return 0.3  # pending
    return 0.75 if recording_exists is False else 0.0

def verdict(G: CaseGraph, recording_exists: Optional[bool] = None) -> Dict:
    v = {
        "case_id": G.case_id,
        "actors": {k: vars(v) for k, v in G.actors.items()},
        "scores": {
            "duty_omission_breach": score_breach_omission(G),
            "behavioural_alibi":    score_behavioural_alibi(G),
            "false_accusation":     score_false_accusation(G, recording_exists),
        },
        "flags": {
            "binding_judgment_ignored": binding_judgment_ignored(G),
            "alibi_detected": behavioural_alibi_present(G),
        },
        "norms": {k: vars(v) for k, v in G.norms.items()},
        "evidence": {k: vars(v) for k, v in G.evidence.items()},
        "events": {k: vars(v) for k, v in G.events.items()},
        "links": [vars(l) for l in G.links],
        "justification": []
    }

    # Human-readable justification
    if v["scores"]["duty_omission_breach"] >= 0.8:
        v["justification"].append("High likelihood of breach: acknowledged duty + binding civil judgment + withdrawal via euphemism (N1, N2).")
    elif v["scores"]["duty_omission_breach"] >= 0.6:
        v["justification"].append("Substantial likelihood of breach: duty acknowledged and later contradicted by withdrawal; judgment present.")
    else:
        v["justification"].append("Insufficient composite for high breach likelihood; verify evidence links or dates.")

    if v["flags"]["alibi_detected"]:
        v["justification"].append("Behavioural alibi detected: acknowledgement + refusal framed as ‘conflictual relationship’.")
    if v["flags"]["binding_judgment_ignored"]:
        v["justification"].append("Binding civil judgment appears ignored/downgraded.")

    if v["scores"]["false_accusation"] >= 0.7:
        v["justification"].append("False-accusation risk elevated: allegation of unauthorized recording contradicted by evidence.")
    elif v["scores"]["false_accusation"] == 0.3:
        v["justification"].append("False-accusation check pending: need definitive evidence whether any recording exists.")

    return v

# ---------- CLI ----------

if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="LEE CaseGraph verdict evaluator")
    parser.add_argument("--json", action="store_true", help="Emit verdict as JSON")
    parser.add_argument("--recording-exists", type=str, default="none",
                        help="true | false | none")
    args = parser.parse_args()

    rec_map = {"true": True, "false": False, "none": None}
    recording_exists = rec_map.get(args.recording_exists.lower(), None)

    out = verdict(G, recording_exists=recording_exists)

    if args.json:
        print(json.dumps(out, indent=2, ensure_ascii=False))
    else:
        from pprint import pprint
        pprint(out)

```

## Usage
```bash
# Emit verdict as JSON (assume no recording exists)
python casegraph_matula.py --json --recording-exists=false
```

## Example JSON output
```json
{
  "case_id": "Matula_CSSPraha_2025",
  "scores": {
    "duty_omission_breach": 1.0,
    "behavioural_alibi": 1.0,
    "false_accusation": 0.75
  },
  "flags": {
    "binding_judgment_ignored": true,
    "alibi_detected": true
  },
  "justification": [
    "High likelihood of breach: acknowledged duty + binding civil judgment + withdrawal via euphemism (N1, N2).",
    "Behavioural alibi detected: acknowledgement + refusal framed as ‘conflictual relationship’.",
    "Binding civil judgment appears ignored/downgraded.",
    "False-accusation risk elevated: allegation of unauthorized recording contradicted by evidence."
  ]
}
```

# Minimal expression set illustrating the issue:
grieg-cli --expr '~false & (true | false)' --mem --ast
grieg-cli --expr '@mem(true -> false)'    --mem --pretty
# (If you can, add a sanitized JSONL snippet from the case.)

