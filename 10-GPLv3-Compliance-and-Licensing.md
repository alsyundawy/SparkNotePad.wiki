<!-- markdownlint-disable-file MD013 MD033 -->

# GPLv3 Compliance & Open Source Legal Analysis

<p align="center">
  <b>English</b> &nbsp;|&nbsp; <b><a href="10-Kepatuhan-Lisensi-GPLv3">Bahasa Indonesia</a></b>
</p>

---

## 1. Executive Summary: Is SparkNotePad 100% GPLv3 Compliant?

**Yes, absolutely.** The creation, rebranding, architectural modernization, and independent standalone maintenance of **SparkNotePad** is **100% compliant** with the legal terms and philosophy of the **GNU General Public License v3.0 (GPL-3.0-or-later)**.

Neither creating an independent repository (rather than clicking GitHub's UI "Fork" button) nor rebranding the project violates any clause of the GPL. On the contrary, SparkNotePad follows the highest standards of FOSS (*Free and Open Source Software*) ethics and copyright law.

---

## 2. In-Depth Legal Analysis: GPLv3 Clauses

### A. GPLv3 Section 2 & 4: Fundamental Freedoms & Source Availability

- **The Four Essential Freedoms**: The Free Software Foundation (FSF) guarantees users the freedom to run, study, modify, and redistribute software.
- **Source Code Accessibility**: SparkNotePad’s complete corresponding source code is publicly accessible on GitHub under GPL-3.0 without restriction or paywalls, fulfilling Section 6 (Conveying Non-Source Forms).

### B. GPLv3 Section 5: Conveying Modified Source Versions

GPLv3 Section 5 establishes the precise rules when distributing modified versions:

1. **Section 5(a) – Prominent Notices of Modification**:
   - *Requirement*: The work must carry prominent notices stating that it was modified, along with a relevant date.
   - *Compliance*: SparkNotePad explicitly documents every change and its provenance across [doc/DOCNOTE.md](https://github.com/alsyundawy/SparkNotePad/blob/main/doc/DOCNOTE.md), [CHANGELOG.md](https://github.com/alsyundawy/SparkNotePad/blob/main/CHANGELOG.md), [doc/PROJECT_PROVENANCE_AND_HERITAGE.md](https://github.com/alsyundawy/SparkNotePad/blob/main/doc/PROJECT_PROVENANCE_AND_HERITAGE.md), and git commit histories, specifically referencing the initial import baseline commit [`4eabd12`](https://github.com/alsyundawy/SparkNotePad/commit/4eabd12beec7e0f05017a49e85198dd58362c3f9).
2. **Section 5(b) & 5(c) – The Copyleft Invariant**:
   - *Requirement*: The entire modified work must remain licensed as a whole under GPL-3.0-or-later to anyone who receives a copy.
   - *Compliance*: SparkNotePad is 100% GPL-3.0 copyleft. No proprietary barriers, closed modules, or incompatible licenses have been introduced.
3. **Section 5(d) – Appropriate Legal Notices in Interactive User Interfaces**:
   - *Requirement*: Interactive user interfaces must display appropriate legal notices and warranty disclaimers.
   - *Compliance*: The native GUI includes a dedicated `AboutDialog` with an explicit **License** tab displaying the full GNU GPLv3 text and a **Credits** tab acknowledging all contributors.

### C. Preservation of Original Copyright Notices (GPLv3 § 4 & § 5)

- **Original Author Attribution**: SparkNotePad strictly preserves original copyright notices for **Justin Dailey (2018–2026)** and Scintilla/Lexilla authors across all inherited source file headers (e.g., `src/main.cpp`).
- **Co-Authorship of Modifications**: Adding secondary copyright notices for the maintainer who authored subsequent modifications (e.g., `Copyright 2025-2026 Harry Dertin Sutisna Alsyundawy`) is the official standard procedure prescribed by the Free Software Foundation.

---

## 3. Why an Independent Standalone Repository (Not a GitHub UI Fork) is Fully Legal

1. **GPL is a Copyright License, Not a GitHub Platform Feature**:
   - The GNU GPL was published in 2007, long before GitHub’s platform conventions dominated software distribution.
   - Copyright law governs *intellectual property rights and code distribution*, not whether a repository is linked to a specific git remote graph in GitHub’s database.
   - Developers have the unrestricted legal right to download a source tarball, initialize a clean git repository, and maintain it independently.
2. **Major Industry Precedents (Hard Forks)**:
   The open-source ecosystem is defined by successful, fully legal standalone projects born from independent code bases:
   - **LibreOffice**: Independent standalone project created from the OpenOffice codebase.
   - **MariaDB**: Independent standalone project created from MySQL by original founder Michael "Monty" Widenius.
   - **Jenkins**: Standalone project created by the community after separating from Oracle's Hudson.
   - **Neovim**: Independent architectural refactor of Vim.
   - **Debian Iceweasel**: Standalone browser package created by Debian from Mozilla Firefox.

---

## 4. Why Rebranding to "SparkNotePad" is Legally & Ethically Sound

In open-source and intellectual property jurisprudence, **renaming a significantly modified project is not only permitted—it is strongly recommended**:

1. **Avoiding Confusion of Origin (Trademark Law)**:
   - If SparkNotePad continued using the name *NotepadNext* after fundamentally overhauling the architecture (strict ISO C++20, removing Qt 5 support, adding Lua sandboxes, AES-256 encryption, and visual diffs), users reporting bugs would direct inquiries to the original maintainer, Justin Dailey.
   - Rebranding ensures that Justin Dailey is never blamed or burdened by issues arising from SparkNotePad's unique architectural modifications.
2. **Clear Technical Responsibility**:
   - Rebranding provides a distinct, unambiguous identity for package managers, issue tracking, and release management across macOS, FreeBSD, and Linux distributions.

---

## 5. Comprehensive GPLv3 Compliance Matrix

| Legal & Ethical Dimension | GPLv3 Legal Requirement | SparkNotePad Status | Compliance Verdict |
| :--- | :--- | :--- | :---: |
| **Source Availability** | Full source code must be freely accessible | 100% public on GitHub | **COMPLIANT** |
| **Copyleft Continuity** | Derivatives must remain under GPL-3.0-or-later | Full GPL-3.0 license preserved | **COMPLIANT** |
| **Original Copyrights** | Original author notices must be retained | Justin Dailey copyright intact | **COMPLIANT** |
| **Modification Notices** | Must prominently state that code was modified | Fully documented in docs & git | **COMPLIANT** |
| **UI Legal Notices** | Interactive GUI must display license notices | Implemented in AboutDialog | **COMPLIANT** |
| **Repository Model** | No requirement to use platform-specific fork | Standalone repository is valid | **COMPLIANT** |
| **Project Rebranding** | Allowed and ethically protects trademarks | Rebranded to SparkNotePad | **COMPLIANT** |
