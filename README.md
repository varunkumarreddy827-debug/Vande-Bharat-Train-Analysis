# 🚄 Vande Bharat Train Analysis (January 2024)

<p align="center">

# Exploratory Data Analysis (EDA)

### Python | Pandas | NumPy | Matplotlib | Seaborn

</p>

---

# 📌 Project Overview

This project presents an **Exploratory Data Analysis (EDA)** of the **January 2024 Vande Bharat Train Dataset** using Python.

The analysis focuses on understanding train operations, travel distance, travel time, coach configuration, passenger occupancy, destination cities, and average speed through statistical summaries and visualizations.

The project follows the complete Data Analysis workflow from **data cleaning** to **business insights**.

---

# 🎯 Project Objectives

- Load and understand the dataset
- Perform data cleaning
- Handle missing values
- Check duplicate records
- Convert columns into appropriate data types
- Perform Exploratory Data Analysis
- Generate meaningful visualizations
- Extract business insights

---

# 🛠 Technologies Used

| Tool | Purpose |
|------|---------|
| Python | Programming |
| Pandas | Data Cleaning & Analysis |
| NumPy | Numerical Operations |
| Matplotlib | Visualization |
| Seaborn | Statistical Visualization |
| Jupyter Notebook | Development |

---

# 📂 Dataset Information

The dataset contains information such as:

- Train Name
- Train Number
- Originating City
- Destination City
- Distance
- Travel Time
- Average Speed
- Coach Configuration
- Frequency
- Average Occupancy
- Operator
- Inauguration Date

---

# 🔄 Project Workflow

```
Dataset Loading
        ↓
Data Exploration
        ↓
Data Cleaning
        ↓
Feature Engineering
        ↓
Exploratory Data Analysis
        ↓
Visualization
        ↓
Business Insights
        ↓
Conclusion
```

---

# 📊 Visualizations

## 1️⃣ Correlation Heatmap

![Correlation Heatmap](corelation%20heat%20map.png)

**Insight**

- Shows the correlation between numerical variables.
- Indicates how variables such as Distance and Number of Cars are related.

---

## 2️⃣ Distance Distribution

![Histogram](histogram(Distance).png)

**Insight**

- Most Vande Bharat trains operate on medium-distance routes.
- Very long-distance services are comparatively fewer.

---

## 3️⃣ Destination City Analysis

![Destination City](destination%20city%20analysis.png)

**Insight**

- Delhi receives the highest number of Vande Bharat services.
- Major metropolitan cities dominate the destination network.

---

## 4️⃣ Coach Configuration Analysis

![Coach Configuration](bargraph(cca).png)

**Insight**

- Both 8-car and 16-car train configurations are available.
- 8-car trains are more common.

---

## 5️⃣ Average Speed by Coach Configuration

![Average Speed](average%20speed%20by%20coach%20configuration%20.png)

**Insight**

- 16-car trains have a slightly higher average operating speed.
- Overall speed difference between configurations is small.

---

## 6️⃣ Frequency Analysis

![Frequency](frquencybargraph.png)

**Insight**

- Most Vande Bharat trains operate on a regular weekly schedule.
- Daily services are the most common.

---

## 7️⃣ Route Distribution

![Route Distribution](countplot(route%20distrabution).png)

**Insight**

- Medium-distance routes account for the majority of train services.
- Long and short routes are comparatively fewer.

---

## 8️⃣ Passenger Occupancy Distribution

![Occupancy Count](countplot(average%20occupancy).png)

**Insight**

- The distribution highlights occupancy across train services.
- Unknown values indicate missing occupancy records.

---

## 9️⃣ Passenger Occupancy Pie Chart

![Passenger Occupancy](piechart(passenger%20occupancy).png)

**Insight**

- Visualizes the percentage distribution of occupancy levels.
- Helps understand passenger demand.

---

## 🔟 Route Categories

![Route Categories](piechart(route%20catogories).png)

**Insight**

- Medium routes form the largest category.
- Short and long routes account for smaller shares.

---

## 1️⃣1️⃣ Distance vs Average Speed

![Distance vs Average Speed](distance%20vs%20average%20speed.png)

**Insight**

- Shows the relationship between travel distance and average speed.
- No strong linear trend is observed.

---

## 1️⃣2️⃣ Distance vs Travel Time

![Distance vs Travel Time](distance%20vs%20travel%20time.png)

**Insight**

- Longer routes generally require more travel time.
- A positive relationship exists between distance and journey duration.

---

# 📌 Key Findings

- The dataset contains **42 Vande Bharat train services**.
- No duplicate records were found.
- Missing values exist only in the **Average Occupancy** column.
- Delhi is one of the major destination hubs.
- Medium-distance routes dominate the network.
- Eight-car trains are more common than sixteen-car trains.
- Distance and Travel Time exhibit a positive relationship.
- Average Speed varies according to route characteristics.

---

# 📷 Project Summary

![Key Findings](key%20findings%20and%20conclusion.png)

---

# 📁 Repository Structure

```
Vande-Bharat-Train-Analysis
│
├── README.md
├── Vande_Bharat_EDA.ipynb
├── requirements.txt
├── Vande Bharat Jan-2024.csv
├── *.png
```

---

# ▶️ How to Run

Clone the repository

```bash
git clone https://github.com/varunkumarreddy827-debug/Vande-Bharat-Train-Analysis.git
```

Install dependencies

```bash
pip install -r requirements.txt
```

Open

```text
Vande_Bharat_EDA.ipynb
```

Run all notebook cells.

---

# 👨‍💻 Author

## Varun Kumar Reddy

**Aspiring Data Analyst**

**Skills**

- Python
- Pandas
- SQL
- Power BI
- Data Visualization
- Exploratory Data Analysis

---

⭐ **If you found this project useful, consider giving it a Star!**
