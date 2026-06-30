# PolitiPulse

**Public Policy and Opinion Cell (PPOC), IIT Kanpur** · May 2026 – Present

A real-time public sentiment analysis system that converts citizen feedback into actionable policy intelligence for policymakers.

## Overview

PolitiPulse helps policymakers understand public opinion on policies by analyzing citizen feedback at scale. Instead of relying on manual review of comments, surveys, and social posts, the system automatically scores sentiment and surfaces friction points between public opinion and specific policy clauses.

## Features

- **Zero-training sentiment pipeline** – combines web-scraped citizen feedback with VADER (Valence Aware Dictionary and sEntiment Reasoner) for sentiment scoring, requiring no model training or labeled data.
- **Policy Approval Index** – aggregates sentiment scores into a single, interpretable metric tracked over time.
- **Interactive Streamlit dashboard** – visualizes sentiment trends, approval index movement, and feedback volume for policymakers.
- **Clause-level sentiment mapping** – maps sentiment trends against individual policy clauses to identify friction points and generate actionable recommendations.

## Tech Stack

- **Data collection:** Web scraping (Python)
- **Sentiment analysis:** VADER (NLTK)
- **Dashboard:** Streamlit
- **Language:** Python

## How It Works

1. **Data Collection** – Scrapes citizen feedback (comments, posts, articles) related to a given policy.
2. **Sentiment Scoring** – Runs VADER sentiment analysis on collected text to assign positive/negative/neutral scores without requiring any training data.
3. **Policy Approval Index** – Aggregates scores into a single index representing overall public approval.
4. **Clause Mapping** – Cross-references sentiment trends with specific policy clauses to flag points of friction.
5. **Visualization** – Renders all of the above on an interactive Streamlit dashboard for policymakers to explore.

## Project Status

Actively under development as part of the Public Policy and Opinion Cell (PPOC), IIT Kanpur.

## Author

Mayank Raj, IIT Kanpur
