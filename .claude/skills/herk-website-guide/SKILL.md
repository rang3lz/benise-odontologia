---
name: herk-website-guide
description: Build a one-screen, mobile-first website preview for a real small business (a prospect or lead) using Nate Herk's 5 conversion patterns — mirror-test copy, 60-30-10 color, front/middle/back layers, motion with a job, free sample — then review it against a 5-line checklist. Outputs one self-contained index.html plus a short message to send the lead. Use when the user says "herk website guide", "prévia de site", "site pro lead", "monta um site pra [negócio]", "website preview for this prospect", or wants a site mock to pitch a business. Not for full multi-page sites or paid client delivery.
argument-hint: "[business name / lead details]"
metadata:
  author: arthur
  version: "1.0.0"
---

# Herk Website Guide

One business → one screen that makes its customer feel "this is for me" → one button.
A preview that sells the site, not the site. Source and evidence: [references/source.md](references/source.md).
Do not re-read the source transcript; everything needed is here.

## Step 0 — Mode

- `os/priority.md` exists in the working directory → **Arthur OS mode**: the lead comes from the
  Prospect tab (`automations/prospeccao/`, leads tagged `site`); output goes to
  `content/sites/<slug>/index.html`; **never quote a price** while the site price is TBD in
  `strategy/commercial.md`; the message goes to the "Enviar" button, never hand-typed outreach.
- Otherwise → **generic mode**: ask for the business details; output to `./sites/<slug>/index.html`.

## Step 1 — Brief: the mirror test (copy before design)

Collect, in one ask if missing: business name, niche, city, Google rating + review count,
WhatsApp number, 1–3 services. Don't invent facts (no fake testimonials, prices, addresses);
use a clear placeholder like `[foto do espaço]` where a real asset is missing.

Write the three answers **before any code**, in the language of the business's customers
(PT-BR for Brazilian businesses):

1. **Who is this for?** Niche + city in the headline, in the words a customer would search
   ("Dentista em Campinas", not "Soluções odontológicas").
2. **What do I get?** The outcome, not the feature ("Sorriso alinhado sem faltar no trabalho",
   not "Tecnologia de ponta").
3. **What do I do next?** Exactly one CTA: "Chamar no WhatsApp" → `https://wa.me/55<number>`.

Social proof on the first screen: the real rating ("Nota 4,8 · 212 avaliações no Google").

## Step 2 — Color: the highlighter rule, 60-30-10

Declare the hex values before writing code:

- **60** background (neutral: off-white or near-black)
- **30** structure (text, nav, cards, section blocks)
- **10** accent, used **only** on the CTA and links. Not on headlines, icons, borders or backgrounds.

If the accent shows up anywhere that isn't clickable, it's wrong.

## Step 3 — Layers: front, middle, back

- **Back:** something real or a soft shape behind the hero (a niche photo or gradient shape), not a plain white box.
- **Middle:** headline, subtext, cards. Let one card or image hang halfway into the next section so the page isn't a stack of boxes.
- **Front:** only the CTA gets lifted (a soft shadow). Nothing covers it.

## Step 4 — Motion with a job

- First screen: **static and readable instantly**. No fade-in, fly-in or word-by-word text.
- At most **one** thing moves per screen, and only if it shows the product/result or points to the next step.
- `@media (prefers-reduced-motion: reduce)` turns every animation off.
- No parallax, spinning or decorative scroll effects. The business wants customers, not a movie.

## Step 5 — Free sample (optional in a preview, required in a paid site)

One short section that answers the question every customer of this niche asks before buying
("quanto custa?", "qual serviço é pra mim?"): a mini-quiz or estimate with **≤ 3 inputs** that ends
by sending the answer to the WhatsApp CTA (prefilled `?text=`). Short enough that people finish it.

## Build

If a visual-design skill is available (`frontend-design`), use it for typography and taste; this
guide governs copy, color, layering and motion on top of it.

- One self-contained `index.html`: inline CSS, no build step, no external JS. A Google Font is OK.
- Mobile-first (design at 390px wide, then widen). Sections: hero → 3 services → proof → (free sample) → final CTA → footer.
- Keep it short. A preview is 1 hero + 3–4 sections.

## Step 6 — Review checklist (pass/fail, all 5 must pass)

Open it at mobile width (chrome-devtools `emulate` + `take_screenshot` if available) and check:

| # | Pattern | Pass when |
|---|---|---|
| 1 | Mirror | First screen says who it's for, what they get, and has one button, with no scrolling |
| 2 | 60-30-10 | Accent color appears only on clickable things |
| 3 | Layers | Background isn't flat, one element breaks a section edge, only the CTA has a shadow |
| 4 | Motion | Nothing animates above the fold, and reduced-motion disables all motion |
| 5 | Sample | Present and ≤ 3 inputs, or consciously skipped for a preview |

Fix failures before handing over. Report the table with ✓/✗.

## Output

1. The file path.
2. The message for the lead, 2 lines, no price. Example: *"Oi, [nome]! Montei uma prévia de como
   ficaria o site da [negócio], com a nota de vocês no Google em destaque: [link]. Faz sentido pra vocês?"*
3. **Hosting is the user's call.** This skill never publishes a page carrying a real business's
   name. Suggest Netlify Drop (drag the folder onto app.netlify.com/drop: free, no build) and stop.
