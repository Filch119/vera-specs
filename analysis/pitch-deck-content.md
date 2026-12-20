# VERA Pitch Deck Content

Deck file: `analysis/Pitch Deck.pptx` (7 slides, 16:9, editable). Speaker notes carry each slide's sources.

## Design
- Fonts: **Calibri** (primary, sans-serif) and **Georgia** (secondary, serif, for taglines). Both ship with Office.
- Type scale: title 34-40 pt bold, tagline 22-24 pt, headings 24-28 pt, body 18-24 pt, footnotes 11-12 pt.
- Palette: navy `0B1B34`, blue `2B6FC0`, teal `3DBFCF`, mint `7ADBB8`, amber `F2B84B`. Dark title and closing slides, light content slides.
- Visuals: phone mockups drawn from the spec (study calendar, practice with hint, mastery tiers), large key numbers, and a market funnel. Replace mockups with live app screenshots when available.

## Slides

### 1. Name, tagline, contact
- **VERA**: "Prepare with purpose. Master every topic."
- An offline-first, mastery-based study companion for DOST scholarship and JLSS examinees.
- Presented by Verifai. `[contact email]`
- Sources: `analysis/business-logic.md`

### 2. Problem: exam prep is unstructured, offline-hostile, and high-stakes
- **Nearly 1 in 2** Filipino students lack reliable home internet (UNESCO & SEAMEO, 2023).
- **1 in 4** university students already use supplemental online courses (UNESCO & SEAMEO, 2023).
- **PHP 8,000 / month** stipend plus up to PHP 40,000 yearly tuition support rides on the exam (DOST-SEI, 2024).
- Gap: accessible, structured, measurable preparation.
- Speaking points: structured Pomodoro breaks help students regulate effort and sustain focus (Biwer et al., 2023); Pomodoro structure reduced procrastination and improved concept mastery (Santiago & Gurat, 2023); Philippine college students report heightened academic procrastination (WVSU Research Journal, 2025).
- Sources: `planning/sense-making.md`

### 3. Solution: Vera turns practice into measurable progress
- **Plan**: four-phase calendar with slip recovery.
- **Practice**: hints and worked solutions.
- **Master**: five mastery tiers, spaced review, mock exams.
- **Offline**: download packs, sync on reconnect.
- MVP content: 48 subtopics, about 1,200 questions.
- Sources: `analysis/business-requirements.md`, `analysis/use-case-model.md`, `analysis/business-logic.md`

### 4. Market opportunity
- 97,617 undergraduate examinees + 11,592 JLSS examinees = **109,209** combined annual exam pool (TAM).
- SOM: about **1,092** pilot users (1%), the Year 1 free-access pilot target.
- Footnote: PRCBoard (2026) and The Summit Express (2025); the pools are from different years and examinees may overlap.
- Sources: `planning/market-evidence.md`

### 5. Business model: free to start, paid tiers carry it to break-even
- **Free MVP**: no paywall, no payment gateway.
- **Season Pass**: PHP 249/year, 1,000 buyers in Year 2 growing to 6,000 by Year 5 (0.9% to 5.5% of TAM).
- **SUC Cohort License (add-on)**: PHP 25,000/year, 2 universities in Year 3 and 4 from Year 5, about 6% of Year 10 inflows.
- **Break-even**: payback in Year 7, NPV +PHP 334,999 at a 10% discount rate, with team pay ramping with revenue from Year 4 (Conventional Tech).
- Footnote: assumed prices and volumes, not forecasts, validated in the Year 1 pilot. Slower adoption or lower prices push NPV below zero.
- Sources: `planning/feasibility-analysis.md`, `planning/market-evidence.md`, `analysis/business-logic.md`

### 6. Team
- Technical Lead, Android Developer, Back-end Developer (`[team email]` for each).
- Content review: Mathematics, Science, English and Logical Reasoning.
- Stack: React, Capacitor, Supabase, Gemini batch AI.
- Documented plan: 10 use cases, 7 actors, COSMIC and IFPUG estimates.
- Contact: `[contact email]`. Names and photos to be added.
- Sources: `planning/feasibility-analysis.md`, `analysis/business-logic.md`, `analysis/use-case-model.md`, `analysis/project-estimation*.md`

### 7. Call to action
- **MAKE EVERY STUDY SESSION COUNT.**
- Prepare smarter. Practice consistently. Master with Vera.
- Year 1 pilot: about 1,092 examinees. Year 3 pilot: 2 SUC licences.
- Free to start. Works offline. Built for DOST.
- VERA by Verifai, `[contact email]`
- Sources: `planning/market-evidence.md`, `planning/feasibility-analysis.md`, `analysis/business-logic.md`
