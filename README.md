# CommunityHub Modeler — Prototype (v0.1)

A working seed of the engine specified in the **Technical Manual (Vol. 2)** and
**System Design Approach (Vol. 1)**. Pure Python 3, no dependencies.

```
python3 demo.py
```

The demo replays the manual's worked example as five conversational turns:

1. **Echo card** — a parsed prompt ("5 MW TPO lease, $2.10/W, 7%, 20-year term")
   is restated with units, defaults flagged, and an assumption-set hash, before
   any computation (Manual A6).
2. **Solve** — bisection finds the year-1 lease payment that delivers a 9.5%
   sponsor IRR ($730,629), then runs the full model: monthly engine, annual
   pro forma, sponsor IRR/NPV/payback, min/avg DSCR, ITC transfer proceeds at
   month 11, host cost-benefit (net savings, SIR), and the checks report —
   which correctly **flags min DSCR 1.0x below the 1.25x target** (Manual A3–A4).
3. **Patch** — "what if interest is 8.5%?" via an audit-logged assumption patch.
4. **Patch** — "make it 3 MW at $2.25/W".
5. **Explain** — deterministic one-at-a-time driver decomposition: the rate
   change contributes −9.77 pp of sponsor IRR (Manual A6 explanation pattern).

Plus: the assumption **audit log** (who/what/why per version) and **lineage**
walk (what feeds DSCR). Full 20-year pro forma exports to `proforma_base.csv`
with the run's recipe hash.

## Files
- `model.py` — schema with units/ranges/enums; Model (patches + audit log +
  hash); monthly time engine; TPO-lease structure (capex/ITC/transfer,
  revenue, opex, mortgage & DSCR-sculpted debt, simplified tax, returns, host
  CBA); checks framework; robust IRR (grid-bracketed, multi-root guarded);
  lease-for-IRR solver; explain().
- `demo.py` — the five-turn conversation, simulated at the parsed-parameter
  level (the LLM layer's output), everything downstream real.

## Deliberate simplifications (v0.1 → build plan Phase 1)
Annual-lag-free taxes paid each December; 5-yr SL stand-in for MACRS remainder;
no construction period/IDC; no VDER hourly valuation (lease/PPA revenue only);
no reserves/DSRA; single structure. Each maps to a specified module in the
Technical Manual A3.
