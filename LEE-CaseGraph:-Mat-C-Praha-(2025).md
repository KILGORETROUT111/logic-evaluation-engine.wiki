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

Neutral **CaseGraph** demo for evaluating Czech-law obligations vs. observed acts in the Mat / C Praha matter.

This is a working, self-contained code sample with CLI and example JSON output.

---

LEE / CaseGraph – Case: Mat_C Praha 2025

Purpose: Evaluate Czech-law obligations vs. observed acts using a graph of norms ↔ events.

Output: structured verdict with breach-likelihood scores and traceable justifications.


```

# Minimal expression set illustrating the issue:
grieg-cli --expr '~false & (true | false)' --mem --ast
grieg-cli --expr '@mem(true -> false)'    --mem --pretty
# (If you can, add a sanitized JSONL snippet from the case.)

