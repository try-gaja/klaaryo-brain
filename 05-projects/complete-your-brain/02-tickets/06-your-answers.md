---
status: emergent
scope: company
description: "Ticket 6: the questions every other ticket left open"
last-reviewed: 2026-11-25
tags: [project, onboarding]
related: []
---

# Ticket 6, your-answers

What the public web, the documents, the CRM, the calls and the contacts could not answer, page by page, as questions the operator answers when they want to finish the brain. Every other ticket adds its questions here as it runs, so the list is ready whenever the operator is.

**For Claude.** A ticket that cannot fill a section writes its question here, under the page, the moment it finds the gap. When the operator opens this ticket, run [[.claude/skills/brain-fill/scripts/plan.py]] `--write` first: it lists every page still empty by the ticket that owns it, and a page it lists with no question below gets its questions now. Then ask, one question at a time, with AskUserQuestion.

## How a question is written

- **One fact per question, at most 18 words.**
- **The answer already written in it**, so "yes" is a full answer: "Is the maximum discount a seller can give without approval 15%?", never "What is your discount policy?"
- **The options**: yes, the correction the strategist thinks most likely, and the operator's own. Where the work is ours to offer, a help option worded as [[.claude/skills/brain-fill/prompts/strategist.md]] says.
- **The weakest first**: the questions on pages a skill reads before it runs, then the `[HYPOTHESIS]` sections, then the rest.
- **The answer goes into its page at once**, with the operator as its source, and the question is ticked.

## When the questions are answered

`brain-fill` runs [[.claude/skills/brain-fill/scripts/step-report.py]] `--step 6 --write`, the final report: the pages in the brain by area, with their links, what the prospecting skills can now run on, and the CTA of this ticket. Then one AskUserQuestion, the counts in the preview: run the prospecting chain on the brain now, or have the gaja team run it with you, the help option of [[.claude/skills/brain-fill/prompts/strategist.md]] with the service line of the CTA below.

## The questions

One section per page, in the order above. Each line: `- [ ] {the question}`, ticked `- [x] {the question}: {the answer}` once answered.

### [[01-foundations/01-identity/identity.md]]

- [ ] Was Klaaryo founded in 2024, as LinkedIn says, rather than 2023 or 2021 as directories say?
- [ ] Do you sell in Brazil today, where the site has a Portuguese version and an SDR role?
- [ ] Are La Piadineria's figures 45,300 applications and 500 restaurants, newer than the site's 32,200 and 457?

### [[01-foundations/01-identity/leadership-team.md]]

- [ ] Does Luca Tamborino Frisari own operations and customer delivery, and Luigi Adornetto the product?

### [[01-foundations/01-identity/category.md]]

- [ ] Do your buyers file Klaaryo under recruiting software before they hear "operating system of frontline staff"?

### [[01-foundations/03-offer/offerings.md]]

- [ ] Are Recruiting, Onboarding, Engagement and Employer Branding each bought separately, by name?

### [[01-foundations/03-offer/packaging.md]]

- [ ] Is the first paid step a pilot on one opening or one region?

### [[02-wiki/03-sales-enablement/01-context/04-commercial/pricing.md]]

- [ ] Is the subscription priced on applications handled, rather than on locations or modules?
- [ ] Is the agent's set-up with your recruiting team charged once, apart from the subscription?

### [[01-foundations/02-audience/01-icp/icp.md]]

- [ ] Are multi-location restaurant and quick-service chains in Italy the accounts you win first?
- [ ] Are staffing agencies such as Iziwork a buyer you sell to on their own volume?

### [[01-foundations/02-audience/01-icp/exclusion-rules.md]]

- [ ] Is a company hiring fewer than about 50 frontline people a year out?

### [[01-foundations/02-audience/03-archetypes/decision-maker.md]]

- [ ] Does the HR director sign, after a pilot run by the head of talent acquisition?

### [[02-wiki/01-product-marketing/01-context/02-personas/head-of-talent-acquisition/profile.md]]

- [ ] The head of talent acquisition is our reading of who carries the deal: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/hr-director/profile.md]]

- [ ] The HR director is our reading of who signs: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/store-manager/profile.md]]

- [ ] The store manager is our reading of who uses Klaaryo every day: is it right, and what would you change?

### [[02-wiki/04-revenue-operations/01-context/02-scoring/account-scoring.md]]

- [ ] Are frontline job ads open in ten or more locations at once the best sign of a fit?

### [[01-foundations/03-offer/differentiators.md]]

- [ ] Is Klaaryo certified ISO 27001, with a certificate number, where the home page says "allineata"?
- [ ] Which customer and period does the clients page's "accelerato il recruiting del 60%" for Burger King measure?
- [ ] Is the home page's 93% La Piadineria's response rate, where three product pages use 93% for satisfaction?

### [[02-wiki/02-demand-generation/01-context/01-motion/entry-wedges.md]]

- [ ] Would you run a free week on one store and one role, as the first step of a pilot?

### [[02-wiki/01-product-marketing/01-context/04-competitive/README.md]]

- [ ] Are Paradox, Cumino and Inaz HE ATS the competitors you meet, with no other to research?

<!-- CTA -->
---

## Want your brain put to work?

The brain now holds what the prospecting skills read before they run. gaja runs them with your team: the lists, the qualification, the research on each account and the first messages, on your own brain. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
