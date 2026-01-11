**Response File: 002-response-interactive-animations.md**

**Expertise/Background**
Blender animator & technical artist with 12+ years experience in product visualization, architectural presentation, and interactive 3D demos (furniture, interiors, appliances). Frequent user of Python scripting in Blender for custom tools, drivers, and simple interactivity in viewport/presentations. Familiar with MCP-style remote execution environments.

### Recommended Overall Approach for Your Use Case

Given your constraints (**Blender-only**, **manufacturing integrity**, **MCP compatibility**, **non-destructive**, **simple for non-experts**), full "click-on-knob-in-viewport" interactivity (like a game) is **not practically achievable** in standard Blender viewport without heavy custom modal operators or add-ons that simulate raycast picking — and even then it's clunky, not production-smooth, and breaks easily in 4.x+.

**Best realistic compromise (strongly recommended):**
- Use **armatures + bones** for precise, clean animation of doors & drawers.
- Control via **custom properties (sliders)** + **drivers** for smooth, real-time partial opening.
- Add a **simple custom UI panel** with toggle buttons ("Open All Doors", "Close Drawers", etc.) using Python.
- Optional: **NLA tracks** for predefined open/close sequences that can be triggered via buttons.
- For "clickable feel": Use **named selections** or **colored handles** + **camera views** showing open states.

This is non-destructive, preserves manufacturing geometry (just add hidden armatures), works perfectly with MCP Python execution, and is very user-friendly.

### Q1: Animation Setup (HIGH PRIORITY)

**Recommended method: Armatures with single-bone rigs per moving part (best practice for mechanical/furniture animation)**

**Why armatures over direct object keyframes?**
- Precise pivot control (origin placement issues disappear)
- Easy hierarchy (parent drawers to slides, doors to hinges)
- Better for complex motion later (soft-close simulation via curves)
- Non-destructive: Armature can be disabled/hidden for export
- Compatible with drivers & custom properties

**Step-by-step setup (execute via MCP Python):**

1. **Doors** (hinged rotation):
   - Create single-bone armature per door, bone origin exactly at hinge edge.
   - Parent door object to bone (With Automatic Weights or Bone parent).
   - Animate bone rotation on local Y-axis (or correct local axis): -110° open, 0° closed.
   - Use **Copy Rotation** constraint if needed for mirroring Left/Right.

2. **Drawers** (linear slide):
   - Single bone per drawer, aligned along slide direction (-Y).
   - Parent drawer front + box to bone.
   - Animate bone **location** -40 cm on local Y for full extension.

**Pivot point tip**: Always place bone head/tail at exact hinge/slide start. Use **3D Cursor snap** → **Origin to 3D Cursor** on armature before parenting.

**Alternative (simpler but less flexible)**: Direct object animation + empty as pivot parent (good for quick tests, but armatures scale better).

### Q2: Interactive Triggers (Clickable objects)

**Short answer**: Native Blender viewport does **not** support reliable "click on specific mesh → trigger action" without a custom modal operator that does raycasting + hit detection on every mouse click.

This is possible in Python (modal operator listening to events, ray_cast from camera → mouse position), but:
- It's complex (200–400 lines code)
- Performance hit in dense scenes
- Breaks easily with selection changes / modes
- Not beginner-friendly

**Recommended alternatives (much simpler & stable):**
- **Custom UI panel** with buttons (see Q3)
- **Proxy clickable objects**: Add small emissive spheres/cubes at knobs/handles, parent them, hide in renders, use them to visually indicate "click here" and link drivers to them.
- **NLA + markers**: Pre-bake open/close, trigger via frame jumps or buttons.

**Verdict**: Skip true clickable meshes for now — go with UI panel + sliders. It's the industry standard for furniture/interior presentation files.

### Q3: UI Integration (Recommended Solution)

**Best & simplest**: Custom Python panel with buttons + sliders

Create a small add-on-like panel in the **N-Panel → Tool** tab:

```python
import bpy

class WARDROBE_PT_Controls(bpy.types.Panel):
    bl_label = "Wardrobe Controls"
    bl_idname = "WARDROBE_PT_controls"
    bl_space_type = 'VIEW_3D'
    bl_region_type = 'UI'
    bl_category = 'Wardrobe'

    def draw(self, context):
        layout = self.layout
        col = layout.column(align=True)

        # Sliders (custom props on scene or empty controller)
        col.prop(context.scene, '["door_open"]', slider=True, text="Doors Open")
        col.prop(context.scene, '["drawer_extend"]', slider=True, text="Drawers Extend")

        # Toggle buttons
        row = col.row(align=True)
        row.operator("wardrobe.toggle_doors", text="Toggle Doors")
        row = col.row(align=True)
        row.operator("wardrobe.open_all", text="Open All")
        row.operator("wardrobe.close_all", text="Close All")

# Register (run once via MCP)
bpy.utils.register_class(WARDROBE_PT_Controls)
```

Then add operators for toggle / open / close (using `bpy.ops.screen.animation_play()` or frame_set for NLA).

**Even easier**: Use **drivers** connected to scene custom properties (floats 0–1) → control all doors/drawers with one slider.

### Q4: State Management

- **Toggle behavior**: Store state in custom property (0=closed, 1=open). Operator flips value → drivers react.
- **Smooth transitions**: Use **F-Curve modifiers** (Ease In/Out) on driven properties.
- **Prevent conflicts**: Use one master slider/property — everything follows it.
- **Reset**: Button that sets properties to 0.

### Q5: Performance Considerations

- Armatures + drivers = negligible impact (real-time in EEVEE).
- Avoid heavy modal operators or constant raycasting.
- For presentation: Use **viewport render animation** or **Playblast** for quick videos.
- Keep armature count low (one per door/drawer is fine).

### Recommended Next Steps

1. Rig doors & drawers with single-bone armatures (quick test).
2. Create 0–1 custom properties + drivers for open/close.
3. Add simple N-panel with sliders/buttons (code above).
4. Bake nice open/close NLA strips as fallback.
5. Test in MCP environment — run registration code once.

This gives you 90% of the desired experience (smooth control, toggle, partial open) without complexity that breaks manufacturing export.

If you want code snippets for drivers/operators or armature setup, provide object names — I can generate ready-to-paste MCP code!