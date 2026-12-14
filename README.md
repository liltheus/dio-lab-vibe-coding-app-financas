# Sobra? — a conversational personal-finance app built with vibe coding

> DIO Bootcamp Afya — Agentes de IA para Desenvolvedores · Creative project: *Criando um APP de Organização de Finanças Pessoais com Vibe Coding*
>
> Fork of `digitalinnovationone/dio-lab-vibe-coding-app-financas`, edited with the final PRD prompt, the app concept, the prompt-iteration log, and a reflection, as the brief requires. A runnable single-file prototype lives in [`index.html`](index.html) — open it in any browser; data stays in `localStorage`, nothing leaves the device.

## 1. App concept (summary)

**Sobra?** ("Anything left?") answers the one question people with variable income actually ask: *"Can I spend this and still be fine at the end of the month?"* Instead of forms and spreadsheets, the user talks to a finance agent:

- "Paid 84.90 for groceries" → the agent registers, categorizes (Food), and replies with the remaining safe-to-spend amount.
- "Can I buy a 300 course?" → the agent simulates the purchase against fixed bills, the savings goal, and the month's pace, then answers yes / yes-if / not-yet with the numbers behind the answer.
- Every Monday the agent sends a 5-line digest: spent, pace vs. plan, biggest leak, goal progress, one concrete suggestion.

**Target user:** freelancers and CLT employees with side income in Brazil who abandon finance apps after two weeks of manual entry. **Core promise:** zero forms — one sentence in, one clear answer out. **Differentiator:** the agent never shows a chart without a decision attached ("Food is 18% over pace → moving 120 from Leisure keeps the goal on track. Confirm?").

### Key features (MVP)

1. **Chat entry in natural language** (text first, voice later) with automatic categorization and one-tap correction.
2. **Safe-to-spend balance** — income − fixed bills − goal contribution − spent so far, recalculated on every entry.
3. **Purchase simulator** — "can I afford X?" with a transparent breakdown, never a bare yes/no.
4. **Goals with auto-rules** — e.g. "move 10% of every Pix received to the emergency fund" (suggested, always confirmed by the user; the agent never moves money by itself).
5. **Weekly digest + leak detector** — recurring charges, duplicate subscriptions, category drift.

### Screen flow

```mermaid
flowchart LR
    A[Chat home - safe-to-spend card] --> B[Entry parsed - category + amount]
    B --> C{Confidence high?}
    C -- yes --> D[Saved + new balance]
    C -- no --> E[One-tap correction chips]
    E --> D
    A --> F[Can I afford it? simulator]
    F --> G[Verdict with breakdown]
    A --> H[Goals and auto-rules]
    A --> I[Weekly digest]
```

## 2. Final prompt (PRD) used with the AI

This is the consolidated prompt after three iterations (see the log below). It is written so it can be pasted into Copilot, Lovable, or any coding agent:

```text
# Context
Build "Sobra?", a mobile-first personal-finance web app for people in Brazil
with variable income who hate manual data entry. The whole experience is a
conversation with a finance agent; there are no forms except settings.

# Problem
Finance apps fail because registering every expense feels like homework.
Users need one answer — "how much can I safely spend today?" — not charts.

# Target user
Freelancers and employees with side income, 25-40, comfortable with Pix and
WhatsApp-style chat, allergic to spreadsheets.

# Core features (MVP, in priority order)
1. Chat entry: parse natural-language entries ("paid 84.90 groceries",
   "received 1500 from client X") into {type, amount, category, date}.
   Categories: Housing, Food, Transport, Health, Leisure, Subscriptions,
   Income, Other. If confidence is low, ask with one-tap correction chips —
   never silently guess.
2. Safe-to-spend card: monthly income - fixed bills - goal contribution -
   spent so far. Show the formula breakdown on tap; no black-box numbers.
3. Purchase simulator: "Can I afford 300?" returns yes / yes-if / not-yet
   with the arithmetic shown and one concrete trade-off suggestion.
4. Goals with suggested auto-rules (e.g. 10% of every income to savings).
   The agent proposes; the user confirms. The agent NEVER moves money,
   pays bills, or connects to a bank in the MVP.
5. Weekly digest: spent, pace vs plan, biggest leak, goal progress,
   one suggestion. Maximum five lines.

# Agent behavior rules
- Friendly, direct, zero financial jargon; explain any term you must use.
- Every insight ends with a decision or a question, never a bare statistic.
- Never invent amounts: if data is missing, say what is missing and ask.
- Currency is BRL, formatted pt-BR. Dates dd/mm.
- Privacy: all data local-first; export/delete in two taps (LGPD-friendly).

# Screens
Chat home (safe-to-spend card + conversation), Simulator, Goals,
Digest/History, Settings. Mobile-first, thumb-reachable primary action.

# Deliverable
A working single-file HTML prototype (no build step) with localStorage
persistence, seeded with fictional demo data clearly labeled as demo,
plus a short README explaining how to run and extend it.
```

## 3. Prompt-iteration log (the "interaction" record)

Instead of screenshots of a chat window, the iterations are documented so they can be reproduced:

| # | Prompt change | Why | Result |
|---|---|---|---|
| 1 | "Create a personal finance app with AI chat" | Starting point | Generic dashboard, charts everywhere, no clear user — the classic vague-prompt trap |
| 2 | Added target user (variable income), the safe-to-spend question, and "no forms" | The concept needed a decision, not data display | Chat-first flow emerged; simulator idea appeared |
| 3 | Added agent rules: never invent amounts, never move money, show the arithmetic, low-confidence → correction chips | Trust and safety are the product in finance | Final PRD above; prototype in `index.html` follows it |

**Visual record:** the screen-flow diagram in section 1 is the storyboard of the interaction; the prototype itself is the clickable version of those screens (chat entry, safe-to-spend card, simulator, goals, digest).

## 4. MVP plan and validation

- **Week 1:** chat entry + categorization + safe-to-spend (the prototype already covers this loop).
- **Week 2:** simulator + goals; recruit 5 variable-income users; success = 4/5 register expenses for 7 straight days without a reminder.
- **Metrics:** entries/user/week, correction rate of auto-categorization (target < 15%), simulator usage before purchases over R$ 200, D30 retention.
- **Risks:** miscategorization eroding trust (mitigated by correction chips), advice liability (agent informs, never recommends investments), LGPD (local-first, export/delete).

## 5. Reflection — what I learned

Vibe coding is not "asking the AI for an app"; it is product management at conversation speed. The first prompt produced a pretty, useless dashboard. The breakthrough came from writing the PRD like a briefing for a new teammate: who it is for, the single question it must answer, and — most importantly — what the agent must **never** do. Constraints ("never invent amounts", "never move money", "show the arithmetic") improved the output more than any feature list. I also learned to treat the AI as a junior partner: fast and creative, but every number it shows needs a visible formula, and every automation needs a human confirmation. That division of labor — AI proposes, human decides — is the real skill this bootcamp is teaching.

## 6. How to run the prototype

Open [`index.html`](index.html) in a browser. Try: `paid 84.90 groceries`, `received 1500 freelance`, `can I afford 300`. Demo data is fictional and stored only in your browser.
