# Ultra Marathon Analysis (Python)

## Overview
This project analyzes ultra marathon race data using Python, Pandas, Matplotlib, and Seaborn.

The analysis focuses on **50km** and **50mi** races held in the **USA** during **2020**.  
The dataset was cleaned, transformed, and explored to identify patterns in athlete performance, gender differences, age impact, and seasonal trends.

## Dataset
- Source file: `TWO_CENTURIES_OF_UM_RACES.csv`
- Filtered scope:
  - Race lengths: `50km`, `50mi`
  - Year: `2020`
  - Country: `USA`

## Data Cleaning Steps
- Filtered the dataset for 50km and 50mi races only
- Selected races held in the USA in 2020
- Removed `USA` from race names
- Created a new `athlete_age` column using:
  - `2020 - Athlete year of birth`
- Cleaned `Athlete performance` by removing the trailing `h`
- Dropped unnecessary columns
- Removed missing values
- Removed duplicates
- Converted data types for analysis
- Renamed columns for easier use

## Tools Used
- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## Key Questions Explored
- What is the difference in average speed between male and female athletes in 50km and 50mi races?
- Which age groups perform best in 50-mile races?
- Are runners slower in summer compared to winter?
- How does athlete age relate to average speed?

## Key Findings
- Male athletes had higher average speed than female athletes in both 50km and 50mi races
- 50km runners were generally faster than 50mi runners
- Some of the best average speeds in 50mi races appeared in the late 20s to early 30s age range
- Spring had the highest average speed
- Summer had the lowest average speed, indicating slower performance compared to winter

## Visualizations
The project includes:
- Distribution plots for race length
- Gender-based comparisons
- Speed distribution for 50mi races
- Violin plots for race length vs average speed
- Regression plot for athlete age vs average speed
- Seasonal average speed analysis

## Project Files
- `TWO_CENTURIES_OF_UM_RACES.csv`
- Jupyter Notebook / Python analysis file
- Output charts and visualizations
