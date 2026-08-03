# Reproducibility in Machine-Learning research in engineering: Practices, Barriers, and policy preferences

## Overview

This repository accompanies the paper *Reproducibility in Machine-Learning Research in
Engineering: Practices, Barriers, and Policy Preferences*. It holds the anonymized
respondent-level data and the code for every analysis and figure in the manuscript.

## Repository structure

```
├── data/
│   ├── survey_raw.csv            # eligible respondents (n = 755)
│   └── survey_clean.csv          # analytical sample (n = 588)
├── notebooks/
│   ├── 00_search_queries.ipynb   # Scopus queries used to find participants
│   ├── 01_data_cleaning.ipynb    # 755 -> 588
│   └── 02_analysis.ipynb         # results and figures
├── figures/                      # written by notebook 02
└── requirements.txt
```

## Data

One row per respondent, in randomized order. The column headers are the survey
questions, the answers are the original labels ("Never" … "Very often").

`survey_raw.csv` holds everyone who confirmed authorship of an ML paper in an
engineering discipline and got past the landing page. `survey_clean.csv` holds the
respondents analysed in the paper.

## Requirements

Package versions used for the analyses are listed in `requirements.txt`.

## Analysis

Both notebooks read the data files in `data/`, so either one runs on its own.

**01_data_cleaning** keeps the complete responses (755 → 604), then drops the
respondents meeting one of the four response-quality criteria (604 → 588).

**02_analysis** produces the response frequencies, the comparison of Computer Science
with engineering respondents, and the figures:

| Manuscript | File |
| --- | --- |
| Fig 1 | `career_by_field_total.pdf` |
| Fig 2 | `repro_attempt_perc.pdf` |
| Fig 3 | `repro_scenarios_perc.pdf` |
| Fig 4 | `reuse_frequency_perc.pdf` |
| Fig 5 | `reuse_barriers_perc.pdf` |
| Fig 6 | `share_frequency_perc.pdf` |
| Fig 7 | `share_barriers_perc.pdf` |
| Fig 8 | `institutional_support_perc.pdf` |

## Citation

tbu

## License

MIT
