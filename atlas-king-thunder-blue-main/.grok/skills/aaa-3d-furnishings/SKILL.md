---
name: aaa-3d-furnishings
description: Design and specify AAA-grade 3D model furnishings, furniture, fixtures, props, soft goods, and set dressing tailored to any host 3D model or scene. Use when the user asks to furnish a 3D model, interior, building, vehicle, or environment, or requests AAA-quality furniture specs, prop manifests, PBR furnishing materials, ergonomic layout, or high-fidelity 3D asset dressing.
---
# AAA 3D Furnishings

Design and specify production-ready, AAA-grade 3D furnishings, fixtures, soft goods, and micro-props tailored to the style, scale, and function of whatever host 3D model is being built.

## When to Use

- The user asks to furnish or dress a 3D model (architectural interior, exterior patio, vehicle cabin, spacecraft, yacht, retail space, or studio scene).
- The user requests AAA-quality furniture modeling specs, prop manifests, or set-dressing breakdowns.
- The user pairs a structural or CNC 3D model with interior fixtures, hardware, lighting, textiles, or surface props.
- The user needs PBR material definitions, bevel/chamfer tolerances, or LOD/poly-budget guidance for 3D furnishings.

## Workflow

### 1. Anchor to the Host Model

Extract or confirm the host model's core parameters before designing any furnishing:

- **Context and Function:** Identify the model type (e.g., 2-story Brutalist villa, sci-fi command deck, luxury RV, boutique lobby) and how each zone is used.
- **Scale and Clearances:** Lock real-world units (metric or imperial) and respect ergonomic clearances (e.g., 900 mm minimum walkway, 450 mm seat height, 750 mm desk height) so furnishings fit naturally without clipping or dwarfing the host geometry.
- **Style and Era Cohesion:** Match the host model's visual language, joinery, and hardware era so furnishings feel integrated rather than dropped in from unrelated asset packs.

### 2. Tiered Furnishing Breakdown

Organize furnishings into three fidelity tiers so the scene reads cleanly at both hero camera distance and close-up inspection:

- **Hero Assets:** Primary focal pieces (sofas, dining tables, beds, consoles, cockpit seats, reception desks) modeled with multi-part sub-assemblies, real joinery seams, stitched/piped upholstery, and chamfered edges.
- **Secondary Fixtures:** Functional support pieces (task lighting, shelving, credenzas, cabinetry hardware, window treatments, rugs) that bridge architecture and hero pieces.
- **Micro-Props and Set Dressing:** Lived-in storytelling details (books, ceramic vessels, trays, cables, coasters, folded throws, switches) placed in natural clusters to break up sterile surfaces.

### 3. Geometry, Topology, and Grounding Rules

- **No Razor-Sharp Edges:** Specify micro-bevels or chamfers (0.5 mm to 3 mm depending on material) on all rigid edges to catch specular highlights under ray-traced or PBR lighting.
- **Contact Grounding:** Ensure every floor-standing or surface-resting item sits flush on its supporting plane with subtle contact-shadow geometry (glides, plinths, felt pads, or compression creases on cushions).
- **Sub-Assembly Separation:** Keep moving or distinct material parts (drawers, hinges, cushions, lampshades, fasteners) as separate mesh elements or UV islands for clean rigging, baking, and shader assignment.
- **Target Poly Budgets and LODs:** Define clean quad-dominant subdivision or mid-poly weighted-normal topology for hero pieces, with explicit LOD0 (close-up), LOD1 (mid-room), and LOD2 (distant) expectations when targeting real-time engines like Unreal Engine 5 or Unity.

### 4. PBR Material and Shader Manifest

Specify physically accurate materials for every furnishing surface rather than generic labels:

- **Woods:** Name the species, cut, and finish (e.g., quarter-sawn smoked white oak, matte open-pore oil, 0.55-0.68 roughness, directional grain normal map).
- **Metals:** Name the alloy and surface treatment (e.g., brushed champagne brass, anodized gunmetal aluminum, 1.0 metallic, anisotropic micro-scratch roughness 0.22-0.38).
- **Textiles and Leather:** Define weave or grain, sheen, and subsurface/fuzz (e.g., heavyweight Belgian boucle, full-grain aniline saddle leather with edge burnishing and crease normal maps).
- **Stone, Glass, and Ceramics:** Include IOR, translucency, and edge wear (e.g., honed travertine with filled pores, smoked borosilicate glass at 1.52 IOR, satin-glazed stoneware).

### 5. Output Format

Deliver a structured furnishing package tailored to the user's request:

- **Zone-by-Zone Manifest:** Table or structured list of Hero, Secondary, and Micro-Prop items with real-world dimensions (W x D x H), placement coordinates/anchors, and material IDs.
- **PBR Material Table:** Map IDs, roughness/metallic ranges, and texture resolution targets (4K-8K for hero assets, 2K for micro-props).
- **Engine or Generator Prompts (if requested):** Ready-to-use prompts or procedural/script parameters for Blender, Unreal Engine 5, Octane, or mesh-generation pipelines.

## Gotchas

- **Generic Material Labels:** Never output bare labels like "wood", "metal", or "fabric". Always specify species/alloy/weave, finish, and roughness range.
- **Floating or Clipping Props:** Always anchor furnishings to a host surface (floor, wall, tabletop) with realistic clearance margins.
- **Low-Poly Defaults:** Default to AAA film/game-ready detail unless the user explicitly asks for low-poly, stylized, or mobile-budget assets.
- **Missing Host Context:** If the user has not specified the host model yet, briefly ask what model or room is being furnished, or state a sensible default assumption and proceed.
