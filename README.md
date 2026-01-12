# Clara's Wardrobe 🪵

*Polish: "Szafa Klary"*

**A custom alcove wardrobe designed programmatically in Blender**

![Wardrobe Model](doc/img/MCP_tool_result.png)

## About

This project is an experiment in **"vibe coding"** a 3D furniture model—our first attempt at building a fabrication-ready wardrobe entirely through AI-assisted conversation, without manually touching Blender's UI.

The wardrobe is designed to fit a specific alcove niche (199 × 49 × 249 cm) and includes:
- **Wardrobe section** with internal divider, 4 drawers, 2 doors, hanging rods
- **Bookshelf section** with 5 L-shaped shelves and 2 drawers
- **AV equipment zone** for soundbar and projector
- **Interactive animations** for doors and drawers via custom N-Panel controls

## The Experiment

We used a structured documentation approach with:
- **`.cursorrules`** — AI assistant guardrails for code generation
- **`doc/` folder** — nested README files defining architecture, decisions, guidance, and todos

This framework helped maintain consistency across a complex, multi-session project while keeping the AI assistant aligned with project conventions and manufacturing constraints.

## Project Structure

```
szafa_klary/
├── wardrobe.blend          # The Blender model
├── doc/
│   ├── architecture/       # System design & Blender standards
│   ├── decisions/          # Architecture Decision Records (ADR)
│   ├── development/        # Panel identification, progress tracking
│   ├── guidance/           # Expert consultations
│   ├── ToDo/               # Implementation tasks
│   └── vision/             # Design specifications
└── README.md
```

## Key Documents

| Document | Purpose |
|----------|---------|
| [Design Doc](doc/vision/design-doc.md) | Original wardrobe specifications |
| [Panel ID System](doc/development/panel-identification-system.md) | Complete panel inventory for fabrication |
| [ADR-0002](doc/decisions/ADR-0002-wardrobe-section-enlargement.md) | Width/height adjustment decision |
| [Blender Standards](doc/architecture/blender-geometry-standards.md) | Geometry and naming conventions |

## Tech Stack

- **Blender 4.x** + Python API
- **[Blender MCP](https://github.com/ahujasid/blender-mcp)** - Model Context Protocol integration for Blender
- **Claude 4.5 (Sonnet)** as AI pair programmer
- **Cursor IDE** with MCP integration

---

*Built with curiosity and conversation* ✨
