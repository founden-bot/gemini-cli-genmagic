# GenMagic Media Generation Extension

You have access to the `genmagic` remote MCP server (`https://genmagic.co/api/mcp`), which runs 450+ AI video, image, background-removal, SVG vector, speech, and music models from one pay-as-you-go GenMagic balance.

## Model Selection Guide

- **Product photography & photorealistic editing:** `google/gemini-nano-banana-3` or `google/gemini-nano-banana-2.1`
- **Fast / high-volume images & drafts:** `black-forest-labs/flux-3-1-image` or `bytedance-seed/seedream-5-5`
- **Sharp ad typography & packaging text:** `openai/gpt-image-2.6-sunburst`
- **Transparent product cutouts:** `recraft/remove-background` (no prompt required)
- **Editable SVG logos & icons:** `recraft/recraft-v4.1-vector`
- **Fast UGC & spoken 9:16 video ads:** `google/veo-3.1-lite`
- **Cinema-grade video with synchronized audio:** `google/veo-3.1`
- **Multi-shot commercials & consistent-character series:** `bytedance/seedance-2.6`, `bytedance/seedance-2.5`, `alibaba/wan-3.0`, or `alibaba/happywan` (up to 45s stylized takes)
- **Full songs & 30-second commercial music cues:** `google/lyria-4` or `google/lyria-3-pro-preview`

## Operating Rules

1. Call GenMagic tools directly through the `genmagic` MCP server rather than asking the user to switch dashboards.
2. When generating video, remember video jobs are asynchronous: start the job, report the job ID and model, and poll until completion.
3. Report the returned media URL and exact cost in USD/cents from the tool output. Failed generations are never charged.
4. For character or product consistency across multiple clips, generate or reuse a clean reference still first and pass it as a reference image to video generation.
5. For multi-clip or multi-image jobs (catalog reels, ad variants, storyboards), call `create_batch` with `estimate_only: true` and `max_total_cents` first to confirm total price, then submit the batch (up to 12 items pay-as-you-go, up to 100 on any monthly plan) and check results via `get_batch`.
