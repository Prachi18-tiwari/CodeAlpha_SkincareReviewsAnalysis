# CodeAlpha Skincare Reviews Analysis

This project explores customer reviews of skincare products. It examines rating patterns, review length, and ratings by skin type, then builds a text-classification baseline to predict positive, neutral, and negative sentiment from review text.

## CodeAlpha internship task alignment

This project is structured to demonstrate three tasks from the CodeAlpha Data Analytics brief:

| CodeAlpha task | Project work |
| --- | --- |
| Task 2 — Exploratory Data Analysis | Inspect data quality and missing values; analyze ratings, review length, and skin-type groups; test rating differences with Kruskal-Wallis and flag review-length outliers using IQR. |
| Task 3 — Data Visualization | Use Matplotlib and Seaborn charts to communicate rating distributions and group comparisons. |
| Task 4 — Sentiment Analysis | Classify review text as positive, neutral, or negative with TF-IDF and logistic regression, then evaluate the model. |

The skincare product collection notebook is supplementary; the three tasks claimed above are EDA, visualization, and sentiment analysis.

The public GitHub repository is named `CodeAlpha_SkincareReviewsAnalysis`, following the required `CodeAlpha_ProjectName` format.

## Project contents

- `eda.ipynb` — project index linking to the three CodeAlpha task notebooks.
- `Task_2_EDA/task_2_eda.ipynb` — data structure, quality checks, descriptive statistics, and EDA findings.
- `Task_3_Data_Visualization/task_3_visualization.ipynb` — rating, skin-type, and review-length charts.
- `Task_4_Sentiment_Analysis/task_4_sentiment_analysis.ipynb` — text preparation, classification, and model evaluation.
- `01_scraping.ipynb` — supplementary Open Beauty Facts serum API example; it is not one of the three tasks claimed above.
- `requirements.txt` — Python packages used by the notebooks.

The CSV datasets are intentionally not included in this repository. They may contain extensive review text and author identifiers, and the large review file is not appropriate to commit to GitHub.

## Data setup

For the task notebooks, place the review dataset you are authorized to use in the project root:

- `reviews_0-250.csv`

The task notebooks read this file from either the repository root or the task notebook's parent folder. `product_info.csv` is not currently used by these notebooks. Add the original review dataset source and license here before submitting. Do not upload raw review data unless you have confirmed its license and permission to redistribute it.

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

4. Open `eda.ipynb` for the project index, then open a task notebook after placing the required CSV file in the project root.

The supplementary data collection notebook makes an HTTP request to Open Beauty Facts and requires an internet connection.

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
- Include the original dataset source and license in this README.
- Record a short video explaining the three tasks, key findings, and model limitations; post it on LinkedIn with the repository link and tag `@CodeAlpha`.
- Submit the completed work using the form shared by the internship coordinator.
