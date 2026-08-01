# 🍽️ Restaurant Success Analysis using Yelp Dataset

_Analyzing user engagement, customer sentiment, and restaurant performance using SQL and Python to uncover the key drivers of business success through exploratory data analysis and business intelligence._

---

## 📌 Table of Contents

- <a href="#overview">Overview</a>
- <a href="#business-problem">Business Problem</a>
- <a href="#dataset">Dataset</a>
- <a href="#tools--technologies">Tools & Technologies</a>
- <a href="#project-structure">Project Structure</a>
- <a href="#database-creation">Database Creation</a>
- <a href="#data-analysis">Data Analysis</a>
- <a href="#research-questions--key-findings">Research Questions & Key Findings</a>
- <a href="#report">Report</a>
- <a href="#how-to-run-this-project">How to Run This Project</a>
- <a href="#final-recommendations">Final Recommendations</a>
- <a href="#author--contact">Author & Contact</a>

---

<h2><a class="anchor" id="overview"></a>Overview</h2>

Restaurant success depends on multiple factors beyond food quality, including customer engagement, online reviews, check-ins, and user sentiment. This project analyzes the Yelp Open Dataset to identify how user interactions influence restaurant performance.

Using SQL for database creation and querying, along with Python for exploratory data analysis and visualization, the project investigates customer engagement patterns, sentiment metrics, geographical trends, peak business hours, and elite user behavior to provide actionable business recommendations.

---

<h2><a class="anchor" id="business-problem"></a>Business Problem</h2>

In a highly competitive restaurant industry, understanding what drives customer engagement and business success is essential.

This project aims to answer several important business questions:

- Does higher user engagement lead to greater restaurant success?
- Do reviews, tips, and check-ins influence ratings?
- How does customer sentiment affect restaurant performance?
- Which cities and states have the most successful restaurants?
- How does user engagement change over time?
- What are the busiest hours for restaurants?
- How much impact do Elite Yelp users have on restaurant visibility?

**Research Question:** Which customer engagement factors contribute most to restaurant success on Yelp?

---

<h2><a class="anchor" id="dataset"></a>Dataset</h2>

This project uses  **Yelp Open Dataset** containing information from restaurants across **8 metropolitan areas** in the United States and Canada.

**Dataset Source:**
- https://business.yelp.com/data/resources/open-dataset/


The JSON files were imported into a SQL database for efficient querying and analysis.

---

<h2><a class="anchor" id="tools--technologies"></a>Tools & Technologies</h2>

- SQL (SQLite)
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- JSON
- Git
- GitHub

---

<h2><a class="anchor" id="project-structure"></a>Project Structure</h2>

```text 
User-Engagement-Analysis-sqlite-Python_libraries-Json/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── reports/
│   └── User_engagement_Analysis_Report.pdf
│
├── notebooks/
│   ├── Database Creation.ipynb
│   └── Analysis.ipynb

---

<h2><a class="anchor" id="database-creation"></a>Database Creation</h2>

The project begins by creating a relational SQL database from the Yelp JSON dataset.

Key tasks include:

- Loading JSON datasets
- Creating relational database tables
- Importing business, review, user, tip, and check-in data
- Preparing the dataset for SQL analysis
- Writing SQL queries for data extraction

---

<h2><a class="anchor" id="data-analysis"></a>Data Analysis</h2>

The analysis explores multiple dimensions of restaurant performance, including:

### User Engagement Analysis

- Reviews
- Tips
- Check-ins

### Correlation Analysis

Relationship between:

- Review Count
- Tips
- Check-ins
- Average Rating

### Sentiment Analysis

Evaluation of user feedback through:

- Useful votes
- Funny votes
- Cool votes

### Geographic Analysis

Comparison of restaurant success across:

- Cities
- States

### Time Trend Analysis

- Monthly engagement trends
- Seasonal patterns
- COVID impact on engagement

### Elite User Analysis

Comparison between:

- Elite Yelp Users
- Non-Elite Users

### Peak Business Hours

Identification of the busiest restaurant hours using customer engagement data.

---

<h2><a class="anchor" id="research-questions--key-findings"></a>Research Questions & Key Findings</h2>

### 1. Does higher engagement lead to restaurant success?

Restaurants with higher reviews, check-ins, and tips generally achieve better business performance.

---

### 2. Do highly rated restaurants receive greater engagement?

Restaurants with approximately 4-star ratings receive the highest customer engagement.

---

### 3. Are reviews, tips, and check-ins correlated?

Yes.

Strong positive relationships exist between all three engagement metrics.

---

### 4. Which locations perform best?

Philadelphia achieved the highest overall restaurant success score, followed by Tampa, Indianapolis, and Tucson.

---

### 5. How does engagement change over time?

Highly rated restaurants maintain consistent customer engagement over time despite temporary disruptions such as COVID.

---

### 6. Does customer sentiment influence success?

Useful, Funny, and Cool review reactions are positively associated with restaurant popularity and engagement.

---

### 7. Do Elite users matter?

Although Elite users represent a small percentage of Yelp users, they contribute a disproportionately large number of reviews and significantly influence restaurant visibility.

---

### 8. What are the busiest restaurant hours?

Restaurant engagement peaks between **4 PM and 1 AM**, making this the most important operational window.

---

<h2><a class="anchor" id="report"></a>Report</h2>

A comprehensive business report accompanies this project containing:

- Problem Statement
- Research Objectives
- Hypotheses
- SQL Database Overview
- Exploratory Data Analysis
- User Engagement Analysis
- Sentiment Analysis
- Time-Series Analysis
- Business Insights
- Strategic Recommendations

---

<h2><a class="anchor" id="how-to-run-this-project"></a>How to Run This Project</h2>

### Clone Repository

```bash
git clone https://github.com/yourusername/User-Engagement-Analysis-sqlite-Python_libraries-Json.git
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Run:

```text
Database Creation.ipynb
```

Followed by:

```text
Analysis.ipynb
```

---

<h2><a class="anchor" id="final-recommendations"></a>Final Recommendations</h2>

- Encourage customers to leave reviews, tips, and check-ins to increase restaurant visibility.
- Engage with Elite Yelp users to amplify brand exposure.
- Focus marketing efforts during peak dining hours (4 PM–1 AM).
- Maintain high service quality to sustain customer engagement over time.
- Expand operations or marketing investments in high-performing cities.
- Monitor customer sentiment regularly and respond proactively to feedback.
- Use engagement metrics alongside ratings when evaluating restaurant performance.

---

<h2><a class="anchor" id="author--contact"></a>Author & Contact</h2>

**Yash Dubey**


📧 Email: yash12dubey12@gmail.com

🔗 LinkedIn: https://www.linkedin.com/in/yash-dubey-236b70418/

💻 GitHub: https://github.com/yashdb223

---

## ⭐ Project Highlights

- SQL Database Creation
- JSON Data Processing
- Exploratory Data Analysis (EDA)
- User Engagement Analysis
- Customer Sentiment Analysis
- Correlation Analysis
- Geographic Analysis
- Time-Series Analysis
- Elite User Analysis
- Business Intelligence & Recommendations

