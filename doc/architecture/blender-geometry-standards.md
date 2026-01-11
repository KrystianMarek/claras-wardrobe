# Blender Geometry Standards for Fabrication-Ready Models

## Overview

This document defines the standards and best practices for creating 3D models in Blender that are intended for:
1. **Collision detection** between environment and furniture
2. **Fabrication export** to manufacturing companies
3. **Clear organization** for maintainability and iteration

These standards are based on industry best practices from [BlenderArtists](https://blenderartists.org/), [Blender StackExchange](https://blender.stackexchange.com/), and CAD-to-fabrication workflows.

---

## Core Principle: Separate Objects

> **Always model distinct physical components as separate Blender objects.**

### Rationale

| Benefit | Explanation |
|---------|-------------|
| **Boolean Operations** | Collision detection and fit verification require separate objects for Difference/Intersect operations |
| **Individual Export** | Each part can be exported separately for CNC cutting or cut lists |
| **Easy Editing** | Adjust one component without affecting others |
| **Clear Organization** | Scene hierarchy reflects physical assembly |
| **Debugging** | Hide/show individual parts to inspect fit |

### Anti-Pattern: Merged Geometry

❌ **Do NOT** merge walls, plinths, and architectural elements into a single mesh.

```
# BAD - Single merged mesh
Room_Environment (single object with all walls, floor, ceiling, plinth)

# GOOD - Separate objects
Wall_Left
Wall_Back
Wall_Right
Plinth_Left
Plinth_Back
Floor
Ceiling
```

---

## Object Naming Convention

### Format

```
{Category}_{Location}_{Descriptor}
```

### Categories

| Category | Description | Examples |
|----------|-------------|----------|
| `Wall` | Vertical room surfaces | `Wall_Left`, `Wall_Back` |
| `Plinth` | Baseboard/skirting elements | `Plinth_Left`, `Plinth_Intrusion_Front` |
| `Floor` | Horizontal floor surfaces | `Niche_Floor`, `Room_Floor` |
| `Ceiling` | Horizontal ceiling surfaces | `Ceiling` |
| `Panel` | Wardrobe structural panels | `Panel_Left_Side`, `Panel_Bottom` |
| `Shelf` | Horizontal storage surfaces | `Shelf_L_01`, `Shelf_R_AV` |
| `Drawer` | Drawer components | `Drawer_L1_Box`, `Drawer_L1_Front` |
| `Door` | Door components | `Door_Left`, `Door_Right` |
| `Hardware` | Handles, hinges, rods | `Handle_Door_L`, `Rod_Hanging` |

### Location Codes

| Code | Meaning |
|------|---------|
| `L` / `Left` | Left section/side |
| `R` / `Right` | Right section/side |
| `C` / `Center` | Center divider |
| `Front` | Front-facing |
| `Back` | Back-facing |
| `Top` | Top position |
| `Bottom` | Bottom position |
| `Intrusion` | Related to wall intrusion |

### Numbering

For repeated elements, use two-digit numbering:

```
Shelf_L_01  (first shelf, left section)
Shelf_L_02  (second shelf, left section)
Drawer_R1   (first drawer, right section)
Drawer_R2   (second drawer, right section)
```

---

## Collection Structure

Organize objects into Blender Collections for logical grouping:

```
Scene Collection
├── Room                          # Environment geometry
│   ├── Niche_Floor
│   ├── Room_Floor
│   ├── Ceiling
│   ├── Wall_Left
│   ├── Wall_Back
│   ├── Wall_Right
│   ├── Wall_Intrusion_Front
│   ├── Wall_Intrusion_Side
│   ├── Plinth_Left
│   ├── Plinth_Back
│   ├── Plinth_Right
│   ├── Plinth_Intrusion
│   └── Plinth_Intrusion_Front
│
├── Wardrobe_Carcass              # Main structural frame
│   ├── Plinth_Wardrobe
│   ├── Panel_Left_Side
│   ├── Panel_Right_Side
│   ├── Panel_Center_Divider
│   ├── Panel_Bottom
│   ├── Panel_Top_Left
│   └── Panel_Top_Right
│
├── Wardrobe_Left                 # Left section components
│   ├── Drawer_L1_Box
│   ├── Drawer_L1_Front
│   ├── Drawer_L2_Box
│   ├── Drawer_L2_Front
│   ├── Door_Left
│   ├── Door_Right
│   ├── Shelf_L_AV_Soundbar
│   ├── Shelf_L_AV_Projector
│   └── Shelf_L_Top_01
│
├── Wardrobe_Right                # Right section components
│   ├── Drawer_R1_Box
│   ├── Drawer_R1_Front
│   ├── Drawer_R2_Box
│   ├── Drawer_R2_Front
│   ├── Shelf_R_01
│   ├── Shelf_R_02
│   └── ...
│
├── Hardware                      # Handles, hinges, rods
│   ├── Handle_Door_L
│   ├── Handle_Door_R
│   ├── Handle_Drawer_L1
│   ├── Rod_Hanging
│   └── ...
│
└── Reference                     # Non-fabrication objects
    ├── Camera
    ├── Camera_Top
    ├── AreaLight
    └── Labels/Markers
```

---

## Geometry Requirements

### Watertight Boundaries

For collision detection to work correctly, related objects must form a **watertight boundary** when considered together:

```
┌─────────────────────────────────────┐
│  Wall surfaces form continuous      │
│  boundary with Plinth below         │
│                                     │
│  ┌─────────────────────────────┐   │
│  │         Wall_Back           │   │
│  │                             │   │
│  │    No gaps between          │   │
│  │    wall bottom and          │   │
│  │    plinth top               │   │
│  │                             │   │
│  └─────────────────────────────┘   │
│  ┌─────────────────────────────┐   │
│  │        Plinth_Back          │   │
│  └─────────────────────────────┘   │
└─────────────────────────────────────┘
```

### Overlap Rules

| Scenario | Rule |
|----------|------|
| Adjacent panels | May overlap by material thickness for realistic joints |
| Wall meets plinth | Edges should align exactly (no gap) |
| Drawer in housing | 5mm clearance per side for slide mechanisms |
| Door in frame | Standard hinge gap (2-3mm) |

### Origin Points

Set object origins consistently:

| Object Type | Origin Position |
|-------------|-----------------|
| Panels | Center of geometry |
| Drawers | Front-bottom-center |
| Doors | Hinge edge, bottom |
| Shelves | Center of geometry |
| Room walls | World origin (0,0,0) for vertex positions |

---

## Collision Detection Workflow

### Purpose

Verify that wardrobe components fit within the room niche without intersecting walls or intrusions.

### Method: Boolean Difference

1. **Create bounding volume** of wardrobe (or use actual geometry)
2. **Apply Boolean modifier** with Room geometry as target
3. **Operation: Intersect** shows overlap areas
4. **Operation: Difference** shows what fits

### Implementation

```python
import bpy

def check_collision(wardrobe_obj, room_obj):
    """
    Check if wardrobe intersects with room boundaries.
    Returns True if collision detected.
    """
    # Add boolean modifier
    bool_mod = wardrobe_obj.modifiers.new(name="CollisionCheck", type='BOOLEAN')
    bool_mod.operation = 'INTERSECT'
    bool_mod.object = room_obj

    # Apply and check if result has geometry
    # If intersection mesh has vertices, collision exists
    bpy.context.view_layer.objects.active = wardrobe_obj
    bpy.ops.object.modifier_apply(modifier="CollisionCheck")

    has_collision = len(wardrobe_obj.data.vertices) > 0
    return has_collision
```

### Visual Inspection

1. Enable **X-Ray mode** (`Alt+Z`) to see through surfaces
2. Use **Wireframe mode** to check overlaps
3. Create **section planes** for cross-sectional views

---

## Fabrication Export Guidelines

### File Formats

| Format | Use Case |
|--------|----------|
| `.blend` | Master file, preserves all Blender data |
| `.obj` | Universal mesh export, good for CNC |
| `.fbx` | Preserves hierarchy, good for review software |
| `.dxf` | 2D profiles for laser/CNC cutting |
| `.step` | CAD interchange (requires add-on) |

### Export Checklist

- [ ] All objects named according to convention
- [ ] Objects organized in collections
- [ ] Transforms applied (`Ctrl+A` → All Transforms)
- [ ] Scale set to 1.0 (geometry at real-world dimensions)
- [ ] Materials assigned (for identification)
- [ ] No overlapping vertices or duplicate geometry
- [ ] Normals facing correct direction

### Cut List Generation

Export each panel/component with dimensions:

```
Part Name              | Material | W (cm) | H (cm) | D (mm) | Qty
-----------------------|----------|--------|--------|--------|----
Panel_Left_Side        | MDF      | 49.0   | 237.0  | 20     | 1
Panel_Right_Side       | MDF      | 49.0   | 237.0  | 20     | 1
Panel_Center_Divider   | MDF      | 49.0   | 237.0  | 20     | 1
Panel_Bottom           | MDF      | 195.0  | 49.0   | 20     | 1
Shelf_L_01             | Plywood  | 111.0  | 47.0   | 10     | 1
...
```

---

## Material Standards

### Material Names

Use descriptive names that indicate:
1. **Surface type** (exterior, interior)
2. **Material** (melamine, wood, metal)

```
Mat_Exterior_White_Melamine
Mat_Interior_Wood_Veneer
Mat_Hardware_Metal_Chrome
Mat_Room_Wall
Mat_Room_Floor
```

### Color Coding (for visualization)

| Material | RGB | Purpose |
|----------|-----|---------|
| Exterior panels | (0.95, 0.95, 0.95) | White melamine |
| Interior shelves | (0.7, 0.5, 0.3) | Wood veneer |
| Hardware | (0.8, 0.8, 0.85) | Chrome/metal |
| Room walls | (0.95, 0.95, 0.95) | Reference only |
| Room floor | (0.5, 0.45, 0.35) | Reference only |

---

## Validation Checklist

Before proceeding to fabrication export:

### Geometry
- [ ] All components are separate objects
- [ ] Objects follow naming convention
- [ ] Objects organized in correct collections
- [ ] No unintended overlaps (except designed joints)
- [ ] Clearances correct (drawers, doors)

### Dimensions
- [ ] Units set to centimeters
- [ ] All measurements match specifications
- [ ] Material thicknesses applied (20mm external, 10mm internal)
- [ ] Plinth height correct (12cm)

### Fit
- [ ] Wardrobe fits within niche boundaries
- [ ] Intrusion cutout correct (12.5cm × 17cm)
- [ ] No collision with walls or plinth
- [ ] Door swing clearance verified

### Export
- [ ] Transforms applied
- [ ] Materials assigned
- [ ] Cut list generated
- [ ] Multiple formats exported (.blend, .obj)

---

## References

- [Blender Artists - Automatic Skirting/Plinth Modeling](https://blenderartists.org/t/automatic-skirting-plinth-mould-rim/460462)
- [Blender StackExchange - Consistent Wall Creation](https://blender.stackexchange.com/questions/160036/whats-the-easiest-way-to-make-consistent-simple-walls)
- [Blender Manual - Boolean Modifier](https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/booleans.html)

---

## Document History

| Date | Version | Changes |
|------|---------|---------|
| 2026-01-11 | 1.0 | Initial version based on wardrobe project learnings |
