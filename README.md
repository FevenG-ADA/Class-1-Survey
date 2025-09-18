# Class 1 Survey Data Analysis
## Project Description
This repository includes the Class 1 survey dataset and R markdown code used
to analyze it. The project is part of an exercise to practice working with
real-world data in R markdown.
## Dataset Description
The dataset was collected from students enrolled in the Advanced Data Analysis (ADA) course 
during Fall 2025. It contains responses from 58 participating students in the class survey.
The dataset includes demographic information, academic details, and personal preference questions.
## Files Included
- `class1_survey.csv`: Cleaned version of the Class 1 survey dataset
- `analysis_code.Rmd`: R script used to summarize and visualize the data
- `README.md`: This file
## What the Code Does
- Reads in the survey dataset
- Determines the number of observations (rows) and variables (columns) in the dataset
- Renames the column variables to shorter, descriptive variable names
- Identifies and counts the data types of each variable (character, numeric, integer, etc.)
- Cleans and standardizes the bday (birth day) and bmonth (birth month) variables into numeric format, handling text or irregular entries
- Creates a new variable bseason to categorize each respondent’s birth month into a season and generates cross-tabulations by month and season 
- Analyzes the fav_season variable to answer the question: “What percentage of classmates chose each season as their favorite?”
## How to Run the Code
1. Download or clone this repository to your computer
2. Open `analysis_code.Rmd` in RStudio
3. Make sure your working directory is set to the folder where the files are
saved
4. Run the script
## Author
- Name: Feven Gebrekidan
- Course: Advanced Data Analysis
- Date: September 2025
