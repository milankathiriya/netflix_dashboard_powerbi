# 🎬 Netflix Content Analytics Dashboard (Power BI)

An interactive and visually engaging **Power BI dashboard** built to analyze a large-scale Netflix dataset. This project provides deep insights into content distribution, trends, ratings, and global availability.

---

## 📌 Project Overview

This dashboard is designed to simulate a **real-world Netflix analytics system** using a **large synthetic dataset (100K+ records)**. It helps stakeholders explore:

- Content growth over time 📈
- Distribution of Movies vs TV Shows 🎥📺
- Country-wise content contribution 🌍
- Rating-based insights ⭐
- Runtime and IMDb analysis ⏱️

---

## 🖼️ Dashboard Preview

![Netflix Dashboard](images/screenshot.PNG)

---

## 📊 Key KPIs

| Metric             | Value      |
| ------------------ | ---------- |
| Total Content      | 100,000    |
| Total Movies       | 69,808     |
| Total Shows        | 30,192     |
| Average Runtime    | 95.75 mins |
| Average IMDb Score | 6.75       |

---

## 🎯 Features & Insights

### 🔹 1. Year-wise Filtering

- Interactive slicer to filter content from **1994–2008**
- Enables time-based trend analysis

### 🔹 2. Content Type Distribution

- Donut chart showing:
  - Movies: **69.81%**
  - TV Shows: **30.19%**

### 🔹 3. Trend Analysis (Movies vs Shows)

- Area chart showing growth over years
- Sharp rise in content post-2010

### 🔹 4. Global Content Distribution

- Map visualization highlighting top contributing countries
- Bubble size represents volume of content

### 🔹 5. Top Countries by Content

- United States 🇺🇸 leads the platform
- Followed by India 🇮🇳, UK 🇬🇧, Brazil 🇧🇷, Japan 🇯🇵

### 🔹 6. Rating-wise Analysis

- Most content falls under:
  - TV-MA
  - TV-14
  - PG-13

### 🔹 7. Treemap Visualization

- Visual breakdown of ratings and their contribution

---

## 🛠️ Tools & Technologies

- **Power BI Desktop**
- **DAX (Data Analysis Expressions)**
- **Power Query (ETL)**
- **Excel Dataset (100K+ Records)**

---

## 📂 Dataset Information

The dataset includes:

- Title
- Type (Movie/TV Show)
- Release Year
- Country
- Duration
- IMDb Rating
- Content Rating (TV-MA, PG-13, etc.)

📁 Dataset File: `netflix_content_dataset.xlsx`

---

## 📐 Sample DAX Measures

### ✔ Total Content

```DAX
Total Content = COUNTROWS('Netflix')
```

### ✔ Total Movies

```DAX
Total Movies = CALCULATE(COUNTROWS('Netflix'), 'Netflix'[Type] = "Movie")
```

### ✔ Total Shows

```DAX
Total Shows = CALCULATE(COUNTROWS('Netflix'), 'Netflix'[Type] = "TV Show")
```

### ✔ Average IMDb Score

```DAX
Avg IMDb = AVERAGE('Netflix'[IMDb Score])
```

---

## 🚀 How to Use

1. Clone the repository

```bash
git clone https://github.com/your-username/netflix-powerbi-dashboard.git
```

2. Open `.pbix` file in **Power BI Desktop**

3. Load the dataset if not preloaded

4. Interact with slicers and visuals

---

## 📈 Use Cases

- Business Intelligence Portfolio
- Data Analyst Showcase Project
- Power BI Practice Dataset
- Dashboard Design Inspiration

---

## 🤝 Contribution

Contributions, issues, and feature requests are welcome!

---

## ⭐ Show Your Support

If you like this project, give it a ⭐ on GitHub and share it with others!

---

✨ _Designed with a focus on aesthetics, usability, and real-world analytics storytelling._
