---
name: yuzen.tw
description: A one-person technical services site for SI vendors (and, secondarily, business owners who want automation), set as a dark terminal with one mint accent.
colors:
  ground: "#0d1117"
  panel: "#151b23"
  panel-alpha: "rgba(21, 27, 35, 0.85)"
  panel-soft: "rgba(21, 27, 35, 0.6)"
  image-well: "#141b24"
  hatch-stripe: "#1d2631"
  rule: "#232b36"
  rule-dashed: "#2a3542"
  rule-strong: "#3a4a5c"
  ink: "#e6edf3"
  ink-soft: "#c3ccd6"
  ink-muted: "#8b96a5"
  ink-faint: "#808a99"
  mint: "#45d6a8"
  mint-deep: "#1d5c47"
  mint-wash: "rgba(69, 214, 168, 0.12)"
  danger: "#ff8080"
  danger-line: "#d64545"
  diagram-blue: "#3d9be9"
typography:
  display:
    fontFamily: "Noto Sans TC, system-ui, sans-serif"
    fontSize: "clamp(26px, 8.5vw, 52px)"
    fontWeight: 900
    lineHeight: 1.25
    letterSpacing: "-0.01em"
  headline:
    fontFamily: "Noto Sans TC, system-ui, sans-serif"
    fontSize: "30px"
    fontWeight: 900
  title:
    fontFamily: "Noto Sans TC, system-ui, sans-serif"
    fontSize: "22px"
    fontWeight: 900
  body:
    fontFamily: "Noto Sans TC, system-ui, sans-serif"
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.8
  body-sm:
    fontFamily: "Noto Sans TC, system-ui, sans-serif"
    fontSize: "13.5px"
    fontWeight: 400
    lineHeight: 1.8
  label:
    fontFamily: "IBM Plex Mono, monospace"
    fontSize: "13px"
    fontWeight: 400
  numeral:
    fontFamily: "IBM Plex Mono, monospace"
    fontSize: "30px"
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: "-0.02em"
    fontFeature: "tnum"
  result-numeral:
    fontFamily: "IBM Plex Mono, monospace"
    fontSize: "56px"
    fontWeight: 600
    lineHeight: 1
    fontFeature: "tnum"
  section-numeral:
    fontFamily: "IBM Plex Mono, monospace"
    fontSize: "60px"
    fontWeight: 600
    lineHeight: 1
rounded:
  logo: "8px"
  field: "10px"
  image: "16px"
  card: "18px"
  cta-card: "22px"
  pill: "999px"
spacing:
  grid-gap: "16px"
  gutter-sm: "22px"
  panel-pad: "28px"
  gutter: "48px"
  page-max: "1100px"
components:
  button-primary:
    backgroundColor: "{colors.mint}"
    textColor: "{colors.ground}"
    rounded: "{rounded.pill}"
    padding: "14px 28px"
  text-link:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    height: "44px"
  button-outline-mint:
    backgroundColor: "transparent"
    textColor: "{colors.mint}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "0 20px"
    height: "44px"
  button-outline-mint-hover:
    backgroundColor: "{colors.mint-wash}"
  chip:
    backgroundColor: "{colors.ground}"
    textColor: "{colors.ink-soft}"
    rounded: "{rounded.pill}"
    padding: "6px 13px"
  chip-accent:
    backgroundColor: "{colors.panel-alpha}"
    textColor: "{colors.mint}"
    rounded: "{rounded.pill}"
    padding: "6px 13px"
  panel:
    backgroundColor: "{colors.panel}"
    rounded: "{rounded.card}"
    padding: "28px"
  input:
    backgroundColor: "{colors.ground}"
    textColor: "{colors.ink}"
    rounded: "{rounded.field}"
    padding: "11px 13px"
  race-segment:
    backgroundColor: "{colors.rule}"
    rounded: "{rounded.pill}"
    height: "10px"
  race-segment-auto-done:
    backgroundColor: "{colors.mint}"
  race-segment-manual-done:
    backgroundColor: "{colors.rule-strong}"
  result-card:
    backgroundColor: "{colors.panel}"
    rounded: "{rounded.card}"
    padding: "28px"
  status-badge:
    backgroundColor: "transparent"
    textColor: "{colors.mint}"
    rounded: "{rounded.pill}"
---

# Design System: yuzen.tw

## Overview

**Creative North Star: "The Night-Shift Terminal"**

The site reads like a terminal left running after hours: near-black ground, slate panels, mono labels and timing digits, and one mint accent that lights up only where something is finished or can be acted on. It is dense the way a console is dense: thin rules, small mono captions, tabular numbers. The Chinese headlines carry the weight in Noto Sans TC Black. The playfulness is small and physical: the Q and stamp pills tilt two degrees, section numbers are outlined, and primary pills cast a hard mint shadow.

The world is dark by commitment. The palette in `src/styles/tokens.css` is the brand, and there is no light theme. Depth comes from tone and rules, not soft shadows. Dashed rules mean waiting, unfinished, or parallel; solid rules mean settled. The hero's right column holds the project board: a static panel listing the projects in progress, sector small and scope large, each with a mint 進行中 pill. The signature animated component is the race panel, which now opens the 05 企業自動化 section: one real reconciliation runs as two lanes, manual in greys with hatched slow segments and automated in mint with an arrival rule. The project cards, skill rows, engage terms, results, case bento and about panel reuse the same panel, hairlines and dashed rules, so the page reads as one material. The earlier version's 80% headline, terminal prompt, typing animation and tech-stack section are gone; the stack now folds away in the footer.

The YZ hexagon logo (`/logo.png`, 42px in the nav) is the only brand mark. The share image `public/og.png` (1200×630) is rendered from `scripts/og/og.html` with `npm run og` and must be regenerated when the hero copy changes. Nothing on the site uses emoji. Typographic arrows such as → and ↗ are part of the voice.

**Key Characteristics:**
- Near-black ground (#0d1117), slate panels, a single mint accent.
- Two families: Noto Sans TC for language, IBM Plex Mono for labels, taglines, and numbers.
- Tonal layering and 1px rules instead of ambient shadows.
- Pills for every action, tag, and race segment; 18px cards; 10px fields.
- Dashed versus solid rules carry meaning: pending versus done.
- Motion is time-lapse and count-down, and it always resolves to a static finished state with no JS or with reduced motion.

## Colors

The palette is a cool blue-black terminal with one saturated mint accent and a red reserved for errors.

### Primary
- **Terminal Mint** (`mint`): the only accent. It fills the primary pills, the nav contact pill, the Q marks, the stamps, and the one-line process arrows. It outlines replay, status (進行中, 已上線營運中), and accent chips. It colours the nav tagline, the hero's second headline line, the result numerals, the bento icons, the 現在 labels, the outlined section numerals, focus outlines, the text selection, and the caret. Inside the race panel it marks the automated lane and every finished automated segment.
- **Deep Mint** (`mint-deep`): used only as the hard offset shadow under mint primary pills.
- **Mint Wash** (`mint-wash`): the hover fill of mint-outlined buttons.

### Neutral
- **Night Ground** (`ground`): the page background. It also fills inputs and chips (they sit "below" the panel), the scrollbar track, and the text on mint fills.
- **Slate Panel** (`panel`): hero project board, project cards, skill and service rows, engage panel, race panel, result cards, bento cards, about panel, booking dialog, notifications, play badge. `panel-alpha` (85%) is used for the other-work and FAQ cards. `panel-soft` (60%) is used for the contact card.
- **Image Well** (`image-well`): sits behind screenshots and thumbnails while they load.
- **Hatch Stripe** (`hatch-stripe`): the second stripe of the manual lane's -45deg hatch on its slow segments, alternating 8px with the panel colour.
- **Hairline** (`rule`): the default 1px border on every card, image, chip, and field, the rule between race lanes, the marquee and footer rules, and idle race segments.
- **Dashed Rule** (`rule-dashed`): dashed dividers between project-board rows, skill and service rows, stacked engage terms on phones, and the automation subsections; service chips.
- **Strong Rule** (`rule-strong`): hover border, the hero text link's underline, worked manual segments, the scrollbar thumb.
- **Ink** (`ink`): headlines and primary text. **Soft Ink** (`ink-soft`): hero and case lead copy, nav links, chip text, the manual lane clock, finished steps, 原本 text. **Muted Ink** (`ink-muted`): descriptions, race captions, result labels, form labels, the footer summary. **Faint Ink** (`ink-faint`): captions, the footer copyright. It was raised to #808a99 to clear 4.5:1 on the panel; do not darken it again.

### Tertiary
- **Error Rose** (`danger`) with **Error Line** (`danger-line`): field-level error text and invalid field borders, the form status box, and the error notification. They appear nowhere else.
- **Diagram Blue** (`diagram-blue`): used only inside the two FAQ explainer SVGs, as the second actor colour beside mint. It sits with the explainer palette in tokens.css (`--an-*`, including `--an-red` #e5484d and LINE green #06c755). That palette never appears in page chrome.

### Named Rules
**The Mint Means Done Rule.** Inside the race panel and any future lane diagram, mint marks the automated or finished state and nothing else. Manual and in-progress work stays in the greys. Elsewhere mint is the one action colour. A second accent hue never appears outside the explainers.

**The Dark Commitment Rule.** No light theme and no light sections. Every surface sits on Night Ground or a Slate Panel.

## Typography

**Display Font:** Noto Sans TC (with system-ui, sans-serif), loaded at weights 400, 500, 700, and 900.
**Label/Mono Font:** IBM Plex Mono (with monospace), loaded at weights 400, 500, and 600.

**Character:** A heavy, plain-spoken CJK sans does the talking, and a quiet mono does the measuring. Mono carries no sentence-length copy except short captions.

### Hierarchy
- **Display** (900, 1.25 line height): the hero headline only, two lines (專案缺技術人力的那一段， / 我來補上。), each a block that never wraps inside a term (`word-break: keep-all`); the second line is mint. Below 1024px it tracks the viewport (clamp(20px, 6.4vw, 52px)); from 1024px it sizes from the copy column (clamp(36px, …, 52px)) so the longer first line always fits.
- **Headline** (900, 30px): section titles beside the outlined numeral. The contact card uses 34px and the booking dialog 24px.
- **Title** (700–900, 18–24px): the hero board scope (700, 20px), project card titles (900, 20px), skill and service names (22px), automation subsection titles (900, 24px; 21px on phones), bento card titles (700, 22px), engage term titles (700, 18px), FAQ questions (20px, 17px on phones, 1.55 line height), other-work titles (18px).
- **Body** (400, 15–17px, 1.8): the hero description, the automation lead and the case lead at 17px in Soft Ink; project card text, bento and 原本/現在 text at 15px; engage descriptions at 14.5px in Muted Ink. Service descriptions are 14.5px with 1.85 line height and a 60ch maximum; secondary copy is 13.5–14px. Chinese text uses `word-break: keep-all` where a clause would strand its tail.
- **Label** (mono 400–500, 12–13px): the nav tagline, the hero board head, sector and tag lines, race captions, 原本/現在 and 我負責 labels, form labels, chips, captions, the footer.
- **Numeral** (mono 600, 30px, tabular figures, -0.02em): the race clocks. They are static and read 2 小時 and 20 分鐘; the unit is set in Noto Sans TC 500 at 20px beside the mono number, so there is no monospace gap.
- **Result Numeral** (mono 600, 56px, tabular figures, mint): the result-card figures, with the unit in mono 22px Ink and the old value (120 →) in Muted Ink.
- **Section Numeral** (mono 600, 60px; 44px on phones): transparent fill with a 1.5px mint text stroke. This is "01" to "06" ahead of each section title (01 合作專案, 02 我能補上的技術, 03 合作方式, 04 關於我, 05 企業自動化, and the 06 contact stamp).

### Named Rules
**The Measured-in-Mono Rule.** Times, counts, and step numbers are set in IBM Plex Mono with tabular figures. Claims and explanations are set in Noto Sans TC.

## Layout

The page is one centred column with a maximum width of 1100px and 48px side gutters (22px at 768px and below). The nav uses the same column, so the brand lines up with the h1 and the contact pill with the project board's right edge. Three breakpoints are in use: 1024px (the hero is two columns from 1024px up, and the engage terms pair up below it; the case bento's top row stacks at 1024px and below) and 768px (phones). Sections stack vertically with about 50–60px of top padding and open with a baseline-aligned head: outlined numeral and title. Section heads sit 44px above their content.

The page order is Hero, Marquee, 01 合作專案 (#projects), 02 我能補上的技術 (#skills), 03 合作方式 (#engage), 04 關於我 (#about), 05 企業自動化 (#automation), 06 聯絡 (#contact), then the footer.

The hero is a two-column grid (1.3fr copy, 0.7fr project board with a 300px floor, 48px gap, centred vertically). The copy column holds the two-line headline, the description, and the actions; the right column holds the project board. Below 1024px the grid is one column and the board sits 32px under the actions.

The marquee band follows the hero. Projects are two equal cards at a 16px gap (one column on phones) with a small Muted note under them. Skills are one panel of rows. The engage terms are four columns on one panel, two by two below 1024px, and a single stack split by dashed rules on phones.

The automation section opens with a lead line, then the race beside the results (1.4fr and 1fr; the three result cards stack beside the race and share its height; one column on phones). Each later subsection (case, 服務項目, 其他作品, 常見問題, 合作流程) is an `.auto-block` that opens on a 1px dashed rule with 40px of top padding and a 24px heading. Inside the race each lane is a stack: name and clock on one baseline row, a five-segment bar (6px gap), and the step list, which wraps between steps, never inside one. The case is a bento: a top row of the Dashboard screenshot (2fr) beside the reconciliation card (1fr), and a bottom row of three (shipping card, roles card, the two side screenshots). At 1024px and below the top row stacks and the bottom row pairs the two text cards over the full-width side shots; on phones everything is one column. Skills and automation services are panels holding rows, not cards: a 220px title on the left, the description over chip stations on the right, rows divided by dashed rules, one column on phones. The automation process is one line of four steps joined by mint arrows, followed by the booking pill. Cards and FAQ items stack at a 16px gap. Every interactive target is at least 44px tall.

## Elevation & Depth

The system is flat and tonal. Ground, Slate Panel, and the translucent panels make the layers, and 1px Hairline borders define the edges. There are no ambient or blurred shadows. The only shadow is a hard offset under mint primary pills, a native device of this world. Overlays (lightbox, booking dialog) dim the page with a blue-black backdrop rather than lifting the surface.

### Shadow Vocabulary
- **Hard Mint Offset** (`box-shadow: 4px 4px 0 #1d5c47`): mint primary pills only (the hero "洽談合作", the contact "洽談合作", the automation "免費諮詢 15 分鐘", and the booking submit button).
- **Dialog Backdrop** (`rgba(5, 8, 12, 0.72)`; the lightbox uses 0.86): dims the page behind modals.

### Named Rules
**The One Shadow Rule.** The hard mint offset belongs only to filled mint pills. Cards, panels, images, and dialogs never cast shadows.

## Shapes

Shapes are rounded but not soft. Every button, chip, tag, status badge, stamp, and race segment is a full pill (999px); Content cards (project board, project cards, engage panel, race, results, bento, about) use an 18px radius, images, screenshots and explainer diagrams 16px, and the contact card and booking panel 22px. Fields, thumbnails, notifications, and the lightbox image share 10px. The hexagonal logo is the one non-rectilinear mark. Borders are 1px solid by default. Dashed 1.5px borders mark the contact card and booking panel (in mint). Small tilts are part of the form language: the Q pill and stamps sit at -2deg.

## Components

### Buttons
- **Shape:** full pill (999px).
- **Primary:** Terminal Mint fill, Night Ground text, 700 at 15px, 14px 28px padding, Hard Mint Offset. The hero "洽談合作" links to #contact. The contact "洽談合作" pill and the automation "免費諮詢 15 分鐘" carry `data-booking` and open the booking dialog. As a `<button>` it brightens on hover (`brightness(1.08)`) and drops to 0.55 opacity when disabled.
- **Text Link:** the hero's secondary action "看進行中的專案 →": Ink text at 16px, 44px tall, a 1px Strong Rule underline that turns mint on hover and focus.
- **Mint Outline:** a 1px mint border, mint mono 13px text, 44px tall, filled with Mint Wash on hover. Used for race replay.
- **Nav Contact:** mint pill in the nav, mono 600 at 13px, reading "聯絡我".
- **Text Action:** mono 13–14px in mint (case link), or Faint Ink for cancel.
- **Focus:** every interactive element gets a 2px mint outline at a 2px offset.

### Chips
- **Style:** mono 11–13px pills with 6px 13px padding. Service chips use a Ground fill with a dashed-rule border and Soft Ink text. There are no tech chips; the stack is a plain list in the footer.
- **Accent variant:** a mint border and mint text mark the Taiwan-specific integrations (LINE Pay, ECPay, and similar) only.
- **Status badge:** a mint outline pill with a 6px mint dot (`.case-status`), used for "進行中" on the hero board and project cards and for the live "已上線營運中" case status.

### Cards / Containers
- **Corner Style:** 18px (22px for the contact card and booking panel).
- **Background:** Slate Panel, or the 85% translucent panel (other work, FAQ).
- **Shadow Strategy:** none (see Elevation & Depth).
- **Border:** 1px Hairline; the hover border is Strong Rule. Bento cards also lift 2px on hover and focus-within (not under reduced motion).
- **Internal Padding:** 28px (22px on phones); the FAQ uses 28px 26px.

### Inputs / Fields
- **Style:** Ground fill, 1px Hairline, 10px radius, 11px 13px padding, Noto Sans TC 14px, a mint caret, labels in mono 12px Muted Ink above.
- **Focus:** the border turns mint, with a 2px mint outline at a 1px offset on keyboard focus.
- **Error:** `aria-invalid` turns the border Error Line. A field-level message in Error Rose at 12.5px sits directly under the field. A bordered status box above the actions handles send failures. Errors are never colour-only; they always come with text.

### Navigation
The nav sits in the page column (1100px, 48px gutters). On the left is the brand block: the YZ logo (42px) beside "Yuzen Chen" (Noto Sans TC 700, 16px, Ink) over the mono tagline "基礎架構 × 資料庫 × 維運" (12px, mint). The links are Chinese (專案, 技術, 合作方式, 關於我, 企業自動化, pointing at #projects, #skills, #engage, #about and #automation; Noto Sans TC 15px, Soft Ink, 28px gap, 44px targets), pushed right, followed by the mint "聯絡我" pill. At 768px and below the brand and pill share the first row and the five links spread across a second row (16px gap). The nav is labelled 主選單, has no background, and is not sticky.

### Hero Project Board
A static Slate Panel (18px radius, 28px padding, 22px on phones) in the hero's right column, labelled by its mono head 目前進行中的專案 (13px, Muted Ink). Each project is a row opening on a dashed rule: the 進行中 status badge and the sector in mono 12px Muted Ink, then the scope at 20px 700 Ink on its own line, then an optional mono tag line in Soft Ink joined by middle dots. Sectors only; no client, vendor or project name ever appears. No motion.

### Project Cards
Section 01 合作專案: two Slate Panel cards side by side. Each card has its title (sector｜scope, 900 at 20px) with the 進行中 badge at the end of the title line, a Soft Ink paragraph, a `<dl>` with the 我負責 label and the role, and optional chips. A Muted note under the grid states that clients are not named because of confidentiality.

### Race Panel (signature)
A compact Slate Panel (18px radius, 28px padding, 22px on phones) at the top of the 05 企業自動化 section, beside the results. Its head holds a three-line mono caption (每次對帳，兩種跑法 / Wama' House 實測 / 縮時：1 秒約 20 分鐘) and the Mint Outline "重跑一次" button, which always reserves its space and stays inert and invisible until a run completes, so the panel never resizes. Two lanes follow, divided by a Hairline: 人工處理 (greys) and 系統自動 (mint, bold name). Each lane has its name and a static clock (2 小時, 20 分鐘), a five-segment 10px pill bar, and the five-step list joined by → arrows. Worked manual segments turn Strong Rule; the active one is hatched and crawls (`grind`, 0.9s linear), and the two slow steps stay hatched in the finished state. Automated segments go solid mint. When the automated lane lands, a 2px mint rule draws in under its bar (scaleX, 0.55s, `cubic-bezier(0.16, 1, 0.3, 1)`). Only the bars and step lists play, on scroll-in, at the real 6:1 ratio (50ms per reconciliation minute); the clocks never count. The server-rendered markup is the finished race, so no-JS and reduced-motion visitors see the result.

### Results
Three Slate Panel cards stacked beside the race in the automation section: 每次對帳 120 → 20 分鐘, 人工介入 0 次, 超商寄件單 1 鍵產出. A muted label sits over a 56px mint mono numeral and its unit. Only the first card animates: a 1.6s countdown from 120 to 20 on scroll-in. The markup holds the final figure and a screen-reader sentence, so no-JS and reduced-motion visitors read it as is.

### Marquee
A full-bleed band between two Hairlines carrying 基礎架構遷移, 資料庫搬遷, 虛擬化與容器, 監控與自動化維運, 資安, 遠端作業, 白牌交付, separated by ✦, looping at 22s linear. It is `aria-hidden` and stops under reduced motion.

### Skill and Service Rows
Section 02 我能補上的技術 is five rows on one panel (遷移與升級, 資料庫, 網路與負載平衡, 監控與自動化維運, 雲端與資安); the automation 服務項目 subsection reuses the same rows for two (流程自動化, 系統與網站開發). Rows are separated by dashed rules. Each row has a heavy title, a muted description, and parallel chip stations with no connectors.

### Engage Terms
Section 03 合作方式: one Slate Panel (32px 28px padding; 22px 20px on phones) holding four parallel terms (合作交付, 遠端協作, 依專案或人天報價, 技術完整性). Each is a 700 18px title over a 14.5px Muted description. They are terms, not steps: no numbers, no track. Four columns on desktop, two by two below 1024px, one stack split by dashed rules on phones.

### Automation Section
Section 05 企業自動化 gathers everything for businesses that are not SI vendors: a Soft Ink lead (不是 SI 廠商…), the race beside the results, then `.auto-block` subsections each opening on a dashed rule: the case study (`#case`), 服務項目, 其他作品, 常見問題 (`#faq`), and a one-line 合作流程 (免費諮詢 15 分鐘 → 需求訪談與流程圖 → 開發與測試 → 上線與維護, mint arrows trailing each step so a wrapped line never starts with one) followed by the "免費諮詢 15 分鐘" primary pill. The `#case` and `#faq` anchors live inside this section.

### Case Study
The case head (title, 已上線營運中 status badge, lead) sits over a bento of Slate Panel cards. Screenshot cards (營運 Dashboard large, 訂單 / 物流 and 庫存管理 small) are plain links to the image files marked `data-lightbox`, with a "點擊放大" hint and a label over each; they open the shared lightbox, and without JS the link still shows the image. The text cards carry a 28px mint stroke icon and a title (帳，系統自己對; 貨，一鍵就能出; 三種角色，一套系統). The first two hold a `<dl class="ba">` with a 原本 block (Muted label, Soft Ink text) and a 現在 block (mint label, Ink text); the third is a short paragraph. The other-work cards reuse the same 原本/現在 pairs. The live-site link follows the bento.

### About
One Slate Panel (18px radius, 32px 28px padding; 22px 20px on phones), section 04 關於我. On desktop a two-column grid (240px, then the text, 48px gap): the 240px square headshot with a 1.5px Strong Rule border, 16px radius and the hard mint shadow, untilted and unfiltered, beside the bio. Two Soft Ink paragraphs (15.5px, 1.85 line height) lead into three highlights, each marked by an 8px mint square, with the label in bold Ink. Below a 1px dashed rule, a small 經歷 heading (15px, 700) heads the job rows: a 92px mono Faint Ink year column, then the title in Ink and the company in Muted Ink, with no literal separators. The foot line pairs the degree (13px Muted Ink) with the mint "完整經歷見 LinkedIn ↗" link (44px target, opens a new tab). At 768px and below it stacks into one column with a 140px photo on top.

### FAQ Explainers
The FAQ explainers are inline SVG diagrams authored at 1280×720 in a viewBox, framed with a Hairline border and a 16px radius. They use the scoped explainer palette. On desktop they loop. At 768px and below they stay still until tapped: a translucent scrim sits over the diagram with a 56px panel badge (1.5px mint ring, play triangle), and a tap plays the timeline once. With reduced motion the diagrams never play and no badge appears.

### Booking Dialog
Opened by any `data-booking` trigger (the contact "洽談合作" and the automation "免費諮詢 15 分鐘"). The service select offers SI 專案合作, 流程自動化, 系統開發 and 其他. A native `<dialog>` holds a Slate Panel with a 1.5px dashed mint border and a 22px radius. A 44px close icon sits top right. It contains a two-column field grid (one column on phones) and a centred row with the primary submit and a mono cancel.

### Contact
A centred card on the 60% panel with a 1.5px dashed mint border and 22px radius, hung from the tilted "06 / 聯絡" stamp. It asks 手上有專案需要技術支援？, offers the "洽談合作" primary pill (`data-booking`), lists mail@yuzen.tw and the LINE block (add-friend QR and "LINE 詢問" button) underneath, and closes on a small line for automation readers (想做企業自動化？…).

### Footer
A Hairline over a native `<details class="stack-details">` disclosure, "使用的技術" in mono 13px Muted Ink with a rotating chevron. Open, it shows a `<dl>` of four groups (開發, 台灣在地金物流, 部署, 品質) with a 130px mono label column (one column on phones) and the items in Soft Ink joined by middle dots. The copyright line sits below in Faint Ink.

### Icons
Icons are inline SVG with `stroke="currentColor"`, stroke width 1.75, and round caps and joins: a 16-unit viewBox at 14–18px for close, chevron, and play, and a 24-unit viewBox at 28px for the bento card icons. There is no icon font and no glyph-as-icon in page chrome.

## Do's and Don'ts

### Do:
- **Do** keep every surface on Night Ground (#0d1117) or Slate Panel (#151b23), and add depth with 1px Hairline borders, not shadows.
- **Do** reserve mint for automated or finished states inside process diagrams. Elsewhere use it as the single action colour; manual and pending states stay grey.
- **Do** use dashed rules for pending or parallel items and solid rules for settled ones.
- **Do** set times, counts, and step numbers in IBM Plex Mono with tabular figures, and headlines in Noto Sans TC 900.
- **Do** make every action and tag a full pill, and give filled mint pills the 4px 4px 0 Deep Mint offset.
- **Do** draw icons as inline SVG at stroke 1.75 with currentColor.
- **Do** render the finished state on the server so animations degrade to a correct still under reduced motion or without JS. On phones, explainer motion plays only on tap.
- **Do** regenerate `public/og.png` (1200×630) with `npm run og` whenever the hero copy changes.
- **Do** show form errors at the field, in Error Rose text with an Error Line border, and keep targets at least 44px.
- **Do** keep the YZ hexagon logo as the only brand mark.

### Don't:
- **Don't** use emoji anywhere. The smoke test fails on them; typographic arrows (→ ↗) are fine.
- **Don't** introduce a light theme, light section, or second accent hue in page chrome. The explainer palette stays inside the explainers.
- **Don't** put shadows on cards, panels, images, or dialogs, or use a soft blurred shadow anywhere.
- **Don't** bring back the 80% headline, the terminal prompt, the typing animation, or a separate tech-stack section; the stack lives in the footer disclosure.
- **Don't** use mint for manual, waiting, or failing states. Errors are Error Rose, and progress is grey.
- **Don't** darken Faint Ink below #808a99; it is the contrast floor for captions on the panel.
- **Don't** use icon fonts, `<img>` icons, or text glyphs as icons in page chrome.
