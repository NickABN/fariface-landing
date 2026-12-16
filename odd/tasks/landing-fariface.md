# Feature: Fariface landing page (Astro, clean vertical slides)

Objective: marketing landing for Fariface (facial attendance + admin panel, 2027 Mexican workday policy).
Branch: `feat/landing` · Delivery: work-unit commits, ask-on-risk · Runner: `npm run build` (astro build) + Impeccable `detect`/`first-viewport` for visual checks.

## Specs

- S1: "Me gustaría que te implementes una landing page." — Marketing landing for Fariface, built in this repo (`landing/`), following the approved home-page mockup.
- S2: "la app fuera en Astro, con Astro, haga clean vertical slides para el frontend" — Astro static site; sections as clean full-viewport vertical slides (scroll-snap), respecting `prefers-reduced-motion`.
- S3: "instale Impeccable, la skill Impeccable, para este proyecto" — Impeccable installed (`.opencode/skills/impeccable`), its init/new-work flow followed, `detect` run on changed UI files.
- S4: Product copy (verbatim context from user): "aplicación dedicada al control de accesos, entradas y salidas de tus colaboradores, más que nada, e integrada con un sistema facial"; "una nueva política que va a salir en México para 2027, en la cual debe haber registros digitales de las jornadas de trabajo"; admin panel: "las asistencias", "los turnos", "si hay tiempos extras", "incidencias", "reportes, etcétera".
- S5: Primary CTA: "Solicitar demo" (user answer 2026-12-15).
- S6: Brand name: "Fariface" (user answer 2026-12-15).
- S7: Mockup fidelity: home-page.jpeg is the approved comp; its interpretation was delegated to a Luna (image-capable) explorer because the parent model cannot read images.

## Tasks

- T1 [inline] ✅ Scaffold: git repo init (branch feat/landing), Astro project files, deps installed with pnpm. S1, S2.
- T2 [delegated explore, model luna] ✅ Mockups read: home-page.jpeg is the authenticated dashboard (not a landing); brand FariFace, tagline "Tiempo claro", dashboard copy verbatim. S7.
- T3 [inline] ✅ PRODUCT.md written (confirmed facts + labeled inferences). S3.
- T4 [inline] ✅ Design tokens + global styles from identidad grafica; slide system (scroll-snap, 6 slides); Nunito self-hosted via impeccable font-fetch. S2, S7.
- T5 [inline] ✅ Landing content: hero, política 2027, mecanismo, panel demo (dashboard recreation), módulos, demo form + footer. S4, S5.
- T6 [mixed] 🔄 Verification: `pnpm build` ✓ (1 page), `detect --json` on all UI files → `[]` clean, `first-viewport` both breakpoints → all checks ok after hero fold fixes. Finish review (luna) pending. S2, S3.
- T7 [inline] DESIGN.md (Impeccable documenter flow) + close. S3.

## Log

- L1 (2026-12-15, user, verbatim): "Hola, te comparto un poco. Fireface es una aplicación dedicada al control de accesos, entradas y salidas de tus colaboradores, más que nada, e integrada con un sistema facial. [...] Me gustaría que te implementes una landing page. [...] una nueva política que va a salir en México para 2027 [...] Este proyecto [...] ofreciendo servicio de manejo de faciales y esta parte de la interfaz del administrador web para checar: las asistencias, los turnos, si hay tiempos extras, incidencias, reportes, etcétera. [...] Me interesaría que la app fuera en Astro, con Astro, haga clean vertical slides para el frontend e instale Impeccable, la skill Impeccable, para este proyecto [...] En este caso no ocupas orquestar por Herder. Lo puedes hacer todo desde OpenCode."
- L2 (2026-12-15): Impeccable installed via `npx impeccable install --providers=opencode --scope=project` → `.opencode/skills/impeccable`. Context resolved: no PRODUCT.md, project root `/Users/nico/development/flama/fariface/landing`.
- L3 (2026-12-15): Palette extracted programmatically from both jpegs (parent model cannot read images): cream #F0F0E0, dark green #102010, emerald accent #30C050.
- L4 (2026-12-15, user answers): design fidelity → "delega a el perfil de programador de gentle, tiene configurado luna y lo podria hacer"; CTA → "Solicitar demo"; name → "Fariface".
- L5 (2026-12-15): Explorer (gentle-ai-explore, model opencode-go/gpt-6-luna) launched to read both mockups (T2).
- L6 (2026-12-15): Explorer findings: `home-page.jpeg` is the authenticated admin dashboard, NOT a landing comp. Brand wordmark "FariFace" ("Fari" dark + "Face" green), logo = rounded smiling face with overhanging loop and white clock corner; tagline "Tiempo claro"; palette ≈ cream #F7F5EC / forest green #10251B / vivid green #2FC64A. Dashboard copy verbatim: "Todo el tiempo de tu equipo, en orden.", "Revisa asistencia, carga semanal y riesgos antes de que lleguen al cierre de nómina.", callout "48 h semanales — El límite baja a 46 h el 1 de enero de 2027.", sidebar: Resumen/Personas/Asistencia(4)/Turnos/Tiempo extra(3)/Incidencias/Reportes, metrics: Personal activo 128, Presentes hoy 116/128, Horas esta semana 4,932, Alertas de jornada 7, "Promedio de 38.5 h por persona". No landing comp exists → code-led build inside the established brand world; surface brief + direction contract recorded (`.impeccable/surfaces/src-pages-index-astro.md`), form pinned by user's words (seed: none (pinned)).
- L7 (2026-12-15, user, verbatim): "no uses npm usa pnpm" — dependency manager corrected to pnpm; npm artifacts removed; pnpm `onlyBuiltDependencies` approves esbuild/sharp.
- L8 (2026-12-15): Verification evidence: `pnpm build` → 1 page built, no errors. Impeccable `detect --json` on all 11 UI files → `[]`. `first-viewport` (1440x900, 390x844): thesis h1 100% in fold ✓, primary action wholly inside ✓ (after hero copy shortening + mobile compaction + slide padding trim), figures ✓, action answers click ✓.
