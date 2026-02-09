# Sentiment Analysis For Brands

## Overview
This project analyzes customer reviews from the Google Play Store for the Rapido ride-hailing application (com.rapido.passenger) to identify satisfaction patterns, recurring issues, and overall perception of the service. 
By classifying reviews as positive, negative, or neutral, the analysis helps businesses detect product strengths, uncover recurring issues, and make data-driven improvements to user experience.

## Dataset
Reviews were programmatically collected using the Google Play Scraper API, ensuring access to real-world, user-generated feedback.

Dataset Characteristics:
~1,000 English-language reviews
Extracted fields: review text, rating, and timestamp
Data source: Google Play Store

- Key features- 

Review Text: Qualitative feedback capturing user experiences and service expectations.
Rating (1–5): Quantitative measure of customer satisfaction.
Review Date: Enables temporal analysis of sentiment trends.
The combination of textual and numerical data makes the dataset well-suited for sentiment modeling and behavioral analysis.

## Tools & Technologies

Python
Pandas (data manipulation)
NLTK VADER (rule-based sentiment analysis)
Google Play Scraper
Matplotlib (visualization)

## Methodology

1. Data Collection

Reviews were retrieved using the google-play-scraper library, allowing automated extraction of large-scale customer feedback directly from the Play Store.

2. Data Preparation

Selected relevant columns: review text, rating, and date
Renamed fields for clarity (content → text, score → rating)
Checked for null values
Standardized text by converting to lowercase
This preprocessing ensured consistency for downstream analysis.

3. Sentiment Scoring

Sentiment scores were generated using VADER (Valence Aware Dictionary and Sentiment Reasoner), a lexicon-based model optimized for social text.

Each review received a compound polarity score ranging from -1 (negative) to +1 (positive).

4. Sentiment Classification

Reviews were categorized using standard thresholds:

Score Range	Label
≥ 0.05	Positive
≤ -0.05	Negative
Otherwise	Neutral

To validate textual sentiment, ratings were also grouped into sentiment categories and compared against model predictions.

5. Visualization

A pie chart was created to illustrate overall sentiment distribution, enabling quick interpretation of customer perception.

## Key Insights

The majority of reviews were positive, indicating strong overall satisfaction with the Rapido platform.

Negative reviews frequently referenced service reliability and operational friction points.

Alignment between rating-based sentiment and text-based sentiment suggested high dataset consistency.

These findings demonstrate how user-generated data can inform product strategy and prioritize experience improvements.


## Limitations & Next Steps

VADER may struggle with sarcasm, contextual nuance, or mixed sentiment.

The dataset reflects only English-language reviews, which may not represent the entire user base.

Lexicon-based models lack the contextual depth of transformer-based approaches.

Future work could include fine-tuning a machine learning model for higher accuracy.

## Business Impact

Organizations can leverage sentiment analysis to:
Detect emerging customer issues early
Evaluate the impact of product updates
Improve service quality
Guide data-driven product decisions

This workflow demonstrates a scalable approach to transforming unstructured feedback into actionable intelligence.

## Documentation Goal

This document demonstrates the ability to translate a data workflow into clear, user-focused technical documentation.