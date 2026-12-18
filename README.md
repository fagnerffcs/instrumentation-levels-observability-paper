# Replication Package: Multi-Layer Instrumentation and Performance Impact in System Observability: A Rapid Review

This repository contains the replication package, review protocol, screening logs, data extraction matrix, and LaTeX manuscript for our Rapid Review on multi-layer instrumentation and its performance impact in system observability.

> **Paper Title:** Multi-Layer Instrumentation and Performance Impact in System Observability: A Rapid Review  
> **Authors:** Fagner Silva, Jackson Raniel, Vinícius Cardoso Garcia  
> **Affiliations:** Centro de Informática — Universidade Federal de Pernambuco (UFPE) | Universidade de Pernambuco (UPE)

---

## Repository Structure

```text
.
├── 01_protocol/
│   └── parsifal_protocol.md          # Formal Rapid Review protocol registered in Parsifal
├── 02_search_results/
│   ├── raw_search_results.csv        # Raw records retrieved across 4 databases (N = 348)
│   └── deduplicated_dataset.csv      # Unique records after duplicate removal (N = 286)
├── 03_screening/
│   ├── full_text_screening.csv       # Full-text eligibility assessment with justifications (N = 62 -> 14)
│   └── snowballing_additions.csv     # Primary studies added via Connected Papers / snowballing (N = +5)
├── 04_data_extraction/
│   └── extraction_matrix.csv         # Final structured extraction matrix (N = 19 primary studies)
├── figures/
│   └── intrumentation-hierarchy.tex  # TikZ vector diagram of the four instrumentation layers
├── tables/
│   ├── prisma-flow.tex               # PRISMA study selection funnel table
│   └── mapping.tex                   # Comparative mapping across RQ01, RQ02 (Overhead), and RQ03 (Mitigation)
├── IEEE-conference-template-062824.tex  # Main IEEE conference LaTeX manuscript
├── references.bib                    # BibTeX bibliography
├── LICENSE                           # MIT License
└── README.md                         # Replication package documentation (English)
```

---

## PRISMA Study Selection Summary (2003--2025)

| PRISMA Selection Stage | Record Count ($N$) | Artifact File |
| :--- | :---: | :--- |
| **1. Database Identification** (IEEE 124, ACM 102, SpringerLink 76, ScienceDirect 46) | **348** | `02_search_results/raw_search_results.csv` |
| **2. Deduplication** ($-62$ duplicates removed, EC01) | **286** | `02_search_results/deduplicated_dataset.csv` |
| **3. Title & Abstract Screening** ($-224$ off-topic records excluded) | **62** | `03_screening/` |
| **4. Full-Text Eligibility** ($-48$ excluded: 18 EC02/05, 21 EC04, 9 IC03) | **14** | `03_screening/full_text_screening.csv` |
| **5. Citation Graph Expansion** (Connected Papers / Snowballing) | **+5** | `03_screening/snowballing_additions.csv` |
| **6. Final Synthesis Corpus** | **19** | `04_data_extraction/extraction_matrix.csv` |

---

## License

All replication artifacts in this repository are distributed under the **MIT License**.
