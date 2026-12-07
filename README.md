# plp-da-a4-student-eda-and-board-report

Two engagements showing both halves of an analyst's job: **finding the story** in student performance data for a county education office, and **telling the story** of Duka Electronics' first-half sales to its board.

---

## Repository Structure

```
plp-da-a4-student-eda-and-board-report/
├── README.md
├── requirements.txt
├── generate_data.py
├── student_eda.ipynb
├── board_report.ipynb
├── dashboard.md
├── figures/
│   ├── 01_average_score_histogram.png
│   ├── 02_at_risk_share_by_county.png
│   ├── 03_average_score_by_school_type.png
│   ├── 04_study_hours_trend_line.png
│   ├── before.png
│   └── after.png
├── reports/
│   └── duka_board_report.png
└── screenshots/
    ├── dashboard_overview.png
    └── dashboard_online_filter.png
```

| File | Purpose |
|---|---|
| `generate_data.py` | The student-performance generator (seed 55) and the Duka Electronics generator (seed 2026), both unchanged |
| `student_eda.ipynb` | Engagement 1: EDA in five sections (Structure, Univariate, Bivariate, Multivariate, Hypotheses), trend line, Findings, Recommendations and Limitations |
| `board_report.ipynb` | Engagement 2: storyboard, chart makeover, board charts, one-page report and dashboard data export |
| `figures/` | Four EDA charts and the before and after makeover charts |
| `reports/duka_board_report.png` | The one-page board report |
| `dashboard.md` | Looker Studio link and screenshots |

---

## How to Run

**Regenerate the data**
```
pip install -r requirements.txt
python generate_data.py
```
This creates `student_performance.csv` (1,200 students) and `duka_sales.csv` (1,000 orders). The raw CSVs are not committed.

**Run the notebooks:** open `student_eda.ipynb` and `board_report.ipynb` in Jupyter or Google Colab, then restart the kernel and run all cells. Each notebook runs `generate_data.py` itself (in Colab it downloads the file from this repository first), saves its charts to `figures/` or `reports/`, and needs no other setup.

---

## Engagement 1: County Education Office

The County Director of Education is preparing a budget proposal for a learner-support programme and needs evidence on which learners are most at risk and what is associated with better results. `student_eda.ipynb` follows the five-step EDA framework, creates `average_score` and `performance_band` (At Risk below 60, Meeting 60 to 74, Exceeding 75 or above), tests the school-type gap with pivot tables, and fits a trend line of average score against study hours.

### Five Key EDA Insights

1. **8.2% of learners (99 of 1,200) are At Risk**, with an average score below 60, while 35.8% are Exceeding.
2. **Study time has the strongest association with performance.** Each extra weekly study hour is associated with about 2.1 more marks (R² = 0.50), and 21.2% of students who study 2.9 hours or less are At Risk, against 0.3% of those who study 6.8 hours or more.
3. **Low attendance is a clear warning sign.** 23.9% of students with attendance below 70% are At Risk, against 2.6% of those above 85%.
4. **Public-school students are at much higher risk.** They average 70.5 against 76.0 in private schools, and the gap of 3.5 to 7.8 marks persists among students with similar attendance and study hours.
5. **Gender and county make little difference.** Girls and boys average 72.1 and 71.9, and county At Risk shares range only from 6.4% (Nakuru) to 9.2% (Nairobi).

### Recommendations

1. Target the programme at public-school students with attendance below 70% or fewer than 3 study hours a week. This rule finds 81 of the 99 At Risk students, spread across every county.
2. Fund supervised study time and early attendance follow-up, piloted in a few schools first to test whether it actually raises scores.

These are associations, not proven causes. Household income, teacher ratios and prior attainment are not in the data. See the Limitations section of the notebook.

---

## Engagement 2: Duka Electronics Board

The board meets to review the first half of 2026 and will read the report on their phones. `board_report.ipynb` starts with a storyboard (audience, decision, Big Idea and SCR) before any plotting code, then builds every chart with insight titles calculated in code, a before-and-after makeover with each design change explained, and the one-page report.

**Big Idea:** Nairobi drives 36% of revenue, but momentum shifted in Q2: Eldoret grew 50% on Q1 while Mombasa and Nakuru each fell by about a quarter, so the H2 budget should prioritise recovering Mombasa and Nakuru.

### One-Page Board Report

![Duka Electronics H1 2026 board report](reports/duka_board_report.png)

### Chart Makeover

| Before | After |
|---|---|
| ![Before](figures/before.png) | ![After](figures/after.png) |

### Dashboard

A live Looker Studio dashboard with scorecards, a monthly trend, branch and product breakdowns, and date and channel filters: see [dashboard.md](dashboard.md).

### Board Summary

Duka Electronics earned KES 71.8 million in the first half of 2026 from 1,000 orders. Nairobi is our strongest branch, bringing in 36% of all sales, and laptops alone account for 58% of revenue. Sales peaked in April at KES 13.5 million and then fell 19% by June. Total sales were almost the same in the first and second quarters, but the picture changed sharply between branches. Eldoret grew 50% and Kisumu 17%, while Mombasa and Nakuru each lost about a quarter of their sales. We recommend three actions for the second half of the year. First, direct marketing spending to Mombasa and Nakuru to win back lost sales. Second, find out what drove Eldoret's growth and repeat it in the weaker branches. Third, keep laptops well stocked and promoted, because they bring in most of our revenue. June figures stop on 29 June, so June is one day short.

---

## Requirements

pandas, numpy, matplotlib, seaborn and scipy, listed in `requirements.txt`.
