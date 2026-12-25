# Stretch the $30 — Copilot × Microsoft Foundry

A single-page, framework-free **pitch deck website** making the business case for
supplementing **GitHub Copilot** with **Microsoft Foundry** (formerly Azure AI Foundry) models — **DeepSeek, MiniMax, Kimi** —
to get more engineering done inside a fixed **$30 / developer / month** AI budget.

## Run it

It's static — no build step. Either open `index.html` directly, or serve it:

```bash
cd foundry
python3 -m http.server 8000
# → http://localhost:8000
```

## Navigation

- **Scroll** (snap), or **→ / ↓ / Space** and **← / ↑** to move between slides
- **Home / End** jump to first / last
- Click the **dot rail** (right) or the **‹ ›** arrows (bottom-right)

## Slides (the argument)

1. **Title** — Stretch the $30
2. **The budget** — every dev has a finite $30/month envelope
3. **The bottleneck** — power users drain the pooled AI-credit allowance
4. **The idea** — don't replace Copilot, add a cheaper second lane
5. **The models** — DeepSeek, MiniMax, Kimi in your tenant
6. **Cost** — same task, ~7–15× cheaper than Copilot's mid and top tiers (its light models are cheaper still)
7. **Routing** — right task → right model matrix
8. **Calculator** — interactive: how far does $30 go?
9. **At scale** — per-dev saving × the whole org
10. **Governance** — why Microsoft Foundry (in-tenant, private, compliant)
11. **Architecture** — thin routing layer, familiar tools
12. **Rollout** — low-risk 4-phase plan
13. **Risks** — honest trade-offs + mitigations
14. **The ask** — approve a 2-week pilot, no new budget

## ⚠️ About the numbers

All figures in the deck are **illustrative** and meant to frame the conversation, not
quote contract pricing. Before presenting, validate against your own data:

| Assumption (in `app.js`) | Default | Where to confirm |
|---|---|---|
| `RATE_COPILOT` — one Sonnet 5.6 request in Copilot (~4K in + 1K out tokens) | `$0.018` | [Copilot models and pricing](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing) |
| `RATE_FOUNDRY` — equivalent Foundry request (45% DeepSeek V4.1 Flash, 45% MiniMax M3, 10% Kimi K2.7 Code) | `$0.003` | Foundry per-model token pricing, your region; the deck uses [LiteLLM's price tracker](https://models.litellm.ai/providers/azure_ai) |
| `BUDGET` — per-dev monthly AI budget | `$30` | Your org policy (from the brief) |

The cost-comparison bars on slide 6 are hard-coded in `index.html` (the `--w` widths and
labels) — update them alongside the calculator rates if your numbers differ.

**Refreshed December 2026.** Copilot replaced premium requests and model multipliers with
token-metered AI credits on 1 June 2026, so the old `$0.04` per request premise is gone. At the
calculator defaults (2,000 requests, 70% routed) the deck shows $36.00 against $15.00 a month,
or $25,200 a year per 100 developers. Sending the same 70% to a light Copilot model such as
GPT-6 Luna or Haiku 5.5 costs about $12.06, so the Foundry lane has to earn its place on
quality, context length or tenant control, not on price alone. The included seat credits
(1,900 Business, 3,900 Enterprise) are not netted off.

## Files

- `index.html` — content + structure
- `styles.css` — ACME theme (with `../_acme/deck.css`), scroll-snap slides, cards, reveal styles
- `app.js` — nav, keyboard, progress, IntersectionObserver reveals, calculator
- `foundry-single.html` — the same 14-slide deck as one self-contained file
- `pitch-deck.html` — a leaner, self-contained 9-slide rendition styled as literal
  16:9 presentation slides (scroll-snap between slides, dot rail, keyboard nav);
  drops the calculator/governance/architecture/rollout/risks slides down to the
  core narrative — title, budget, bottleneck, idea, models, cost, routing, at
  scale, the ask

## Accessibility / robustness

- Content is fully visible **without JS** (reveals are progressive enhancement).
- Honors `prefers-reduced-motion` (disables animations + smooth scroll).
- Keyboard navigable; dot buttons carry `aria-label` and `aria-current`.
- Responsive via container queries; usable on mobile (dot rail hides, arrows reflow).
