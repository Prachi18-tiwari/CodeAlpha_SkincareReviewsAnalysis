# CodeAlpha Skincare Reviews Analysis

This project explores customer reviews of skincare products. It examines rating patterns, review length, and ratings by skin type, then builds a text-classification baseline to predict positive, neutral, and negative sentiment from review text.

## CodeAlpha internship task alignment

This project is structured to demonstrate three tasks from the CodeAlpha Data Analytics brief:

| CodeAlpha task | Project work |
| --- | --- |
| Task 2 — Exploratory Data Analysis | Inspect data quality and missing values; analyze ratings, review length, and ratings by skin type. |
| Task 3 — Data Visualization | Use Matplotlib and Seaborn charts to communicate rating distributions and group comparisons. |
| Task 4 — Sentiment Analysis | Classify review text as positive, neutral, or negative with TF-IDF and logistic regression, then evaluate the model. |

The scraping notebook is supplementary, not one of the three tasks claimed above: it includes a Books to Scrape demo unrelated to skincare and an Open Beauty Facts API request that retrieves one page of serum results. Do not present the book scrape as skincare analysis.

The brief requires a repository named `CodeAlpha_ProjectName`. A suitable name for this project is `CodeAlpha_SkincareReviewsAnalysis`; rename the GitHub repository to this pattern before submitting if required by your coordinator.

## Project contents

- `eda.ipynb` — review exploration, visualizations, text preparation, and sentiment model.
- `01_scraping.ipynb` — examples of collecting book data from Books to Scrape and serum product data from Open Beauty Facts.
- `requirements.txt` — Python packages used by the notebooks.

The CSV datasets are intentionally not included in this repository. They may contain extensive review text and author identifiers, and the large review file is not appropriate to commit to GitHub.

## Data setup

For the core EDA and sentiment tasks, place the datasets you are authorized to use in the project root using these filenames:

- `reviews_0-250.csv`
- `product_info.csv`

The EDA notebook currently loads `reviews_0-250.csv` and `product_info.csv`. Add the original dataset source and license here before submitting. Do not upload raw review data unless you have confirmed its license and permission to redistribute it.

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

4. Open `eda.ipynb` after placing the required CSV files in the project root.

The supplementary scraping notebook makes HTTP requests to public demo/data services and requires an internet connection.

## Current findings

The review analysis contains 602,130 original records. After removing reviews without text, approximately 601,131 reviews remain. About 64.6% of the original ratings are five stars, and the rating-derived sentiment labels are approximately 82.4% positive, 10.3% negative, and 7.3% neutral.

The exploratory analysis found an average review length of about 59 words. Average ratings by the available skin-type groups are close to 4.3, with only small differences.

A TF-IDF and logistic-regression baseline achieved 85% overall accuracy on the held-out test set. It performed best on positive reviews; neutral reviews were harder to distinguish. These results should be interpreted with the class imbalance and rating-derived labels in mind.

## Limitations

- Sentiment labels are derived from star ratings rather than manually annotated review meaning.
- Most examples are positive, so overall accuracy does not tell the whole story.
- Some demographic fields have missing values, and the dataset may not represent all customers or brands.
- Model performance is a baseline and should not be treated as a production-ready recommendation or moderation system.

## CodeAlpha submission checklist

- Confirm the GitHub repository name follows `CodeAlpha_ProjectName`.
- Include the original dataset source and license in this README.
- Record a short video explaining the three tasks, key findings, and model limitations; post it on LinkedIn with the repository link and tag `@CodeAlpha`.
- Submit the completed work using the form shared by the internship coordinator.
