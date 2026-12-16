---
name: Fariface
description: Control de accesos y registro digital de jornadas con reconocimiento facial — landing y sistema de marca.
colors:
  cream-ground: "#F7F5EA"
  forest-ink: "#0B261C"
  forest-night: "#0B241B"
  vivid-green: "#2CC44D"
  green-hover: "#24A83F"
  green-text: "#157A2E"
  green-pale: "#D7EFD9"
  cream-soft: "#CFDCCB"
  card-white: "#FFFFFF"
  alert-amber: "#C98A12"
  amber-dot: "#E5A52C"
  amber-pale: "#F9E3C2"
  alert-red: "#C0392B"
typography:
  display:
    fontFamily: "Poppins, system-ui, sans-serif"
    fontSize: "clamp(2.35rem, 4.6vw, 3.7rem)"
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: "-0.02em"
  headline:
    fontFamily: "Poppins, system-ui, sans-serif"
    fontSize: "clamp(1.9rem, 3.4vw, 2.8rem)"
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: "-0.02em"
  title:
    fontFamily: "Poppins, system-ui, sans-serif"
    fontSize: "1.25rem"
    fontWeight: 700
  emphasis:
    fontFamily: "Poppins, system-ui, sans-serif"
    fontSize: "1.15rem"
    fontWeight: 700
  metric:
    fontFamily: "Poppins, system-ui, sans-serif"
    fontSize: "1.85rem"
    fontWeight: 700
    fontFeature: "tnum"
  stat:
    fontFamily: "Poppins, system-ui, sans-serif"
    fontSize: "clamp(1.9rem, 2.6vw, 2.5rem)"
    fontWeight: 700
  index-num:
    fontFamily: "Poppins, system-ui, sans-serif"
    fontSize: "2.6rem"
    fontWeight: 700
  lead:
    fontFamily: "Poppins, system-ui, sans-serif"
    fontSize: "clamp(1.05rem, 1.4vw, 1.2rem)"
    fontWeight: 400
  body:
    fontFamily: "Poppins, system-ui, sans-serif"
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.6
  body-sm:
    fontFamily: "Poppins, system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
  label-strong:
    fontFamily: "Poppins, system-ui, sans-serif"
    fontSize: "0.95rem"
    fontWeight: 700
  text-sm:
    fontFamily: "Poppins, system-ui, sans-serif"
    fontSize: "0.92rem"
    fontWeight: 700
  label:
    fontFamily: "Poppins, system-ui, sans-serif"
    fontSize: "0.88rem"
    fontWeight: 700
    letterSpacing: "0.08em"
  caption:
    fontFamily: "Poppins, system-ui, sans-serif"
    fontSize: "0.78rem"
    fontWeight: 700
  dash-label:
    fontFamily: "Poppins, system-ui, sans-serif"
    fontSize: "0.7rem"
    fontWeight: 700
    letterSpacing: "0.1em"
rounded:
  xs: "8px"
  md: "12px"
  lg: "20px"
  xl: "26px"
  pill: "999px"
spacing:
  sm: "12px"
  md: "18px"
  lg: "26px"
components:
  button-primary:
    backgroundColor: "{colors.vivid-green}"
    textColor: "{colors.forest-ink}"
    rounded: "{rounded.pill}"
    padding: "14px 26px"
  button-primary-hover:
    backgroundColor: "{colors.green-hover}"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.forest-ink}"
  chip:
    backgroundColor: "{colors.green-pale}"
    textColor: "{colors.forest-ink}"
    rounded: "{rounded.pill}"
    padding: "7px 14px"
  icon-tile:
    backgroundColor: "{colors.green-pale}"
    textColor: "{colors.green-text}"
    rounded: "14px"
    size: "46px"
---

# Design System: Fariface

## Overview
**Creative North Star: "Tiempo claro"**
La marca promete exactamente lo que su tagline dice: tiempo de trabajo claro, legible, en orden. El sistema visual traduce esa promesa: fondo crema cálido como una hoja de registro en blanco, tinta verde bosque para la seriedad legal de la jornada, y un solo verde vivo que actúa — nunca decora. El logo combina la F de FariFace con un reloj y un rostro sonriente en una sola forma: el producto entero (persona + hora + control) cabe en una marca. La landing demuestra el producto en lugar de describirlo: el dashboard real de administración, recreado con sus propias tarjetas de métricas y semáforo de cumplimiento, es la pieza central de la página.

**Key Characteristics:**
- Fondo crema cálido con tinta verde bosque; el verde vivo es solo para acciones y acentos.
- Poppins (self-hosted 400/700): geométrica, redondeada, sin serifas — carácter de identidad.
- Radios generosos: controles en píldora completa, tarjetas de 12 a 26 px.
- La demostración del producto (dashboard recreado, datos etiquetados como ejemplo) como material de diseño, no adjectivos.
- Un solo momento de motion autoral: el barrido del escáner facial en el hero.

## Colors
Paleta de tres voces sobre crema: tinta responsable, acento que actúa, y estados de alerta acotados al dashboard.
### Primary
- **Vivid Green** (#2CC44D): acciones primarias, íconos activos, barras seleccionadas, la cara del logo. Nunca para texto de cuerpo.
- **Green Hover** (#24A83F): estado hover del botón primario.
### Neutral
- **Cream Ground** (#F7F5EA): fondo universal de página, delimitado por hairlines al 14% de la tinta.
- **Forest Ink** (#0B261C): texto, la F del logo, features faciales, sombras.
- **Forest Night** (#0B241B): slide oscura de política y sidebar del dashboard.
- **Cream Soft** (#CFDCCB): texto secundario sobre superficies oscuras (tintado de la tinta, nunca gris).
- **Card White** (#FFFFFF): tarjetas, formularios, y el dashboard.
- **Green Pale** (#D7EFD9): chips, icon-tiles, barras de gráfica no seleccionadas.
- **Green Text** (#157A2E): verde con contraste legible (≥4.5:1) para texto en verde y "Face" del wordmark sobre crema.
### Secondary
- **Alert Amber** (#C98A12), **Amber Dot** (#E5A52C) y **Amber Pale** (#F9E3C2): exclusivos del semáforo de cumplimiento (punto ámbar, ícono/tono y tile de alerta) y estados de error.
### Named Rules
**The Green Earns Its Place Rule.** El verde vivo (#2CC44D) solo aparece donde el usuario puede tocar o donde hay datos activos: botones, íconos, la marca, el día seleccionado. Si un verde no responde a interacción ni señala un dato, no es vivid-green — es green-pale o green-text.

**The Tinted Ink Rule.** Todo texto secundario se tinta desde la tinta verde bosque (#0B261C sobre crema, #CFDCCB sobre night). El gris neutro no existe en este sistema.

## Typography
**Display/Body/Label Fonts:** Poppins, self-hosted en woff2 (latin + latin-ext, pesos 400 y 700). Geométrica de formas redondeadas — coincide con el carácter del wordmark de la hoja de identidad. Fallback: system-ui.
### Hierarchy
- **Display** (700, clamp 2.35–3.7rem, -0.02em, balanceado): H1 del hero, una sola vez por página.
- **Headline** (700, clamp 1.9–2.8rem): H2 de cada slide.
- **Title** (700, 1.2–1.25rem): H3 de pasos y módulos.
- **Emphasis** (700, 1.15rem): cierre de slide de política y título del header del dashboard.
- **Metric** (700, 1.85rem, tabular): valores de tarjetas de métricas del dashboard.
- **Stat** (700, clamp 1.9–2.5rem): cifras protagonistas de la slide de política (48 h → 46 h).
- **Index-num** (700, 2.6rem, tinta al 18%): numerales fantasma de los pasos del mecanismo.
- **Lead** (400, clamp 1.05–1.2rem): párrafos introductorios, measure ≤34em.
- **Body** (400, 17px, 1.6): párrafos generales.
- **Body-sm** (400, 1rem): inputs y selects.
- **Label family** (700): label-strong 0.95rem (labels de formulario), text-sm 0.92rem (notas y hints), label 0.88rem con +0.08em (chips, captions), caption 0.78rem (dots, micro-labels del dashboard).
- **Dash labels** (700, 0.7rem, uppercase, +0.1em): etiquetas de sección del dashboard ("OPERACIÓN SEMANAL", "SEMANA ACTUAL").
- **Dash micro-copy** (700, 0.88rem): notas y labels internos del dashboard (fuentes unificadas en 0.88rem tras el fix batch).
- **Numbers** (tabular-nums): toda cifra (horas, contadores, horas del reloj 08:59) usa números tabulares.

## Layout
Una página, seis slides de viewport completo (`min-height: 100svh`, `scroll-snap-align: start`, contenedor con `scroll-snap-type: y proximity`). El ritmo densifica al centro: hero → política (dark) → mecanismo → dashboard denso → módulos → cierre con formulario. Contenedor `wrap` de 1140px con padding inline clamp(20px, 5vw, 48px); padding de slide clamp(72px, 10vh, 150px). Breakpoints: 1060px (métricas a 2 columnas), 900px (grids a 1 columna), 880px (sidebar del dashboard oculto), 640px (hero compacto), 1000px (dots de navegación ocultos).

## Elevation & Depth
Profundidad sobria: las tarjetas flotan apenas; la jerarquía la llevan el color y los hairlines, no las sombras.
**Shadow Vocabulary:**
- `--shadow-card: 0 12px 32px -14px rgba(11,38,28,0.22)` — tarjetas en reposo (formularios, scan-card).
- `--shadow-raise: 0 16px 40px -16px rgba(11,38,28,0.30)` — hover del botón primario y el dashboard recreado (la pieza más pesada de la página).
El dashboard profundiza por composición (sidebar forest-night sobre main blanco), no por sombras apiladas.

## Shapes
Radios generosos y coherentes: píldora (999px) para todo control y chip; 26px para tarjetas protagonistas (scan-card, formulario, dashboard); 20px tarjetas; 12–14px métricas, callouts e icon-tiles; 8px (xs) para los corners del escáner y el redondeo de foco del brand link. El logo y el favicon usan rx 17/64 (≈26%) en su cara cuadrada. Los corners del escáner son trazos en L de 3px con radio 8px. Los hairlines (1px, tinta al 14%) separan; el borde fuerte (30%) delimita controles.

## Components
**Buttons.** Píldora 999px, Poppins 700 1.05rem, padding 14px 26px, gap 10px con ícono de flecha. Primario: fondo vivid-green, texto forest-ink, sombra card; hover: bg green-hover + translateY(-2px) + sombra raise. Ghost: inset ring 2px (30% tinta) que se fortalece a tinta pura en hover; sobre dark usa crema.
**Chip.** Píldora green-pale con texto tinta 700 0.92rem; lleva el label "Vista de demostración" sobre el dashboard.
**Icon tiles.** Cuadrado 46px, radio 14px, green-pale sobre green-text, ícono de línea 24px (stroke 1.7, caps redondeados — set autoral de 17 íconos en Icon.astro).
**Metric cards (dashboard).** Blanco, borde hairline, radio 12px, tile 38px arriba, label 0.84rem 700, valor 1.85rem 700 tabular.
**Semáforo rows.** Filas con punto de color (11px: verde/ámbar/rojo) + texto 0.9rem 700 + contador alineado a la derecha.
**Scan-card (hero).** Tarjeta blanca radio 26px con corners de escáner, marca dentro, línea de barrido vivid-green (animación 4.2s cubic-bezier(0.4,0,0.2,1), desactivada con prefers-reduced-motion) y chip "Entrada registrada · 08:59" con ícono check en píldora vivid.
**Form fields.** Label visible 700; input blanco radio 12px borde 30% tinta; focus ring vivid green-text 2.5px; inválido (no placeholder-shown) borde alert-red; select con rango deshabilitado por defecto.
**Brand mark.** Cara cuadrada vivid-green (rx 17/64) con F forest (pata vertical + barra superior + descenso curvo), contador de reloj blanco redondeado con manecillas verdes, ojos y sonrisa forest en el área expuesta. Wordmark "FariFace": Fari en tinta/crema, Face en green-text (sobre crema) o vivid (sobre dark).

## Do's and Don'ts
### Do:
- **Do** usar vivid-green (#2CC44D) con tinta forest encima para acciones primarias (contraste ≈7.8:1).
- **Do** usar green-text (#157A2E) para cualquier texto verde en fondo crema (≥4.5:1).
- **Do** etiquetar todo dato del dashboard recreado como "Vista de demostración · datos de ejemplo".
- **Do** tintar el texto secundario desde la tinta (ink-soft #45523F sobre crema; cream-soft #CFDCCB sobre night).
- **Do** mantener un solo momento de motion autoral por vista (el barrido del escáner).
### Don't:
- **Don't** usar vivid-green para texto de cuerpo, gradientes de texto, ni glass/blur decorativo.
- **Don't** apilar tarjetas dentro de tarjetas; la profundidad va por color, hairline y una sola sombra suave con offset.
- **Don't** usar íconos emoji/unicode: el set de íconos es SVG autoral de un solo peso de trazo (1.7).
- **Don't** inventar testimonios, métricas de clientes, precios ni logos en el copy de marketing.
- **Don't** reclamar envío real de formularios sin un endpoint conectado: el copy debe ser honesto hasta que exista.
