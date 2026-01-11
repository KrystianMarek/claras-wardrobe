# ADR-0002: Wardrobe Section Width and Height Enlargement

## Status
**Accepted**

## Date
2026-01-11

## Decision Maker
Clara's Mom

## Context

After reviewing the initial wardrobe design, it was determined that the wardrobe section (left side with doors, hanging rod, and drawers) needs more space for practical use. The current design allocates 113 cm internal width to the wardrobe section, which is insufficient for comfortable storage and access.

Additionally, the height reduction from 249 cm to 220 cm (done earlier to address vertical panel inconsistencies) can be restored now that the design approach is validated.

### Current Dimensions (Before Change)

| Section | Position | Internal Width | Notes |
|---------|----------|----------------|-------|
| Left (Wardrobe) | x: 2-115 | 113 cm | Two doors, drawers, AV storage |
| V2 (Center Divider) | x: 115-117 | 2 cm | Separates sections |
| Right (Bookshelf) | x: 117-197 | 80 cm | Open shelving, drawers |
| Total Width | x: 0-199 | 199 cm | Full niche width |

| Vertical | Current Height |
|----------|---------------|
| Overall wardrobe | 220 cm (12-220 cm) |
| Gap to ceiling | 29 cm |
| First AV shelf | 180 cm |

---

## Decision

### 1. Enlarge Wardrobe Section Width to 135 cm

The center divider (V2) will be moved to the right, increasing the wardrobe section from 113 cm to **135 cm** internal width.

### 2. Restore Overall Height to 249 cm

Return the wardrobe to its original full-height design (floor to ceiling), providing maximum storage capacity.

### 3. First AV Shelf at 200 cm

The bottom AV equipment shelf (soundbar) will be positioned at 200 cm height instead of 180 cm.

---

## New Dimensions (After Change)

### Width Layout

| Section | Old Position | New Position | Old Width | New Width | Change |
|---------|--------------|--------------|-----------|-----------|--------|
| **V1 (Left Side)** | x: 0-2 | x: 0-2 | 2 cm | 2 cm | — |
| **Left Section (Wardrobe)** | x: 2-115 | x: 2-137 | 113 cm | **135 cm** | **+22 cm** |
| **V2 (Center Divider)** | x: 115-117 | x: 137-139 | 2 cm | 2 cm | Moved +22 cm |
| **Right Section (Bookshelf)** | x: 117-197 | x: 139-197 | 80 cm | **58 cm** | **-22 cm** |
| **V3 (Right Side)** | x: 197-199 | x: 197-199 | 2 cm | 2 cm | — |

### Height Layout

| Element | Old Value | New Value | Change |
|---------|-----------|-----------|--------|
| Overall wardrobe height | 220 cm | **249 cm** | +29 cm |
| Vertical panels (V1, V2, V3) | z: 12-218 (206 cm) | z: 12-247 (235 cm) | +29 cm |
| Top panel (H4) | z: 218-220 | z: 247-249 | +29 cm |
| First AV shelf (S2-AV) | z: 180 | z: **200** | +20 cm |
| Door zone | z: 54-180 (126 cm) | z: 54-200 (146 cm) | +20 cm |

### Affected Components

#### Left Section (Wardrobe) - Width Increase

| Component | Old Dimension | New Dimension | Change |
|-----------|---------------|---------------|--------|
| **Doors (×2)** | 56.5 × 126 cm | **67.5 × 146 cm** | +11 cm W, +20 cm H |
| **Drawers (D1, D2)** | 112 × 44 cm | **134 × 44 cm** | +22 cm W |
| **Drawer fronts** | 113 × 20 cm | **135 × 20 cm** | +22 cm W |
| **Shelves (S0, S1)** | 113 × 49 cm | **135 × 49 cm** | +22 cm W |
| **AV Shelves (S2-AV, S3-AV)** | 113 × 49 cm | **135 × 49 cm** | +22 cm W |
| **Hanging rod** | 109 cm | **131 cm** | +22 cm L |
| **H1 (Bottom Left)** | 113 × 49 cm | **135 × 49 cm** | +22 cm W |

#### Right Section (Bookshelf) - Width Decrease

| Component | Old Dimension | New Dimension | Change |
|-----------|---------------|---------------|--------|
| **Drawers (D3, D4)** | 81 × 31.5 cm | **57 × 31.5 cm** | -24 cm W |
| **Drawer fronts** | 82 × 20 cm | **58 × 20 cm** | -24 cm W |
| **Bookshelves (B1-B5)** | 80 × 49 cm (L-shaped) | **58 × 49 cm (L-shaped)** | -22 cm W |
| **H2 (Bottom Right)** | 80 × 49 cm (L-shaped) | **58 × 49 cm (L-shaped)** | -22 cm W |

#### Height-Affected Components

| Component | Old Height/Position | New Height/Position | Change |
|-----------|---------------------|---------------------|--------|
| **Doors** | 126 cm tall | **146 cm tall** | +20 cm |
| **V1, V2, V3** | 206 cm tall | **235 cm tall** | +29 cm |
| **S2-AV (Soundbar)** | z: 180 | z: **200** | +20 cm |
| **S3-AV (Projector)** | z: 200 | z: **220** | +20 cm |
| **Top storage** | z: 220-249 | z: **249** (none) | Full height |

---

## Verification Calculations

### Width Check
```
V1 (2) + Wardrobe (135) + V2 (2) + Bookshelf (58) + V3 (2) = 199 cm ✓

Breakdown:
- x: 0-2     = V1 (2 cm)
- x: 2-137   = Wardrobe internal (135 cm)
- x: 137-139 = V2 (2 cm)
- x: 139-197 = Bookshelf internal (58 cm)
- x: 197-199 = V3 (2 cm)

Total: 2 + 135 + 2 + 58 + 2 = 199 cm ✓
```

### Door Width Check
```
Each door = (Wardrobe internal width) / 2
         = 135 / 2
         = 67.5 cm per door ✓
```

### Right Section Width Check
```
Bookshelf internal = Total width - V1 - Wardrobe - V2 - V3
                   = 199 - 2 - 135 - 2 - 2
                   = 58 cm ✓

Accounting for intrusion:
- Full depth zone: 58 - 17 (intrusion width) = 41 cm
- Reduced depth zone: 17 cm × 36.5 cm depth
```

---

## Consequences

### Positive
- **More wardrobe storage space** (+22 cm width, +20 cm door height)
- **Larger door opening** for easier access
- **Full ceiling-height design** maximizes vertical storage
- **Longer hanging rod** accommodates more clothes
- **Higher AV zone** provides better viewing angle

### Negative
- **Reduced bookshelf space** (-22 cm width per shelf)
- **Smaller right drawers** (D3, D4 now 57 cm wide)
- **Requires model rebuild** - significant changes to multiple components
- **Door weight increase** - larger doors may need heavier-duty hinges

### Risks
- **Bookshelf may be too narrow** for some books (58 cm internal is still adequate for standard books)
- **Hinge load** - 146 cm tall doors will be heavier; verify hinge capacity

---

## Implementation Notes

### Components to Modify (18 objects)

**Rebuild Required:**
1. `Panel_Center_Divider` (V2) - move to x: 137-139
2. `Door_Left`, `Door_Right` - new dimensions 67.5 × 146 cm
3. `Drawer_L1_Box`, `Drawer_L1_Front` - extend to 135 cm
4. `Drawer_L2_Box`, `Drawer_L2_Front` - extend to 135 cm
5. `Drawer_R1_Box`, `Drawer_R1_Front` - shrink to 57 cm
6. `Drawer_R2_Box`, `Drawer_R2_Front` - shrink to 57 cm
7. `Panel_Bottom_Left` (H1) - extend to 135 cm
8. `Panel_Bottom_Right` (H2) - shrink L-shape to 58 cm main
9. `Panel_Top` (H4) - reposition and resize
10. All shelves (S0, S1, S2-AV, S3-AV) - extend to 135 cm
11. All bookshelves (B1-B5) - shrink L-shape to 58 cm main
12. `Rod_Hanging` - extend to 131 cm

**Height Modifications:**
- All vertical panels (V1, V2, V3): extend from 206 cm to 235 cm
- All AV shelves: reposition upward
- Top panel: reposition to z: 247-249

### Animation System Update
- Door hinges remain at same relative position (x=2 for left, x=137 for right)
- Drawer slides remain same mechanism (Y-axis translation)
- Update animation parameters for new door dimensions

---

## Alternatives Considered

### Alternative 1: Keep Current Width, Only Restore Height
- **Rejected:** Does not address the core need for more wardrobe space

### Alternative 2: 50/50 Split (100 cm each section)
- **Rejected:** Bookshelf section would only be 97 cm (after panels), still losing significant space

### Alternative 3: Remove Bookshelf Section Entirely
- **Rejected:** Clara still needs bookshelf storage; 58 cm is sufficient for books

---

## References
- [Panel Identification System](../development/panel-identification-system.md)
- [Feature: Wardrobe 3D Model](../ToDo/feature-wardrobe-3d-model.md)
- [Manufacturing Optimization Guidance](../guidance/001-response-manufacturing-optimization.md)

---

## Approval
- **Requested by:** Clara's Mom
- **Date:** 2026-01-11
- **Implementation:** ✅ **COMPLETE** (2026-01-11)
