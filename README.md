# AI & Data Science: Zoopla Real Estate Analysis System

This repository contains the end-to-end system developed for scraping, processing, and analyzing real estate data from Zoopla (UK). The project is divided into specialized modules handling data collection and data science analysis.

## System Overview

The architecture is composed of two primary components located in this directory:

### 1. Zoopla Crawler Extension (`/zoopla_extension`)
A custom Google Chrome Extension engineered to scrape property data directly from the user's browser profile, successfully avoiding bot detection mechanisms.
- **Key Features:**
  - Extracts individual property details or runs bulk scrapes across search result pages.
  - Supports parallel multi-tab crawling for different cities simultaneously.
  - Stores data locally using IndexedDB with options to export directly to CSV.
  - Seamlessly integrates with a custom Backend API to automatically push extracted records to a PostgreSQL database.
- **Technologies:** JavaScript, HTML, CSS, Chrome Extensions API.

### 2. Data Analysis & Modeling (`/zoopla_analysis`)
The data science core of the project, featuring the main coursework notebook. This module consumes the scraped data to perform deep exploratory data analysis (EDA) and predictive modeling.
- **Key Features:**
  - **Data Preprocessing:** Handles missing values, outliers, and normalizes scraped text data using Pandas.
  - **Exploratory Data Analysis (EDA):** Visualizes property distributions, price correlations, and location-based trends.
  - **Statistical Summaries:** Generates comprehensive summary statistics and heatmaps for numerical and categorical features.
  - **Machine Learning Models:** Implements predictive modeling to forecast real estate prices based on features like bedrooms, area, and EPC ratings.
- **Technologies:** Python, Jupyter Notebook, Pandas, Scikit-Learn, Matplotlib, Seaborn.

## How the Components Interact

1. **Data Collection:** The user navigates Zoopla via Chrome. The `zoopla_extension` automatically extracts property details (Price, Address, Beds, Area Sqft, EPC Rating, Description, etc.).
2. **Data Storage:** The scraped data is either exported directly as a CSV file (`london_cleaned.csv`) or pushed to the backend database.
3. **Data Science Pipeline:** The Jupyter Notebook in `zoopla_analysis` loads the dataset, runs preprocessing pipelines, visualizes data quality/completeness, and builds machine learning models to analyze the housing market.

## Setup Instructions

Please refer to the individual `README.md` files within each submodule for specific setup and installation instructions:
- [Zoopla Extension Setup Guide](zoopla_extension/README.md)
