# CodeAlpha Skincare Reviews Analysis

This project demonstrates all four CodeAlpha Data Analytics tasks using skincare product data: web scraping, exploratory data analysis, visualization, and review sentiment classification. The internship brief requires any two or three tasks, so select the required tasks when submitting.

## CodeAlpha internship task alignment

This project is structured to demonstrate all four tasks from the CodeAlpha Data Analytics brief:

| CodeAlpha task | Project work |
| --- | --- |
| Task 1 — Web Scraping | Use Requests and BeautifulSoup to find and retrieve the Open Beauty Facts serum-search export, then clean selected product fields and save a local dataset. |
| Task 2 — Exploratory Data Analysis | Inspect data quality and missing values; analyze ratings, review length, and skin-type groups; test rating differences with Kruskal-Wallis and flag review-length outliers using IQR. |
| Task 3 — Data Visualization | Use Matplotlib and Seaborn charts to communicate rating distributions and group comparisons. |
| Task 4 — Sentiment Analysis | Classify review text as positive, neutral, or negative with TF-IDF and logistic regression, then evaluate the model. |

The public GitHub repository is named `CodeAlpha_SkincareReviewsAnalysis`, following the required `CodeAlpha_ProjectName` format.

## Project contents

- `eda.ipynb` — project index linking to the four CodeAlpha task notebooks.
- `Task_1_Web_Scraping/task_1_web_scraping.ipynb` — inspects your supplied Open Beauty Facts export and scrapes a serum export from its portal.
- `Task_2_EDA/task_2_eda.ipynb` — data structure, quality checks, descriptive statistics, and EDA findings.
- `Task_3_Data_Visualization/task_3_visualization.ipynb` — rating, skin-type, and review-length charts.
- `Task_4_Sentiment_Analysis/task_4_sentiment_analysis.ipynb` — text preparation, classification, and model evaluation.
- `requirements.txt` — Python packages used by the notebooks.

The CSV datasets are intentionally not included in this repository. They may contain extensive review text and author identifiers, and the large review file is not appropriate to commit to GitHub.

## Data setup

Place the datasets you are authorized to use in the project root:

- `reviews_0-250.csv`
- `openfoodfacts_export.csv` — your supplied Open Beauty Facts portal export; despite its `.csv` extension, it is tab-separated.

Task 1 reads `openfoodfacts_export.csv` as a tab-separated file and then collects a live serum export from the Open Beauty Facts portal. Tasks 2-4 read `reviews_0-250.csv` from the repository root or the task notebook's parent folder. The CSV datasets are intentionally excluded from GitHub; get them from their original sources and add the source URLs and license/attribution details here before submitting. Do not upload review data unless you have confirmed its license and permission to redistribute it.

## Data sources and attribution

- **Open Beauty Facts export and serum scrape:** [Open Beauty Facts](https://world.openbeautyfacts.org/). Its database is published under the [Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/1.0/) and individual contents under the [Database Contents License](https://opendatacommons.org/licenses/dbcl/1.0/). Review the [terms of use](https://world.openbeautyfacts.org/terms-of-use) before redistributing data.
- **Serum scrape:** [Open Beauty Facts serum search](https://world.openbeautyfacts.org/cgi/search.pl?search_terms=serum&search_simple=1&action=process&page_size=100). Its data reuse terms are described in the [Open Beauty Facts terms of use](https://world.openbeautyfacts.org/terms-of-use).
- **Customer reviews:** Add the exact source/download URL and license for `reviews_0-250.csv` here. The original source cannot be determined from the file alone.

## Run locally

1. Install Python 3 and Jupyter.
2. Install project dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Start Jupyter in this folder:

   ```bash
   jupyter notebook
   ```

4. Open `eda.ipynb` for the project index, then open the task notebook you want to run after placing its required CSV file in the project root.

Task 1 requires an internet connection to retrieve the live Open Beauty Facts export. The generated `openbeautyfacts_serums_scraped.csv` stays local and is ignored by Git.

## Current findings

The review analysis contains 602,130 original records. After removing reviews without text, approximately 601,131 reviews remain. About 64.6% of the original ratings are five stars, and the rating-derived sentiment labels are approximately 82.4% positive, 10.3% negative, and 7.3% neutral.

The exploratory analysis found an average review length of about 59 words. Average ratings by the available skin-type groups are close to 4.3. A Kruskal-Wallis test found a statistically detectable difference (p about 0.0088), but its epsilon-squared effect estimate is about 0.00002, which is negligible in practical terms. The 1.5 times IQR upper fence flags long reviews for inspection rather than automatic removal.

A TF-IDF and logistic-regression baseline achieved 85% overall accuracy on the held-out test set. It performed best on positive reviews; neutral reviews were harder to distinguish. These results should be interpreted with the class imbalance and rating-derived labels in mind.

## Limitations

- Sentiment labels are derived from star ratings rather than manually annotated review meaning.
- Most examples are positive, so overall accuracy does not tell the whole story.
- Some demographic fields have missing values, and the dataset may not represent all customers or brands.
- Model performance is a baseline and should not be treated as a production-ready recommendation or moderation system.

## CodeAlpha submission checklist

- The GitHub repository name follows `CodeAlpha_ProjectName`.
- Include the original dataset source and license/attribution in this README.
- Choose any two or three tasks for the internship submission, as directed by the coordinator.
- Record a short video explaining your selected tasks, key findings, and model limitations; post it on LinkedIn with the repository link and tag `@CodeAlpha`.
- Submit the completed work using the form shared by the internship coordinator.
