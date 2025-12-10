# Overview

As a software developer, my goal with this project is to gain practical experience in **data analysis**, using real-world datasets to ask meaningful questions and extract insights. By working with movie data from IMDB, I aim to practice **data cleaning, filtering, aggregation, visualization, and interpretation**.

The dataset analyzed is a free IMDB movies dataset containing information about movie titles, release dates, ratings, genres, budgets, revenues, and production countries. I obtained the dataset from Kaggle: [IMDB Movies Dataset](https://www.kaggle.com/datasets/ashirwadsangwan/imdb-dataset-of-50k-movie-reviews).

The purpose of writing this software is to explore trends in movie genres, production over time, and profitability. This project helps me develop **Python programming, Pandas data manipulation, and Matplotlib visualization skills**.

[Software Demo Video](http://youtube.link.goes.here)

---

# Data Analysis Results

### Question 1: Which genre has the highest average IMDb score?
**Answer:** History, War, and Animation have the highest average scores.  
- Method: Split multiple genres into separate rows, calculate mean scores per genre, and sort descending.  
- Visualization: Bar chart showing top 10 genres by average score.

### Question 2: Which year had the most movies released?
**Answer:** Movie production has increased over the years, with certain peaks in specific years (details visible in the graph).  
- Method: Converted release dates to datetime, extracted year, counted movies per year, and plotted a line chart.  
- Visualization: Line chart showing the number of movies released per year.

### Question 3: Which movies were the most profitable?
**Answer:** The top 10 most profitable movies were identified by calculating `profit = revenue - budget`.  
- Method: Removed rows with missing budget or revenue, calculated profit, sorted by descending profit.  
- Visualization: Bar chart showing the top 10 movies by profit.

---

# Development Environment

- **Tools Used:** Jupyter Notebook, VS Code  
- **Programming Language:** Python 3  
- **Libraries:** Pandas (for data manipulation), Matplotlib (for visualization)  

---

# Useful Websites

* [Pandas Documentation](https://pandas.pydata.org/docs/)  
* [Matplotlib Documentation](https://matplotlib.org/stable/contents.html)  
* [Kaggle – IMDB Movies Dataset](https://www.kaggle.com/datasets/ashirwadsangwan/imdb-dataset-of-50k-movie-reviews)  
* [Python Official Documentation](https://docs.python.org/3/)  

---

# Future Work

* Improve handling of missing or inconsistent budget and revenue data  
* Explore sentiment analysis on movie overviews or reviews  
* Create interactive visualizations with Plotly or Seaborn  
