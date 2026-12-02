# Project Proposal: Comparative Analysis of Healthcare Access and Chronic Disease Outcomes in Metro Atlanta and Maryland

Access to primary and preventive healthcare directly shapes chronic disease outcomes, 
yet significant county-level disparities persist across major U.S. regions. This capstone project delivers a full-stack interactive analytics platform comparing healthcare access, provider supply, and chronic disease prevalence between 
**Metro Atlanta, Georgia** and **Maryland**. By integrating two authoritative public health datasets—the **CDC PLACES** county-level dataset and the **Health Resources and Services Administration (HRSA) Area Health Resources Files (AHRF)**—our 
platform enables policymakers, researchers, and residents to evaluate how health insurance coverage, routine preventive checkups, and primary care provider availability correlate with conditions such as diabetes, hypertension, and obesity across urban 
and suburban jurisdictions.

Our technical architecture implements a reproducible cloud-to-dashboard data pipeline. Raw CSV extracts from CDC PLACES and HRSA AHRF are ingested, cleaned, and staged in **Google Cloud Storage (GCS)**. A Python ETL pipeline standardizes geographic identifiers 
using 5-digit **`county_fips`** codes, filters records to core Metro Atlanta counties (Fulton, DeKalb, Gwinnett, Cobb, and Clayton) and all 24 Maryland jurisdictions, flags missing or statistically suppressed values, and loads normalized relational tables into a **SQLite** database. 
On top of the database, a **FastAPI** backend exposes RESTful endpoints with documented OpenAPI schemas to serve filtered county metrics, regional aggregations, and head-to-head comparison payloads. A **Streamlit** frontend consumes these endpoints to render interactive choropleth maps, 
correlation scatter plots comparing provider-to-population ratios against chronic disease prevalence, and side-by-side county comparison tables.


* **Ajani Day (Data Engineering & Backend API Lead):** Owns GCS data ingestion, `county_fips` harmonization, SQLite schema design, ETL validation tests, and FastAPI endpoint development.
* **Roderick Johnson (Frontend Visualization, DevOps & Documentation Lead):** Owns the Streamlit interactive dashboard, comparative statistical visualizations, GitHub Actions CI/CD checks, repository documentation, and Canvas submission packaging.

We have established four measurable project objectives:
1. **Data Pipeline Completeness:** Achieve 100% `county_fips` join accuracy across all target Metro Atlanta and Maryland counties with automated null and range validation in Python.
2. **API Performance & Reliability:** Deliver at least five documented FastAPI endpoints returning valid JSON payloads with sub-200ms local response times and automated `pytest` coverage.
3. **Interactive Visual Analytics:** Implement at least three coordinated Streamlit views (regional map, provider-vs.-outcome correlation plot, and county head-to-head comparison) supporting dynamic filtering by health indicator.
4. **Engineering & CI/CD Standards:** Maintain a clean GitHub workflow using feature branches, pull request reviews, and automated linting/testing via GitHub Actions.

Finally, our design prioritizes ethical data handling. Both CDC PLACES and HRSA AHRF contain aggregated, de-identified population statistics with zero personally identifiable information (PII). 
However, small or rural counties may exhibit statistical suppression or wider confidence intervals. Our dashboard will explicitly display CDC confidence intervals, flag suppressed data points rather than imputing misleading values, 
and document ecological fallacy limitations so users do not draw individual-level conclusions from county-level trends.