# Photography Redesign Standard (v3, 2026-12-15)

References given by the user 2026-12-15 and studied live the same day:
aliciawileyphotography.com, meredithmckee.com, willowandmossphotography.com.
This standard applies to photography-business redesigns. The AB Builders + Crumble
standard (REDESIGN-STANDARD.md, v2) still applies to home-services redesigns.

## Shared DNA of the three references

- Warm ivory/cream base, flat colours only, no gradients, no shadows, sharp
  corners everywhere (buttons, cards, images). No pill buttons, no rounded cards.
- High-contrast Didone-style serif display headlines, sentence or mixed case,
  with italic accent words or a whole italic second line inside the headline.
- Small uppercase sans eyebrows, labels, nav and buttons with very wide
  letter-spacing (0.25em to 0.35em).
- Light humanist sans body text, generous line-height (1.7 to 2.1), centered
  narrow columns (roughly 50 to 60 percent width) for statement sections.
- Overlapping photo collages that break section colour boundaries (hero, about).
  Arch or ellipse image masks allowed as an accent.
- Full-bleed flat colour bands alternating with ivory; a testimonial band in the
  deep colour with one huge serif quote.
- Services as three columns: photo, serif title, short text, underlined
  LEARN MORE link. Process as three numbered steps.
- Footer in the deep colour: big serif wordmark, email and phone, service area,
  link columns, copyright line.
- Motion is restrained: gentle fade-in reveals, testimonial crossfade, button
  hover lightens or inverts. No pinned sections, no parallax, no marquee,
  no counters, no preloader.

## Build spec

- One self-contained `index.html` per business in `redesigns/<slug>/`, plus
  `draft.json`. No git commands.
- Fonts (Google Fonts): Playfair Display for display serif (use its italic for
  accent words/lines), Jost or Inter for sans labels and body. Optional script
  accent (Pinyon Script) for at most one subhead, Alicia Wiley style.
- Palette per business: warm ivory base (about #FAF6EF), one deep tone
  (olive, sage, charcoal-brown or deep taupe) and one accent (peach, sage,
  mustard gold or clay) chosen to fit the photographer. Flat colours only,
  zero `linear-gradient`. Text on photos sits on a solid rgba overlay if needed.
- Header: slim, serif wordmark left (or centered), uppercase letter-spaced nav,
  one sharp rectangular Book/Inquire button in the accent.
- Section order:
  1. Hero: overlapping photo collage or mosaic strip from the business's own
     photos, serif headline with an italic accent line, short intro, one or two
     sharp rectangular buttons.
  2. Intro statement: centered narrow column, serif headline, airy body text.
  3. Services: three columns, own photo, serif title, short text, underlined
     LEARN MORE link. Use the business's real services only.
  4. About: split layout, text on a pale accent panel, own photos overlapping
     the panel boundary. Real facts only.
  5. Testimonial band: flat deep colour, one huge serif quote. Only quotes the
     business itself publishes. If none, use a rating band with a verified
     rating, or skip. Crossfade if more than one real quote.
  6. Gallery: staggered grid of the business's own photos, sharp corners.
  7. Process: three numbered steps (01, 02, 03) in rings or large serif numerals.
  8. CTA band: huge serif line plus a wide accent button, phone and email shown.
  9. Footer: deep colour, big serif wordmark, email, phone, service area, and
     the exact line "Concept homepage design prepared for <exact business name>".
- Motion: Lenis smooth scroll plus GSAP ScrollTrigger gentle fade/rise reveals,
  testimonial crossfade, button hover lighten or invert. Nothing pinned.
- PDF safety is mandatory: the page reads perfectly in static order with
  JavaScript disabled, and a pdf-mode stylesheet (`body.pdf-mode` and
  `@media print`) forces every reveal visible (opacity 1, transforms none),
  makes the header static, and stacks every section once, in order, with
  nothing blank, faded or clipped.
- Verified facts only. The business's own photos only, hotlinked from their
  site, each URL checked HTTP 200. If a business has no usable own photos,
  say so in the report and build type-led rather than using stock.
- No em dashes anywhere, in the page or the email.

## Email draft spec (draft.json)

- Fields: `name` (exact business name), `to`, `subject`, `body`, `attachments`.
- Subject: one relevant emoji plus a specific real detail from their site.
- Body: 120 to 150 words TOTAL, counting greeting and sign-off. Structure:
  greeting with the owner's first name where known; opener naming the specific
  verified issue on their current site, quoted exactly; one or two sentences
  presenting the redesign, with the line `{{DESIGN_LINK}}` on its own line
  (it will be replaced with the live Vercel link before sending, and counts as
  one word) and a mention that the design is also attached as a PDF; one short
  sentence of proof naming one or two relevant portfolio examples from
  `~/workspace/user/files/Website_Portfolio-2.txt`; soft close offering a short
  call; sign-off "Best, Hassan". Plain, easy, human words. No em dashes.
- Attachments: `[{"file": "pdfs/<slug>.pdf", "name": "<Business Name without commas> - Redesigned Homepage.pdf"}]`.
- Validate before reporting: draft.json parses, body word count 120 to 150,
  zero em dash characters in page and draft, zero `linear-gradient`,
  pdf-mode stylesheet present, exact concept footer line present.
