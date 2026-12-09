# Cybersecurity Attacks: Exploratory Data Analysis

An exploratory data analysis (EDA) of 20,000 network security events, built in Python. The project checks whether anything in the data explains the **type**, **severity** and **response** (Blocked, Logged or Ignored) of a cyber attack.

## Highlights

- Cleaned and prepared 20,000 records across 25 columns, converting the ~50% blank security fields into Yes/No flags instead of dropping them.
- Answered 42 analysis questions with pandas, from basic counts to time, location and device patterns.
- Visualised the data with countplots, **pie charts**, histograms, **boxplots**, heatmaps and a pairplot.
- Tested relationships with chi-square, ANOVA, t-tests and a Kolmogorov-Smirnov test.
- Found that no variable explains any other, and showed why the dataset looks synthetic.

## Dataset

- **File:** `cybersecurity_attacks_db.csv`
- **Size:** 20,000 rows and 25 columns, from Jan 2020 to 11 Oct 2023
- **Contents:** timestamp, IP addresses, ports, protocol, packet length, traffic type, anomaly score, attack type, severity, action taken, detection signals (malware indicators, alerts, firewall logs, IDS/IPS alerts), device and location
- **Source:** [Cyber Security Attacks by teamincribo on Kaggle](https://www.kaggle.com/datasets/teamincribo/cyber-security-attacks)
- **Licence:** check the licence on the Kaggle page before sharing the CSV. If it does not allow redistribution, keep the file out of this repository and ask readers to download it from Kaggle.

## Project workflow

1. Data collection and understanding
2. Data cleaning (missing values, duplicates, data types, validity checks)
3. Basic calculations
4. Date and time features
5. Univariate analysis (counts, pie charts, histograms, boxplots)
6. Bivariate analysis
7. Date and time analysis
8. Geographic, user and device analysis
9. Feature engineering
10. Correlation and multivariate analysis
11. Statistical tests
12. Outlier detection
13. Trend analysis, key insights and conclusion

## Visuals

![Pie charts](images/pie_charts.png)

![Boxplots of anomaly score](images/boxplot_anomaly_score.png)

## Key findings

- **Everything is evenly split.** Attack type, severity, action, protocol, traffic type and network segment are each about one third, and two-category columns are about one half.
- **The response ignores severity.** 33.2% of High-severity events were Ignored, the same share as Low-severity events. Only 33.9% of all events were Blocked.
- **The security tools act independently.** Malware indicators, alerts, firewall logs and IDS/IPS alerts each fire in about half of events, regardless of each other, the anomaly score or the response.
- **Anomaly score and packet length are unrelated to anything.** The boxplots show the same median, spread and range for every attack type, severity, action, protocol and segment, and there are no outliers.
- **No statistical relationship survives testing.** None of the 8 chi-square tests or 5 ANOVA tests is significant, and numeric correlations are all close to 0.
- **The data appears synthetic.** Values are evenly spread, the payload text is placeholder text, and many city and state pairs are impossible (for example, Mumbai under 25 different states).

## What I learned

- Blank values can carry meaning, so check what a blank represents before dropping or filling it.
- A result of "no relationship" is still a valid finding, and statistical tests are needed to back up what charts suggest.
- Running many tests produces false alarms by chance, so p-values should be read with care.

## Next steps

- Repeat the analysis on a real captured dataset such as CICIDS2017 or UNSW-NB15, where attack features should carry real signal.
- Build a baseline classification model to confirm the data supports no prediction beyond chance.

## Tech stack

Python, pandas, NumPy, Matplotlib, Seaborn, SciPy, Jupyter Notebook

## How to run

```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
jupyter notebook eda_cybersecurity_attacks.ipynb
```

Download `cybersecurity_attacks_db.csv` from the [Kaggle dataset page](https://www.kaggle.com/datasets/teamincribo/cyber-security-attacks) and put it in the same folder as the notebook before running it.

## Repository structure

```
.
├── eda_cybersecurity_attacks.ipynb
├── cybersecurity_attacks_db.csv      (download from Kaggle, see Dataset)
├── images/
│   ├── pie_charts.png
│   └── boxplot_anomaly_score.png
└── README.md
```

## Author

**Shaimah P**
[GitHub](https://github.com/shaimahp) | [LinkedIn](https://www.linkedin.com/in/shaimah-p-8b9668386)
