---
status: emergent
scope: company
description: "How the company looks and sounds, and the pre-publish checks"
last-reviewed: 2026-11-27
tags: [brand, voice]
related: []
---

# Brand guidelines

<!-- ground-default: observed: 2026-11-27 | status: active | trust: trusted | weight: 0.9 | source: https://www.klaaryo.com/ · 05-projects/complete-your-brain/history.md -->

**Klaaryo's colours are a violet-grey neutral ramp with a navy for buttons and a teal for links, its typefaces PS Times for headings and Instrument Sans for text, and its mark two mirrored chevrons before a lowercase wordmark.** It sounds like an HR team that has done the calls itself: short Italian headlines in the second person, a number under each claim, and the recruiter keeping the last word.

## Logo

The mark is two mirrored chevron shapes before the wordmark "klaaryo" in lowercase, one fill, #141518, an inline SVG in the site header; the favicon is https://framerusercontent.com/images/2A5vxjwyT44FCiAyFMFIzbW85M.png.

## Colours

| Name | Hex | Used for |
|---|---|---|
| Ink | #141518 | Text colour: headings, the logo, dark backgrounds |
| Violet grey | #413e49 | Body text, the colour used most as a hardcoded value |
| Navy | #053147 | Brand colour: the primary button, dark sections |
| Lavender grey | #c6c2d0 | Brand tint: borders, dividers, the colour used most in the stylesheet |
| Teal | #0093ad | Highlight: links and accents |
| Mist | #f9f9fa | Light neutral: page backgrounds |
| Pale lilac | #eeedf1 | Secondary buttons and soft backgrounds |
| Muted grey | #6f697d | Muted grey: captions and secondary text |

No red appears on the site; an alert or error colour is not part of the published palette.

## Typefaces

Headings in PS Times Regular at weight 350, body text in Instrument Sans at 400, 500, 600 and 700, with Inter as the fallback.

## Do and do not

| Do | Do not |
|---|---|
| Set headings in PS Times at 350 and text in Instrument Sans | Set headings in a bold sans: the serif at a light weight is the brand's contrast |
| Use the navy for the one action on a page | Use the teal for buttons: it marks links |
| Keep backgrounds white or mist, and text in ink or violet grey | Fill large areas with a saturated colour: the palette is neutral |
| Use the mark in ink on light backgrounds | Recolour the chevrons in the teal or the navy |

## Voice principles

<!-- weight: 0.75 | source: https://www.klaaryo.com/ · https://it.linkedin.com/posts/klaaryo_93-dei-candidati-soddisfatti-dallai-activity-7511096050422640640-a9-R · https://it.linkedin.com/posts/klaaryo_klaaryo-ascensoremedia-wavebyvento-activity-7517982690630041600-8vez -->
1. **Short headline, plain line under it.** A headline of a few words, "Seleziona i candidati ideali, senza attriti.", then one sentence in the second person that says what the reader gets.
2. **A number under each claim, with its customer.** "3-5 giorni Time to hire" belongs to La Piadineria; a figure with no customer and no period is not written.
3. **A scene from the candidate's day.** Customer stories open on a line someone said, "Il lavoro è tuo. Si parte per Berlino tra un mese.", before any feature.
4. **Say the plain thing against the grain.** "I candidati non preferiscono l'AI. Preferiscono una risposta veloce e un recruiter che abbia davvero tempo per loro."
5. **The recruiter keeps the last word.** "L'agente agisce, l'HR decide." The agent never decides alone in a sentence the company writes.

## Checklist before publishing

1. **Conversation.** Would the author say this to a customer in a working session? If it reads too polished, rewrite it.
2. **Specificity.** Could this line appear unchanged in a competitor's post? If yes, it is not ours.
3. **Experience.** Does it require having built, sold or failed at something? If it could be written from reading alone, the voice is missing.
4. **Value.** Does it teach something new, raise trust, or make the reader want to send it to a peer?
5. **Numbers.** Are all the numbers real, and does the piece say where each one comes from?
6. **Cold read.** Read it as a stranger would: ask a third party, or an LLM told to read it cold, then read it aloud.
7. **AI patterns.** Does it sound like AI? Readers spot the patterns, such as "X isn't just Y, it's Z" or "The hard truth".
8. **Terminology.** Are the terms the ones of the messaging and the positioning, or has the piece drifted into generic language?

**This page is read from the public site.** Put the brand book, the press kit or the logo files in `09-sources/raw/` and ask the brain to process them: `ingest` rewrites this page from them.

## Related documents

- [[01-foundations/04-narrative/messaging.md]], what the company says; this page decides how it looks and sounds
- [[01-foundations/04-narrative/positioning.md]], the position every piece holds
- [[02-wiki/02-demand-generation/01-context/04-content/pillars.md]], what each author writes about in their own name
- [[.claude/rules/banned-formulas.md]], the phrases no page and no post uses
