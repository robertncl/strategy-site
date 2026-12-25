# strategy-site

Briefs and decks on agentic AI and the platforms it runs on — GitHub Copilot, Microsoft 365, Azure, and Atlassian.

**Start here:** [index.html](index.html) — the landing page linking to every topic below.

Content last refreshed **December 2026**. Prices, release status and regulatory dates move quickly; each deck's README or source list says what to re-check before presenting.

## Topics

| Topic | Deck | Also |
| --- | --- | --- |
| **Agentic AI You Can Build Yourself** — nine Copilot ideas for non-developers (M365 × Atlassian) | [ideas/](ideas/index.html) | — |
| **Own the Weights** — open-weight AI on Microsoft Foundry + local hardware | [AI/](AI/index.html) | [single](AI/ai-single.html) · [one-pager](AI/onepager.html) |
| **Stretch the $30** — Copilot + Microsoft Foundry on a budget | [foundry/](foundry/index.html) | [single](foundry/foundry-single.html) · [pitch deck](foundry/pitch-deck.html) |
| **Controlling GitHub Copilot** — research report on gateways, sandboxes, policy and harnesses | [copilot-security/](copilot-security/index.html) | — |
| **What Controls Hold When Autopilot Is On** — guardrails for agentic Copilot | [copilot-sandbox/](copilot-sandbox/index.html) | [single](copilot-sandbox/copilot-sandbox-single.html) |
| **Sandboxes for Agentic AI** — Copilot · Copilot Studio · Foundry | [sandbox/](sandbox/index.html) | [single](sandbox/sandbox-single.html) · [email](sandbox/email.html) |
| **DevSecOps Agentic Automation** — programme plan | [agentic/](agentic/index.html) | [single](agentic/agentic-single.html) |
| **Secure CDE for Agentic AI** — strategic investment proposal | [CDE/](CDE/index.html) | [single](CDE/cde-single.html) |
| **Choosing an AI Gateway** — 2026 market scored on Entra ID, Copilot BYOK and Foundry | [gateway/](gateway/index.html) | [architecture](gateway/architecture.html) · [options](gateway/architecture-options.html) · [pptx](gateway/Create_presentation_deck.pptx) |
| **Secure by Default** — Chainguard for the enterprise | [chainguard/](chainguard/index.html) | [single](chainguard/chainguard-single.html) |
| **AI-Driven Risk in the Enterprise** — a security briefing on generated code, autonomous agents, the model supply chain, and the five controls that matter | [ai-risk/](ai-risk/index.html) | — |

## Design system

Every page is styled with the **ACME design system** (v6): white surfaces and 1px borders, ink primary actions, red as the editorial mark, blue for links, selection and chart highlights, grey for baseline data, set in Inter with JetBrains Mono for code. Its `tokens.json`, the `tokens.css` generated from it (variables prefixed `--acme-`), and the self-hosted fonts live in [`_acme/`](_acme/); pages link `_acme/tokens.css` before their own styles, and the four scroll decks (foundry, chainguard, copilot-sandbox, sandbox) also share `_acme/deck.css`. The site is light-only.

The `*-single.html` files are self-contained builds of their decks (tokens, CSS, JS and fonts inlined; they work offline). After editing a deck, rebuild its single:

```bash
python3 tools/build_singles.py            # all decks
python3 tools/build_singles.py AI CDE     # just these
```
