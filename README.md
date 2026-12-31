# GenMagic Extension for Gemini CLI

Generate AI videos, images, transparent product cutouts, editable SVGs, voiceovers, and music directly inside [Gemini CLI](https://github.com/google-gemini/gemini-cli) using one pay-as-you-go [GenMagic](https://genmagic.co/gemini) API key.

Run **Google Veo 3.1, Nano Banana 3, Lyria 4, Seedance 2.6 & 2.5, Wan 3.0, Kling 4.5, HappyWan, FLUX 3.1, GPT Image 2.6, GPT-Audio, Recraft Remove Background, and Recraft V4.1 Vector** without a Google AI Ultra subscription or Vertex Cloud billing setup.

## Install

```bash
gemini extensions install https://github.com/founden-bot/gemini-cli-genmagic
```

During installation, Gemini CLI will prompt for your `GENMAGIC_API_KEY` (stored securely in your system keychain).

Get a free API key with **$0.50 starter credit** (no card required) at [genmagic.co/get-api-key](https://genmagic.co/get-api-key?utm_source=gemini-cli&utm_medium=extension).

## Included Slash Commands & Remote MCP Tools

- `/genmagic:image <prompt>`: Generate or edit images (Nano Banana 3/2.1, FLUX 3.1, GPT Image 2.6, Seedream 5.5, Recraft SVG)
- `/genmagic:video <prompt>`: Generate video clips with sound (Veo 3.1, Veo 3.1 Lite, Seedance 2.6/2.5, Kling 4.5, Wan 3.0, HappyWan)
- `/genmagic:cutout <image-url>`: Remove background into a transparent cutout (Recraft Remove Background)
- `/genmagic:music <prompt>`: Generate full songs or 30-second commercial cues (Google Lyria 4 / Lyria 3)
- `/genmagic:speech <script>`: Generate natural voiceovers (GPT-Audio, Gemini TTS)
- **Batch & Commercial Vertical Tools (`create_batch`, `create_ad_variations`, `create_product_pack`, `create_video_series`, `create_avatar_batch`):** Price and run up to **100 clips or images per batch on pay-as-you-go credit or any plan** with `estimate_only: true` and `max_total_cents` spend guards. Full reference: [genmagic.co/batch-video-api](https://genmagic.co/batch-video-api?utm_source=gemini-cli&utm_medium=extension).

You can also ask Gemini CLI in plain English (for example: *"Generate a 4-second 720p Veo 3.1 Lite video ad of an iced matcha poured in morning sunlight"*), and it will call the connected `genmagic` remote MCP server (`https://genmagic.co/api/mcp`) automatically.

## Production Guardrails (REST API & MCP)

- **Zero free-pool failures:** Pass header `X-GenMagic-Fallback-Model: auto` on `POST /api/v1/chat/completions` so busy `:free` pools automatically fall back to their paid twin on your prepaid balance.
- **Upfront dry-run quotes:** Call `POST https://genmagic.co/api/v1/estimate` ($0 charge) and `GET https://genmagic.co/api/v1/usage` for live burn rate and calls remaining.
- **Auto Top-Up with monthly hard cap:** Enable automatic refills at [genmagic.co/app/settings?autotopup=1#api-keys](https://genmagic.co/app/settings?autotopup=1#api-keys) so unattended batches and agents never halt on HTTP 402.

## Pricing

- **$0.50 free starter credit** once your email is verified (no card required).
- **Pay-as-you-go top-ups from $5**, valid for 12 months.
- **Monthly & Annual Plans** add bonus credit every month (or 2 months free on annual plans) with instant VAT/tax-ID invoices.
- **Failed renders are never charged ($0).**

See live model prices at [genmagic.co/video-api-pricing](https://genmagic.co/video-api-pricing), [genmagic.co/image-api-pricing](https://genmagic.co/image-api-pricing), [genmagic.co/voice-api-pricing](https://genmagic.co/voice-api-pricing), and our [Multi-Model Video, Image & Voice API Guide for Claude, Gemini, Perplexity & Grok](https://genmagic.co/blog/multi-model-video-image-voice-api-for-claude-gemini-perplexity-grok).

## Also Using Google ADK, Claude Code, Perplexity, or Grok Build?

- **Google ADK (Python & TypeScript):** `pip install google-adk-genmagic` / `npm install google-adk-genmagic` ([genmagic.co/gemini](https://genmagic.co/gemini))
- **Claude & Claude Code:** [genmagic.co/claude](https://genmagic.co/claude) | [genmagic.co/claude-code](https://genmagic.co/claude-code)
- **Perplexity Remote MCP:** [genmagic.co/perplexity](https://genmagic.co/perplexity)
- **Grok Bot & Grok Build (Cursor):** [genmagic.co/grok-build](https://genmagic.co/grok-build)
- **Make.com, Zapier & n8n:** [genmagic.co/make](https://genmagic.co/make) | [genmagic.co/zapier](https://genmagic.co/zapier) | [genmagic.co/n8n](https://genmagic.co/n8n)

## License

MIT

## Q1 2027 Pricing, Migration & Companion Hubs

- [Q1 2027 AI Video & Image API Budget & Migration Guide](https://genmagic.co/blog/q1-2027-ai-video-image-api-budget-migration-guide) (live unit rates, `POST /api/v1/estimate` $0 pre-flight quoting, $5-$1,000 packs valid 12 months)
- [Drop-In API Migration Hub (fal.ai, Replicate, Runway, OpenAI, xAI)](https://genmagic.co/migrate) & [MIT Migration Kit](https://github.com/founden-bot/genmagic-api-migration-kit)
- [Grok, Claude, Perplexity & Cursor Remote MCP](https://genmagic.co/grok) (`https://genmagic.co/api/mcp/connect`)
- [Live Video API Pricing](https://genmagic.co/video-api-pricing) | [Compact CC BY 4.0 Pricing JSON (<10 KB)](https://genmagic.co/media-api-brief.json)
