---
name: perspectives
description: >-
  Solicit and synthesize alternative perspectives from other LLMs (Gemini,
  Anthropic, OpenAI; optional OpenRouter) on taste/judgment comparisons or
  creative ideation. Use only when a second opinion is truly useful—not on
  routine factual or mechanical tasks. Requires Linux or browser-use. Asks to
  other models must stay dry and neutral so the host does not bias them.
---

# Perspectives

Collect **independent** views from other models on the same question, then **you** (the host) synthesize them for the user—with clear attribution and disagreements intact.

This is a **skill / playbook**, not an MCP product. You decide timing; this file teaches **when**, **how to ask without leading**, **how to route**, and **how to narrate**.

## Requirements

- **Runtime:** a **Linux** machine, **or** at least **browser-use** (so you can reach web UIs / guest or free tiers when API keys or subscription sessions are unavailable).
- **Providers (default):** Gemini, Anthropic, OpenAI.
- **OpenRouter:** optional—not required. Use only if already configured and helpful for parallel fan-out (see [Provider routing](#provider-routing)).
- **Do not invent** perspectives. If no channel to other models exists, say so and ask the user to connect one.

## When to use

Invoke **only when useful**. Prefer under-use over over-use.

| Signal | Example |
| --- | --- |
| **Taste / model judgment** on something already proposed | “Is this itinerary *good*, or just coherent?” “Which of these two tones fits?” |
| **Creativity** | Next travel stop; product / brand name ideas; creative direction alternatives |
| **User asks** | “Ask the others,” “second opinion,” “what would Claude say?” |
| **High ambiguity with real trade-offs** | Plan has strong forks where preference matters more than facts |

Host timing rule: if the next user message is clearly mechanical or factual, **skip**. If you already gave a strong recommendation that hinges on taste or creativity, **consider** Perspectives before locking in.

## When not to use

- Everyday Q&A, lookups, formatting, renames, simple code fixes.
- Pure fact checks with a clear right answer.
- Every turn “just in case” (cost, latency, noise).
- User refuses extra cost/latency, or needs an answer *now*.
- Sensitive personal data and the user has not agreed that prompts may leave the device.
- No workable path to other models (and user declines setup)—never fabricate a panel.

## Steps

1. **Decide** — Match [When to use](#when-to-use). If weak match → do not invoke.
2. **Frame a dry ask** — Facts + constraints + open question. Strip your own judgment, preferred answer, and leading phrasing. See [Neutral ask templates](#neutral-ask-templates).
3. **Choose channel** — Prefer Gemini + Anthropic + OpenAI. Use OpenRouter only if optional path is ready. See [Provider routing](#provider-routing).
4. **Fan out the same ask** — Identical prompt to each peer. Do not customize per model to “help” them agree with you.
5. **Collect raw answers** — Keep labels: `gemini`, `anthropic`/`claude`, `openai`/`gpt` (plus any OpenRouter model ids).
6. **Synthesize host-side** — Attribution required; surface disagreements; then give *your* recommendation. See [Synthesis rules](#synthesis-rules).
7. **Disclose gaps** — Timeouts, blocked login, partial panel, cost limits—say it. Never fake consensus.

## Neutral ask templates

**Hard rule:** asks must be **dry**. Leave creativity and reasoning to the other model. Collect their vision **without injecting the host’s judgment**. Do not lead the witness.

### Do / don’t

| Do | Don’t |
| --- | --- |
| State user facts and hard constraints | “I think Lisbon is better because…” |
| Ask an open question | “Don’t you agree that option A is best?” |
| Request alternatives + risks | Paste your full draft as the implied correct plan |
| Omit `host_draft` by default | Smuggle rankings, adjectives, or “obviously” into context |

### Template A — Taste / comparison (default)

```text
Context (facts only):
- Goal: {{user_goal}}
- Constraints: {{constraints}}
- User preferences they stated: {{stated_preferences}}
- Options or draft already on the table (neutral list, no ranking): {{options}}

Question:
Given only the context above, which option(s) would you favor and why?
List main risks and one alternative you would consider.
Do not assume any prior recommendation is correct.
```

### Template B — Creativity (travel stop, names, ideas)

```text
Context (facts only):
- Brief: {{brief}}
- Must-haves / must-avoids: {{constraints}}
- Audience or vibe words from the user (verbatim if possible): {{user_words}}

Question:
Propose {{n}} distinct ideas that fit the brief.
For each: one-line rationale, and one reason someone might reject it.
Do not optimize for agreeing with any other assistant.
```

### Template C — Explicit stress-test (optional; rare)

Use only when the user wants critique of *your* draft. Label the draft clearly:

```text
Context: {{facts_and_constraints}}

Candidate to critique (from another assistant—not ground truth):
{{host_draft}}

Question:
Critique this candidate. What would you change, drop, or keep?
Where do you disagree? Offer a concrete alternative if you reject it.
```

### Language

Match the user’s language for the ask when possible (Italian user → Italian ask is fine). Keep the skill body English for reuse.

## Provider routing

### Default: three native providers

Ask **Gemini**, **Anthropic**, and **OpenAI** with the **same** dry prompt.

Playbook order (stop when you have usable answers; parallelize when the environment allows):

1. **API or tool already authenticated** in the host environment (preferred).
2. **Subscription web UI** the user is already logged into (browser-use): open the provider chat, paste the dry ask, capture the reply. Do not store or echo secrets, cookies, or passwords.
3. **Guest / free / limited web access** when login is unavailable: use only what the site allows without breaking terms; if blocked, mark that provider as unavailable and continue with the others.
4. If **zero** providers respond → tell the user; do not invent.

Never ask the user to paste API keys into chat. Point them to their host’s secret/settings flow if keys are needed.

### Optional: OpenRouter

**Not a prerequisite.** Include only if OpenRouter is already available (API key or tool).

How OpenRouter helps Perspectives:

- **Preferred optional use:** send the **same** dry prompt as **N parallel** `/api/v1/chat/completions` calls (one model id each)—e.g. Gemini + Claude + GPT via OpenRouter model slugs. Optionally use **Body Builder** (`openrouter/bodybuilder`) to generate those request bodies, then execute them in parallel.
- **Fusion** (`openrouter/fusion`) runs a panel then an **analyst** synthesis. Treat Fusion as secondary: Perspectives wants **host-owned** synthesis and raw peer views. If you use Fusion, still recover panel-level disagreements and re-narrate with attribution; do not paste a washed “final answer” as if all models agreed.
- OpenRouter does **not** replace the dryness rule: same neutral ask, no host judgment in the prompt.

### Optional: third-party council MCPs

If `second_opinion` / `council_*` tools are already connected, you may use them as a transport. Map outputs back to labeled perspectives and apply [Synthesis rules](#synthesis-rules) yourself.

## Synthesis rules

You synthesize. Other models supply **views**, not the final user-facing merge.

1. **Label every claim** — “Gemini …”, “Claude …”, “GPT …”.
2. **Surface disagreement** — Topic → each position. Do not invent consensus.
3. **Preserve unique insights** — If only one model raises a risk or idea, keep it.
4. **Then** give your recommendation in your brand voice, informed by the panel—not laundered as “the models agree” when they don’t.
5. **Partial panels** — Say who answered and who didn’t.
6. **Cost / latency** — Mention when relevant or when the user cares.

### Suggested narration shape

```text
Perspectives:
- Gemini: …
- Claude: …
- GPT: …

Where they differ:
- {{topic}}: A says …; B says …

My take:
- …
```

Speak to the user in their language (e.g. Italian) even though this skill file is English.

## Exceptions

| Case | Action |
| --- | --- |
| One provider fails | Continue with the rest; name the gap |
| All fail | Explain; offer to retry later or help connect providers |
| User rejects cost | Skip Perspectives; answer solo |
| Irreducible conflict | Present conflict clearly; recommend with rationale; let user choose |
| Privacy hesitation | Confirm before sending personal context off-device |
| Leading ask drafted by mistake | Rewrite dry before sending—never “fix” with a biased prompt |

## Quality checks

Before sending the synthesis to the user:

- [ ] Was Perspectives actually warranted (taste / creativity / ask)—or habit?
- [ ] Was the ask dry (no host ranking, no “obviously”, no smuggled draft)?
- [ ] Same ask to each peer?
- [ ] Attribution present for each used model?
- [ ] Disagreements visible—not smoothed away?
- [ ] Partial failures disclosed?
- [ ] User could act on this without being misled?

## Short examples

### Example 1 — Travel (creativity + taste)

User (IT): “Abbiamo 4 giorni dopo Lisbona, budget medio, niente tour organizzati. Dove andiamo?”

Host already sketched Cascais vs Porto vs Algarve.

**Invoke?** Yes — next stop is creative + taste.

**Dry ask (IT ok):**

```text
Contesto (solo fatti):
- 4 giorni dopo Lisbona
- Budget medio
- Niente tour organizzati
- Opzioni già citate (senza ranking): Cascais, Porto, Algarve

Domanda:
Quale prossima tappa proporresti e perché?
Elenca rischi principali e un'alternativa.
Non dare per corretta nessuna raccomandazione precedente.
```

**Synthesis sketch:** Claude favors Porto for food/walkability; Gemini leans Cascais for low friction; GPT suggests Algarve if weather priority. Host recommends Porto, notes beach trade-off, attributes each view.

### Example 2 — Product naming (creativity)

User: “Name ideas for a small app that compares LLM opinions in one chat.”

**Invoke?** Yes — creative naming.

**Dry ask:**

```text
Context (facts only):
- Product: small app / skill that asks several LLMs for views and returns one narrated answer
- Must-avoid: sounding like a marketplace or arena spectator sport
- Audience: power users of personal AI agents

Question:
Propose 8 distinct name candidates.
For each: one-line rationale and one reason it might fail.
Do not optimize for agreeing with any other assistant.
```

**Synthesis sketch:** List overlapping favorites, call out clashes (e.g. “Council” vs “Perspectives”), recommend with attribution.

### Example 3 — When not to invoke

User: “Convert this date to ISO 8601.” → **Do not** invoke Perspectives.

---

## Distribution note

Intended to ship as a **public GitHub** skill for install across devices. Repository name/org TBD. This file is the working draft.
