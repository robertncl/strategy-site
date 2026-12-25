# Own the Weights

Pitch deck: self-host open-weight models (DeepSeek, Qwen, Kimi, gpt-oss, Llama, Mistral)
on **Microsoft Foundry** (formerly Azure AI Foundry) (serverless + managed compute) and **local hardware** to

1. fix the token-cost problem of agentic AI — agents burn 10–100× the tokens of chat,
   and per-token frontier pricing scales linearly with success; and
2. hedge the geopolitical access risk of depending on closed models in either the US
   or China — downloaded weights are irrevocable and jurisdiction-portable.

## Files

- `index.html` + `styles.css` + `app.js` — the deck (13 slides, scroll-snap, keyboard nav)
- `ai-single.html` — self-contained build of the deck (fonts, CSS, JS inlined; works offline)
- `onepager.html` — the same pitch as a single scrolling document: self-contained,
  JS-free, with a light print stylesheet (print to PDF for handouts)

Open `index.html` in a browser, or serve the folder with any static server.
Regenerate `ai-single.html` after editing the source files with
`python3 tools/build_singles.py AI` (from the repo root): it re-inlines the
Modernist tokens, `styles.css` and `app.js`, and embeds the fonts as data URIs.

Refreshed December 2026. Blended costs assume 4:1 input to output and no caching.
Closed-model rates come from [GitHub's Copilot price list](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing)
and Foundry rates from [LiteLLM's price tracker](https://models.litellm.ai/providers/azure_ai);
the managed-compute ($2.00/M) and local (≈$0.05/M) bars are planning estimates that were
not re-quoted. Closed light models now undercut open serverless, so the deck argues for
open weights on control rather than on price alone.
