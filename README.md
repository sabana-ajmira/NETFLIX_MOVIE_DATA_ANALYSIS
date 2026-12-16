Netflix / Movie Data Analysis (mymoviedb.csv)

📌 Project Overview

This project performs Exploratory Data Analysis (EDA) on a movie dataset (mymoviedb.csv) containing 9,827 records. The goal of this analysis is to clean, preprocess, and categorize movie attributes—such as release dates, popularity, vote averages, and genres—to uncover key trends and answer specific business/analytical questions about movie performance and audience preferences.

📂 Dataset Information

File Name: mymoviedb.csv

Notebook File: movie_data_analysis.ipynb

Total Entries: 9,827 rows (initially)

Original Columns (9):
Release_Date (object/str) – Date the movie was released.
Title (object/str) – Name of the movie.
Overview (object/str) – Brief summary of the movie.
Popularity (float64) – Popularity score of the movie.
Vote_Count (int64) – Total number of votes received.
Vote_Average (float64) – Average user rating score.
Original_Language (object/str) – Language in which the movie was originally produced.
Genre (object/str) – Comma-separated list of genres associated with the movie.
Poster_Url (object/str) – URL link to the movie poster.


🛠️ Data Cleaning & Preprocessing Steps

1. Initial Inspection & Duplicate Check:
Verified data types and non-null counts using df.info().
Checked for duplicate rows using df.duplicated().sum().

3. Column Dropping:
Dropped unnecessary columns (Overview, Original_Language, Poster_Url) that were not required for statistical and genre-based analysis.

5. Date Formatting:
Converted Release_Date into datetime format and extracted only the release Year (e.g., 2021, 2022).

7. Feature Engineering (Categorizing Vote_Average):
Created a custom function categorize_col() using pd.cut() based on descriptive statistical quartiles (min, 25%, 50%, 75%, max).
Transformed numerical Vote_Average scores into 4 distinct categorical labels:
not_popular
below_avg
avg
popular

9. Genre Normalization (Exploding Lists):
Split comma-separated strings in the Genre column into lists and exploded the DataFrame so each row represents a single movie-genre pair for accurate frequency distribution.

📊 Exploratory Data Analysis & Visualizations
Genre Distribution Chart: Plotted a horizontal bar chart (seaborn.catplot / countplot) ordered by frequency to visualize the distribution of all 19 genres across the dataset.

🔍 Key Insights & Conclusions

Q1. What is the most frequent genre in the dataset?
Drama is the most frequent genre in the dataset, appearing in more than 14% of all entries among the 19 genres.

Q2. What genre has the highest votes?
Roughly 25.5% of the dataset falls under the popular vote category (6,520 rows after exploding genres). Drama again leads with the highest popularity among fans, accounting for more than 18.5% of popular movies.

Q3. What movie got the highest popularity?
Spider-Man: No Way Home achieved the highest popularity score (5083.954) in the dataset (Genre: Action, Adventure, Science Fiction).

Q4. What movie got the lowest popularity?
The United States vs. Billie Holiday (released in 2021) and Threads (released in 1984) recorded the lowest popularity scores.

Q5. Which year had the most filmed movies?
The year 2020 had the highest number of filmed/released movies in the dataset.

💻 Technologies & Libraries Used
Python 3 (JupyterLab)
Pandas – Data manipulation, cleaning, and quartile binning (pd.cut).
NumPy – Numerical operations.
Matplotlib & Seaborn – Data visualization and distribution plotting.
