# SBIR Proposal Toolkit

**Tooling that builds a compliant DoD SBIR Phase I proposal.**

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![FAR](https://img.shields.io/badge/FAR%20Part%2031-compliant-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

> Built by **Troy Thompson** — [fridaysovereign.com](https://fridaysovereign.com)

---

## Overview

A toolkit for assembling a Department of Defense SBIR Phase I proposal end to end. I built it to submit my own proposal to topic **A254-P050** (Advanced Battery Maintenance with AI/ML) — a proposal that was submitted through the Defense SBIR/STTR Innovation Portal (DSIP) and went through the Defense Innovation Unit's formal review process.

The centerpiece is an **8-tab cost volume** with 61 interlocking formulas that produces a defensible ~$245K budget compliant with FAR Part 31 cost principles. Around it sit generators for the technical volume, cover sheet, and principal-investigator resume, so the whole package stays internally consistent.

---

## Tech Stack

- **Language:** Python
- **Cost model:** 8-tab spreadsheet engine, 61 formulas
- **Compliance:** FAR Part 31 cost principles
- **Outputs:** cost volume, technical volume, cover sheet, PI resume

---

## Features

- **8-tab cost volume** — labor, materials, overhead, G&A, fee, and more
- **61 formulas** cross-linked so a single change propagates correctly
- **~$245K Phase I budget** built to FAR Part 31
- **Technical volume generator**
- **Cover sheet generator**
- **PI resume builder**
- Used for a **real submission** (topic A254-P050) through DSIP / DIU review

---

## Related

- [friday-sovereign](https://github.com/t123troy44-dev/friday-sovereign) — the platform proposed as the technical basis
- Portfolio: [fridaysovereign.com](https://fridaysovereign.com)

---

*Built entirely through AI pair-programming — 600+ documented sessions.*
