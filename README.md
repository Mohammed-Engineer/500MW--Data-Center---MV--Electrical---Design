# âš¡ 50MW Hyperscale Data Center â€” MV Electrical Design Study

![IEC 61936](https://img.shields.io/badge/IEC_61936-MV_Installations-blue?style=for-the-badge)
![IEC 60909](https://img.shields.io/badge/IEC_60909-Fault_Calculations-blue?style=for-the-badge)
![IEC 60076](https://img.shields.io/badge/IEC_60076-Transformers-blue?style=for-the-badge)
![Draw.io](https://img.shields.io/badge/Draw.io-SLD_Design-orange?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge)

> Self-developed MV electrical design study for a 50MW hyperscale data center â€” covering complete power hierarchy from 33kV utility supply to 415V LV distribution, including transformer sizing, fault calculations, switchgear specification and protection coordination.

**Prepared by:** Mohammed Azam Ali MIET â€” Electrical Design Engineer
**Date:** May 2026 | **Ref:** EDE-50MW-2026-001

---

## ðŸ—ï¸ Project Overview

Complete MV/HV power distribution system design for a 50MW UK hyperscale data center.

```
33kV Utility Supply
      â†“
33kV/11kV Main Transformers  (3 Ã— 40MVA â€” N+1)
      â†“
11kV MV Switchboard  (Metal Clad â€” 4000A â€” 50kA)
      â†“
11kV/415V Distribution Transformers
      â†“
415V LV Final Distribution
      â†“
IT Load â€” 50MW
```

---

## ðŸ“Š Key Design Parameters

| Parameter | Value | Standard |
|---|---|---|
| IT Load | 50 MW | Project Brief |
| PUE Target | 1.4 | EN 50600 |
| Total Facility Load | 70 MW | Calculated |
| Utility Supply | 33 kV | DNO |
| MV Distribution | 11 kV | IEC 61936 |
| LV Distribution | 415V | BS 7671 |
| Redundancy | N+1 â€” Tier 3 | EN 50600 |
| Availability | 99.982% | EN 50600 |
| Earthing | TN-S | IEC 60364 |

---

## âš¡ Equipment Sizing Summary

| Equipment | Rating | Quantity | Standard |
|---|---|---|---|
| Main Transformer 33/11kV | 40 MVA â€” Dyn11 | 3 Ã— N+1 | IEC 60076 |
| 33kV Switchgear | 2000A â€” 25kA | Per incoming | IEC 62271 |
| 11kV Switchboard Busbar | 4000A | Main bus | IEC 62271 |
| 11kV Switchgear | 50kA fault rating | All feeders | IEC 62271 |
| Generators | 10 MVA each | 9 Ã— N+1 | EN 50600 |
| UPS Systems | 1 MVA each | 54 Ã— N+1 | EN 50600 |

---

## ðŸ”´ Fault Level Calculations â€” IEC 60909

| Location | 3-Phase Fault | Equipment Rating | Status |
|---|---|---|---|
| 33kV Incoming Bus | 17.5 kA | 25 kA | âœ… OK |
| 11kV Main Busbar | 42.0 kA | 50 kA | âœ… OK |
| 415V LV Board | < 50 kA | 65 kA | âœ… OK |

---

## ðŸ›¡ï¸ Protection Settings â€” IEC 60255

| Protection | Setting | Standard |
|---|---|---|
| OC Pickup | 1.2 Ã— FLC = 4,898A primary | IEC 60255-151 |
| OC TMS | 0.3 â€” Standard Inverse curve | IEC 60255-151 |
| Earth Fault Pickup | 20% FLC = 816A primary | IEC 60255-151 |
| EF TMS | 0.1 â€” Fast acting | IEC 60255-151 |
| Communication | IEC 61850 GOOSE < 4ms | IEC 61850 |

---

## ðŸ“ Single Line Diagram

![11kV SLD](11kV_SLD_DrawIO_RevD.drawio.png)

*11kV MV Single Line Diagram â€” Draw.io Rev D*

---

## ðŸ“ Files in This Repository

| File | Description |
|---|---|
| `11kV_SLD_DrawIO_RevD.drawio.png` | Single Line Diagram â€” visual image |
| `11kV_SLD_DrawIO_RevD.xml` | Draw.io editable SLD file |

---

## ðŸ“š Standards Applied

![IEC 60909](https://img.shields.io/badge/IEC_60909-Fault_Calculations-grey?style=flat-square)
![IEC 60076](https://img.shields.io/badge/IEC_60076-Transformers-grey?style=flat-square)
![IEC 61936](https://img.shields.io/badge/IEC_61936-MV_Installations-grey?style=flat-square)
![IEC 62271](https://img.shields.io/badge/IEC_62271-Switchgear-grey?style=flat-square)
![IEC 60255](https://img.shields.io/badge/IEC_60255-Protection-grey?style=flat-square)
![IEC 61850](https://img.shields.io/badge/IEC_61850-GOOSE_Comms-grey?style=flat-square)
![BS 7671](https://img.shields.io/badge/BS_7671-18th_Edition-grey?style=flat-square)
![EN 50600](https://img.shields.io/badge/EN_50600-Data_Centres-grey?style=flat-square)
![TIA 942](https://img.shields.io/badge/TIA_942-Tier_Classification-grey?style=flat-square)

---

> âš ï¸ **Note:** This is a self-developed design study to demonstrate MV electrical design calculation capability. Not a commissioned project.

---

**Author:** Mohammed Azam Ali MIET | Final Testing Engineer â€” Schneider Electric Leeds UK
**GitHub:** github.com/Mohammed-Engineer | **LinkedIn:** linkedin.com/in/mohammed-azam-ali-30154a62
