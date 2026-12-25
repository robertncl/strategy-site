# Sandboxes for Agentic AI — Copilot · Copilot Studio · Foundry

A single-page, framework-free **comparison deck website** for enterprise decision-makers choosing
**where AI should run its code**. It surveys the three sandbox (isolated, ephemeral code-execution)
options across the GitHub & Microsoft stack — **GitHub Copilot** local/cloud sandboxes,
**Microsoft Copilot Studio**'s code interpreter, and **Microsoft Foundry** (formerly Azure AI Foundry) agent
sandboxes — and shows that all three keep one contract (isolated, ephemeral, egress-gated) with
different isolation engines.

## Run it

It's static — no build step. Either open `index.html` directly, or serve it:

```bash
cd sandbox
python3 -m http.server 8000
# → http://localhost:8000
```

## Navigation

- **Scroll** (snap), or **→ / ↓ / Space** and **← / ↑** to move between slides
- **Home / End** jump to first / last
- Click the **dot rail** (right) or the **‹ ›** arrows (bottom-right)

## Slides (the argument)

1. **Title** — where should AI run its code?
2. **Why now** — AI stopped suggesting; it started executing
3. **The risk** — autonomy without isolation is a breach waiting to happen
4. **Three surfaces** — three products, three audiences, one idea
5. **GitHub Copilot** — local & cloud sandboxes + the cloud agent on Actions
6. **Copilot Studio** — the code interpreter sandbox for low-code makers
7. **Microsoft Foundry** — code interpreter & per-session VM-isolated hosted agents
8. **Side by side** — a dimension-by-dimension comparison matrix
9. **Under the hood** — one contract, three different isolation engines
10. **Which one?** — interactive selector that scores fit from your requirements
11. **Security model** — defense in depth, by construction
12. **Governance** — enterprise controls + inherited compliance
13. **Rollout** — a pragmatic, low-risk three-track plan
14. **Trade-offs** — honest risks + mitigations
15. **The ask** — approve a three-track pilot this quarter

## The interactive selector (slide 10)

Toggle the requirement chips and the three products fill bars proportional to fit; the leader is
highlighted. Weights live inline in `index.html` as `data-gh` / `data-cs` / `data-af` attributes on
each `.chip`, and the scoring/normalisation runs in `app.js`. It's a **heuristic conversation aid**,
not a procurement decision — adjust the weights to match your own priorities.

## ⚠️ About the facts

The deck reflects publicly documented behaviour as of **December 2026**. Earlier versions said one
engine (Azure Container Apps + Hyper-V) sat under all three products; current docs support that only
for Foundry, so the claim is gone. Re-verify against current docs before presenting:

| Claim | Source |
|---|---|
| Copilot local sandboxing GA 7 Oct 2026; OS-level, off by default, can be required | [GitHub changelog](https://github.blog/changelog/2026-10-07-local-sandboxing-for-github-copilot-now-generally-available/), [docs](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/about-cloud-and-local-sandboxes) |
| Copilot cloud sandboxes GA 28 Oct 2026, single "Copilot in the cloud" policy | [GitHub changelog](https://github.blog/changelog/2026-10-28-work-from-anywhere-with-a-new-connected-copilot-cloud-experience/), [what's changing](https://docs.github.com/en/copilot/get-started/whats-changing-with-copilot-in-the-cloud) |
| Cloud sandbox compute rates; 2 vCPU / 4 GiB for 10 minutes = $0.036 | [GitHub billing docs](https://docs.github.com/en/billing/concepts/product-billing/cloud-and-local-sandboxes) |
| Copilot Studio code interpreter — isolated Azure VM, no egress, live-monitored, off by default | Microsoft Learn — "FAQ for code interpreter (Copilot Studio)" |
| Foundry code interpreter — ACA dynamic sessions, Hyper-V boundary, ≤1 hr / 30-min idle, no egress | Microsoft Learn — "Use Code Interpreter with Microsoft Foundry agents" |

The comparison matrix (slide 8) and selector weights are **editorial summaries** for framing — confirm
specifics (region availability, pricing, sovereign-cloud coverage) for your tenant.

## Files

- `index.html` — content + structure (15 slides)
- `styles.css` — ACME theme (with `../_acme/deck.css`), scroll-snap slides, cards, comparison matrix, selector, reveal styles
- `app.js` — nav, keyboard, progress, IntersectionObserver reveals, the "which sandbox" selector
- `email.html` — standalone, table-based HTML email (Outlook/MSO-safe) summarizing the deck and linking back to it; open directly or paste into an email client/ESP

## Accessibility / robustness

- Content is fully visible **without JS** (reveals are progressive enhancement).
- Honors `prefers-reduced-motion` (disables animations + smooth scroll).
- Keyboard navigable; dot buttons carry `aria-label` / `aria-current`; chips use `aria-pressed`.
- Responsive via container queries; usable on mobile (dot rail hides, arrows reflow, matrix scrolls).
