# Consumer Complaints Data Analysis (R)

## 📌 Purpose of the Project

This project analyzes **consumer complaint data (2019–2025)** to uncover insights into complaint patterns, company responsiveness, and consumer issues across the United States.  
Using **RStudio and R Markdown**, the analysis visualizes key metrics, identifies high-risk companies and products, and offers actionable recommendations to improve customer experience and compliance.

The main objectives are:
- To identify **trends in complaint volumes** by year, product, and state.  
- To evaluate **company response times** and resolution effectiveness.  
- To determine **top issues, dispute rates, and complaint channels**.  
- To provide **data-driven recommendations** for improving service and regulatory compliance.

---

## 📁 Folder Structure

```
Consumer-Complaints-Data-Analysis-R/
│
├── 📂 data/
│   └── consumer_complaints_data.csv
│
├── 📂 scripts/
│   └── Consumer_Complaints_Analysis.Rmd
│
├── 📂 images/
│   ├── Complaint_Volume_Trends.png
│   ├── Top_Products.png
│   ├── Top_Issues.png
│   ├── Top_Companies.png
│   ├── Complaints_By_State.png
│   ├── Response_Time_Distribution.png
│   ├── Complaint_Channels.png
│   ├── Product_Issue_Heatmap.png
│   ├── Dispute_Rates.png
│
├── 📂 reports/
│   ├── Consumer_Complaints_Report.html
│   ├── Consumer_Complaints_Report.pdf
│   └── Consumer_Complaints_Insights.docx
│
├── README.md
├── .gitignore
```

---

## 📌 Steps to Use This Project

1. Clone the repository:
```bash
git clone https://github.com/your-username/Consumer-Complaints-Data-Analysis-R.git
```

2. Navigate to the folder:
```bash
cd Consumer-Complaints-Data-Analysis-R
```

3. Open the R Markdown file in **RStudio**:
```r
Consumer_Complaints_Analysis.Rmd
```

4. Install required R packages (if not already installed):
```r
install.packages(c("tidyverse", "ggplot2", "lubridate", "dplyr", "scales", "reshape2", "plotly"))
```

5. Click **Knit** in RStudio to generate the final report (HTML / PDF / Word).

---

## 🔍 Analysis Performed

### 1. **Yearly and Weekly Trends**
- Highest complaint volume observed in **2024–mid 2025**.  
- **Wednesdays** had the highest complaint counts (~1.95M).  
- Time-series plots show consistent upward trend in complaint volumes.

### 2. **Top 10 Products**
- **Credit Reporting or Personal Consumer Reports** dominated complaints.  
- Followed by **Debt Collection**, **Mortgage**, and **Checking/Savings Accounts**.

### 3. **Most Common Issues**
- **Incorrect information on reports** ranked highest.  
- Other key issues: Improper use of reports, investigation problems, and debt collection errors.

### 4. **Top Companies Receiving Complaints**
- **Equifax, Inc.** recorded the highest volume (~2.7M).  
- Followed by **TransUnion** and **Experian** — the three major credit bureaus dominate complaints.

### 5. **Geographical Analysis**
- **Florida**, **Texas**, **California**, **Georgia**, and **New York** had the highest complaint counts.

### 6. **Response Time Evaluation**
- Majority of responses were:  
  - **Closed with Explanation** (55.4%)  
  - **Closed with Non-Monetary Relief** (33.7%)  
  - **In Progress** (8.6%)  
- Average response time: **0.8 days**  
- Median: **0 days**  
- 95th percentile: **3 days**

### 7. **Primary Complaint Channels**
- **Web-based submissions** accounted for over **10 million** complaints — the dominant channel.

### 8. **Product-Issue Correlation**
- Heatmap revealed strongest correlation between **Credit Reporting** and **Incorrect Information on Reports**.

### 9. **Dispute Rate by Company**
- **Bank of America, N.A.** – 8.9%  
- **Wells Fargo & Co.** – 7.7%  
- **JPMorgan Chase & Co.** – 6.4%

---

## 📊 Key Findings Summary

| Category | Finding |
|-----------|----------|
| **Top Year** | 2024 had the highest complaint volume |
| **Top Day** | Wednesday recorded the most complaints |
| **Top Product** | Credit Reporting |
| **Top Issues** | Incorrect Info, Improper Use, Investigation Problems |
| **Top Companies** | Equifax, TransUnion, Experian |
| **Top States** | Florida, Texas, California, Georgia, New York |
| **Response Type** | Closed with Explanation (55%) |
| **Avg Response Time** | 0.8 days |
| **Main Channel** | Web (10M+ complaints) |
| **Highest Dispute Rate** | Bank of America (8.9%) |

---

## 💡 Recommendations

1. **Enhance Data Accuracy**  
   Strengthen verification in credit reporting systems to reduce incorrect report data.

2. **Improve Response Times**  
   Automate response workflows to address simple cases quickly.

3. **Proactive Consumer Engagement**  
   Notify customers before reports escalate to formal disputes.

4. **Geographic Targeting**  
   Develop state-specific complaint handling strategies (focus on Florida & Texas).

5. **Enhance Digital Platforms**  
   Optimize website and online submission experience to ensure transparency and faster resolution.

---

## 📈 Monitoring Metrics

- Complaint volume trends by **month, product, and region**.  
- Company **response times** and **resolution quality**.  
- **Dispute rates** and trends in recurring issues.  
- Distribution of **submission channels** (web, phone, postal).  

---

## 🧰 Technologies Used

- **R:** tidyverse, ggplot2, dplyr, lubridate, reshape2, plotly  
- **Visualization:** ggplot2, plotly (interactive charts), heatmaps  
- **Data Manipulation:** tidyverse, dplyr, lubridate  
- **Statistical Analysis:** summary statistics, correlation, percentile calculations  
- **Reporting:** R Markdown (HTML, PDF, Word output)

---

## 📈 Business Impact

This analysis provides companies and regulators with:
- **Early detection** of high-risk complaint patterns.  
- **Improved response efficiency** and customer satisfaction.  
- **Regulatory compliance insights** through transparency in reporting.  
- **Evidence-based decision-making** for product, service, and process improvements.
