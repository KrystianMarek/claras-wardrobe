# Task: Clara's Wardrobe 3D Model for Fabrication

## Status
🟡 In Progress

## Priority
High

## Goal
Create a precise 3D model of a custom alcove wardrobe that can be sent to a fabrication company for manufacturing. The model must accurately represent the room niche with all irregularities, and the wardrobe assembly with all components.

---

## Project Stages

### Stage 1: Room/Niche Model ✅ COMPLETE
**Objective:** Recreate the physical space to validate dimensions and understand constraints.

- [x] **1.1** Clear Blender scene and set up metric units (cm)
- [x] **1.2** Create floor plane for the room corner
- [x] **1.3** Model left wall (full height 249 cm)
- [x] **1.4** Model back wall (182 cm visible, rectangular niche)
- [x] **1.5** Model right wall section (stops at intrusion)
- [x] **1.6** Model wall intrusion column at back-right corner (12.5 cm deep × 17 cm wide × full height)
- [x] **1.7** Add existing wall plinth (12 cm high × 2 cm thick) along walls
- [x] **1.8** Model ceiling
- [ ] **1.9** ~~Add room door (for reference)~~ - Skipped (not critical for fabrication)
- [x] **1.10** Validate niche dimensions visually
- [x] **1.11** Take viewport screenshot for verification

**Deliverable:** ✅ Accurate 3D representation of the alcove space with corner intrusion.

**Objects Created:**
- `Niche_Floor` - Rectangular with corner notch
- `Wall_Left`, `Wall_Back`, `Wall_Right` - Straight walls
- `Wall_Intrusion_Front`, `Wall_Intrusion_Side` - L-shaped corner column
- `Ceiling` - Matching floor shape
- `Plinth_Left` (49cm), `Plinth_Back` (182cm), `Plinth_Right` (36.5cm) - Main wall plinths
- `Plinth_Intrusion` (12.5cm), `Plinth_Intrusion_Front` (17cm) - Intrusion corner plinths
- `Room_Floor` - Context floor
- `Camera`, `AreaLight` - Visualization

**Standards Applied:** See [Blender Geometry Standards](../architecture/blender-geometry-standards.md)

---

### Stage 2: Wardrobe Carcass (External Shell) ✅ COMPLETE
**Objective:** Build the main structural frame of the wardrobe.

- [x] **2.1** Create wardrobe plinth (12 cm high, L-shaped for intrusion)
- [x] **2.2** Model left side panel (20 mm thick, 208 cm high)
- [x] **2.3** Model center divider between left/right sections (20 mm thick, 237 cm high)
- [x] **2.4** Model right side panel with intrusion cutout (36.5 cm depth)
- [x] **2.5** Model bottom panels (above plinth) - L-shaped for intrusion
- [x] **2.6** Model left section top panel (at 220 cm)
- [x] **2.7** Model right section top panels (at 249 cm) - L-shaped for intrusion
- [x] **2.8** Verify fit within niche (clearances)

**Deliverable:** ✅ Carcass structure optimized for manufacturing.

**Expert Guidance Applied (from #001):**
- ✅ **Panel divisions resolved:** H2/H3 and H5/H6 joined into single L-shaped panels
- ✅ **Manufacturing approach:** Single panels with CNC-cut notches (+2-5mm tolerance)
- ✅ **Assembly sequence:** Plinth-first modular approach recommended
- ✅ **Joinery approach:** Butt joints + screws + glue (modern standard)
- 📋 **Material nesting:** To be handled by fabricator

**Visual Identification:**
- ✅ Color-coded all panels (Brown=Plinth, Blue=Vertical, Green=Bottom, Orange=Top)
- ✅ Numbered labels (P1-P2, V1-V3, H1-H2, H4-H5)
- ✅ Panel identification document created

**Objects Created (in `Wardrobe_Carcass` collection): 9 panels**
- `Plinth_Wardrobe_Main` (182×49×12 cm), `Plinth_Wardrobe_Right` (17×36.5×12 cm)
- `Panel_Left_Side` (2×49×208 cm), `Panel_Center_Divider` (2×49×237 cm), `Panel_Right_Side` (2×36.5×237 cm)
- `Panel_Bottom_Left` (113×49×2 cm), **`Panel_Bottom_Right` (80×49×2 cm L-shaped)** ✨
- `Panel_Top_Left` (113×49×2 cm), **`Panel_Top_Right` (80×49×2 cm L-shaped)** ✨

---

### Stage 3: Left Section Components (Wardrobe) ✅ COMPLETE
**Objective:** Add all internal components for the wardrobe section.

#### 3A: Bottom Drawers (14-54 cm)
- [x] **3.1** Model drawer boxes (112×44×18 cm, 5mm clearance)
- [x] **3.2** Create drawer 1 (14-34 cm)
- [x] **3.3** Create drawer 2 (34-54 cm)
- [x] **3.4** Add drawer fronts (113×20 cm, white)

#### 3B: Wardrobe Compartment (54-180 cm)
- [x] **3.5** Internal shelf at 100 cm (adjustable)
- [x] **3.6** Add hanging rod (109 cm long, 3 cm diameter at 160 cm height)
- [x] **3.7** Create left door (56.5×126 cm, hinged left)
- [x] **3.8** Create right door (56.5×126 cm, hinged right)
- [ ] **3.9** Add door handles (round, white) - *Pending*
- [x] **3.10** Internal shelf below rod (113×49 cm at 100 cm)

#### 3C: AV Equipment Shelves (180-220 cm)
- [x] **3.11** Sound bar shelf (113×49 cm at 180 cm - fits TCL TS8111 100cm ✓)
- [x] **3.12** Projector shelf (113×49 cm at 200 cm - fits 40×30cm projector ✓)
- [x] **3.13** Cable management channel (5×3×168 cm vertical routing)
- [x] **3.14-15** Cable channel routes from 12 cm (bottom) to 180 cm (soundbar)

#### 3D: Top Storage (220-249 cm)
- [x] **3.16** Top storage shelf (113×49 cm at 234.5 cm - creates two 14.5cm bays)

**Deliverable:** ✅ Complete left section with 15 functional components.

**Objects Created (in `Wardrobe_Left` collection):**
- 2× Drawer boxes, 2× Drawer fronts
- 2× Wardrobe doors (left/right opening)
- 1× Hanging rod (chrome)
- 4× Shelves (internal, soundbar, projector, top storage)
- 1× Cable management channel

---

### Stage 4: Right Section Components (Bookshelf) ✅ COMPLETE
**Objective:** Add all components for the bookshelf section.

#### 4A: Bottom Drawers (14-54 cm)
- [x] **4.1** Drawer 1 box (81×44×18 cm, purple)
- [x] **4.2** Drawer 2 box (81×44×18 cm, purple)
- [x] **4.3** Drawer fronts (82×20 cm, white, 5mm clearance)

#### 4B: Open Bookshelves (54-249 cm)
- [x] **4.5** 6 shelves at: 54, 90, 125, 160, 195, 230 cm
- [x] **4.6** Each shelf: 82×49×1 cm (10mm thick, wood)
- [x] **4.7** Bay heights: ~35 cm each (standard book height)
- [x] **4.8** Full depth shelves (intrusion only affects carcass back)

**Deliverable:** ✅ Complete right section with 10 objects.

**Objects in `Wardrobe_Right`:**
- Drawer_R1_Box, Drawer_R1_Front (D3)
- Drawer_R2_Box, Drawer_R2_Front (D4)
- Shelf_R_Book_01-06 (B1-B6 bays)

---

### Stage 5: Materials and Finishing
**Objective:** Apply materials for realistic visualization.

- [ ] **5.1** Create white melamine material (external surfaces)
- [ ] **5.2** Create wood veneer material (shelves, internal)
- [ ] **5.3** Create metal material (handles, hanging rod, hinges)
- [ ] **5.4** Apply materials to all components
- [ ] **5.5** Add edge banding visualization where needed

**Deliverable:** Visually accurate representation with materials.

---

### Stage 6: Assembly Organization and Export
**Objective:** Prepare model for fabrication handoff.

- [ ] **6.1** Organize into Blender collections:
  - `Room` (niche, walls, floor, ceiling)
  - `Wardrobe_Left` (all left section components)
  - `Wardrobe_Right` (all right section components)
  - `Hardware` (handles, hinges, rod, slides)
- [ ] **6.2** Name all objects clearly (e.g., `Left_Side_Panel`, `Drawer_L1_Front`)
- [ ] **6.3** Add dimension annotations or measurement reference objects
- [ ] **6.4** Create cut list / parts list documentation
- [ ] **6.5** Export as .blend (master file)
- [ ] **6.6** Export as .obj or .fbx (for fabrication software)
- [ ] **6.7** Render final visualization images

**Deliverable:** Complete assembly ready for fabrication company.

---

## Technical Parameters Reference

### Niche Dimensions (CORRECTED)
| Parameter | Value | Notes |
|-----------|-------|-------|
| Height | 249 cm | Floor to ceiling |
| Width | 199 cm | **RECTANGULAR** (same front & back) |
| Depth | 49 cm | Full depth |
| Back wall visible | 182 cm | 199 - 17 (intrusion width) |
| Wall intrusion | 12.5 cm deep × 17 cm wide | Back-right corner, full height |

### Wardrobe Section Widths
| Section | Front Width | Notes |
|---------|-------------|-------|
| Left (Wardrobe) | 115 cm | Accessible when door open |
| Right (Bookshelf) | 84 cm | May be obscured by door |
| **Total** | **199 cm** | Full niche width |

### Construction Thicknesses
| Element | Thickness |
|---------|-----------|
| External shell | 20 mm |
| Internal elements | 10 mm |
| Back panel | None (use wall) |
| Drawer clearance | 5 mm per side |

### Derived Internal Dimensions
| Component | Calculation | Result |
|-----------|-------------|--------|
| Left section internal width | 115 - (2 × 2.0 cm) | 111 cm |
| Right section internal width | 84 - 2.0 cm (one divider) | 82 cm |
| Hanging rod length | 111 - ~4 cm (mounting) | ~107 cm |

### Plinth
| Parameter | Value |
|-----------|-------|
| Height | 12 cm |
| Flush with front | Yes |

### AV Equipment
| Device | Dimensions (W×H×D) |
|--------|-------------------|
| TCL TS8111 Soundbar | 1000×65×90 mm |
| Projector | 400×300×300 mm |

---

## Progress Log

| Date | Stage | Status | Notes |
|------|-------|--------|-------|
| 2026-01-11 | Stage 1 | ✅ Complete | Niche model with rectangular shape, intrusion cutout verified |
| 2026-01-11 | Stage 2 | ✅ Complete | Expert guidance received & applied: 9 panels, L-shaped H2/H5 |
| 2026-01-11 | Stage 3 | ✅ Complete | Left section: 2 drawers, 2 doors, rod, 4 shelves, cable mgmt |
| 2026-01-11 | Stage 4 | ✅ Complete | Right section: 2 drawers, 6 bookshelves (10 objects) |

---

## Dependencies
- ✅ Blender MCP server connection active
- ✅ Reference photos in `doc/img/`
- ✅ Design specifications in `doc/vision/design-doc.md`

## Notes
- ⚠️ **CORRECTED:** Niche is RECTANGULAR (199×49 cm), NOT trapezoidal
- The 182 cm back wall dimension = 199 cm total width - 17 cm intrusion width
- Each stage should be verified with viewport screenshots before proceeding
- Dimensions are critical - model must be fabrication-accurate
- Cable management route: bottom-left → vertical channel → AV shelf
- All measurements in centimeters (Blender units = cm)
