---
version: 1
slug: "src-pages-index-astro"
primary_target: "src/pages/index.astro"
related_targets: ["src/layouts/Layout.astro","src/styles/global.css","src/components"]
---

# Surface brief — Fariface landing (src/pages/index.astro)

Scope: single-page marketing landing, six clean full-viewport vertical slides (scroll-snap), Spanish (Mexican B2B).
Mode: Persuade. Build path: code-led (brand world established by docs/identidad-grafica.jpeg; no landing comp exists — home-page.jpeg is the authenticated dashboard, used as demonstration reference).
Audience: owners/HR/ops administrators of Mexican companies facing the 2027 digital workday-record policy.
Job: understand the 2027 requirement, see the facial check-in mechanism and the admin panel working, request a demo.
Proof: dashboard recreation built from the user's own product mockup and its verbatim copy ("Todo el tiempo de tu equipo, en orden.", "Tiempo claro", 48h→46h callout); demonstration data labeled as such. No testimonials, logos, metrics, or pricing may be fabricated.
Constraints: CTA is "Solicitar demo"; brand FariFace; palette from the identity sheet — cream #F7F5EA, forest green #0B261C, vivid green #2CC44D; typography Poppins (400/700, self-hosted) matching the sheet's bold rounded/geometric sans character; brand mark is the sheet's combined F/clock/face mark (not a generic smiling face); the demo form is front-end only — its success state uses honest non-submission copy until the owner provides a real endpoint; craft-floor bans respected (no kicker eyebrow, no same-size card grid as page structure, one authored motion moment).
Related targets: src/layouts/Layout.astro, src/styles/global.css, src/components/*.astro.

## Direction contract

- THESIS: The 2027 policy turns attendance into a legal record; FariFace makes that record automatic — face at the door, order in the panel. Refuses the stock-photo "security software" landing.
- OWN-WORLD: Warm cream ground #F7F5EA, forest-green ink #0B261C, vivid green accent #2CC44D; Poppins (self-hosted, 400/700); generous radii; the identity sheet's combined F/clock/face mark; the product's own dashboard motifs (metric cards, semáforo, dark sidebar) as living demonstration.
- STORY: A worried employer learns the 2027 requirement in one slide, watches a face become a timestamped record, sees the panel where the whole jornada is already in order, and requests a demo.
- FIRST VIEWPORT: Full-viewport slide; left column headline "En 2027, la jornada de tu equipo se registra sola." with sub and primary action "Solicitar demo"; right column a facial check-in motif: the brand mark in a scan frame with scan-line sweep and entry chip "Entrada registrada · 08:59"; wordmark top-left, one accent button top-right.
- FORM: Clean vertical slides — full-viewport scroll-snap sections. seed: bff9fb32f5d957ee (rolled post-build on 2026-12-15 for provenance at the finish reviewer's direction; the user's request pinned the vertical-slides form and the brand world; dealt indices 6, 1, 7, lead 6).
- FINISH: "unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance".
