# Data sources
Terms checked and files downloaded on 27 December 2026. This is a plain reading of the terms, not legal advice.

## 1. FCA complaints data: 2026 H1 by firm is used in the notebook
The other files are optional and still to be downloaded by hand.
- **Reuse:** datasets in the FCA's Data section are under the Open Government Licence, so they can be published with credit. See [FCA legal terms](https://www.fca.org.uk/legal), 2.2.
- **Downloading:** automated tools are banned (4.8), so click each link and save the file in `data/raw/fca/`.
- **By firm:** [2026 H1](https://www.fca.org.uk/publication/data/firm-level-complaints-data-2026-h1.xlsx), [2025 H2](https://www.fca.org.uk/publication/data/firm-level-complaints-data-2025-h2.xlsx), [2025 H1](https://www.fca.org.uk/publication/data/firm-level-complaints-data-2025-h1.xlsx), [2024 H2](https://www.fca.org.uk/publication/data/firm-level-complaints-data-2024-h2.xlsx), [2024 H1](https://www.fca.org.uk/publication/data/firm-level-complaints-data-2024-h1.xlsx)
- **By product:** [2026 H1](https://www.fca.org.uk/publication/data/aggregate-complaints-data-2026-h1.xlsx)

## 2. FOS statistics: in `data/raw/fos/`
- **Reuse:** personal use only. Storing them in a database or republishing needs permission. See [FOS legal page](https://www.financial-ombudsman.org.uk/legal-policy).
- **By product:** [Q1 2026/27](https://www.financial-ombudsman.org.uk/businesses/resolving-complaint/our-insight/quarterly-complaints-data-q1-2026-27) (April to June 2026), [Q2 2026/27](https://www.financial-ombudsman.org.uk/businesses/resolving-complaint/our-insight/quarterly-complaints-data-q2-2026-27) (July to September 2026)
- **By business:** [H2 2025](https://www.financial-ombudsman.org.uk/businesses/resolving-complaint/our-insight/half-yearly-complaints-data-h2-2025), [H1 2026](https://www.financial-ombudsman.org.uk/businesses/resolving-complaint/our-insight/half-yearly-complaints-data-h1-2026)
- The CSV files are made from the saved pages by `python/extract_fos_tables.py`.

## 3. PSR scam refund data: in `data/raw/psr/`
- **Reuse:** personal use only; same limits as FOS. See [PSR copyright page](https://www.psr.org.uk/copyright/).
- [Reimbursement dashboard, Q2 2026](https://www.psr.org.uk/information-for-consumers/app-scams-reimbursement-dashboard/): figures for all firms together. The saved page holds the text and data notes.
- [2024 performance report](https://www.psr.org.uk/media/b50p3mlm/psr-2024-app-scam-performance-data-february-2026.pdf): covers 1 January to 6 October 2024, before mandatory refunds began.

## 4. FOS decisions: read and labelled by hand
- [Search page](https://www.financial-ombudsman.org.uk/businesses/resolving-complaint/ombudsman-decisions). Record only the reference, link, labels and a short note in your own words.

## Don't mix these up
- FCA figures count complaints made to firms. FOS figures count cases taken to the Ombudsman. PSR figures count scam refund claims.
- FOS half-yearly files cover different lengths: "H2 2025" is described as July 2025 to March 2026 (nine months), but "H1 2026" is April to September 2026 (six months). Compare monthly averages, not totals.
- FOS quarterly tables hide uphold rates when there are too few cases (shown as `<30`).
