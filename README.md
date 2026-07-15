# 📊 Data Visualization with Matplotlib & Seaborn

A hands-on practice repository covering core data visualization techniques in Python using **Matplotlib** and **Seaborn**. This project contains a series of notebooks exploring different chart types, styling options, and multi-plot layouts — built while learning data visualization fundamentals as part of my Data Analytics coursework.

## 📁 Project Structure

```
data-visualization-matplotlib-seaborn/
│
├── matplotlib_1.ipynb      # Matplotlib fundamentals & chart types
├── Seaborn.ipynb           # Seaborn statistical visualizations
├── assets/
│   └── monthly_sales_trend.png   # Sample output chart
└── README.md
```

## 🚀 What's Inside

### `matplotlib_1.ipynb`
- Basic line plots and custom styling (`plt.style.use`, `xkcd` theme)
- **Monthly Sales Trend** — dual-line comparison chart with custom markers, colors, and legends
- Bar charts (simple, grouped, and horizontal)
- Scatter plots (single and multi-dataset comparisons)
- Pie charts with exploded slices and custom wedge styling
- Histograms (including legit vs. fraud transaction distribution analysis)
- Box plots (single and multi-group comparisons)
- Stack plots for marketing/traffic data
- Subplots — both `plt.subplot()` and the Object-Oriented API (`fig, ax = plt.subplots()`)
- Multi-panel dashboards (e.g., temperature trends across cities)

### `Seaborn.ipynb`
- Loading built-in datasets (`tips`, `flights`, `penguins`)
- Relational plots (`relplot`) with hue, size, and style encoding
- Scatter and line plots with categorical grouping
- Bar plots and box plots with categorical breakdowns
- Distribution plots (`histplot`)
- Pivot tables + heatmaps (e.g., flight passengers by month/year)

## 📈 Sample Output

**Monthly Sales Trend Comparison**

Compares two months of sales data side-by-side using styled line markers, dashed/solid line styles, and a clean grid layout.

![Monthly Sales Trend](assets/monthly_sales_trend.png)

## 🛠️ Tech Stack

- **Python 3**
- **Matplotlib** — core plotting library
- **Seaborn** — statistical data visualization built on Matplotlib
- **NumPy** — numerical operations and random data generation
- **Jupyter Notebook**

## ▶️ How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/tal123ph/data-visualization-matplotlib-seaborn.git
   cd data-visualization-matplotlib-seaborn
   ```

2. Install the required libraries:
   ```bash
   pip install matplotlib seaborn numpy jupyter
   ```

3. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```

4. Open `matplotlib_1.ipynb` or `Seaborn.ipynb` and run the cells.

## 🎯 Purpose

This repo is part of my ongoing journey to build strong data visualization skills as an aspiring **AI Engineer / Data Scientist**. It's meant as both a personal reference and a demonstration of practical charting techniques used in exploratory data analysis (EDA).

## 👤 Author

**Muhammad Talha**
Data Analytics Student | Aspiring AI Engineer & Data Scientist
- GitHub: [@tal123ph](https://github.com/tal123ph)
- LinkedIn: [muhammad-talha12b](https://www.linkedin.com/in/muhammad-talha12b)

## 📄 License

This project is open source and available for learning purposes.
