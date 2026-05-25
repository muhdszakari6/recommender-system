# Task 2 - Recommender System

## Overview

A collaborative filtering recommender system built with Apache Spark's MLlib, trained on Steam (video game platform) user interaction data. The system predicts game recommendations for users based on their play history and purchase behaviour.

## Approach

**Algorithm:** Alternating Least Squares (ALS) — a matrix factorisation technique that decomposes the user-game interaction matrix into latent factor representations for both users and items.

**Filtering type:** Collaborative filtering — recommendations are derived from patterns in other users' behaviour, not game content attributes.

## Dataset

- Source: Steam, an online video game distribution service
- Features per row:
  - User ID (unique member identifier)
  - Game name
  - Behaviour (`play` or `purchase`)
  - Hours played (or a purchase signal)

## Notebook

`Task 2 Recommender System.ipynb` — contains the full pipeline:
1. Exploratory Data Analysis (EDA)
2. Data preprocessing and cleaning
3. ALS model training
4. Model evaluation
5. Game recommendations generation

## Tech Stack

- Apache Spark (PySpark)
- Spark MLlib (ALS)
- Databricks environment
# recommender-system
