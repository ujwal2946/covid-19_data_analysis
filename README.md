# 🌍 COVID-19 Data Analysis Dashboard

A comprehensive COVID-19 analytics dashboard built with **Streamlit**, **Pandas**, and **Matplotlib** to visualize and analyze global pandemic data by country and WHO region.

## 📋 Overview

This project provides an interactive web application for exploring COVID-19 statistics, including confirmed cases, deaths, recoveries, and active cases across different countries and WHO regions. The dashboard features dynamic filtering, sorting, and multiple visualization types to help understand pandemic trends.

## ✨ Features

- **Interactive Filters**
  - Filter by WHO Region
  - Filter by Country/Region
  - Range slider for confirmed cases
  - Sort data by multiple metrics (Confirmed, Deaths, Recovered, Active)

- **Key Performance Indicators (KPIs)**
  - Total Confirmed Cases
  - Total Deaths
  - Total Recovered
  - Total Active Cases

- **Data Visualizations**
  - Top 10 countries by confirmed cases (bar chart)
  - Region-wise confirmed cases distribution (horizontal bar chart)
  - Recovery rate vs Death rate scatter plot (by WHO Region)
  - Active cases distribution histogram with KDE curve

## 📁 Repository Structure

```
covid-19_data_analysis/
├── README.md                      # Project documentation
├── covid19.py                     # Main Streamlit application
├── country_wise_latest.csv        # COVID-19 dataset (country statistics)
└── requirements.txt               # Python dependencies
```

## 🛠️ Tech Stack

- **Streamlit** (≥1.28.0) - Web application framework
- **Pandas** (≥1.5.0) - Data manipulation and analysis
- **Matplotlib** (≥3.5.0) - Data visualization
- **Seaborn** (≥0.12.0) - Statistical data visualization

## 📦 Installation

1. Clone the repository:
```bash
git clone https://github.com/ujwal2946/covid-19_data_analysis.git
cd covid-19_data_analysis
```

2. Create a virtual environment (optional but recommended):
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

## 🚀 Usage

Run the Streamlit application:
```bash
streamlit run covid19.py
```

The application will open in your default web browser at `http://localhost:8501`

### Dashboard Navigation

1. Use the **Sidebar Filters** to customize your view:
   - Select a WHO Region (or "All" for global view)
   - Choose a specific Country (or "All" to see multiple countries)
   - Adjust the Confirmed Cases range using the slider
   - Select a metric to sort by

2. View the **KPI Cards** showing aggregate statistics based on your filters

3. Explore the **Visualizations** to understand:
   - Which countries are most affected
   - Regional distribution of cases
   - Correlation between recovery and death rates
   - Distribution of active cases globally

## 📊 Dataset

The `country_wise_latest.csv` file contains the latest COVID-19 statistics with the following columns:

- **Country/Region** - Name of the country or region
- **WHO Region** - WHO geographic region classification
- **Confirmed** - Total confirmed COVID-19 cases
- **Deaths** - Total deaths
- **Recovered** - Total recovered cases
- **Active** - Currently active cases
- **Recovered / 100 Cases** - Recovery rate per 100 cases
- **Deaths / 100 Cases** - Death rate per 100 cases

## 🔧 Customization

To modify the dashboard:

1. **Change data source**: Update the file path in line 10 of `covid19.py`
2. **Add new metrics**: Extend the KPI cards section (lines 54-58)
3. **Add visualizations**: Add new chart sections following the existing pattern
4. **Modify styling**: Adjust Seaborn style (`sns.set_style()`) or Streamlit configuration

## 📝 Code Overview

### Main Components:

- **Data Loading** (Lines 9-10): Reads COVID-19 CSV data
- **Sidebar Filters** (Lines 12-35): Creates interactive filter controls
- **Data Filtering** (Lines 37-48): Applies selected filters to dataset
- **KPI Display** (Lines 54-58): Shows key metrics in columns
- **Visualizations** (Lines 60-95): Generates four different chart types

## 🤝 Contributing

Contributions are welcome! Please feel free to:
- Report issues
- Suggest new features or visualizations
- Submit pull requests with improvements

## 📄 License

This project is open source and available for educational and research purposes.

## 👨‍💻 Author

**ujwal2946** - Created on January 28, 2026

## 🔗 Resources

- [Streamlit Documentation](https://docs.streamlit.io/)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Matplotlib Documentation](https://matplotlib.org/)
- [Seaborn Documentation](https://seaborn.pydata.org/)

---

**Last Updated**: January 28, 2026
