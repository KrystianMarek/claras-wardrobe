# Guidance Request: Manufacturing & Assembly Optimization for Custom Alcove Wardrobe

## Date
2026-01-11

## Status
⏳ Awaiting Response

## Context

We are designing a custom alcove wardrobe in Blender for fabrication by a manufacturing company. The wardrobe must fit a **rectangular niche** (199 cm × 49 cm × 249 cm) with a **wall intrusion** at the back-right corner (12.5 cm deep × 17 cm wide, floor to ceiling).

The current 3D model consists of:
- **2 sections**: Left (115 cm wide, wardrobe) and Right (84 cm wide, bookshelf)
- **Material thicknesses**: 20mm external panels, 10mm internal elements
- **11 carcass components** currently modeled as separate Blender objects

### Current Design Approach

We are modeling each physical component as a separate Blender object following these principles:
- Separate objects for collision detection and fit verification
- Individual export capability for cut lists
- Clear scene organization by function

### Problem Identified

**Unnecessary panel divisions** that don't make manufacturing sense:
- Example: Bottom panel of right section is split into `Panel_Bottom_Right_Main` and `Panel_Bottom_Right_Front`
- These two pieces should likely be a **single L-shaped panel** or handled differently
- This pattern repeats for top panels in the right section

See attached screenshot showing the highlighted split panels.

---

## Current Approach

### Panel Breakdown (Right Section - with intrusion)

```
Bottom Panels (Right Section):
├─ Panel_Bottom_Right_Main: 65 cm × 49 cm × 2 cm (full depth)
└─ Panel_Bottom_Right_Front: 15 cm × 36.5 cm × 2 cm (reduced depth for intrusion)

Top Panels (Right Section):
├─ Panel_Top_Right_Main: 65 cm × 49 cm × 2 cm (full depth)
└─ Panel_Top_Right_Front: 15 cm × 36.5 cm × 2 cm (reduced depth for intrusion)
```

**Our assumption:** We split panels where geometry changes due to intrusion.

**Concern:** This creates unnecessary cuts and complexity for manufacturing.

### Visual Organization Needs

Currently all panels are the same color, making it difficult to:
1. Identify individual components
2. Verify assembly sequence
3. Communicate with fabricators
4. Generate cut lists

**Proposed solution:**
- Color-code each panel uniquely
- Add visual numbering/labels for identification
- Group by assembly sequence

---

## Questions

### 1. Panel Division Strategy (HIGH PRIORITY)

**Question:** How should we handle panels that encounter the wall intrusion?

**Options we're considering:**
- **A)** Single L-shaped panel with notch cut out
- **B)** Two separate panels (current approach - but seems wrong?)
- **C)** Single rectangular panel that's oversized, expecting it to be cut on-site
- **D)** Something else entirely?

**Sub-questions:**
- Is it better to pre-cut complex shapes (L-shaped) or provide oversized panels for site adjustment?
- How does the intrusion affect joinery between panels?
- Should we model the notch as a boolean subtraction or keep it simple?

### 2. Material Optimization (MEDIUM PRIORITY)

**Question:** How should we lay out panels to minimize material waste?

**Current panel dimensions (horizontal surfaces):**
- Left bottom: 113 × 49 cm
- Left top: 113 × 49 cm
- Right bottom (if split): 65 × 49 cm + 15 × 36.5 cm
- Right top (if split): 65 × 49 cm + 15 × 36.5 cm

**Considerations:**
- Standard sheet sizes (MDF/plywood): typically 244 × 122 cm or 250 × 125 cm
- Should panels be oriented to maximize cuts from single sheets?
- Is it worth combining smaller panels to reduce waste?

### 3. Assembly Sequence & Joinery (MEDIUM PRIORITY)

**Question:** In what order should the carcass be assembled, and how does this affect the 3D model?

**Current structure:**
- Bottom panels sit on plinth
- Side panels attach to bottom panels
- Top panels cap the structure

**Concerns:**
- Should we model joinery details (dado grooves, dowels, cam locks)?
- How do we account for assembly clearances?
- Does assembly order affect which panels can be one piece vs. split?

### 4. Visual Identification System (LOW PRIORITY)

**Question:** What's the best practice for color-coding and labeling components for fabrication?

**Ideas:**
- Unique color per panel type (all horizontals one color, all verticals another)?
- Unique color per individual panel?
- Numbered labels embedded in 3D model?
- Color by assembly sequence?

---

## Constraints

### Physical
- **Niche dimensions**: 199 × 49 × 249 cm (rectangular)
- **Wall intrusion**: 12.5 × 17 cm at back-right corner, full height
- **Door clearance**: Room door obscures right 84 cm when open
- **Transport**: Must fit through standard doorways for delivery

### Material
- **Budget**: Moderate (prefer standard materials)
- **Finish**: White melamine exterior, wood veneer interior
- **Hardware**: Soft-close hinges/slides, round white handles

### Manufacturing
- **Fabricator**: External company (CNC capable)
- **Skill level**: Professional fabrication, amateur on-site assembly
- **Timeline**: Not critical, prefer quality over speed

---

## Priority

**Which questions are most critical?**

1. **Panel division strategy** (Question 1) - blocking current progress
2. **Material optimization** (Question 2) - affects cost and waste
3. **Assembly sequence** (Question 3) - affects model structure
4. **Visual identification** (Question 4) - quality of life improvement

---

## Supporting Information

### Current Model State
- **Stage 1** ✅ Complete: Room niche with walls and intrusion
- **Stage 2** 🟡 In Progress: Carcass external shell (needs optimization)
- **Stage 3-6** ⏳ Pending: Internal components, materials, export

### Files
- 3D Model: `wardrobe.blend` (in progress)
- Design Spec: `doc/vision/design-doc.md`
- Standards: `doc/architecture/blender-geometry-standards.md`
- Progress: `doc/ToDo/feature-wardrobe-3d-model.md`

### References
- Photos of existing space: `doc/img/IMG_1974.jpg`, `IMG_1975.jpg`
- Blender geometry best practices applied
- Following fabrication-ready modeling standards

---

## Expected Output from Expert

We're hoping for:
1. **Clear decision** on how to handle intrusion-affected panels (Question 1)
2. **Best practices** for panel layout and material optimization (Question 2)
3. **Recommendations** on what level of detail to include in 3D model (joinery, clearances)
4. **Examples** of similar projects with complex geometry
5. **Visual identification system** recommendations

---

## Additional Notes

- This is our first fabrication-ready 3D model project
- We're learning Blender procedural modeling while designing
- Open to completely restructuring the approach if needed
- Final deliverable: Blender file + exported formats (.obj, .fbx, cut list)

---

## Response Instructions

**For the expert responding to this request:**

Please save your response as: `001-response-manufacturing-optimization.md`

Include:
- Your expertise/background (e.g., "Cabinet maker, 15 years experience")
- Direct answers to each numbered question
- Any additional considerations we haven't thought of
- Example images/diagrams if helpful
- Recommended next steps
