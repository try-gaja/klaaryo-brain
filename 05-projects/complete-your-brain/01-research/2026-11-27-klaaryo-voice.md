---
status: emergent
scope: company
description: "Klaaryo voice evidence from 17 public sources"
last-reviewed: 2026-11-27
tags: [research, onboarding]
related: []
---

# Klaaryo, voice from public sources

Fetched 2026-11-27, 17 sources. The site is a Framer build read from raw HTML with curl, the LinkedIn surfaces through Exa. The company page and the founders write in Italian, the Spain posts in English and Spanish. Ad copy: in the narrative evidence file (it did not exist when this run reached surface 1).

## 02-wiki/01-product-marketing/01-context/03-brand/brand-guidelines.md

Logo
- Wordmark in lowercase "klaaryo" preceded by a mark made of two mirrored chevron shapes, a single fill rgb(20,21,24) = #141518, viewBox 0 0 124.36 32, inlined as SVG in the page header · observed · https://www.klaaryo.com/ (raw HTML, 2026-11-27)
- Favicon https://framerusercontent.com/images/2A5vxjwyT44FCiAyFMFIzbW85M.png (same file for light and dark) · observed · https://www.klaaryo.com/
- Apple touch icon https://framerusercontent.com/images/N2vzOOPLCAYTF7KLiMHo7P8iIY.png · observed · https://www.klaaryo.com/
- Social preview image https://framerusercontent.com/images/bs5L5HIaa0330XN2c52MXIAmGVQ.png · observed · https://www.klaaryo.com/
- "Oggi Klaaryo cambia pelle. Nuovo logo, nuovi colori, nuovo tono. Non per estetica." (2025-11-26) and "Il vecchio brand era figlio di quella fase esplorativa... Il nuovo racconta un'azienda più matura." · said · https://it.linkedin.com/posts/federicopedron_oggi-klaaryo-cambia-pelle-nuovo-logo-nuovi-activity-7399356253950590977-a_lz
- Rebrand credited to the team and "Dario Ferrando" · said · same post

Colours, counted in the page's inline CSS (home, 639,356 characters, raw HTML 2026-11-27)
- Hex values by frequency: #413e49 x42, #c6c2d0 x37, #d4d1dc x30, #000 x27, #fff x20, #ffffff x16, #141518 x11, #053147 x9, #a39db3 x7, #f9f9fa x6, #b5b0c3 x6, #6f697d x4, #0093ad x4, one each of #eeedf1, #eceaf2, #d9d9d9, #8c869e, #222327 · observed · https://www.klaaryo.com/
- The same colours as rgb() values: rgb(198,194,208) x176 (=#c6c2d0), rgb(255,255,255) x149, rgb(20,21,24) x47 (=#141518), rgb(65,62,73) x36 (=#413e49), rgb(111,105,125) x20 (=#6f697d), rgb(5,49,71) x10 (=#053147), rgb(0,147,173) x9 (=#0093ad), rgb(163,157,179) x6 (=#a39db3), rgb(238,237,241) x6 (=#eeedf1) · observed · https://www.klaaryo.com/
- The design tokens declared in the stylesheet (Framer `--token-` variables, 15): #053147, #fff, #d4d1dc, #413e49, #b5b0c3, #d9d9d9, #eeedf1, #c6c2d0, #8c869e, #a39db3, #141518, #0093ad, #222327, #6f697d, #f9f9fa · observed · https://www.klaaryo.com/
- Text colour used most as a hardcoded value: #413e49 (28 inline `color:#413`); page background tokens: #fff (16 uses), #141518 (6), #f9f9fa (4), #053147 (3), #eeedf1 (2) · observed · https://www.klaaryo.com/
- The palette is a violet-tinted neutral grey ramp (#413e49, #6f697d, #a39db3, #c6c2d0, #d4d1dc, #eeedf1, #f9f9fa) plus two accents that each appear few times: navy #053147 (10 rgb uses, 9 hex) and teal #0093ad (9 rgb uses, 4 hex). No single saturated colour repeats as a brand colour; the navy and the teal are neighbours of one another in frequency · observed · https://www.klaaryo.com/
- Scraper branding format, home: primary #6F697D, secondary #0093AD, accent #0093AD, link #0093AD, background #FFFFFF, textPrimary #141518; buttonPrimary background #053147 with text #FFFFFF; buttonSecondary background #EEEDF1 with text #141518; input border #D4D1DC, input text #413E49; border radius 6px; base unit 4; colour scheme light; confidence 0.88 colours · observed · https://www.klaaryo.com/ (Firecrawl branding, 2026-11-27)
- Scraper branding format, /product/recruiting: the same colours, button and radius values, h1 48px, h2 48px, body 16px; confidence 0.91 colours · observed · https://www.klaaryo.com/product/recruiting (Firecrawl branding, 2026-11-27)
- Agreement of files and scraper: every colour the scraper returned is in the stylesheet. The scraper names #6F697D primary although the stylesheet uses #413e49 and #c6c2d0 far more often, and it names #0093AD secondary and accent although it appears 13 times in all against 19 for #053147 · observed · both sources above
- The old brand's colours are not on any surface read, so what changed in 2025-11 is not recoverable here · observed · none

Typefaces
- Font declarations in the CSS: "Instrument Sans" (38 `--framer-font-family` uses, loaded from fonts.gstatic.com/s/instrumentsans/v4, normal and italic), "PS Times Regular" (10 uses, a custom file at https://framerusercontent.com/assets/agPpOzdFP1xBmiukHZjRPB1b8MQ.woff2, declared at weight 350), "Inter" (2 `--framer-font-family` uses, a fallback in the base reset at weights 400, 700, 900) · observed · https://www.klaaryo.com/
- Weights set on Framer text styles: 500 (23 uses), 600 (17), 350 (10, the PS Times Regular headings), 700 (5), 400 (3) · observed · https://www.klaaryo.com/
- The H2 preset uses "PS Times Regular", weight 350, letter-spacing -0.02em, line-height 1.15em, 38px at tablet and 30px at phone; the scraper reports h1 64px and h2 48px on the desktop home · observed · https://www.klaaryo.com/ , Firecrawl branding
- Scraper roles: heading "PS Times", body "Instrument Sans" · observed · Firecrawl branding (home and /product/recruiting)
- No public UI kit named: the scraper returns framework "custom" and the tokens are Framer variables with no match to a kit's defaults · observed · Firecrawl branding

Press kit
- No brand or press page: /brand, /press, /media-kit, /presskit, /stampa, /about, /chi-siamo, /risorse each returned 404; the footer links to LinkedIn, Privacy Policy and Terms only. No press-kit file was downloaded, so the scratchpad folder klaaryo-presskit was not created · observed · https://www.klaaryo.com/ (curl, 2026-11-27)

Voice principles, read from the copy
- Short declarative headline, then a plain line under it, with a verb-first list of three things the agent does: "Valuta competenze e soft skill con domande mirate / Coordina in automatico i colloqui con team e hiring manager / Raccoglie feedback strutturati subito dopo ogni colloquio" · said · https://www.klaaryo.com/
- Second person singular to the buyer: "Klaaryo ti permette di gestire in automatico e con la massima semplicità candidati e dipendenti" · said · https://www.klaaryo.com/
- Claims close on a number: "7 minuti Tempo per qualificare un candidato", "-60% Riduzione dei no show", "93% Tasso di risposta", "3-5 giorni Time to hire" · said · https://www.klaaryo.com/
- Negation as a hook: "Niente più task ripetitive.", "Niente più chiamate senza risposta", "Nessuna app da installare. Nessuna curva di apprendimento." · said · https://www.klaaryo.com/
- Customer story posts open on a quoted line or a scene and close on a result list with a diamond bullet: "'Il lavoro è tuo. Si parte per Berlino tra un mese.' In Big Mamma Group questa telefonata la fa il team Talent Acquisition", ending "90 giorni dopo, a Berlino: 🔹 circa 150 persone incontra..." · said · https://www.linkedin.com/posts/klaaryo_bigmamma-customerstory-talentacquisition-activity-7528063158880636928--DMF (2026-11-16)
- The company page uses bold Unicode letters for emphasis, arrows for lists and emojis at line ends: "→ turni scoperti", "↳ Gli agenti lavorano su WhatsApp, email e voice" · observed · https://it.linkedin.com/posts/klaaryo_freehr-hrtech-agenticai-activity-7524435139645353984-EexG (2026-11-06), https://www.linkedin.com/posts/klaaryo_hrtech-recruiting-agenticai-activity-7526995938360528898-KOE8 (2026-11-13)
- Plain admission against the grain of the sector: "i candidati non preferiscono l'AI. Preferiscono una risposta veloce e un recruiter che abbia davvero tempo per loro." · said · https://it.linkedin.com/posts/klaaryo_93-dei-candidati-soddisfatti-dallai-activity-7511096050422640640-a9-R (2026-09-30)
- Founder voice, first person, with a stated doubt: "Klaaryo non risolve un problema molto 'sexy'." · said · https://it.linkedin.com/posts/federicopedron_dopo-lannuncio-del-round-di-ieri-21-milioni-activity-7396449621591375872-qrTV (2025-11-18)
- Typos left on the live site: "Manufacaturing" in the sector list, "selezione conversionale" in one of two repeated "Screening rivoluzionario" cards, "Scopri di piú" with an acute accent on every blog and case-study card · observed · https://www.klaaryo.com/ , https://www.klaaryo.com/blog

Not found: a brand book, a stated colour name or Pantone, a written voice guide, a do and do not list; the scraper's logo is a data URI, so no logo file URL exists beyond the inline SVG in the page.

## 02-wiki/01-product-marketing/01-context/01-messaging/taglines.md

- Main claim, home headline and og:title: "L'AI conversazionale che guida l'HR. Veloce, oltre l'automazione." · said · https://www.klaaryo.com/ , under it "Klaaryo ti permette di gestire in automatico e con la massima semplicità candidati e dipendenti. L'integrazione con ATS e HCM riduce tempi e costi, e trasforma le conversazioni in insight azionabili." (also the meta description)
- English version of the same title: "Conversational AI that powers HR. Fast, beyond automation." · said · https://www.klaaryo.com/en/ (Firecrawl, 2026-11-27)
- Public phrase on LinkedIn: "Klaaryo is the operating system for frontline workers, from first application to last day on the job." · said · https://www.linkedin.com/company/klaaryo
- The 2025-11 claim: "Conversations that move talents", with "More talking, less ghosting" · said · https://it.linkedin.com/posts/federicopedron_oggi-klaaryo-cambia-pelle-nuovo-logo-nuovi-activity-7399356253950590977-a_lz (2025-11-26)
- The campaign hashtag and label: #FreeHR, explained as "lasciamo che sia l'AI a fare gli straordinari sui processi noiosi, così chi fa HR resta libero per la parte che nessun algoritmo può fare: valutare, decidere, essere umano" · said · https://it.linkedin.com/posts/klaaryo_freehr-freehr-hrtech-activity-7507703566414045185-imQw (2026-09-21)
- 2.0 launch line: "La nuova era del recruiting parte oggi. Abbiamo ripensato il recruiting con l'AI: ogni candidatura diventa una conversazione." · said · https://it.linkedin.com/posts/luigi-adornetto_la-nuova-era-del-recruiting-parte-oggi-activity-7524441511896440832-zoRX (2026-11-06)
- Footer band, every page: "La rivoluzione HR inizia da Klaaryo. Risparmia tempo e migliora le performance HR con il tuo nuovo AI Agent conversazionale." and, above the form, "Un unico flusso per gestire l'HR end-to-end? Adesso esiste." · said · https://www.klaaryo.com/
- Spanish launch line: "Two markets. One vision." · said · https://www.linkedin.com/posts/klaaryo_klaaryo-agenticai-hrtech-activity-7500526714419183616-mEYn (2026-09-01)

Website headlines (Italian, as published, 2026-11-27)

| Page | Headline | Under the headline |
|---|---|---|
| Home https://www.klaaryo.com/ | L'AI conversazionale che guida l'HR. Veloce, oltre l'automazione. | Klaaryo ti permette di gestire in automatico e con la massima semplicità candidati e dipendenti. L'integrazione con ATS e HCM riduce tempi e costi, e trasforma le conversazioni in insight azionabili. |
| AI Agent https://www.klaaryo.com/agent | AI Agent. Un'unica voce. La tua. | Crea e personalizza il tuo assistente AI conversazionale. |
| Recruiting https://www.klaaryo.com/product/recruiting | Volumi alti? Semplifica il recruiting con l'AI. | Klaaryo trasforma il recruiting operativo in un flusso continuo e senza attriti. |
| Onboarding https://www.klaaryo.com/product/onboarding | Onboarding più veloce. Persone più coinvolte. | Documenti, firme digitali, link e checklist sono gestiti in un unico flusso conversazionale. |
| Engagement https://www.klaaryo.com/product/engagement | Relazioni che continuano. Anche dopo l'assunzione. | Automatizza l'ascolto. Valorizza le persone. |
| Employer Branding https://www.klaaryo.com/product/employer-branding | Trasforma l'employer branding in un vantaggio competitivo. | Più visibilità al tuo brand. Meno tempo e risorse sprecate. |
| Clienti https://www.klaaryo.com/clienti | Usato da molti. Consigliato da tutti. | Come La Piadineria ha standardizzato e automatizzato il recruiting per sostenere l'espansione multi-location |
| Blog https://www.klaaryo.com/blog | Stay updated on everything HR | (24 article cards, no line under the headline) |
| Careers https://talent.klaaryo.com/ | Costruiamo tecnologia per 2,7 miliardi di lavoratori. | Abbiamo fondato Klaaryo partendo da una convinzione semplice: il recruiting operativo è stato trascurato per troppo tempo. |
| Pricing | not published | none |

Page titles as published: Recruiting "Klaaryo Software Recruiting AI | Automatizza la Selezione dei Candidati"; Agent "Klaaryo AI Agent HR Personalizzabile | Configura il tuo Assistente AI"; Onboarding "Klaaryo Onboarding Digitale Conversazionale | Firma Digitale e Raccolta Documenti"; Engagement "Klaaryo Employee Engagement con AI | Pulse Survey e HR Concierge Conversazionale"; Employer Branding "Klaaryo Employer Branding Conversazionale | Rafforza il Brand con l'AI"; Clienti "Klaaryo Case Study | Risultati Reali con AI Recruiting"; Blog "Blog HR | Klaaryo, Articoli su Recruiting, Onboarding e AI" · observed · each page's title tag, 2026-11-27

Section headers on the home page, in order: AI AGENT "Niente più task ripetitive. Il tuo AI Agent le gestisce per te." · RECRUITING "Seleziona i candidati ideali, senza attriti." · ONBOARDING "Finalmente, puoi dire addio alla burocrazia." · Engagement "Un dialogo continuo tra azienda e persone." · "I numeri di klaaryo: Quando il processo funziona, i risultati parlano chiaro." · "TUTti gli strumenti che ti servono: Soluzioni HR che fanno la differenza." · MULTIPIATTAFORMA "La conversazione giusta, nel posto giusto." · "Massima SICUREZZA, sempre." · PROVA KLAARYO "Un unico flusso per gestire l'HR end-to-end? Adesso esiste." · said · https://www.klaaryo.com/

Calls to action on the site: "Richiedi una demo" (header, hero, footer band), "Crea il tuo AI Agent", "Scopri come scalare il recruiting", "Scopri come semplificare l'onboarding", "Scopri come attivare l'engagement", "Scopri di piú" (case study and blog cards), "Prova Klaaryo" (a form), "Parla con Claudia su WhatsApp" (footer) · observed · https://www.klaaryo.com/

Not found: a pricing page headline; an about page headline on klaaryo.com (the careers site holds it).

## 02-wiki/02-demand-generation/01-context/04-content/pillars.md

The subjects that recur across the company-page and founder posts read (2025-10-10 to 2026-11-19) and the blog's 24 titles, grouped, with counts of the items read, not of everything published.

Problem group (the frontline hiring problem), about 16 items
- "2,7 miliardi di persone lavorano nel frontline. Sono l'80% della forza lavoro mondiale." with the cost list "turni scoperti, straordinari per chi resta, ore di agenzia pagate di più" · said · https://it.linkedin.com/posts/klaaryo_freehr-hrtech-agenticai-activity-7524435139645353984-EexG (2026-11-06)
- "99% of HR technology is built for 20% of the workforce. The other 80% are deskless workers." · said · https://www.linkedin.com/posts/federicopedron_99-of-hr-technology-is-built-for-20-of-activity-7454812950365675521-B0gk (Federico Pedron, 2026-04-28)
- Federico on stage: "Due miliardi e settecento milioni di persone mandano avanti il mondo." followed by "Eppure vengono ancora assunte a mano, tra telefonate, fogli di calcolo e caselle email che nessuno ha il tempo di aprire." · said · https://it.linkedin.com/posts/klaaryo_klaaryo-ascensoremedia-wavebyvento-activity-7517982690630041600-8vez (2026-10-19)
- "Nel frontline il tempo è la vera moneta... Sono figlia di ristoratori" · said · https://it.linkedin.com/posts/luana-terrile-19601288_nel-frontline-il-tempo-%C3%A8-la-vera-moneta-activity-7524442470487752707-QGjq (Luana Terrile, 2026-11-06)
- "Ieri sera Outlook si è spento in mezzo mondo... Il candidato non aspetta che il server torni su." · said · https://www.linkedin.com/posts/klaaryo_hrtech-recruiting-agenticai-activity-7526995938360528898-KOE8 (2026-11-13)
- "Il retail è uno dei motori dell'economia italiana... trovare, inserire e trattenere le persone giuste, velocemente e su larga scala." · said · https://it.linkedin.com/posts/klaaryo_klaaryo-confimprese-retail-activity-7508566663613747203-AUDI (2026-09-23)
- "Klaaryo non risolve un problema molto 'sexy'... il 70% della forza lavoro europea" · said · https://it.linkedin.com/posts/federicopedron_dopo-lannuncio-del-round-di-ieri-21-milioni-activity-7396449621591375872-qrTV (2025-11-18)
- Blog titles on the problem (9 of 24): "I 10 errori più comuni nella selezione dei candidati e come evitarli", "Le 5 Sfide più Comuni nella Selezione del Personale e Come Superarle", "Turnover Aziendale: Cos'è, Come si Calcola e Come Ridurlo", "Come Ridurre il Turnover Aziendale: 10 Strategie di Selezione", "Cosa Cerca un Candidato? Le 10 Nuove Aspettative del Mercato del Lavoro", "10 Strategie per Eliminare i Bias Inconsci nel Recruiting", "10 Errori da Evitare nell'Implementazione di un ATS", "Soft Skills vs Hard Skills nella Selezione del Personale: Quale Conta di Più?", "10 Strategie per Migliorare la Candidate Experience nel Recruiting" · observed · https://www.klaaryo.com/blog

Offer group (what the agent does, with numbers), about 14 items
- Klaaryo 2.0 (2026-11-06): the six-line "Cosa c'è di nuovo" list, posted word for word by the company page, Luigi Adornetto, Luca Tamborino Frisari, Lorenzo Cappabianca and reshared by Luana Terrile · said · URLs under Outside the checklist
- "93% dei candidati soddisfatti dell'AI. Da dove arriva questo dato?... oltre 90.600 valutazioni, compresi i voti più bassi" · said · https://it.linkedin.com/posts/klaaryo_93-dei-candidati-soddisfatti-dallai-activity-7511096050422640640-a9-R (2026-09-30)
- Customer story, Big Mamma: "Quasi 2.000 candidature per posizione. Quattro aperture insieme.", then "Gloria" the named agent · said · https://www.linkedin.com/posts/klaaryo_bigmamma-customerstory-talentacquisition-activity-7528063158880636928--DMF (2026-11-16)
- Hiring-days proof, reshared from the customer: "125 candidati in appena due giorni di hiring days" for the tenth UK Big Mamma restaurant · reported · https://it.linkedin.com/posts/klaaryo_hr-hrtech-frontlineworkers-activity-7506296362452418560-qwuw (2026-09-17)
- Evolution post: "Da piattaforma di AI agentica focalizzata sul recruiting, siamo diventati una soluzione che accompagna l'intero employee journey" · said · https://it.linkedin.com/posts/klaaryo_hrtech-agenticai-hospitality-activity-7500190919053365248-wRu8 (2026-08-31)
- Luigi on the site launch: "un orchestration layer per i processi HR della workforce deskless... un layer che si integra sopra ATS e HCM esistenti" · said · https://it.linkedin.com/posts/luigi-adornetto_oggi-lanciamo-il-nuovo-sito-di-klaaryo-activity-7439248050306433025-j0VO (2026-03-16)
- Spanish-language item from the Spain lead: "¿Te imaginas volver del puente con 30 entrevistas ya agendadas?" · said · https://www.linkedin.com/posts/beatriziborra_hrtech-recruitment-selecciondepersonal-activity-7514222135347793921-3ggi (Beatriz Iborra, 2026-10-09)
- Blog titles on the offer (7 of 24): "10 Vantaggi dell'Automazione nel Recruiting per Aziende ad Alto Volume", "10 Tendenze nel Recruiting: Come l'AI sta Trasformando la Selezione del Personale", "Come Usare WhatsApp per il Recruiting: Guida Completa", "Gestione Candidati su WhatsApp: Strategie e Best Practice", "Integrazione WhatsApp con ATS: Come Funziona e Perché Conviene", "WhatsApp e Candidate Experience: Come Migliorare il Processo di Selezione", "Come Scegliere il Software Gestionale Giusto per la Tua Azienda" · observed · https://www.klaaryo.com/blog

People group (the team, the founders' road, events and community), about 18 items
- Funding and the founders' road: "Nel 2022 eravamo in tre, con un prodotto che piaceva ma che nessuno voleva pagare... due pivot, un deal da €1M saltato all'ultimo momento" · said · https://it.linkedin.com/posts/federicopedron_oggi-con-klaaryo-chiudiamo-un-round-da-21-activity-7396099137844260864-5Qrm (2025-11-17)
- "L'ossessione batte il talento." · said · https://it.linkedin.com/posts/luigi-adornetto_lossessione-batte-il-talento-lho-sentito-activity-7396140150541422592-BIlf (Luigi Adornetto, 2025-11-17)
- Hiring and growth: "6 mesi fa eravamo in 5. Oggi siamo in 17.", "Tre foto, dieci mesi" (5, then 11, then 17), "Dopo 3 anni a Berlino, Klaaryo torna in Italia" · said · https://it.linkedin.com/posts/federicopedron_6-mesi-fa-eravamo-in-5-oggi-siamo-in-17-activity-7490090993686495232-3Au8 (2026-08-03), https://www.linkedin.com/posts/luca-tamborino-frisari_spagna-activity-7500952805361360896-i5Cp (2026-09-02), https://it.linkedin.com/posts/federicopedron_dopo-3-anni-a-berlino-klaaryo-torna-in-italia-activity-7400081576967024640-zdMR (2025-11-28)
- Management lessons: "Dobbiamo passare da noi che eseguiamo a noi che abilitiamo l'azienda a eseguire. Execution enabler" · said · https://it.linkedin.com/posts/federicopedron_finora-klaaryo-%C3%A8-cresciuta-perch%C3%A9-io-luca-activity-7422907928388730880-Rn0b (2026-01-30)
- Life at the company: "Cosa significa lavorare in Klaaryo?" from the Mallorca retreat; "Go Klaaryans" · said · https://it.linkedin.com/posts/federicopedron_la-cosa-che-da-founder-mi-motiva-di-pi%C3%B9-%C3%A8-activity-7488976917497503744-BtVr (2026-07-31)
- Events, community and partners: HR Hackathon with Milano-Bicocca on 2026-10-28 (posts 2026-09-25, 2026-10-26, 2026-11-02, 2026-11-09, 2026-11-10, 2026-11-12), Forum HR People & Culture 2026-11-18, Wave by Vento and Ascensore Media 2026-10-19, HR Innovation Summit Spain 2026-10-02, Confimprese partnership 2026-09-23, The Blue Corner Hospitality Media partnership 2026-08-31, Talent Garden Roma on 2026-12-04, Milan Startup Sales Meetup on 2026-10-15 · said · the URLs above and https://www.linkedin.com/company/klaaryo
- Careers site, the team as content: "Uno sguardo dentro le nostre giornate", "Un modo di lavorare che ci somiglia" · said · https://talent.klaaryo.com/

Order of the groups: the problem and the offer are close together on the company page (the 2.0 post is both at once), the people group is the founders' own. The operator's ruling sets the order problem, offer, people; the evidence above supports the same three groups.

Subtopics, the recurring angles inside each group, three per group, as the posts word them
- Problem: (1) the frontline is the neglected 80%, (2) a slow answer loses the candidate in hours, (3) the cost of an open position and of turnover as a P&L line.
- Offer: (1) the agent talks on the candidate's channel, WhatsApp first and now email and voice, (2) from recruiting to the whole employee journey, (3) proof in a named customer with numbers (La Piadineria, Big Mamma) and the 93% candidate satisfaction.
- People: (1) the founders' road, pivots and funding told plainly, (2) building the team and the culture, a first-time founder's lessons, (3) opening markets and events: Spain, Brazil, the Hackathon, the Forum.

Founder viewpoints (what each person publishes)
- Federico Pedron, CEO: first person, on the market gap, the road of the company and hiring; opens on a number or a confession and closes on an invitation to write to him ("Se vuoi far parte di questa scommessa, scrivimi!", "I'd like to compare notes") · said · https://it.linkedin.com/posts/federicopedron_6-mesi-fa-eravamo-in-5-oggi-siamo-in-17-activity-7490090993686495232-3Au8 , https://www.linkedin.com/posts/federicopedron_99-of-hr-technology-is-built-for-20-of-activity-7454812950365675521-B0gk
- Luigi Adornetto, CTO: speaks for the company on launches (2.0, the new site, the Hackathon as a jury member) and in first person on the founders' bond; his one technical sentence is "integrazioni enterprise, orchestrazione di workflow people e AI agents conversazionali"; no post about how something is built or what broke was found · said · https://it.linkedin.com/posts/luigi-adornetto_oggi-lanciamo-il-nuovo-sito-di-klaaryo-activity-7439248050306433025-j0VO
- Luca Tamborino Frisari, COO: reposts the 2.0 text word for word; posts on funding and on team growth with photos; announces Spain · said · https://www.linkedin.com/posts/luca-tamborino-frisari_spagna-activity-7500952805361360896-i5Cp
- Luana Terrile, Partner and Head of Sales: personal voice with a customer-business argument ("figlia di ristoratori", spiral to flywheel), reshares company posts with her own lead, writes in English for Spain and Portugal events · said · https://it.linkedin.com/posts/luana-terrile-19601288_nel-frontline-il-tempo-%C3%A8-la-vera-moneta-activity-7524442470487752707-QGjq , https://www.linkedin.com/posts/luana-terrile-19601288_c%C3%B3mo-la-ia-ag%C3%A9ntica-reduce-el-tiempo-de-contrataci%C3%B3n-activity-7526647984739082240-foqP
- Lorenzo Cappabianca, Team Lead SDR: reposts the 2.0 text, announces the Hackathon, and runs his own community event (Milan Startup Sales Meetup, 78 reactions, 2026-09-08) · said · https://www.linkedin.com/posts/lorenzo-cappabianca_milan-startup-sales-meetup-%C3%A8-levento-a-cui-activity-7502980323987714048-czH_
- Beatriz Iborra, Spain Market Lead: posts in Spanish and English for the Spanish market, moderates the 2026-11-24 webinar · said · https://www.linkedin.com/posts/beatriziborra_hrtech-recruitment-selecciondepersonal-activity-7514222135347793921-3ggi
- Functions the company's own record names, for the page to propose a viewpoint for: engineering (Luigi; Product Engineer and AI Engineer openings), sales (Luana, Lorenzo, a Spanish SDR), customer success (Anna Ferrari, Customer Success Lead per the company file), product (a Product Manager opening) · observed · https://talent.klaaryo.com/ , https://www.linkedin.com/company/klaaryo

Who publishes, and as what
- The company page writes its own posts (2.0, customer story, Hackathon, partnerships) and also reshares: of the 11 items listed on 2026-11-09 to 2026-11-19, 8 were Posted and 3 Reshared (a Talent Garden item and two Spain webinar items) · observed · https://www.linkedin.com/company/klaaryo
- Founders and the team repost the company text word for word: the 2.0 post exists on the company page, Luigi, Luca, Lorenzo and (resharing) Luana on 2026-11-06 · observed · the URLs in Outside the checklist
- Customers write in their own name and the company reshares it: Vittoria Pellegrini (Big Mamma Group) on 2026-09-17 · reported · https://it.linkedin.com/posts/klaaryo_hr-hrtech-frontlineworkers-activity-7506296362452418560-qwuw
- A paid post is labelled: the 2026-09-21 video with two journalists ends "#adv" · observed · https://it.linkedin.com/posts/klaaryo_freehr-freehr-hrtech-activity-7507703566414045185-imQw

Not found: a newsletter; a podcast of their own (the founders appeared on La Tech Made in Italy, held in the company file); posts by Anna Ferrari.

## 02-wiki/02-demand-generation/01-context/04-content/subtopics.md

The three subtopics per pillar are listed under pillars above with the posts that carry each. Single arguments, as the company words them:
- "Chi non riceve risposta in fretta, spesso, ha già detto sì a un altro colloquio." · said · https://www.linkedin.com/posts/klaaryo_hrtech-recruiting-agenticai-activity-7526995938360528898-KOE8 (2026-11-13)
- "In operational hiring, candidates decide in hours. If your process takes two weeks to reply, the best people are already working somewhere else, and your new openings start short-staffed." · said · https://www.linkedin.com/posts/luana-terrile-19601288_c%C3%B3mo-la-ia-ag%C3%A9ntica-reduce-el-tiempo-de-contrataci%C3%B3n-activity-7526647984739082240-foqP (2026-11-12)
- "prima i processi, poi le persone, infine la tecnologia" · said · https://www.linkedin.com/posts/klaaryo_white-paper-hr-hackathon-2026-activity-7526695718246600705-BrGY (2026-11-12)
- "L'agente agisce, l'HR decide." · said · https://it.linkedin.com/posts/klaaryo_klaaryo-ascensoremedia-wavebyvento-activity-7517982690630041600-8vez (2026-10-19)
- "Cosa delegare all'AI nei processi People, e cosa deve restare alle persone?" · said · https://www.linkedin.com/posts/klaaryo_white-paper-hr-hackathon-2026-activity-7526695718246600705-BrGY (2026-11-12)
- The Hackathon white paper holds "linee guida per avviare un progetto di AI agentica, con i KPI per misurarne l'impatto" and a reading of "i dati di mercato sull'adozione dell'AI nelle imprese italiane" · said · same post

Not found: a published list of topics on the site or in a post.

## 02-wiki/02-demand-generation/01-context/04-content/funnel.md

What each thing asks of the reader (the last line of each post or page), by surface
- Site, every page: "Richiedi una demo" (the one conversion), with "Prova Klaaryo" as a form (name, surname, email, phone, company, sector) and "Parla con Claudia su WhatsApp" as a live trial of the product · observed · https://www.klaaryo.com/ , https://www.klaaryo.com/whatsapp
- Demo promise: "Richiedi una demo personalizzata (e gratuita)... ti mostriamo i risultati in 30 minuti" · said · https://www.klaaryo.com/richiedi-demo (held in the company file)
- Blog and case-study cards: "Scopri di piú" · observed · https://www.klaaryo.com/blog
- Company-page product launch: "Guardalo in azione, trovi il link nel primo commento" (a video) · said · https://it.linkedin.com/posts/klaaryo_freehr-hrtech-agenticai-activity-7524435139645353984-EexG (2026-11-06)
- Company-page proof post: "Scorri il carosello e raccontaci: nel tuo team, chi risponde per primo ai candidati?" (a question to the reader) · said · https://it.linkedin.com/posts/klaaryo_93-dei-candidati-soddisfatti-dallai-activity-7511096050422640640-a9-R (2026-09-30)
- Video interview post: "chiedi una demo gratuita nei commenti" and, in the reshared text, "Richiedi una demo gratuita nei commenti" · said · https://it.linkedin.com/posts/klaaryo_freehr-freehr-hrtech-activity-7507703566414045185-imQw (2026-09-21)
- Event posts: "con una piccola demo potete vedere dal vivo come funziona Klaaryo e provarlo con mano!", "demo live dal recruiting all'induction e un'esperienza su WhatsApp con il nostro agente AI", "speed date di 10 minuti... I posti sono limitati" · said · https://www.linkedin.com/posts/klaaryo_forumhr-forumhr2026-peopleandculture-activity-7528849812046315520-X9n3 (2026-11-18), https://www.linkedin.com/posts/klaaryo_prenota-10-minuti-con-viola-di-claudio-al-activity-7525924766998753283-Pt4u (2026-11-10)
- Webinar: "Link to save your spot in the comments", "Online and free, limited spots for the live Q&A" · said · https://www.linkedin.com/posts/klaaryo_hrtech-freehr-klaaryo-activity-7526649507497963520-inRz (2026-11-12)
- Founder and market posts: no ask at all (the 2.0 intro, the Outlook post, the Mallorca retreat post) or a soft one ("scrivimi", "I'd like to compare notes") · said · Federico's posts above
- Hiring posts: "Se pensi di essere la persona giusta - o di conoscerla - scrivimi." · said · https://it.linkedin.com/posts/federicopedron_negli-ultimi-mesi-con-klaaryo-abbiamo-costruito-activity-7382384569397710848-wvFb (2025-10-10)
- The same action under two verbs: "Richiedi una demo" (site) and "chiedi una demo gratuita" (posts); "Prova Klaaryo" (a form) and "provarlo con mano" (event) · observed · surfaces above

What the company gives away
- The HR Hackathon white paper, "disponibile gratuitamente", download link on LinkedIn · said · https://www.linkedin.com/posts/klaaryo_white-paper-hr-hackathon-2026-activity-7526695718246600705-BrGY (2026-11-12)
- A free webinar in Spanish with a customer, 2026-11-24 · said · https://www.linkedin.com/posts/klaaryo_hrtech-freehr-klaaryo-activity-7526649507497963520-inRz
- A free 100-seat hackathon with Milano-Bicocca, 2026-10-28 · said · https://it.linkedin.com/posts/lorenzo-cappabianca_klaaryo-e-universit%C3%A0-degli-studi-di-milano-bicocca-activity-7509163221854007296-VcjI
- A demo agent on WhatsApp, "Claudia", that screens the visitor like a candidate · said · https://www.klaaryo.com/whatsapp
- 10-minute one-to-one slots with a customer-side expert (Viola di Claudio) at the Forum · said · https://www.linkedin.com/posts/klaaryo_prenota-10-minuti-con-viola-di-claudio-al-activity-7525924766998753283-Pt4u
- A gadget at the Forum stand, "un ricordo del Forum firmato Klaaryo" · said · https://www.linkedin.com/posts/klaaryo_forumhr-forumhr2026-peopleandculture-activity-7528849812046315520-X9n3
- Free articles: 24 blog posts with no gate and no form inside the article, each closing on the site's demo band · observed · https://www.klaaryo.com/blog (3 posts fetched, 2026-11-27)

Rhythm
- Company page, 2026-11: posts on 02, 06, 09, 10, 12, 13, 16, 18 and reshares on 12 and 19, about one item every one to two days; earlier in the sample 2026-10-02, 2026-10-19, 2026-09-01, 17, 21, 23, 30 and 2026-08-31 · observed · https://www.linkedin.com/company/klaaryo and the posts above (what Exa returned, not a full archive)
- Series: #FreeHR (2026-09-21 to 2026-11-12, 6 items read), the customer story format (Big Mamma 2026-11-16, UK hiring days 2026-09-17), the Hackathon sequence (announce, live, video, white paper: 2026-09-25, 2026-10-26, 2026-11-02, 2026-11-09, 2026-11-12), the Klaaryo 2.0 launch (2026-11-06, posted by 5 accounts the same day) · observed · posts above
- Founders in the sample: Federico 2025-10-10, 2025-11-17, 2025-11-18, 2025-11-26, 2025-11-28, 2026-01-30, 2026-04-28, 2026-07-31, 2026-08-03; Luigi 2025-11-17, 2026-03-16, 2026-10-26, 2026-11-06; Luca 2025-11-18, 2026-09-02, 2026-11-06 · observed · posts above
- Blog: 24 articles, no date on the index or on the three posts opened, no author line, the label "Product" on every card; sitemap_it.xml lists the articles with no lastmod. Six titles are about opening and running a restaurant, which has no match on the company page · observed · https://www.klaaryo.com/blog , https://www.klaaryo.com/sitemap_it.xml

Not found: a posting calendar; an email newsletter; dates for blog posts.

## Conflicts
- Tagline: "Conversations that move talents" and "More talking, less ghosting" (https://it.linkedin.com/posts/federicopedron_oggi-klaaryo-cambia-pelle-nuovo-logo-nuovi-activity-7399356253950590977-a_lz, 2025-11-26) against "L'AI conversazionale che guida l'HR. Veloce, oltre l'automazione." (https://www.klaaryo.com/) against "Klaaryo is the operating system for frontline workers" (https://www.linkedin.com/company/klaaryo) against "un orchestration layer per i processi HR della workforce deskless" (Luigi, https://it.linkedin.com/posts/luigi-adornetto_oggi-lanciamo-il-nuovo-sito-di-klaaryo-activity-7439248050306433025-j0VO, 2026-03-16): four self-descriptions on four surfaces.
- Share of the workforce: "il 70% della forza lavoro europea" (Federico, 2025-11-18) against "il 70 to 80% della forza lavoro mondiale" as Luigi wrote it with an en rule (2026-03-16), against "l'80% della forza lavoro mondiale" (company page, 2026-11-06), against "99% of HR technology is built for 20% of the workforce. The other 80%" (Federico, 2026-04-28).
- Same label, two numbers: home "90% Incremento produttività" (https://www.klaaryo.com/, "I numeri di klaaryo") against "+60% productivity" on the onboarding page (held in the company evidence file, https://www.klaaryo.com/product/onboarding). Home "93% Tasso di risposta" (La Piadineria case) is a different 93% from "il 93% dei candidati ... si dichiara soddisfatto" (company page, 2026-09-21).
- The same 60% attached to three measures: "-60% Riduzione dei no show" (home), "Riduci il time-to-hire del 60%" (recruiting page meta description, https://www.klaaryo.com/product/recruiting), "Burger King hanno accelerato il recruiting del 60%" (clienti meta, held in the company file).
- Name of the product: "AI Agent" (site nav and home), "assistente AI" (founders 2025-11), "agente" (2.0 post), a named colleague per customer (Gloria, La Giovanna, Claudia): the label varies by surface.
- Colour: the scraper says primary #6F697D and secondary #0093AD (Firecrawl branding on https://www.klaaryo.com/) against the stylesheet, where #413e49 and #c6c2d0 dominate and #053147 appears more often than #0093ad. The files win; the scraper's primary is one of the neutrals.
- Language route: the scraper reports the home url as https://www.klaaryo.com/en/ while the raw fetch of /en answers 308 to / and serves Italian · observed · https://www.klaaryo.com/en

## Outside the checklist
- Klaaryo 2.0 text, identical on five accounts the same day (company page, Luigi Adornetto, Luca Tamborino Frisari, Lorenzo Cappabianca, Luana Terrile resharing) · observed · https://it.linkedin.com/posts/klaaryo_freehr-hrtech-agenticai-activity-7524435139645353984-EexG , https://it.linkedin.com/posts/luigi-adornetto_la-nuova-era-del-recruiting-parte-oggi-activity-7524441511896440832-zoRX , https://it.linkedin.com/posts/luca-tamborino-frisari_la-nuova-era-del-recruiting-parte-oggi-activity-7524441106822881280-xmiB , https://www.linkedin.com/posts/lorenzo-cappabianca_la-nuova-era-del-recruiting-parte-oggi-activity-7524440858658701312-JbWh · the narrative phase (one block of copy on several surfaces, surface 4)
- HR Hackathon with Milano-Bicocca, 2026-10-28, 50+ HR professionals from 37 organisations, 8 tables, white paper published 2026-11-12 · said · https://www.linkedin.com/posts/klaaryo_white-paper-hr-hackathon-2026-activity-7526695718246600705-BrGY · the narrative phase and funnel giveaways
- Klaaryo's first webinar in Spain on 2026-11-24 with Big Mamma Group: "cut time-to-hire from 20 to under 5 days, with 200 hires in 90 days", speakers Jeniffer Aguilar Gamboa (Head of People Spain at Big Mamma Group) and Renata Lovallo · said · https://www.linkedin.com/posts/klaaryo_hrtech-freehr-klaaryo-activity-7526649507497963520-inRz · the audience phase (customer proof)
- Spain launch 2026-09-01 with Beatriz Iborra (Spain Market Lead) and Jesús Cid López (SDR, Spain); Brazil via a partnership "laying the foundations for our LATAM journey" · said · https://www.linkedin.com/posts/klaaryo_klaaryo-agenticai-hrtech-activity-7500526714419183616-mEYn · the company phase (markets)
- Partnership with Confimprese: "500 marchi commerciali, 100.000 punti vendita e 1,2 milioni di addetti" · said · https://it.linkedin.com/posts/klaaryo_klaaryo-confimprese-retail-activity-7508566663613747203-AUDI (2026-09-23) · the audience phase (distribution channel)
- The 93% candidate satisfaction rests on "oltre 90.600 valutazioni" · said · https://it.linkedin.com/posts/klaaryo_93-dei-candidati-soddisfatti-dallai-activity-7511096050422640640-a9-R · the narrative phase (proof)
- Customer voice named in a post: Viola di Claudio "former HR Director di La Piadineria e oggi HR Advisor", on the Hackathon jury and at the Forum · said · https://www.linkedin.com/posts/klaaryo_prenota-10-minuti-con-viola-di-claudio-al-activity-7525924766998753283-Pt4u · the audience phase (the company file holds her as HR Director)
- Cost-of-vacancy framing: "In Europa retail, commercio, trasporti, hotel e ristoranti spendono ogni anno €1.800 miliardi per il personale" · said · https://it.linkedin.com/posts/klaaryo_freehr-hrtech-agenticai-activity-7524435139645353984-EexG · the narrative phase (problem)
- Site compliance block: "Allineata a ISO 27001", "Pronta per l'AI Act", "Conforme al GDPR", "AI responsabile by design" · said · https://www.klaaryo.com/ · the company phase (security), already in the company file
- Careers page benefits: Smartworking, "2 retreat all'anno", Stock options, "1000 euro" (a budget line, its label did not survive the raw HTML), Buoni pasto, Orario flessibile, Fondo pensione; open roles AI Engineer, Product Manager, Sales Development Representative (Spanish market), Product Engineer Intern, Senior Implementation Consultant, Product Engineer · observed · https://talent.klaaryo.com/ · the company phase (team and hiring)
- Careers page counters "Dalla idea al rilascio" and "Di colloqui gestiti dall'AI" (the numbers did not survive the raw HTML) · observed · https://talent.klaaryo.com/ · the company phase
- Sector list of the demo form (Construction, Facilities Services, Franchising, Hospitality (Hotel), Logistics, Manufacaturing, Restaurants, Retail, Staffing, Transportation), repeated on every page · observed · https://www.klaaryo.com/ · the audience phase
- Blog cluster aimed at restaurant owners rather than HR buyers: "Come Aprire un Ristorante", "Come Ottenere Finanziamenti per Aprire un Ristorante", "Normativa Ristorante", "Gestionali per Ristorante", "Tendenze nel Franchising della Ristorazione", "Ristoranti in Franchising", plus "Guida Completa alla Busta Paga" aimed at employees · observed · https://www.klaaryo.com/blog · the audience phase (search traffic outside the ICP)
- LinkedIn headcount 25 (+177.8% YoY), workforce Italy, Spain, Germany · observed · https://www.linkedin.com/company/klaaryo · the company phase
- Milan Startup Sales Meetup on 2026-10-15 at Santeria, run by Lorenzo Cappabianca with a peer, supported by the Head of Sales · said · https://www.linkedin.com/posts/lorenzo-cappabianca_milan-startup-sales-meetup-%C3%A8-levento-a-cui-activity-7502980323987714048-czH_ · an example for the people pillar
- Ad copy read in the Meta and LinkedIn ad libraries: in the narrative evidence file (2026-11-27-klaaryo-narrative.md did not exist when this run read surface 1) · none · the narrative phase

## Sources
| URL | Tool | Characters | Rendered |
|---|---|---|---|
| https://www.klaaryo.com/ | curl | 639,356 | yes |
| https://www.klaaryo.com/en | curl | 639,356 (308 to /) | yes |
| https://www.klaaryo.com/product/recruiting | curl | 445,081 | yes |
| https://www.klaaryo.com/blog | curl | 379,980 | yes |
| https://www.klaaryo.com/agent, /product/onboarding, /product/engagement, /product/employer-branding, /clienti | curl | headlines read | yes |
| https://talent.klaaryo.com/ | curl | headlines and benefits read | yes |
| https://www.klaaryo.com/sitemap.xml, /sitemap_it.xml | curl | 331 and 3,463 | yes |
| https://www.klaaryo.com/blog/whatsapp-recruiting, /blog/come-aprire-un-ristorante, /blog/tendenze-recruiting-intelligenza-artificiale | curl | about 375,000 to 390,000 each, no date found | yes |
| https://www.klaaryo.com/ (branding) | Firecrawl scrape, branding | returned in full | yes |
| https://www.klaaryo.com/product/recruiting (branding) | Firecrawl scrape, branding | returned in full | yes |
| LinkedIn company page and 11 posts of 2026-08-31 to 2026-11-19 | Exa search | highlights | yes |
| Federico Pedron profile and 10 posts of 2025-10-10 to 2026-08-03 | Exa search | highlights | yes |
| Luigi Adornetto and Luca Tamborino Frisari posts, 2025-11-17 to 2026-11-06 | Exa search | highlights | yes |
| Luana Terrile, Lorenzo Cappabianca and Beatriz Iborra posts, 2025-09-01 to 2026-11-12 | Exa search | highlights | yes |
