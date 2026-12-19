Living document — update these diagrams when adding features.
# r-theory — Architecture

Relationship to r-theory-rewrite: r-theory-rewrite is the SOURCE repo — the full rewrite series with all books, audit scripts, and build tooling. R-Theory is a derived BACKUP MIRROR containing page groups copied from r-theory-rewrite: tables, research, and appendix, plus content added directly to the mirror in November 2026 (the Lie branching library and the Fourier / IO-word operator diagonal tables — see below). The repo's own GitHub description says: backup mirror of the R Theory rewrite site research pages, synced from r-theory-rewrite. It has a README (added 2026-09-30, commit 4cf3898; revised in HEAD commit 12b840f3), whose own text states this repository is not the canonical source and is not the GitHub Pages deployment, and that no completeness or synchronisation should be assumed without a dated comparison. It has no build tooling — it exists to preserve a readable copy of the research pages independent of the main series repo.

Observed contents (recursive tree listing at HEAD 12b840f3, verified 2026-12-19 — 40 paths total): LICENSE, README.md, docs/architecture.md, three HTML pages (appendix/index.html, research/index.html, tables/index.html), 27 data files under tables/ (25 CSV and 2 JSON, including the 12 Fourier / IO-word operator diagonal tables added 2026-11-03), and 7 Markdown files under tables/lie/ (README.md, BRANCHING.md — the Lie branching library, carrying the 2026-11-03 census of 55 branchings — AUDIT_REPORT_2026-11-03.md, and four restriction-matrix files under tables/lie/matrices/). Page titles observed from the HTML: "R Theory — Active Research", "Computational Audit Appendix — R Theory Rewrite Series", "Pre-computed Tables — R Theory Rewrite Series".

## 1. Context diagram (level 0)
```mermaid
flowchart
    E1["r-theory-rewrite repo (source)"]
    E2["Kit researcher"]
    E3["Reader"]
    SYS(["R Theory mirror repo"])
    E1 -->|"source HTML pages and table files — manual, partial sync: mirror lags source (see grounding: research/calibration.html target absent in mirror, verified 2026-12-19)"| SYS
    E1 -->|"Lie branching library — tables/lie/BRANCHING.md, 55-branching census (added 2026-11-03)"| SYS
    E1 -->|"12 Fourier / IO-word operator diagonal tables (added 2026-11-03)"| SYS
    E2 -->|"manual backup commits (named source snapshot)"| SYS
    SYS -->|"mirrored research pages, tables, Lie branching library and data files"| E3
    E3 -->|"GitHub file-browse page requests (browse-only: has_pages=false, verified 2026-12-19)"| SYS
```

## 2. Level-1 data flow diagram
```mermaid
flowchart
    E1["r-theory-rewrite repo (source)"]
    E2["Kit researcher"]
    E3["Reader"]
    P1("1.0 Copy synced pages")
    P2("2.0 Serve research pages")
    P3("3.0 Publish table files")
    D1[("D1 Table files (CSV/JSON)")]
    D2[("D2 Mirrored pages (HTML)")]
    D3[("D3 Lie branching library (Markdown, tables/lie/)")]
    E1 -->|"source HTML and table files"| P1
    E2 -->|"manual backup trigger"| P1
    P1 -->|"table files"| D1
    P1 -->|"mirrored HTML"| D2
    P1 -->|"BRANCHING.md, lie README/audit and restriction matrices (added 2026-11-03)"| D3
    D3 -->|"Lie branching library files"| E3
    E3 -->|"page request"| P2
    D2 -->|"active research page (links to calibration.html — target absent in mirror)"| P2
    D2 -->|"audit appendix page"| P2
    P2 -->|"static pages"| E3
    D2 -->|"table page with 27 download links"| P3
    D1 -->|"27 present data files"| P3
    P3 -->|"page and files (0 data-file links unresolvable — recomputed 2026-12-19)"| E3
```

Process grounding: 1.0 is grounded on the mirror's own commit be47ccb4 (2026-09-25): "Backup 2026-09-25: updated webpages (tables/research/appendix) from r-theory-rewrite@c0faab2" — the backup is a manual copy by Kit, not a script, webhook, or cron (none observed in the 40-path tree). Later syncs are likewise individual manual commits (page re-syncs 2026-09-28/29; the Lie library and the 12 Fourier / IO-word diagonal tables added file-by-file on 2026-11-03). 2.0 and 3.0 reflect the static HTML pages and CSV/JSON data files actually present in the tree; the link count was recomputed on 2026-12-19 from HEAD 12b840f3: tables/index.html carries 27 relative data-file hrefs and all 27 named files are present in tables/ (0 unresolvable) — this supersedes the September count (15 hrefs, 6 present, 9 unresolvable) recorded in the previous revision of this document. The recomputation covers data-file hrefs only, as the September count did; the tables and appendix pages also carry ../ledger/ tag links, which have no target anywhere in the mirror (no ledger/ directory exists in the tree).

## 3. Entity–relationship diagram

No persistent data model observed — this is a static mirror with no code, no database, no forms. Minimal honest ERD of what the repo holds:

```mermaid
erDiagram
    PAGE {
        string path PK
        string title
        boolean present_in_repo
    }
    TABLE_FILE {
        string filename PK
        string format
        boolean present_in_repo
        string source_page_path FK
    }
    LIE_DOC {
        string path PK
        string title
    }
    PAGE ||--o{ TABLE_FILE : links_to
```

Observed (verified 2026-12-19 at HEAD 12b840f3): three pages held in the repo (appendix/index.html, research/index.html, tables/index.html; present_in_repo=true) and 27 data files (25 CSV, 2 JSON) under tables/. The tables/index.html page links to 27 named data files; all 27 are present in the mirror (present_in_repo=true for every linked file). The appendix page documents the computational audit; the research page is titled Active Research and links to research/calibration.html, which is a referenced PAGE with present_in_repo=false — no such file exists in the mirror's tree. The Lie branching library is held as 7 Markdown files under tables/lie/ (LIE_DOC: README.md, BRANCHING.md, AUDIT_REPORT_2026-11-03.md, and the four matrices/ restriction-matrix files); no HTML page in the mirror links to them — they are reached by browsing the tables/lie/ directory on GitHub.

## Grounding notes
- OBSERVED (re-verified 2026-12-19 via the public GitHub API): repo metadata — description "Backup mirror of the R Theory rewrite site research pages (tables, research, appendix), synced from r-theory-rewrite", default branch main, language HTML, has_pages=false (no GitHub Pages; readers reach files through GitHub's file browser — the /pages API endpoint returns 404), license Unlicense, pushed 2026-11-05T03:32:11Z (HEAD 12b840f3, 2026-11-04 PT). This re-verification supersedes the September metadata note in the previous revision (pushed 2026-09-28).
- OBSERVED: the repo has a README (README.md, added 2026-09-30, commit 4cf3898; revised in 12b840f3) — the previous revision's "no README (readme API 404)" note is superseded. The README itself states the mirror is not the canonical source, is not the GitHub Pages deployment, and makes no current byte-level synchronisation claim.
- OBSERVED (2026-12-19): full recursive tree listing at HEAD 12b840f3 — 40 paths: LICENSE, README.md, docs/architecture.md, appendix/index.html, research/index.html, tables/index.html, 27 data files under tables/ (Me_reference_diag.csv, Me_reference_params.json, P54_135_diag.csv, Pi0_grade_diag.csv, Pi2_grade_diag.csv, Pi_rest_grade_diag.csv, B_critical.csv, M_so16_critical.csv, Pi_pm_critical.csv, U_Splus_critical.csv, gammas_critical.csv, singlet_critical.csv, table_30380_full.csv, table_30380_dominant.csv, table_30380_summary.json, and the 12 added 2026-11-03: C1_decay_growth_1820_diag.csv, C2_phase_cophase_1820_diag.csv, C3_manifest_mirror_1820_diag.csv, Gamma10_intertwiners_diagonals.csv, Gamma_sqrtMeps_1820_diag.csv, J120_so16_on_1820_diag.csv, M_eps_diag.csv, Me_ioword_diag.csv, P126_so10_diagonals.csv, Pi_eps_minus_diag.csv, Pi_eps_plus_diag.csv, Pk_fourier_diag.csv), and 7 Markdown files under tables/lie/. This supersedes the previous revision's 15-path September listing.
- OBSERVED (2026-11-07 grounding in cosbykit-afk/docs/system.md §3a, confirmed against this tree 2026-12-19): on 2026-11-03 the mirror gained the Lie branching library (tables/lie/BRANCHING.md: the 2026-11-03 census of 55 branchings, the E6 → SU(5) chain, hand-built restriction matrices) and 12 Fourier / IO-word operator diagonal tables (tables/ catalog updated in commit 9d230d1); commit 12b840f3 (2026-11-05) clarifies the mirror's scope and sync status. The mirror's declared backup-mirror role is unchanged.
- OBSERVED: <title> tags of the three HTML pages and the full tables/index.html fetched via the contents API (September) and re-read from the local tree 2026-12-19.
- OBSERVED (link integrity, recomputed 2026-12-19): tables/index.html carries 27 relative data-file hrefs and all 27 resolve to files present in tables/ (0 unresolvable). The 9 files absent in September (table_30380_full.csv, table_30380_dominant.csv, table_30380_summary.json, gammas_critical.csv, Pi_pm_critical.csv, B_critical.csv, U_Splus_critical.csv, M_so16_critical.csv, singlet_critical.csv) were added on 2026-09-28 (individual "Add missing table download" commits), and the 12 Fourier / IO-word tables followed on 2026-11-03. The previous revision's "9 links unresolvable" claim is superseded. Separately, the tables and appendix pages carry ../ledger/ tag links with no target in the mirror, and research/index.html links to calibration.html with no target in the mirror (next note).
- OBSERVED (calibration, corrected 2026-12-19): the mirror's research/index.html DOES link to calibration.html ("Calibration Predictions ledger — opened 2026-09-28") — the page was re-synced from r-theory-rewrite on 2026-09-29 (commit 17044e6), after the calibration ledger page was added to the source on 2026-09-28. But research/calibration.html itself has never been added to the mirror: the link is present and its target is absent, so the calibration page does not resolve in the mirror. The previous revision's note ("no link to calibration.html; page last changed 2026-09-25") described the pre-re-sync page and is superseded. The structural point stands: manual backups lag the source, and the lag is visible in the mirror's own pages.
- OBSERVED: tables/Me_reference_params.json — documents the M_e reference construction M_e(m0,m2,M_rest) = m0*Pi0 + m2*Pi2 + M_rest with numeric reference choices m0=2.0, m2=5.0; states the symbolic form keeps m0, m2 free (manuscript-unspecified) and documents the M_rest random-block construction (seed=20260924).
- OBSERVED: the sync is manual, not automated — commit be47ccb4 message "Backup 2026-09-25: updated webpages (tables/research/appendix) from r-theory-rewrite@c0faab2", author Kit Cosby, and every later addition is an individual named commit. No sync script, webhook, or cron exists in this repo's tree.
- INFERRED: the exact keystrokes/commands Kit uses for each manual backup (only the commit messages and the resulting files are observed).
- INFERRED: how readers reach the pages (GitHub's file-browser view; has_pages=false re-verified 2026-12-19, but no reader traffic was measured).
