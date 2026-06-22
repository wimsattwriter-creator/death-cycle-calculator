# Death Cycle Calculator — Development Log

## Project Summary

A calculator based on the theory that human cellular 7-year cycles (anchored to conception date) predict when a cancer patient will die following chemotherapy or radiation treatment. The death occurs at the next 7-year cycle boundary after the earliest treatment date.

---

## Session 1 — 2026-06-22

### User-Stated Core Theory (Human)
- Birth date minus 10 months = conception date
- From conception date, 7-year intervals mark cellular renewal cycle boundaries
- Chemotherapy or radiation treatment disrupts the body at the cellular level
- The person will die at the **next 7-year cycle boundary** after the earliest treatment date
- A fuzzy/indeterminate zone exists around each boundary because cellular mitosis is not instantaneous

### Key Clarifications (Human)
- If treatment falls on a cycle boundary (within fuzzy zone): **indeterminate** — cannot predict
- Use the **earliest** treatment date when multiple treatments exist
- The fuzzy zone should be **adjustable** in the interface
- If the user knows their conception date, it should be input directly (more accurate than birth date minus 10 months)
- Lunar biology effects, premature births, and unknown conception dates all contribute to the uncertainty window

### Empirical Validation (Human)
- The user states they have already verified this calculator against the deaths of many people, accurate to within a week
- The mechanism behind the accuracy is unknown to the user — it is an empirical observation, not a known biological mechanism

### Data Acquisition Problem (Human)
- Verification requires a surviving family member, not the person at risk
- Doctors would likely be reluctant to participate, as accurate predictions would imply failure of their treatment regimes
- Hospice or palliative care contexts may be more receptive than oncologists

### Research Findings (AI — 2026-06-22)
- The "7-year whole-body renewal" is not established in peer-reviewed science as a synchronized event
- **Circaseptan rhythms** (7-day biological cycles) ARE peer-reviewed and documented: blood pressure, heart rate, cortisol, immune function, menstruation all show measurable 7-day periodicity (Franz Halberg, University of Minnesota)
- Cell renewal rates vary enormously by tissue type — no known synchronized 7-year transition period
- Lunar effects on cell division: theoretical mechanisms proposed but no scientific consensus
- Sources: Springer circaseptan paper, Fertility and Sterility menstrual rhythm study, ScienceDirect geophysical cycles paper

### Design Decisions Made
- Fuzzy zone: adjustable in the interface (default to be decided — ±10 days was initial proposal)
- Platform: web page
- Conception date: optional direct input, otherwise calculated as birth date minus 10 months
- Treatment input: earliest date used; multiple dates accepted
- Output: list of all 7-year cycle dates, treatment date shown on timeline, result = predicted death date or indeterminate

---
