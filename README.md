# EU Parliament Voting Analysis

Analysis of European Parliament plenary sessions and votes, using data from the [EP Open Data API](https://data.europarl.europa.eu/).

## Contents

- `notebooks/`: Jupyter notebooks for the data pipeline and analysis, numbered in run order. The `NEW_` notebooks are the up-to-date, cleaned up versions of the older notebooks, which I created when first starting to look into this.
- `new_pipeline_raw_meetings_jsons/`: raw plenary meeting data from the API, one file per year.
- `new_pipeline_raw_votes_jsons/`: raw decisions and vote results per plenary sitting, 2023 onwards.
- `spreadsheets/`: cleaned CSVs of meetings and votes, plus lobby meeting CSVs for big tech companies.
- `graph_*.html`: charts on attendance and absolute-majority votes.

### Description of the analysis of votes reaching absolute majority numbers

- For the analysis of the prevalence of regular votes reaching absolute majority numbers (361), several ways of analysis was tried.

- First ALL votes were analyzed, yielding this result:
On Thursdays: 1535 of 4102 (37.4%) reached an absolute majority in favor
On Tuesdays: 964 of 2126 (45.3%) reached an absolute majority in favor
On Wednesdays: 1619 of 4676 (34.6%) reached an absolute majority in favor

While this shows a similar pattern, although Thursdays scoring higher than Wednesdays, it did not match results from a preliminary analysis I had done.

I decided to look at the first and last votes of an item only, as they would be more probable to be votes on adopting or rejecting laws, rather than amendments etc. I considered this a more representative pool of votes to analyze.

This yielded similar results, with the result from the analysis of last agenda votes being those that are published in the article (https://arvidgrange.substack.com/publish/post/228254384). I also did a semantic filtering of procedures (def classify(s):), in order to filter out most votes that were not adopting or rejecting legislation, as well as checking if the filtering of first and last votes really preserve mainly the votes on adopting or rejecting. These methods further supported the validity of the analysis.
