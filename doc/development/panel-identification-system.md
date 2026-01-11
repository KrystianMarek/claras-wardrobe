# Panel Identification System

## Overview

All carcass panels are color-coded and numbered for easy identification during design, manufacturing, and assembly.

**Overall Dimensions:** 199 × 49 × 249 cm (W×D×H) — *Updated per ADR-0002*

## Color Coding Scheme

| Category | Color | IDs | Purpose |
|----------|-------|-----|---------|
| **Plinth** | 🟤 Brown | P1-P2 | Base support structure |
| **Vertical Panels** | 🔵 Blue (shades) | V1-V3 | Side panels and dividers |
| **Bottom Panels** | 🟢 Green | H1-H2 | Horizontal surfaces at 14cm |
| **Top Panels** | 🟠 Orange | H4 | Horizontal surfaces at 249cm |

---

## Complete Panel List

### Plinth (P-series)

| ID | Object Name | Dimensions (W×D×H cm) | Position | Notes |
|----|-------------|----------------------|----------|-------|
| **P1** | `Plinth_Wardrobe_Main` | 182 × 49 × 12 | x: 0-182 | Main plinth section |
| **P2** | `Plinth_Wardrobe_Right` | 17 × 36.5 × 12 | x: 182-199 | Reduced depth for intrusion |

---

### Vertical Panels (V-series) — *Updated per Internal Divider Rebuild*

| ID | Object Name | Dimensions (W×D×H cm) | Position | Notes |
|----|-------------|----------------------|----------|-------|
| **V1** | `Panel_Left_Side` | 2 × 49 × 235 | x: 0-2, z: 12-247 | Against left wall |
| **V2** | `Panel_Center_Divider` | 2 × 49 × 235 | x: 137-139, z: 12-247 | Main section divider |
| **V3** | `Panel_Right_Side` | 2 × 36.5 × 235 | x: 197-199, z: 12-247 | Reduced depth for intrusion |
| **V4** | `Panel_Wardrobe_Divider` | 2 × 49 × **221** | x: **68.5-70.5**, z: **12-233** | **NEW: Internal wardrobe divider** |

**V4** divides the wardrobe section into two 66.5cm halves, creating 3 vertical sections total.

---

### Bottom Panels (H1-H2) — *Updated per ADR-0002*

| ID | Object Name | Dimensions (W×D×H cm) | Position | Notes |
|----|-------------|----------------------|----------|-------|
| **H1** | `Panel_Bottom_Left` | **135** × 49 × 2 | x: 2-**137**, z: 12-14 | **+22cm width** |
| **H2** | `Panel_Bottom_Right` | **58** × 49 × 2 (L-shaped) | x: **139**-197, z: 12-14 | **-22cm width** |

**H2 L-shape:** Main 41×49, Extension 17×36.5 (intrusion notch 17×12.5cm)

---

### Top Panel (H4) — *Updated per ADR-0002*

| ID | Object Name | Dimensions | Position | Notes |
|----|-------------|------------|----------|-------|
| **H4** | `Panel_Top` | L-shaped: 182×49 + 17×36.5 × 2 cm | x: 0-199, z: **247-249** | **Moved from z:218-220** |

---

## Left Section Components (Wardrobe_Left) — *Updated per Internal Divider Rebuild*

### Wardrobe Drawers (D-series) — Split by V4

| ID | Object Name | Dimensions (W×D×H cm) | Position | Color |
|----|-------------|----------------------|----------|-------|
| **D1-L-Box** | `Drawer_D1_L_Box` | **64** × 44 × 18 | x: 3-67, z: 12-32 | Purple |
| **D1-L-Front** | `Drawer_D1_L_Front` | **64** × 2 × 20 | x: 3-67, z: 12-32 | White |
| **D1-R-Box** | `Drawer_D1_R_Box` | **64** × 44 × 18 | x: 72-136, z: 12-32 | Purple |
| **D1-R-Front** | `Drawer_D1_R_Front` | **64** × 2 × 20 | x: 72-136, z: 12-32 | White |
| **D2-L-Box** | `Drawer_D2_L_Box` | **64** × 44 × 18 | x: 3-67, z: 34-54 | Purple |
| **D2-L-Front** | `Drawer_D2_L_Front` | **64** × 2 × 20 | x: 3-67, z: 34-54 | White |
| **D2-R-Box** | `Drawer_D2_R_Box` | **64** × 44 × 18 | x: 72-136, z: 34-54 | Purple |
| **D2-R-Front** | `Drawer_D2_R_Front` | **64** × 2 × 20 | x: 72-136, z: 34-54 | White |

**Change:** 2 full-width drawers split into 4 half-width drawers (64cm each) by V4 divider.

### Doors — *Updated per Internal Divider Rebuild*

| ID | Object Name | Dimensions (W×D×H cm) | Position | Hinge |
|----|-------------|----------------------|----------|-------|
| **Door-L** | `Door_Left` | **65** × 2 × 146 | x: 2-67, z: 55-201 | Left (x=2) |
| **Door-R** | `Door_Right` | **65** × 2 × 146 | x: 72-137, z: 55-201 | Right (x=137) |

**Change:** Each door now covers one half-section (65cm wide) separated by V4 divider.

### Shelves (S-series) — *Updated per Internal Divider Rebuild*

| ID | Object Name | Dimensions (W×D×H cm) | Position | Purpose |
|----|-------------|----------------------|----------|---------|
| **S0-L** | `Shelf_S0_Left` | **66.5** × 49 × 1 | x: 2-68.5, z: 54-55 | Left drawer top |
| **S0-R** | `Shelf_S0_Right` | **66.5** × 49 × 1 | x: 70.5-137, z: 54-55 | Right drawer top |
| **S2-AV-L** | `Shelf_AV_Left` | **66.5** × 49 × 1 | x: 2-68.5, z: 200-201 | Left AV shelf |
| **S2-AV-R** | `Shelf_AV_Right` | **66.5** × 49 × 1 | x: 70.5-137, z: 200-201 | Right AV shelf (projector) |
| **S3-AV** | `Shelf_L_AV_Soundbar` | **135** × 49 × 1 | x: 2-137, z: 233-234 | Soundbar (full width above V4) |

**Change:** S0 and S2-AV split into L/R variants by V4 divider. S3-AV remains full-width. S1 removed.

### Hardware — *Updated per Internal Divider Rebuild*

| ID | Object Name | Dimensions | Position | Notes |
|----|-------------|------------|----------|-------|
| **Rod-L** | `Rod_Hanging_Left` | ⌀3 × **64** cm | x: 3-67, z: 190 | Left section rod |
| **Rod-R** | `Rod_Hanging_Right` | ⌀3 × **64** cm | x: 72-136, z: 190 | Right section rod |
| **Cable** | `Cable_Channel` | 5 × 3 × 188 | z: 12-200 | Power/AV cables |

**Change:** Single 131cm rod split into two 64cm rods by V4 divider.

---

## Right Section Components (Wardrobe_Right) — *Updated per ADR-0002*

### Drawers (D-series continued)

| ID | Object Name | Dimensions (W×D×H cm) | Position |
|----|-------------|----------------------|----------|
| **D3-Box** | `Drawer_R1_Box` | **57** × 31.5 × 18 | z: 14-32 |
| **D3-Front** | `Drawer_R1_Front` | **58** × 2 × 20 | z: 14-34 |
| **D4-Box** | `Drawer_R2_Box` | **57** × 31.5 × 18 | z: 34-52 |
| **D4-Front** | `Drawer_R2_Front` | **58** × 2 × 20 | z: 34-54 |

**Change:** Width decreased from 81/82cm to 57/58cm (-24cm)

### Bookshelves (B-series) — *Updated per ADR-0002*

| ID | Object Name | Position | Bay Height |
|----|-------------|----------|------------|
| **B1** | `Shelf_R_Book_01` | z: 54 | 36 cm |
| **B2** | `Shelf_R_Book_02` | z: 90 | 35 cm |
| **B3** | `Shelf_R_Book_03` | z: 125 | 35 cm |
| **B4** | `Shelf_R_Book_04` | z: 160 | 35 cm |
| **B5** | `Shelf_R_Book_05` | z: 195 | ~52 cm to top |

**L-shaped geometry (all B1-B5):**
- Main: **41** × 49 cm (was 65×49)
- Extension: **17** × 36.5 cm (unchanged)
- Intrusion notch: 17 × 12.5 cm

**Change:** Main section narrowed from 65cm to 41cm (-24cm)

---

## ADR-0002 Summary

| Parameter | Before | After | Change |
|-----------|--------|-------|--------|
| **Wardrobe section width** | 113 cm | **135 cm** | +22 cm |
| **Bookshelf section width** | 80 cm | **58 cm** | -22 cm |
| **V2 (center divider)** | x: 115-117 | x: **137-139** | +22 cm |
| **Overall height** | 220 cm | **249 cm** | +29 cm |
| **Vertical panels** | 206 cm | **235 cm** | +29 cm |
| **Door dimensions** | 56.5×126 | **67.5×146** | +11W, +20H |
| **First AV shelf** | z: 180 | z: **200** | +20 cm |
| **Door zone** | z: 54-180 | z: **54-200** | +20 cm |

---

## Document History

| Date | Version | Changes |
|------|---------|---------|
| 2026-01-11 | 1.0 | Initial panel identification system |
| 2026-01-11 | 1.1 | Joined H2/H3 and H5/H6 into L-shaped panels per expert guidance |
| 2026-01-11 | 1.2 | Added Stage 3/4 components (left + right sections) |
| 2026-01-11 | 1.3 | Height cutoff at 220cm: removed S4-Top, B6; all vertical panels now 206cm |
| 2026-01-11 | 1.4 | Unified H4+H5 into single L-shaped top panel spanning full width |
| 2026-01-11 | 1.5 | Made B1-B5 bookshelves L-shaped to account for wall intrusion |
| 2026-01-11 | 1.6 | Reduced right drawer depth (D3, D4): 44 → 31.5 cm for intrusion |
| 2026-01-11 | 1.7 | Added S0 shelf above drawers at z=54 (drawer/wardrobe separator) |
| 2026-01-11 | 2.0 | ADR-0002: Wardrobe width 135cm, height 249cm, AV shelf at z=200 |
| 2026-01-11 | **3.0** | **Internal Divider Rebuild: Added V4, split D1/D2→4 drawers, split S0/S2-AV, 2 rods** |
