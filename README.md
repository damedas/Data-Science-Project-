# DBLP Venue Analysis (COSC 3337, Group 24)

| Team member | UH ID | Tasks |
|---|---|---|
| William Mensah | 2098061 | Exploratory data analysis, clustering |
| Denzel Maldonado | 2407616 | Data preprocessing, regular classification |
| Angel Garcia | 2502050 | Anomaly detection |

## Dataset

The DBLP dataset (v10) is not included. Download it from the course page, unzip it, and put the four JSON files in a
`data/` folder at the top of the project:

```
data/
├── dblp-ref-0.json
├── dblp-ref-1.json
├── dblp-ref-2.json
└── dblp-ref-3.json
```

## Setup

Python 3.10 or newer.

```
pip install -r requirements.txt
```

## Notebooks

Run each notebook from top to bottom. All random steps use `random_state=42`, so the results in the report can be reproduced.

| Notebook | Owner | What it does | Run time |
|---|---|---|---|
| `01_preprocessing.ipynb` | Denzel | Data quality checks (missing values, duplicates), cleaning, text cleaning, selects 15 venues, saves `intermediate/classification_papers.json` | ~1 min |
| `02_venue_classification.ipynb` | Denzel | Classifies papers and authors into the 15 venues with TF-IDF features and 5 models; cross-validation, test results, confusion matrices, predictive keywords, case studies | ~25 min |
| `03_preprocessing_all_venues.ipynb` | William | Same cleaning as 01, but keeps all venues with at least 1,000 papers. Saves a summary table (citations, authors, references), a sample of 500 papers per venue, and a sample of authors with their papers | a few minutes (reads the raw files three times) |
| `04_eda.ipynb` | William | Data quality by decade, papers per venue and year, common words per venue, TF-IDF terms per venue, terms and citations over time, authors per venue and whether keyword bias comes from a few authors | a few minutes |
| `05_clustering.ipynb` | William | Average TF-IDF features for venues and authors, SVD, scaling comparison (none, z-score, min-max), K-Means with silhouette, hierarchical clustering, cluster interpretation, author venue fractions | a few minutes |
| `06_anomaly_detection.ipynb` | Angel (draft by William) | Citation outliers (IQR and z-score on log citations, within venue and 5-year period), papers that do not fit their venue (distance to the venue's average TF-IDF vector), Isolation Forest, and a manual check sheet (`results/anom_manual_check.csv`) | about 1 min plus about 1 min to read titles from the raw files |

`02_venue_classification.ipynb` needs the output of `01_preprocessing.ipynb`, so run 01 first. Most of the run time in 02 is the Decision Tree and Random Forest
cross-validation. `04_eda.ipynb` and
`05_clustering.ipynb` need the output of `03_preprocessing_all_venues.ipynb`. `04_eda.ipynb` also shows the data quality tables
saved by 01 if you ran it. `06_anomaly_detection.ipynb` also needs the output of 03 (`paper_summary.csv.gz` and `venue_papers.json`) and the raw files in `data/`
(only to read paper titles). After running it, fill in the `judgment` column of `results/anom_manual_check.csv` and run the last cell.

Run times for 03 to 05 are estimates, not measured on the real files. 06 was run on the real output of 03 (without the raw files) in under a minute.

## Anomaly detection (`06_anomaly_detection.ipynb`)

There are no labels for "anomaly", so the notebook flags papers with three methods and checks a sample of them by hand.
It needs `intermediate/paper_summary.csv.gz` and `intermediate/venue_papers.json` from `03_preprocessing_all_venues.ipynb`,
and the raw files in `data/` (only to read the titles of the papers it shows).

| Method | What it flags | Settings (constants at the top of the notebook) |
|---|---|---|
| Citation outliers | Papers with many more citations than other papers of the same venue and 5-year period. Two rules: IQR (above Q3 + 1.5 x IQR) and z-score of log(1 + citations) above 3. Only the high side is flagged. | `PERIOD_YEARS = 5`, `MIN_GROUP = 30` (smaller venue-periods are not scored), `MIN_CITATIONS = 10`, `Z_CUTOFF = 3`, `IQR_K = 1.5` |
| Papers that do not fit their venue | Papers whose TF-IDF vector is far from the average vector of their venue (cosine similarity, the paper is left out of its own venue's average). The IQR rule is applied to log(similarity) inside each venue, because the raw distances are all close to 1. Only papers with an abstract are flagged. Each flagged paper also gets its closest other venue as a hint. | same TF-IDF as notebook 05 (`stop_words="english"`, 5,000 words), `IQR_K = 1.5` |
| Isolation Forest | Papers that are unusual in four values together: citation z-score, number of authors, number of references, and the distance score above. | 200 trees, `IF_CONTAMINATION = 0.01`, `random_state=42` |

**Manual check.** The notebook writes `results/anom_manual_check.csv`: 10 random papers for each flag type and 10 unflagged papers for comparison,
with title, venue, year, citations, and the start of the abstract. Fill in the `judgment` column (`real anomaly`, `metadata error`,
`interdisciplinary`, or `not an anomaly`) and a short note, save the file, and run the last cell to get the summary table
(`results/anom_manual_check_summary.csv`). The notebook never overwrites the sheet once it exists, so the judgments are safe;
delete the file to draw a new sample.

**Outputs.** Figures in `figures/`: `anom_citation_flags.png`, `anom_venue_distance.png`, `anom_isolation_forest.png`.
Tables in `results/`: `anom_citation_flag_counts.csv`, `anom_top_cited.csv`, `anom_venue_distance_by_venue.csv`,
`anom_venue_distance_flags.csv`, `anom_isolation_forest_flags.csv`, `anom_method_overlap.csv`, `anom_manual_check.csv`,
`anom_manual_check_summary.csv`.

## Output folders

These are created by the notebooks:

- `intermediate/`: cleaned data made by 01 and 03. Not in the repo or the final zip.
- `figures/`: every figure used in the report.
- `results/`: every result table used in the report, as CSV.

## Preprocessing used by the classification notebooks

1. Combine the 4 files (3,079,007 papers).
2. Remove duplicate IDs and papers missing a title, venue, or year.
3. Remove duplicate papers with the same title, venue, and year.
4. Lowercase venue names and collapse extra spaces. Remove arXiv venues.
5. Keep the 15 selected venues (106,042 papers after text cleaning).
6. Text = title + abstract (title only if there is no abstract), lowercased, punctuation and numbers removed.
7. TF-IDF with `TfidfVectorizer(stop_words="english", max_features=5000)`, fit on training data only.

5. Keep the 15 selected venues (106,042 papers after text cleaning).
6. Text = title + abstract (title only if there is no abstract), lowercased, punctuation and numbers removed.
7. TF-IDF with `TfidfVectorizer(stop_words="english", max_features=5000)`, fit on training data only.
lowercased, punctuation and numbers removed.
7. TF-IDF with `TfidfVectorizer(stop_words="english", max_features=5000)`, fit on training data only.
