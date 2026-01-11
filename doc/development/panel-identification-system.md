# Panel Identification System

## Overview

All carcass panels are color-coded and numbered for easy identification during design, manufacturing, and assembly.

## Color Coding Scheme

| Category | Color | IDs | Purpose |
|----------|-------|-----|---------|
| **Plinth** | 🟤 Brown | P1-P2 | Base support structure |
| **Vertical Panels** | 🔵 Blue (shades) | V1-V3 | Side panels and dividers |
| **Bottom Panels** | 🟢 Green | H1-H2 | Horizontal surfaces at 14cm |
| **Top Panels** | 🟠 Orange | H4-H5 | Horizontal surfaces at 220/249cm |

---

## Complete Panel List

### Plinth (P-series)

| ID | Object Name | Dimensions (W×D×H cm) | Position | Notes |
|----|-------------|----------------------|----------|-------|
| **P1** | `Plinth_Wardrobe_Main` | 182 × 49 × 12 | x: 0-182 | Main plinth section |
| **P2** | `Plinth_Wardrobe_Right` | 17 × 36.5 × 12 | x: 182-199 | Reduced depth for intrusion |

---

### Vertical Panels (V-series)

| ID | Object Name | Dimensions (W×D×H cm) | Position | Notes |
|----|-------------|----------------------|----------|-------|
| **V1** | `Panel_Left_Side` | 2 × 49 × 208 | x: 0-2, z: 12-220 | Against left wall |
| **V2** | `Panel_Center_Divider` | 2 × 49 × 237 | x: 115-117, z: 12-249 | Divides left/right sections |
| **V3** | `Panel_Right_Side` | 2 × 36.5 × 237 | x: 197-199, z: 12-249 | Reduced depth for intrusion |

---

### Bottom Panels (H1-H2)

| ID | Object Name | Dimensions (W×D×H cm) | Position | Notes |
|----|-------------|----------------------|----------|-------|
| **H1** | `Panel_Bottom_Left` | 113 × 49 × 2 | x: 2-115, z: 12-14 | ✅ Single panel |
| **H2** | `Panel_Bottom_Right` | 80 × 49 × 2 (L-shaped) | x: 117-197, z: 12-14 | ✅ **FIXED:** Joined L-shaped panel |

**✅ RESOLVED:** H2 is now a single L-shaped panel (two boxes merged). Represents the geometry that will be CNC-cut from one piece with intrusion notch (17×12.5 cm).

---

### Top Panels (H4-H5)

| ID | Object Name | Dimensions (W×D×H cm) | Position | Notes |
|----|-------------|----------------------|----------|-------|
| **H4** | `Panel_Top_Left` | 113 × 49 × 2 | x: 2-115, z: 218-220 | ✅ Single panel |
| **H5** | `Panel_Top_Right` | 80 × 49 × 2 (L-shaped) | x: 117-197, z: 247-249 | ✅ **FIXED:** Joined L-shaped panel |

**✅ RESOLVED:** H5 is now a single L-shaped panel (two boxes merged). Represents the geometry that will be CNC-cut from one piece with intrusion notch (17×12.5 cm).

---

## Visual Identification

### In Blender Viewport
- **Panel colors** clearly distinguish different components
- **Yellow 3D text labels** (P1, V1, H1, etc.) positioned on each panel
- **Labels collection** can be hidden/shown for clarity

### Screenshots
Labels are visible in viewport screenshots for documentation and communication.

---

## Assembly Sequence (Preliminary)

```
1. Install Plinth (P1, P2)
2. Install Bottom Panels (H1, H2 L-shaped)
3. Install Vertical Panels (V1, V2, V3)
4. Install Top Panels (H4, H5 L-shaped)
```

**✅ Updated per expert guidance:** L-shaped panels (H2, H5) are now single pieces.

---

## Manufacturing Considerations

### Manufacturing Status

| Issue | Affected Panels | Status |
|-------|----------------|--------|
| Unnecessary panel splits | H2, H5 | ✅ **RESOLVED** - Joined into L-shaped panels |
| Material waste optimization | All | 📋 Per expert: Let fabricator handle nesting |
| Joinery details not modeled | All | 📋 Per expert: Model basic clearances only |
| Back panel (optional) | N/A | ⏳ To be added (3-6mm MDF recommended) |

### Standard Sheet Sizes
- **MDF/Plywood**: 244 × 122 cm or 250 × 125 cm
- All panels currently fit within single sheet if laid out efficiently
- **P1** (182 cm) is the longest panel

---

## Cut List (Preliminary)

### Material Requirements

| Panel Type | Count | Total Area | Material |
|------------|-------|------------|----------|
| 20mm panels | 5 (V1, V2, V3, P1, P2) | ~3.2 m² | White melamine MDF |
| 2mm panels | 4 (H1, H2, H4, H5) | ~4.1 m² | White melamine MDF |

**Total carcass panels**: 9 (reduced from 11)
**Total estimated**: ~7.3 m² (does not account for waste/cuts)
**Note:** H2 and H5 are L-shaped with intrusion notches (will be CNC-cut from rectangular stock)

---

## Expert Guidance Applied

✅ **Q1-2: Panel divisions** - Resolved: Single L-shaped panels with CNC-cut notches
✅ **Q3: Joinery** - Recommendation: Butt joints + screws + glue (modern standard)
✅ **Q4: Intrusion notches** - Recommendation: Pre-cut on CNC with +2-5mm tolerance

**Source:** `doc/guidance/001-response-manufacturing-optimization.md`

---

## Document History

| Date | Version | Changes |
|------|---------|---------|
| 2026-01-11 | 1.0 | Initial panel identification system |
| 2026-01-11 | 1.1 | Joined H2/H3 and H5/H6 into L-shaped panels per expert guidance |