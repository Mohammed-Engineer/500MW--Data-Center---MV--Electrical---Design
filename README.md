# 50MW Hyperscale Data Center — MV Electrical Design

**Prepared by:** Mohammed Azam Ali MIET — Electrical Design Engineer  
**Date:** May 2026 | **Standard:** IEC 61936, IEC 60076, IEC 60909, BS 7671

---

## Project Overview

Complete MV/HV power distribution system design for a 50MW hyperscale data center (UK).  
Full power hierarchy from 33kV utility supply → 11kV MV distribution → 415V LV final distribution.

**Redundancy:** N+1 (Tier 3) — 99.982% availability  
**Design Tools:** Draw.io (SLD), IEC calculations, Python

---

## Key Design Parameters

| Parameter | Value |
|---|---|
| IT Load | 50 MW |
| PUE | 1.4 |
| Total Facility Load | 70 MW |
| Utility Supply | 33 kV |
| MV Distribution | 11 kV |
| LV Distribution | 415V |
| Redundancy | N+1 Tier 3 |

---

## Fault Levels

| Location | Fault Level | Equipment Rating |
|---|---|---|
| 33kV Incoming | 17.5 kA | 25 kA ✅ |
| 11kV Busbar | 42.0 kA | 50 kA ✅ |
| 415V LV Board | < 50 kA | 65 kA ✅ |

---

## Files in This Repository

| File | Description |
|---|---|
| `50MW_SLD.png` | Single Line Diagram — 11kV MV System |
| `50MW_SLD.xml` | Draw.io editable SLD file |

---

## Standards Applied
IEC 60909 · IEC 60076 · IEC 62271 · IEC 60255 · IEC 61850 · BS 7671 · EN 50600 · TIA-942
