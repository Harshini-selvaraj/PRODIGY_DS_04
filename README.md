# Social Media Sentiment Analysis

## Project Overview
This project aims to analyze and visualize sentiment patterns in social media data, specifically Twitter tweets, to understand public opinion and attitudes towards various topics and brands. The analysis utilizes the VADER (Valence Aware Dictionary and sEntiment Reasoner) sentiment analysis tool from the NLTK library to classify tweets as Positive, Negative, or Neutral.

## Dataset
The analysis uses the `twitter_training (1).csv` dataset. The dataset contains the following columns:
- `id`: Unique identifier for each tweet.
- `entity`: The brand or topic associated with the tweet.
- `sentiment`: Original sentiment label (e.g., Positive, Negative, Neutral, Irrelevant).
- `tweet_text`: The content of the tweet.

## Methodology

### 1. Data Loading and Cleaning
- The dataset was loaded into a pandas DataFrame, explicitly defining column names: `id`, `entity`, `sentiment`, `tweet_text`.
- Rows with missing `tweet_text` were dropped to ensure data quality for sentiment analysis.

### 2. Sentiment Analysis (VADER)
- **Preprocessing:** Each tweet's text underwent a series of preprocessing steps:
    - Lowercasing.
    - Removal of mentions (`@username`).
    - Removal of hashtags (`#`).
    - Removal of retweet indicators (`RT`).
    - Removal of hyperlinks (`http://...`).
    - Removal of punctuation and numbers.
- **VADER Application:** The VADER sentiment lexicon was used to assign a compound sentiment score to each preprocessed tweet. Based on this score, tweets were classified into 'Positive' (compound >= 0.05), 'Negative' (compound <= -0.05), or 'Neutral' (-0.05 < compound < 0.05).
- New columns `preprocessed_text` and `vader_sentiment` were added to the DataFrame.

### 3. Sentiment Distribution Comparison
- The distribution of sentiments as classified by VADER was compared against the original sentiment labels provided in the dataset.
- Bar charts were generated to visually represent both distributions, highlighting differences and the presence of an 'Irrelevant' category in the original data.

### 4. Entity-level Sentiment Analysis
- The distribution of different entities (brands/topics) within the dataset was analyzed and visualized to understand their prevalence.
- Sentiment patterns were then analyzed for each entity, showing the proportion of Positive, Negative, and Neutral tweets associated with them. This was visualized using a stacked bar chart.

## Key Findings
- The dataset provided a balanced distribution across various entities, allowing for meaningful entity-specific analysis.
- VADER sentiment classification showed a higher proportion of 'Positive' tweets compared to the 'Negative' and 'Neutral' categories overall.
- A significant difference was observed between VADER's 'Neutral' classification and the original 'Neutral' and 'Irrelevant' categories, indicating VADER's focus purely on emotional tone.
- Entity-level analysis revealed varying sentiment profiles; for example, some entities like 'Amazon' and 'WorldOfCraft' exhibited generally more positive sentiment, while others like 'johnson&johnson' had a notable negative sentiment component.

## Visualizations
- **Bar Chart: VADER vs. Original Sentiment Distribution:** Compares the overall counts of sentiment categories from both methods.
- **Bar Chart: Distribution of Entities:** Shows the count of tweets for each unique entity.
- **Stacked Bar Chart: Sentiment Distribution Per Entity (VADER):** Illustrates the breakdown of Positive, Neutral, and Negative sentiment for each entity.

## Libraries Used
- `pandas`
- `nltk` (specifically `SentimentIntensityAnalyzer` for VADER)
- `matplotlib`
- `seaborn`

## How to Run
1. Ensure you have Python and the listed libraries installed (`pip install pandas nltk matplotlib seaborn`).
2. Download the `twitter_training (1).csv` dataset and place it in the same directory as the notebook or adjust the file path.
3. Run the notebook cells sequentially.
```
