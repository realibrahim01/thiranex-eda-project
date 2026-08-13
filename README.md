# Netflix Movies and TV Shows — Exploratory Data Analysis

## Thiranex Internship — Task 3

### Project Overview

This project performs an exploratory data analysis of the Netflix Movies and TV Shows dataset to identify patterns, trends, relationships, and important characteristics of the platform's catalog.

## Objectives

- Understand the structure and quality of the dataset
- Analyze content types
- Identify release and catalog-addition trends
- Study ratings and audience categories
- Analyze countries and genres
- Examine movie-duration distributions
- Explore relationships between categorical and numerical variables
- Identify important patterns and influencing factors
- Communicate findings through visualizations

## Technologies Used

- Python 3.11
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset

The analysis uses a Netflix Movies and TV Shows dataset containing 8,809 records.

The meaningful fields include:

- `show_id`
- `type`
- `title`
- `director`
- `cast`
- `country`
- `date_added`
- `release_year`
- `rating`
- `duration`
- `listed_in`
- `description`

## Data Preparation

The raw file contained several completely empty export columns, which were removed during notebook preprocessing.

The file also required Latin-1 encoding when loaded into Pandas.

No duplicate records were found.

Missing metadata was retained where appropriate because the purpose of this project was exploratory analysis rather than aggressive data imputation.

## Key Findings

- Movies represent approximately 69.6% of the catalog.
- TV Shows represent approximately 30.4%.
- 2019 was the peak year for titles added in the available records, with 1,999 additions.
- International content is highly represented among both Movies and TV Shows.
- The United States is the largest country contributor, followed by India and the United Kingdom.
- TV-MA is the most common content rating.
- International Movies, Dramas, and Comedies are prominent movie categories.
- International TV Shows, TV Dramas, and TV Comedies are prominent TV categories.
- The median movie duration is 98 minutes and the mean is approximately 99.6 minutes.
- Metadata completeness varies substantially across fields such as director, cast, and country.

## Visualizations

The project includes visualizations for:

- Content type distribution
- Release-year distribution
- Titles added by year
- Titles added by content type
- Rating distribution
- Rating by content type
- Top countries
- Top genres
- Numerical correlation
- Missing values
- Movie duration distribution
- Movie duration by rating
- EDA summary dashboard

## Project Structure

```text
thiranex-eda-project/
│
├── data/
│   ├── raw/
│   │   └── netflix_titles.csv
│   └── processed/
│       └── netflix_cleaned.csv
│
├── notebooks/
│   └── netflix_eda.ipynb
│
├── visualizations/
│   └── *.png
│
├── README.md
├── requirements.txt
└── .gitignore