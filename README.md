# Where should Barclays UK look first to reduce upheld complaints?

A benchmarking study of UK bank complaints, using public FCA data for January to June 2026.

- **Tableau dashboard:** [view it online](https://public.tableau.com/app/profile/jayant.babbar/viz/UKBankComplaintsAnalysis/Dashboard1)
- **Web dashboard:** `dashboard/index.html`; download it and open it in any browser
- **Presentation:** [presentation/bank_complaints_story.pptx](presentation/bank_complaints_story.pptx)
- **Full analysis:** [notebooks/01_bank_complaints_analysis.ipynb](notebooks/01_bank_complaints_analysis.ipynb)

## Main findings
- **Home finance:** Barclays UK upheld 73.1% of the complaints it closed, against 59.2% for seven other large high-street bank firms combined. It ranks first of those eight, and fourth among all 28 firms that closed at least 500 home finance complaints.
- **Everyday banking:** 92% of everything Barclays UK upheld, but the fewest complaints per 1,000 accounts of the eight.
- **Recommendation:** review a sample of upheld home finance complaints to find the root causes, and review repeat causes in everyday banking separately.

![Upheld rate by bank](outputs/upheld_rate_by_bank.png)

This data shows where to look, not why things went wrong. The notebook lists the other limits.

## How the firms were chosen
The comparison covers eight UK bank firms that:
- reported for January to June 2026
- closed at least 15,000 banking complaints
- closed at least 100 home finance complaints

The two size limits were set after a first look at the data, so the notebook also tests the result against a wider list of lenders.

The FCA publishes figures for each legal firm, not each banking group. Lloyds and Bank of Scotland share a parent group, as do NatWest and RBS, so the eight firms come from six groups.

**Nationwide is left out because its reporting period differs** (October 2025 to March 2026). Its home finance upheld rate was 56.4%, so including it would not change Barclays UK's position as the highest.

## Tools
Python (pandas, SciPy, Matplotlib) and SQL (SQLite), in a Jupyter notebook, and Tableau Public. The web dashboard is a single HTML page.

## How it was made
I chose the question, explored the data, built the Tableau dashboard and directed the analysis. I used AI assistance for the notebook code, web dashboard and slides.

## Run it
The [FCA firm-level data for 2026 H1](https://www.fca.org.uk/publication/data/firm-level-complaints-data-2026-h1.xlsx) is already in `data/raw/fca/`.
1. Run `pip install -r requirements.txt`.
2. Open the notebook and choose **Restart & Run All**.

## Planned next
- Add earlier FCA releases, to see whether the home finance gap lasts.
- Read and label Financial Ombudsman scam decisions, using the [labelling guide](docs/labelling_guide.md). Not started.

Contains FCA data, reused under the Open Government Licence v3.0. [All sources and rules](docs/data_sources.md).
