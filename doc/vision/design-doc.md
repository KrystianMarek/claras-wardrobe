# Custom Wardrobe Design Document

## Project Overview
This document outlines the design specifications for a custom-made alcove wardrobe to replace the existing flat-pack wardrobe. The new construction will fully utilize the niche space, accounting for irregularities such as the wall intrusion. The design divides the wardrobe into two functional sections: a left wardrobe area (not obscured by the room door when open) and a right bookshelf area (which may be partially obscured). The overall structure will be built to fit the rectangular niche space, accounting for a wall intrusion at the back-right corner.

The 3D model will be generated in Blender using procedural scripting (e.g., via Python in Blender's API) to ensure precise dimensions and easy adjustments. The model should include:
- Basic geometry for all components (carcass, doors, drawers, shelves).
- Materials: Assign simple materials like white laminate for the exterior, wood for shelves, and metal for hardware (handles, hinges).
- Assembly visualization: Group components logically (e.g., left section, right section, top shelves).
- Export readiness: Prepare for export as .blend or .obj for further use in Cursor or fabrication.

Target AI Model Instructions: Use this document as a prompt to generate Blender Python code that creates the 3D model. Start with an empty scene, add meshes for each component, apply transformations for positioning, and handle the irregular shape by beveling or subtracting for the wall intrusion.

## Niche Dimensions and Irregularities
- **Overall Height**: 249 cm (floor to ceiling).
- **Width**: 199 cm (rectangular - same at front and back).
- **Back Wall Visible**: 182 cm (199 cm minus 17 cm intrusion width).
- **Depth**: 49 cm (uniform except for intrusion).
- **Wall Intrusion**: A vertical column located at the back-right corner of the niche, extending from floor to ceiling. Dimensions: **12.5 cm deep** (from back wall) × **17 cm wide** (from right wall). This reduces the local depth to 36.5 cm (49 cm - 12.5 cm) in the affected area.
- **Obscured Section**: When the room door is open, the left 115 cm remains accessible and unobscured.

The niche is **rectangular** in top view (199 cm × 49 cm). The wall intrusion at the back-right corner creates an L-shaped notch that must be accommodated in the wardrobe design.

## Overall Structure
- **Division**: Split into left (115 cm wide) and right (84 cm wide, calculated as 199 cm - 115 cm) sections.
- **Material Assumptions**: MDF or plywood carcass with white melamine finish to match existing aesthetic. Shelves in natural wood veneer. Doors and drawers with soft-close hinges/slides.
- **Construction Notes**: The unit is built-in, fixed to walls/floor for stability. Include 2-3 cm plinth at the bottom for leveling. Ensure the design allows for easy assembly on-site (modular sections).
- **Top Clearance**: Left section tops at ~180 cm for audio/visual shelves; right extends to 249 cm.

## Left Section: Wardrobe (115 cm Wide)
This section is prioritized for clothing storage and remains accessible even with the room door open.

- **Width**: 115 cm (full depth available, no intrusion on left side).
- **Depth**: 49 cm (full depth, avoiding intrusion which is on the right).
- **Height Breakdown**:
  - Bottom Drawers: 2 drawers, each 20 cm high (total 40 cm). Full width, with dividers if needed for organization.
  - Wardrobe Compartment: From 40 cm to ~180 cm height (140 cm internal height). Divided into two wings:
    - Left wing door: Opens to the left.
    - Right wing door: Opens to the right.
    - Internal: Hanging rod at ~160 cm from bottom, shelves or compartments below.
  - Audio/Visual Shelves: From ~180 cm to ~220 cm.
    - Sound bar shelf: ~20 cm high.
    - Projector shelf: ~20 cm high above it.
  - Top Storage: ~29 cm (249 cm - 220 cm) for boxes, open or with light doors.

- **Doors**: Bi-fold or standard hinged, white with round handles (inspired by existing stickers for a playful look).
- **Internal Features**: Adjustable shelves, pull-out trays if feasible.

## Right Section: Bookshelf (84 cm Wide)
This section is for books/storage and may be obscured by the room door.

- **Width**: 84 cm (must accommodate wall intrusion at back-right).
- **Depth**: 49 cm at front, reducing to 36.5 cm at the back-right corner due to the wall intrusion (12.5 cm deep × 17 cm wide column).
- **Height Breakdown**:
  - Bottom Drawers: 2 drawers, each 20 cm high (total 40 cm), matching left section for uniformity.
  - Bookshelves: From 40 cm to 249 cm (full height).
    - Adjustable shelves every 30-40 cm.
    - No doors; open shelving for easy access.
- **Intrusion Handling**: The back-right corner must be notched to fit around the wall column. The cutout is **12.5 cm deep × 17 cm wide × full height** (floor to ceiling). In Blender, use a boolean modifier to subtract a rectangular prism of these dimensions from the back-right corner of the carcass.

## Top Integration
- The left and right sections share a continuous top surface where possible, but the left tops lower (~220 cm) for AV equipment, while right extends full height.
- Include a seamless transition or divider between sections.
- Topmost ~30 cm on left: Enclosed or open for boxes.

## 3D Modeling Guidelines for AI Generation
- **Blender Setup**: Use metric units (cm). Origin at floor-left-front corner.
- **Base Carcass**: Create a rectangular prism for the overall shape (199 cm × 49 cm × 249 cm), then subtract the intrusion volume.
- **Sections**: Use collections for left/right. Add cubes for drawers/shelves, then apply array or manual duplication.
- **Doors**: Model as separate objects, parented to carcass, with rotation limits for opening simulation.
- **Intrusion**: Add a subtractive mesh at right-back corner (12.5 cm deep × 17 cm wide × full height box for boolean subtraction).
- **Rendering**: Add basic lights/camera for previews. Apply materials: White for exterior (RGB 0.9,0.9,0.9), wood texture for internals.
- **Script Structure**:
  1. Import bpy.
  2. Clear scene.
  3. Define variables for dimensions.
  4. Build base (floor plinth).
  5. Add left section components.
  6. Add right section components.
  7. Apply modifiers and materials.

This design ensures functionality, maximizes space, and fits the niche perfectly. Adjustments can be made based on material availability or precise measurements.