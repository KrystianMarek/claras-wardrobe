# Guidance Request: Interactive Door and Drawer Animations

## Date
2026-01-11

## Priority
Medium - Enhancement for presentation/demonstration purposes

---

## Context

We are building a custom alcove wardrobe 3D model in Blender for manufacturing purposes. The model is now structurally complete with:

- **Left section:** 2 drawers (D1, D2), 2 hinged doors (Door-L, Door-R), hanging rod, shelves
- **Right section:** 2 drawers (D3, D4), 5 open bookshelves (B1-B5)

Current model state:
- All components are separate mesh objects (per our geometry standards)
- Doors and drawer fronts are properly positioned at closed state
- Components have clear naming convention and are organized in collections

We want to add **interactivity** to demonstrate how the wardrobe functions - specifically opening/closing doors and pulling out drawers.

---

## Current Approach (Uncertain)

We are considering several approaches but unsure of best practices:

### Option A: Simple Keyframe Animation
- Create keyframe animations for open/close states
- Use timeline scrubbing or action playback
- **Con:** Not truly interactive

### Option B: Drivers + Custom Properties
- Use custom properties as animation drivers
- Slider controls in UI to open/close
- **Con:** Not click-based interaction

### Option C: Python Scripting
- Custom operators triggered by buttons in a panel
- **Con:** Complex, requires UI development

### Option D: Game Engine / Interactive Mode
- Use Blender's EEVEE or consider export to game engine
- **Con:** May be overkill for our use case

---

## Questions

### Q1: Animation Setup
What is the recommended way to set up door/drawer animations in Blender for a furniture model?

Specific sub-questions:
- Should we use **armatures/bones** for door hinges and drawer slides?
- Or is **direct object animation** (location/rotation keyframes) sufficient?
- How do we handle the **pivot point** for hinged doors (hinge should be at door edge, not center)?

### Q2: Interactive Triggers
Can we make specific model elements (like door knobs or drawer handles) act as **clickable trigger areas**?

Specific sub-questions:
- Is there a way to detect **mouse clicks on specific objects** in Blender viewport?
- Can we assign an **action/operator to a mesh object** that triggers when clicked?
- Would this require a custom **modal operator** or is there a simpler approach?

### Q3: UI Integration
What's the best way to create **user-friendly controls** for the animations?

Options we're considering:
- Custom panel with buttons (Open Door L, Close Door L, etc.)
- Clickable knobs/handles directly on the model
- Slider controls for partial opening (e.g., drawer 50% open)
- Keyboard shortcuts (D for doors, 1/2 for drawer selection)

### Q4: State Management
How should we handle **animation states**?

- Toggle behavior (click once to open, click again to close)
- Smooth transitions (easing, realistic timing)
- Preventing conflicting actions (can't close while opening)
- Resetting to default closed state

### Q5: Performance Considerations
Are there any **performance concerns** with interactive animations?

- Impact on viewport performance
- Best practices for real-time preview
- Considerations if we need to render animation sequences

---

## Constraints

1. **Blender-only solution** - We prefer not to export to external tools/game engines
2. **Manufacturing focus** - The model must remain valid for CNC/manufacturing export
3. **User-friendly** - End result should be simple to use (not require Blender expertise)
4. **Non-destructive** - Animations shouldn't alter the base geometry
5. **MCP compatibility** - We're using Blender MCP server; solution should work with Python scripting

---

## Desired Outcome

Ideally, we want:

1. **Click on door/drawer** → triggers open/close animation
2. **Visual feedback** - smooth, realistic motion
3. **Optional UI panel** - buttons as alternative control method
4. **Preset views** - camera positions showing open/closed states

Example user flow:
```
User clicks on Door-L knob → Door-L swings open (90° rotation)
User clicks on Door-L knob again → Door-L swings closed
User clicks on D1 drawer front → D1 slides out
```

---

## Reference Information

### Current Door Objects
| Object | Type | Hinge Side | Dimensions |
|--------|------|------------|------------|
| `Door_Left` | Hinged | Left (x=2) | 56.5 × 2 × 126 cm |
| `Door_Right` | Hinged | Right (x=115) | 56.5 × 2 × 126 cm |

### Current Drawer Objects
| Object | Type | Slide Direction | Dimensions |
|--------|------|-----------------|------------|
| `Drawer_L1_Box` + `_Front` | Slide out | -Y (toward user) | 112 × 44 × 18 cm |
| `Drawer_L2_Box` + `_Front` | Slide out | -Y (toward user) | 112 × 44 × 18 cm |
| `Drawer_R1_Box` + `_Front` | Slide out | -Y (toward user) | 81 × 31.5 × 18 cm |
| `Drawer_R2_Box` + `_Front` | Slide out | -Y (toward user) | 81 × 31.5 × 18 cm |

### Animation Parameters (Proposed)
| Component | Motion | Open State | Duration |
|-----------|--------|------------|----------|
| Door-L | Rotate around left edge | -110° (Y-axis) | 0.5 sec |
| Door-R | Rotate around right edge | +110° (Y-axis) | 0.5 sec |
| Drawers | Translate -Y | -40 cm (full extend) | 0.3 sec |

---

## Technical Environment

- **Blender Version:** 4.x (via MCP server)
- **Rendering:** EEVEE (for real-time preview)
- **Scripting:** Python via MCP `execute_blender_code`
- **Model format:** Native .blend file

---

## Additional Context

We are open to:
- Installing Blender add-ons if they solve this elegantly
- Using Python scripting for custom solutions
- Simplifying the interaction model if full clickable objects aren't feasible

We are NOT interested in:
- Exporting to game engines (Unity, Unreal)
- Using Blender's legacy game engine (removed in 2.8+)
- Solutions that require modifying geometry for manufacturing

---

## Summary of Questions (Priority Order)

1. **Q2: Clickable objects** - Can model elements (knobs) trigger animations?
2. **Q1: Animation setup** - Best method for door hinges and drawer slides?
3. **Q3: UI controls** - Panel buttons vs. direct interaction?
4. **Q4: State management** - Toggle behavior and smooth transitions?
5. **Q5: Performance** - Any concerns with real-time interactivity?

---

## Attachments

- Model file: `wardrobe.blend`
- Component documentation: `doc/development/panel-identification-system.md`
- Geometry standards: `doc/architecture/blender-geometry-standards.md`
