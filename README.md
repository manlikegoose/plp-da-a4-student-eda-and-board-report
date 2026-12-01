# Student Performance EDA and Duka Board Report

## Engagement 1: Student Performance Analysis

This analysis uses student data from five counties. It explores student scores, study hours, attendance, school types and performance bands to understand factors related to academic performance.

## Engagement 2: Duka Electronics Sales Analysis

This analysis explores Duka Electronics sales from January to June 2026. It compares revenue by branch, product, month and sales channel. The findings are presented in a board report and a Looker Studio dashboard.

## How to Run the Project

1. Open Google Colab.
2. Upload the project CSV files and Python files.
3. Run 'generate_data.py` to generate the datasets.
4. Open `student_eda.ipynb` to view the student performance analysis.
5. Open `board_report.ipynb` to view the Duka Electronics sales analysis.

## Five Key Student Performance Findings

1. Most students (56.09%) are Meeting expectations.
2. About 8.26% of students are in the At Risk performance band.
3. Students who study more hours generally achieve higher scores.
4. Private schools have higher average scores than public schools across attendance groups.
5. Private schools also have higher average scores across study-hour groups.

## Recommendations

- Provide extra lessons and support for students who are At Risk.
- Improve learning resources and support in public schools.
- Encourage regular study habits and good class attendance.

## Final One-Page Board Report

The following image presents the final Duka Electronics board report, including the key sales findings and visualisations.

![Final One-Page Board Report](reports/duka_board_report.png)

## Board Summary

This analysis looked at Duka Electronics sales for the first half of 2026. It compared sales across five branches, different products, months and sales channels. Nairobi made the highest revenue, while laptops brought in the most money. This shows that some branches and products perform better than others. The business should make sure popular products are available and continue supporting branches that perform well. It should also look at branches with lower sales and find ways to improve. Monthly sales can help the business plan stock and prepare for customer demand. The sales channels can also help management understand how customers prefer to buy. These findings can support business decisions. However, the data was generated for this assignment, so the results may not be the same as real business results.

## Looker Studio Dashboard

The Duka Electronics dashboard provides a visual summary of sales performance. It includes sales scorecards, charts and filters to help users explore the data.

The public dashboard link and screenshots are available in `dashboard.md`.

## Project Files

- `generate_data.py` – Generates the datasets.
- `student_eda.ipynb` – Student performance analysis.
- `board_report.ipynb` – Duka Electronics board report.
- `figures/` – Saved charts from the analyses.
- `reports/` – Final one-page board report image.
- `dashboard.md` – Dashboard link and screenshots.
- `requirements.txt` – Python libraries used.

## Limitations


The datasets were generated for this assignment and may not represent real-world results. The analysis identifies relationships in the data but does not prove that one factor causes another.
