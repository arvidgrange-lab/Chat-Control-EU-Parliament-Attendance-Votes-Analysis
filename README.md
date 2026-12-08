# EU Parliament Voting Analysis

Analysis of European Parliament plenary sessions and votes, using data from the [EP Open Data API](https://data.europarl.europa.eu/).

## Contents

- Jupyter notebooks for the data pipeline and analysis.
- raw plenary meeting data from the API, one file per year.
- raw decisions and vote results per plenary sitting, 2023 onwards.
- cleaned CSVs of meetings and votes, plus lobby meeting CSVs for big tech companies.
- charts on attendance and absolute-majority votes.

### Description of the analysis of votes reaching absolute majority numbers

- For the analysis of the prevalence of regular votes reaching absolute majority numbers (361), several ways of analysis was tried.

- First ALL votes were analyzed, yielding this result:
On Thursdays: 1535 of 4102 (37.4%) reached an absolute majority in favor
On Tuesdays: 964 of 2126 (45.3%) reached an absolute majority in favor
On Wednesdays: 1619 of 4676 (34.6%) reached an absolute majority in favor

While this matches the pattern of Thursdays scoring lower than Tuesdays, as expected, Thursdays scored higher than Wednesdays. A preliminary analysis I had done earlier had gotten much higher rates.
So I I decided to look at the first and last votes of an item only, as they would be more probable to be votes on adopting or rejecting laws, rather than amendments etc. I considered this a more representative pool of votes to analyze, in regards to the subject.
This yielded similar results, with the result from the analysis of last agenda votes being those that are published in the article (https://arvidgrange.substack.com/publish/post/228254384). I also did a semantic filtering of procedures (def classify(s):), in order to filter out most votes that were not adopting or rejecting legislation, as well as checking if the filtering of first and last votes really preserve mainly the votes on adopting or rejecting. These methods further supported the validity of the analysis.
