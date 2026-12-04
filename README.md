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
| `04_eda.ipynb` | William,Angel | Data quality by decade, papers per venue and year, common words per venue, TF-IDF terms per venue, terms and citations over time, authors per venue and whether keyword bias comes from a few authors | a few minutes |
| `05_clustering.ipynb` | William | Average TF-IDF features for venues and authors, SVD, scaling comparison (none, z-score, min-max), K-Means with silhouette, hierarchical clustering, cluster interpretation, author venue fractions | a few minutes |

`02_venue_classification.ipynb` needs the output of `01_preprocessing.ipynb`, so run 01 first. Most of the run time in 02 is the Decision Tree and Random Forest
cross-validation. `04_eda.ipynb` and
`05_clustering.ipynb` need the output of `03_preprocessing_all_venues.ipynb`. `04_eda.ipynb` also shows the data quality tables
saved by 01 if you ran it. The anomaly detection can reuse `intermediate/paper_summary.csv.gz` (citations, authors, and
references of every paper) and `intermediate/venue_papers.json` (text and authors of the sampled papers).

Run times for 03 to 05 are estimates; they were tested on a small synthetic copy of the data, not on the real files.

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
lowercased, punctuation and numbers removed.
7. TF-IDF with `TfidfVectorizer(stop_words="english", max_features=5000)`, fit on training data only.
