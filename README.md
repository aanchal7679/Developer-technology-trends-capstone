# 💻 Developer Technology Trends & Job Market Capstone

## 📌 Project Overview
In this end-to-end **Data Analyst Capstone Project**, I analyzed global developer survey data (65,457 respondents across 185 countries), live job postings, and salary benchmarks to uncover current technology adoption, emerging developer preferences, and workforce demographics. The project combines **Python** for API collection, web scraping, exploratory data analysis, and visualization with **IBM Cognos Analytics** for interactive multi-tab executive dashboards.

- **Tools & Technologies:** Python (`pandas`, `requests`, `BeautifulSoup`, `openpyxl`, `Matplotlib`), REST APIs, IBM Cognos Analytics
- **Deliverables:** Executive Capstone Presentation, 3-Tab IBM Cognos Analytics Dashboard, and Python Jupyter Notebooks

---

## 🛠️ Methodology & Data Pipeline
1. **API Data Collection (`Collecting_Job_Data_Using_APIs.ipynb`):**
   - Queried live job postings JSON data via REST APIs using Python `requests` to count open roles across major US tech hubs and key programming skills, exporting results to Excel via `openpyxl`.
2. **Web Scraping (`Web_Scraping_Lab.ipynb`):**
   - Used `BeautifulSoup` and `requests` to parse HTML structures, extract webpage links/tables, and scrape programming language salary benchmarks.
3. **Exploratory Data Analysis (`Exploring_the_Dataset.ipynb`):**
   - Explored the Stack Overflow Developer Survey dataset (`65,457 rows × 114 columns`), mapped respondent age brackets to calculate an average respondent age of **32.7 years**, and profiled global distribution across **185 countries**.
4. **Visualization & Executive Dashboarding:**
   - Built sorted horizontal bar charts in **Matplotlib** comparing job posting volume by city and average annual salaries by programming language.
   - Designed a 3-tab interactive dashboard in **IBM Cognos Analytics** covering *Current Technology Usage*, *Future Technology Trends*, and *Demographics* using distinct respondent counts (`ResponseId`).

---

## 🔍 Key Findings & Business Insights

### 1. Programming Languages & Compensation
- **Market Leaders:** **C#**, **Python**, and **JavaScript** dominate active production usage, while **Python** and **TypeScript** show the strongest upward momentum for upcoming projects.
- **Salary Benchmarks:** **Swift ($130,801)**, **Python ($114,383)**, **C++ ($113,865)**, and **JavaScript ($110,981)** command the highest average annual salaries.
- **Hiring Hotspots:** Job posting demand is highest in **Washington DC (5,316)**, **Detroit (3,945)**, **Seattle (3,375)**, and **New York (3,226)**.

### 2. Databases, Cloud Platforms & Web Frameworks
- **Databases:** Relational SQL systems (**PostgreSQL**, **SQLite**, **Microsoft SQL Server**, and **MySQL**) lead current adoption. **PostgreSQL** ranks #1 for future adoption intent (1,265 respondents), more than doubling its closest competitor.
- **Cloud Platforms:** **Amazon Web Services (AWS)** and **Microsoft Azure** dominate both current infrastructure usage and future adoption plans.
- **Web Frameworks:** **ASP.NET Core**, **React**, **Spring Boot**, and **Node.js** lead current and future web framework adoption.

### 3. Workforce Demographics
- **Age & Education:** **41.3%** of respondents are aged **25–34**, followed by **27.3%** aged **35–44** (nearly 69% combined). A **Bachelor's degree (8,629 respondents)** is the most common formal education level, followed by a **Master's degree (5,000)**.
- **Geography:** Respondent concentration is led by the **United States (3,441)**, followed by **India** and **Germany**.

---

## 📂 Repository Files
- `Data_Analyst_Capstone_Report.pdf` — Complete executive presentation deck with methodology, Matplotlib charts, Cognos dashboard views, and strategic recommendations
- `Cognos_Developer_Trends_Dashboard.pdf` — Exported 3-tab IBM Cognos Analytics dashboard (*Current Technology Usage*, *Future Technology Trends*, *Demographics*)
- `Collecting_Job_Data_Using_APIs.ipynb` — Python script querying job postings via REST APIs and generating Excel summaries
- `Exploring_the_Dataset.ipynb` — Exploratory data analysis of the global developer survey dataset
- `Web_Scraping_Lab.ipynb` — Python web scraping notebook using `BeautifulSoup` and `requests`
