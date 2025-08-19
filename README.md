# 📊 Netflix Movies & TV Shows EDA

## 📌 Project Overview
This project explores the **Netflix Movies and TV Shows dataset** to uncover insights about content trends, genres, release years, ratings, and other factors.  
The goal is to practice **data cleaning, wrangling, visualization, and exploratory data analysis (EDA)**.

---

## 📂 Dataset
- Source: [Netflix Movies and TV Shows dataset (Kaggle)](https://www.kaggle.com/shivamb/netflix-shows)
- Size: ~8800 records
- Columns: Title, Type, Director, Cast, Country, Date Added, Release Year, Rating, Duration, Genre, Description

---

## 🔍 Analysis Performed
- Data Cleaning: handling missing values, converting dates, extracting year/month  
- Content Distribution: Movies vs TV Shows  
- Yearly Trend: Titles added by year  
- Country Analysis: Top countries producing Netflix content  
- Ratings Analysis: Content rating distribution  
- Duration Analysis: Most common movie durations and TV show seasons

---

## 📈 Key Findings
- 📺 Netflix has **more movies (~70%) than TV shows (~30%)**.  
- 📅 The number of titles grew rapidly after **2015**, peaking around 2019.  
- 🌍 The **United States** dominates the content library, followed by India and the UK.  
- 🔞 The most common rating is **TV-MA**, indicating a majority of mature content.  
- 🎬 Most movies are **90 minutes long**, and most TV shows have **1–2 seasons**.  

---

## 🛠️ Tech Stack
- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn

---

## Project Motivation
I chose this dataset because Netflix is widely recognized, making the analysis relatable and impactful. 
It also helps practice real-world skills in cleaning messy datasets and visual storytelling.

---

## Future Work
- Use NLP on show descriptions to cluster genres.
- Predict which type of content Netflix is more likely to add.

---

## 📌 How to Run
1. Clone this repo:
   ```bash
   git clone git@github.com:SayamAggarwal/Netflix-EDA.git
   
2. Open the Netflix_EDA.ipynb notebook in Jupyter/Colab.

3. Run all cells to reproduce the analysis.
