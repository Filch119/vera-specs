# VERA Pitch Deck: Content, Sources, and Flags

Deck file: `analysis/Pitch Deck.pptx` (7 slides, 16:9, editable; speaker notes carry the same source mapping).

## Fonts and type scale
- Primary (sans-serif): **Calibri**. Secondary (serif, taglines): **Georgia**. Both ship with Office, so nothing to install.
- Title 34-40 pt bold, tagline 22-24 pt, headings 24-28 pt, body 18-24 pt, footnotes 11-12 pt. Mockup UI text is graphic content and is smaller by design.
- Palette: navy `0B1B34` dominant, blue `2B6FC0`, teal `3DBFCF`, mint `7ADBB8`, amber `F2B84B` accent. Dark title/closing slides, light content slides.

## Slide to artifact map
| # | Slide | Content | Supporting artifacts in vera-specs |
|---|---|---|---|
| 1 | Name, tagline, contact | VERA; "Prepare with purpose. Master every topic."; `[contact email]` | `analysis/business-logic.md` (Project Details, DOST-SEI disclaimer) |
| 2 | Problem | Nearly 1 in 2 lack reliable home internet; 1 in 4 use supplemental online courses; PHP 8,000/mo stipend and up to PHP 40,000/yr tuition at stake | `planning/sense-making.md` (UNESCO & SEAMEO 2023; DOST-SEI 2024; Biwer et al. 2023; WVSU 2025) |
| 3 | Solution | Plan, Practice, Master, Offline; MVP 48 subtopics, ~1,200 questions | `analysis/business-requirements.md`, `analysis/use-case-model.md` (C-G, J), `analysis/business-logic.md` |
| 4 | Market | 97,617 Undergraduate + 11,592 JLSS = 109,209 TAM; SOM ~1,092 at 1% | `planning/market-evidence.md` |
| 5 | Business model | Free MVP; PHP 99 x 500 from Y2; PHP 25,000 x 2 from Y3; PHP 99,500/yr from Y3 | `planning/feasibility-analysis.md`, `analysis/business-logic.md` (no paywall) |
| 6 | Team | Technical Lead, Android Developer, Back-end Developer (`[team emails]`), 3 content review domains, stack | `planning/feasibility-analysis.md` (Staff), `analysis/business-logic.md`, `analysis/use-case-model.md`, `analysis/project-estimation*.md` |
| 7 | Call to action | "Make every study session count." Free, offline, built for DOST; Year 1 pilot target ~1,092 examinees (1% SOM) and Year 3 pilot with 2 SUCs | `analysis/business-logic.md`, `planning/market-evidence.md`, `planning/feasibility-analysis.md` |

## Remaining Operational / Visual Items
1. **Contact and team placeholders (slides 1, 6, 7):** `[contact email]` and `[team emails]` are intentionally left as placeholders until team members confirm their preferred addresses.
2. **Team bios & photos (slide 6):** The repo documents roles only (`Technical Lead`, `Android Developer`, `Back-end Developer`, and 3 Content Reviewers). Add member names, photos, and qualifications manually before presenting.
3. **Profitability framing (slide 5):** The Conservative baseline in `planning/feasibility-analysis.md` yields `-PHP 6,039,715` NPV with no 10-year payback under full Year 4-10 salaries; slide 5 states this transparently and notes that `Conventional Tech` founder salary deferral or higher SUC institutional licensing is required for break-even.
4. **Screenshots (slides 1, 3):** Slides 1 and 3 currently use spec-based UI mockups and a sample practice question. Replace with live app screenshots once `vera-web` / `vera-android` implementation progresses beyond scaffolding.
5. **Problem slide speaking notes (slide 2):** Pomodoro effort-regulation and procrastination findings (Biwer et al., 2023; WVSU Research Journal, 2025) are documented in `planning/sense-making.md` for speaker delivery rather than adding dense text to the slide.
