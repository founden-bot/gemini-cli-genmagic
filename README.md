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
- **Pay-as-you-go top-ups from $5** that never expire.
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
