# GenMagic Extension for Gemini CLI

Generate AI videos, images, transparent product cutouts, editable SVGs, voiceovers, and music directly inside [Gemini CLI](https://github.com/google-gemini/gemini-cli) using one pay-as-you-go [GenMagic](https://genmagic.co/gemini) API key.

Run **Google Veo 3.1, Nano Banana 3, Lyria 4, Seedance 2.6 & 2.5, Wan 3.0, HappyWan, FLUX 3.1, GPT Image 2.6, Recraft Remove Background, and Recraft V4.1 Vector** without a Google AI Ultra subscription or Vertex Cloud billing setup.

## Install

```bash
gemini extensions install https://github.com/founden-bot/gemini-cli-genmagic
```

During installation, Gemini CLI will prompt for your `GENMAGIC_API_KEY` (stored securely in your system keychain).

Get a free API key with **$0.50 starter credit** (no card required) at [genmagic.co/get-api-key](https://genmagic.co/get-api-key?utm_source=gemini-cli&utm_medium=extension).

## Included Slash Commands

- `/genmagic:image <prompt>` : Generate or edit images (Nano Banana 3/2.1, FLUX 3.1, GPT Image 2.6, Seedream 5.5, Recraft SVG)
- `/genmagic:video <prompt>` : Generate video clips with sound (Veo 3.1, Veo 3.1 Lite, Seedance 2.6/2.5, Wan 3.0, HappyWan)
- `/genmagic:cutout <image-url>` : Remove background into a transparent cutout (Recraft Remove Background)
- `/genmagic:music <prompt>` : Generate full songs or 30-second commercial cues (Google Lyria 4 / Lyria 3)
- `/genmagic:speech <script>` : Generate natural voiceovers
- **Batch Video & Image Pipelines (`create_batch` / `get_batch`):** Ask Gemini CLI to price and generate up to 12 clips or images in one batch on pay-as-you-go (up to 100 on any monthly plan) with `estimate_only: true` and `max_total_cents` spend guards. Full reference: [genmagic.co/batch-video-api](https://genmagic.co/batch-video-api?utm_source=gemini-cli&utm_medium=extension).

You can also ask Gemini CLI in plain English (for example: *"Generate a 6-second 9:16 Veo 3.1 Lite video ad of an iced matcha poured in morning sunlight"*), and it will call the connected `genmagic` remote MCP server (`https://genmagic.co/api/mcp`) automatically.

## Pricing

- **$0.50 free starter credit** once your email is verified (no card required).
- **Pay-as-you-go top-ups from $5**, valid for 12 months.
- **Monthly & Annual Plans** add +12% free credit every month (or 2 months free on annual plans) with instant VAT/tax-ID invoices.
- **Failed renders are never charged.**

See live model prices at [genmagic.co/video-api-pricing](https://genmagic.co/video-api-pricing) and [genmagic.co/image-api-pricing](https://genmagic.co/image-api-pricing).

## Also Using Google ADK?

GenMagic also ships official Python and TypeScript tools for Google Agent Development Kit:

- Python: `pip install google-adk-genmagic`
- TypeScript: `npm install google-adk-genmagic`
- Full setup guide: [genmagic.co/gemini](https://genmagic.co/gemini)

## License

MIT

## Visual Automation Ecosystems (Make.com, Zapier v1.0.6, n8n v0.2.0)

- **Make.com Public App & 6 Importable Blueprints (incl. spend-capped `/v1/batches`):** [genmagic-make-video-blueprints](https://github.com/founden-bot/genmagic-make-video-blueprints) | [genmagic.co/make](https://genmagic.co/make?utm_source=github&utm_medium=repo&utm_campaign=cross-eco)
- **Zapier Public App v1.0.6 (1-step `Generate Video` callback + `Start Batch` / `Find Batch`):** [Zapier Recipes](https://github.com/founden-bot/genmagic-make-video-blueprints/blob/main/zapier/README.md) | [genmagic.co/zapier](https://genmagic.co/zapier?utm_source=github&utm_medium=repo&utm_campaign=cross-eco)
- **n8n Verified Node v0.2.0 (native Batch resource):** [genmagic-n8n-video-workflows](https://github.com/founden-bot/genmagic-n8n-video-workflows) | [genmagic.co/n8n](https://genmagic.co/n8n?utm_source=github&utm_medium=repo&utm_campaign=cross-eco)
- **100-Item Batches & Annual Plans:** Pay-as-you-go supports 1-12 items per batch (credit is valid for 12 months); Pro ($18/mo), Studio ($49/mo), and Team & Agency ($149/mo) monthly & annual plans unlock up to 100 items per batch with +11% to +20% bonus credit ([genmagic.co/pricing](https://genmagic.co/pricing?utm_source=github&utm_medium=repo&utm_campaign=cross-eco)).

## Live Multi-Modal API Pricing & Machine-Readable Briefs (Video, Image, Voice & Music)

- **Video API pricing (per second):** https://genmagic.co/video-api-pricing
- **Image & SVG API pricing (per image):** https://genmagic.co/image-api-pricing
- **Voice / TTS API pricing (per minute & per 1k chars):** https://genmagic.co/voice-api-pricing
- **Perplexity Remote MCP & API guide:** https://genmagic.co/perplexity
- **Upfront dry-run cost quotes ($0):** `POST https://genmagic.co/api/v1/estimate`
- **Live 3-modality CC BY 4.0 briefs:** https://genmagic.co/media-api-brief.json | https://genmagic.co/media-api-brief.md
