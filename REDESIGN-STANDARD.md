# Redesign standard v2 (set by user 2026-12-07)

References studied live 2026-12-07: https://ab-builders.vercel.app/ and https://crumble-pakistan-three.vercel.app/
Every outreach redesign (the HTML the attached PDF is printed from) follows this standard. It supersedes the Nov 17 flat-editorial-only standard for these redesigns. The older rules still hold: flat solid colours, one accent per business, verified facts only, the business's own photos, exact concept footer line, no em dashes anywhere.

## Stack
- One self-contained index.html per business in redesigns/<slug>/.
- Lenis smooth scroll (CDN) + GSAP 3 + ScrollTrigger (CDN). Google Fonts.
- Type: display grotesque (Archivo, Space Grotesk or Sora, chosen per business) with ONE italic serif accent word in each headline (Cormorant Garamond italic or Playfair Display italic), Inter for body. Eyebrows: 11-12px uppercase, wide letter spacing, in the accent colour.

## Layout rhythm
- Alternating flat light (warm off-white paper) and dark (near-black ink) sections. No gradients anywhere; where text sits on a photo, use a solid rgba overlay, not a gradient.
- Content max-width about 1300px. Section padding 110px or more. One idea per screen, generous whitespace.
- Header: minimal and fixed, business name left, phone number or Free Estimate pill right.
- Buttons are pills. No pill chips or badges on content, no bordered card walls, no filled stat boxes.

## Sections, in order
1. HERO, pinned ScrollTrigger sequence (about 300vh): the business's own best photo, full bleed, scales up on scroll with scrub; the huge headline (one italic serif word) fades and slides out; a second state fades in over the zoomed photo: a short welcome line plus Call pill and Free Estimate pill.
2. MARQUEE: flat accent band under the hero, a looping ticker of the services and the city.
3. STATEMENT: one very large type statement of the business's promise, one word in italic serif.
4. SERVICES: editorial numbered rows (01, 02, ...) separated by hairline rules, service name plus one honest line each.
5. WHY US, pinned: a dark section that pins for about 300vh while 3 points crossfade one at a time, each with its own photo from their site and one short line.
6. WORK: captioned grid of the business's own photos, staggered fade-up reveals.
7. STATS strip (only when the numbers are verified): hairline rules top and bottom, huge thin numbers, small caps labels. Years in business, review count and rating as verified in the lead brief.
8. REVIEWS: only quotes the business itself publishes on its own site. If none are verifiable, a rating-only band or skip the section.
9. CTA band: ink or accent background, the phone number set huge, plus email.
10. FOOTER: the business name set very large, then the exact line: Concept homepage design prepared for <exact business name>

## Motion
- Every heading, photo and block: fade plus rise (24-40px) reveal on entering the viewport, slight stagger inside a group. Headlines may reveal line by line.
- Gentle parallax on work photos is welcome. No animated counters, no custom cursor, no preloader (a preloader prints badly and slows the concept down).

## PDF safety (the email attaches a printed PDF of this page)
- The page must read perfectly in static order with JavaScript disabled.
- Include a pdf-mode stylesheet: under @media print and when body carries the class pdf-mode, all pinned sections become static, all transforms are none, all opacities are 1, pin-spacers collapse. The renderer adds this before printing, then the visual check confirms every section appears once, in order, with nothing blank or clipped.

## Draft (draft.json beside each index.html)
- Fields: name (exact business name), to, subject, body, attachments [{file: pdfs/<slug>.pdf, name: "<Business Name without commas> - Redesigned Homepage.pdf"}].
- Subject: one emoji, then a specific real detail from their site. No clickbait, no all caps.
- Body: greeting, the specific verified issue as the opener, a paragraph presenting the attached PDF redesign and what it does, 2 relevant portfolio examples from ~/workspace/user/files/Website_Portfolio-2.txt at 1-2 plain sentences each, a soft close, sign-off "Best, Hassan". Plain human words. No em dashes.
