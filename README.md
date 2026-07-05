# ESG & Financial Risk Analytics System

## Project Summary
This project analyzes the relationship between corporate ESG (Environmental, Social, Governance) performance and financial outcomes. It combines financial statement data with ESG scoring metrics to build a risk analytics framework that supports investment-style decision making. The project includes data modeling in Snowflake, transformation logic in Python/SQL, and interactive dashboards for business insights.

## Business Problem
Companies and investors need a way to quantify ESG risk and understand how sustainability factors correlate with financial performance. Traditional financial analysis alone does not capture long-term environmental or governance risks. This project addresses that gap by building a structured ESG risk analytics system.

## Objectives
- Build a structured ESG + financial data warehouse
- Standardize ESG and financial metrics across companies
- Develop a composite ESG risk scoring framework
- Analyze correlation between ESG performance and financial outcomes
- Create dashboards for executive-level insights

## Data Sources
- S&P Capital IQ Financials (financial statements and fundamentals)
- S&P Global ESG Scores (ESG indicators and ratings)
- Additional macroeconomic or industry datasets (if needed)

## Tech Stack
- Snowflake (data warehouse)
- SQL (data modeling & transformations)
- Python (data processing / scoring logic)
- Pandas (analysis)
- Tableau (dashboarding)
- Git & GitHub (version control)

## Planned Data Model
Star schema design with fact and dimension tables to support ESG and financial analysis at the company and time level.

## Key Features
- ESG scoring framework (benchmark vs custom model)
- Financial performance integration
- Time-series analysis of ESG trends
- Risk segmentation by industry
- Interactive BI dashboards

## Project Status
Data acquisition in progress (awaiting dataset approvals). Initial architecture and project structure defined.

## Future Enhancements
- Machine learning-based ESG risk prediction
- Industry-level ESG benchmarking model
- Automated data pipeline (ETL orchestration)
- Real-time ESG monitoring dashboard

## Project Structure
- data/ → raw and processed datasets
- notebooks/ → exploratory analysis
- src/ → production code
- sql/ → database queries
- dashboards/ → Power BI / Tableau files
- reports/ → final business report

## How to Run
1. Install dependencies: `pip install -r requirements.txt`
2. Run notebooks or scripts in order
3. View dashboards in Power BI / Tableau

## Contact
Stephen Schab — GitHub: https://github.com/stephen-schab