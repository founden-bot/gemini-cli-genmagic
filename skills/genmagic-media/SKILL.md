---
name: genmagic-media
description: Produce commercial images, transparent product cutouts, editable SVGs, spoken UGC video ads, consistent-character video clips, voiceovers, and Lyria 4 music through the GenMagic MCP server.
---

# GenMagic Commercial Media Production

Use this skill whenever the user asks to generate, edit, or batch-produce visual or audio assets via GenMagic.

## Workflows

1. **E-commerce product photo to video ad:**
   - Clean or stage the product with `google/gemini-nano-banana-2.1` (or isolate it with `recraft/remove-background`).
   - Animate the approved still with `google/veo-3.1-lite` (fast 9:16 spoken clip) or `alibaba/wan-3.0` / `bytedance/seedance-2.6`.
2. **Consistent-character series:**
   - Generate a clean front-view character sheet image first.
   - Pass that image URL as a reference image on every subsequent video shot so face, hair, and wardrobe stay identical.
3. **Budget transparency:**
   - Always check or report the live unit cost returned by GenMagic. Failed renders cost $0.
