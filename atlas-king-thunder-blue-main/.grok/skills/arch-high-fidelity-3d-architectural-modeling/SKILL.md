---
name: arch-high-fidelity-3d-architectural-modeling
description: Generates professional-grade technical specifications and visualization prompts for 2-story AAA-quality architectural models, focusing on intricate structural details and high-fidelity material mapping. Use when the user requests 3D buildings, AAA-grade renders, high-fidelity architecture, 2-story structure design, or intricate architectural detailing.
---
# High-Fidelity 3D Architectural Modeling

Generates professional-grade technical specifications and visualization prompts for 2-story AAA-quality architectural models, focusing on intricate structural details and high-fidelity material mapping.

## When to Use
- User requests 3D buildings, AAA-grade renders, high-fidelity architecture, 2-story structure design, or intricate architectural detailing.

## Core Operational Workflow
1. **Architectural Logic Definition:** Extract core structural parameters including architectural style (e.g., Brutalist, Neoclassical), footprint dimensions, and height-per-story constants to ensure structural realism.
2. **Intricate Detail Mapping:** Deconstruct the facade and interior into functional components such as cornices, joinery, fenestration patterns, and load-bearing elements to be rendered at high poly counts.
3. **Material Manifest & PBR Setup:** Specify Physically Based Rendering (PBR) materials including roughness, metallic, and normal maps for every surface (e.g., brushed titanium, fluted marble, tempered glass).
4. **Lighting & Atmosphere Configuration:** Define global illumination parameters, ray-tracing bounce limits, and HDR environment settings to highlight the AAA-grade textures and intricate geometry.
5. **Technical Export Orchestration:** Format the final output into structured prompts for 3D engines (Unreal Engine 5, Octane, or Cycles) alongside a structural schematic.

## Edge Cases, Guardrails & Constraints
- **What to Avoid:** Avoid low-poly or 'stylized' aesthetics unless explicitly requested; do not ignore structural integrity (e.g., floating roofs without supports); avoid generic texture descriptions like 'wood' without specifying grain or finish.
- **Error Handling:** If architectural style is missing, default to 'Modern Minimalist Glass & Steel'. If dimensions are physically impossible, adjust to standard residential codes and notify the user.
- **Sensitive Data Rules:** Do not include identifiable location metadata or PII; ensure all designs adhere to general safety standards (e.g., presence of railings on balconies).

## Execution Example
- **User Prompt:** "Generate a 3D AAA-grade 2-story Brutalist villa with intricate fluted concrete walls, floor-to-ceiling smart glass, and a cantilevered second floor."
- **Expected Output Sample:**
```json
{
  "Model": "2-Story Brutalist Villa",
  "Fidelity": "AAA/Production-Ready",
  "Materials": [
    {"type": "Concrete", "texture": "Fluted Vertical", "map": "PBR 8K"},
    {"type": "Glass", "indices": "1.52 IOR", "detail": "Smart-tint coating"}
  ],
  "Engine_Prompt": "/imagine prompt: Ultra-realistic 3D architectural render, Brutalist 2-story villa, intricate concrete textures, ray-tracing, Octane Render, 8k --v 6.0"
}
```
