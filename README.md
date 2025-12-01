# Baby Names Decline Analysis: 2007 vs 2020

[![Python](https://img.shields.io/badge/python-3.7+-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yourusername/baby-names-analysis/blob/main/baby_names_analysis.ipynb)

A data analysis project that identifies the 10 most popular baby names from 2007 that experienced significant decline, falling outside the top 100 by 2020.

## 📊 Project Overview

This analysis examines naming trends in the United States over a 13-year period, revealing which once-popular names have fallen out of favor. The project uses official Social Security Administration (SSA) data to track these cultural shifts in baby naming preferences.

## 🎯 Key Findings

### Male Names (Top 10 Declines)
Names that were highly ranked in 2007 but dropped out of the top 100 by 2020, including traditional names and early 2000s trends.

### Female Names (Top 10 Declines)
Popular girl names from 2007 that saw dramatic decreases in popularity, reflecting changing preferences in female naming conventions.

## 🔍 Methodology

1. **Data Collection**
   - Sourced top 100 baby names for both male and female categories from 2007
   - Collected corresponding 2020 top 100 rankings
   - Data verified against SSA official records

2. **Analysis Process**
   - Merged 2007 and 2020 datasets by name
   - Identified names present in 2007 top 100 but absent from 2020 top 100
   - Ranked declined names by their 2007 popularity (most popular first)
   - Selected top 10 for each gender category

3. **Selection Criteria**
   - Must be ranked in top 100 in 2007
   - Must fall outside top 100 in 2020
   - Prioritized by highest 2007 ranking (most dramatic declines)

## 🚀 Getting Started

### Prerequisites

```bash
pip install pandas numpy matplotlib
```

### Installation

1. Clone the repository
```bash
git clone https://github.com/yourusername/baby-names-analysis.git
cd baby-names-analysis
```

2. Run the analysis
```bash
python baby_names_analysis.py
```

### Google Colab

Click the "Open in Colab" badge above to run the analysis directly in your browser without any installation.

## 📁 Project Structure

```
baby-names-analysis/
│
├── baby_names_analysis.py       # Main analysis script
├── baby_names_analysis.ipynb    # Jupyter/Colab notebook version
├── README.md                     # Project documentation
├── requirements.txt              # Python dependencies
├── data/
│   ├── boys_2007.csv            # 2007 male names data
│   ├── girls_2007.csv           # 2007 female names data
│   ├── boys_2020.csv            # 2020 male names data
│   └── girls_2020.csv           # 2020 female names data
├── results/
│   └── baby_names_decline_2007_2020.csv  # Analysis output
└── visualizations/
    ├── male_names_decline.png
    └── female_names_decline.png
```

## 📈 Output

The script generates:

- **Console Output**: Formatted tables showing the top 10 declined names for each gender
- **Visualizations**: Horizontal bar charts displaying 2007 rankings
- **CSV Export**: Complete results table with rankings and metadata
- **Summary Statistics**: Overview of total names analyzed and trends identified

## 🔬 Technical Details

### Data Sources
- **Primary Source**: U.S. Social Security Administration (SSA)
- **Time Period**: 2007 - 2020
- **Sample Size**: Top 100 names per gender per year

### Libraries Used
- `pandas` - Data manipulation and analysis
- `matplotlib` - Data visualization
- `numpy` - Numerical computations

## 📊 Sample Results

| 2007 Rank | Name      | Gender | Status in 2020        |
|-----------|-----------|--------|-----------------------|
| 20        | Nicholas  | Male   | Dropped from Top 100  |
| 21        | Tyler     | Male   | Dropped from Top 100  |
| 42        | Zachary   | Male   | Dropped from Top 100  |
| ...       | ...       | ...    | ...                   |

*Note: Actual results displayed when running the analysis*

## 🤔 Insights & Interpretation

This analysis reveals:
- Cultural shifts in naming preferences over 13 years
- The decline of traditional vs. modern names
- Gender-specific naming trend differences
- The lifecycle of "trendy" names from the 2000s

## 🛠️ Future Enhancements

- [ ] Extend analysis to include 2021-2024 data
- [ ] Add regional variation analysis (state-by-state)
- [ ] Implement predictive modeling for future trends
- [ ] Include name etymology and cultural background
- [ ] Create interactive dashboard with Plotly/Dash
- [ ] Compare with international naming trends

## 📝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Author

**Your Name**
- GitHub: [@yourusername](https://github.com/yourusername)
- LinkedIn: [Your Profile](https://linkedin.com/in/yourprofile)

## 🙏 Acknowledgments

- U.S. Social Security Administration for providing public baby names data
- The data analysis community for inspiration and best practices
- Contributors and users who provide feedback

## 📧 Contact

For questions or feedback, please open an issue or contact [bcash2233@gmail.com](mailto:bcash2233@gmail.com)

---

⭐ If you find this project useful, please consider giving it a star!

## 📚 References

- [SSA Baby Names Database](https://www.ssa.gov/oact/babynames/)
- [Baby Name Trends Research](https://www.babynamestats.com/)
- Original analysis inspired by data analyst assessment tasks

---

**Last Updated**: December 2025
