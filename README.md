# Hi, I'm Rafia 👋

I study Engineering Physics & Data Science at Munich University of Applied Sciences. I like building small AI and data tools and getting them from a rough idea to something people can actually use.

🏆 My team won **1st prize at the ZEISS AI Challenge 2026** with an energy app for microscope workflows: a rule-based model plus a Gemini-powered assistant that suggests fixes, demonstrated live on a held-out test scenario.

## What I work on

- **AI and LLM apps:** LLM apps, RAG, rule-based systems, fine-tuning, prompt workflows, automation with Zapier and n8n
- **Computer vision:** building and testing vision models with a volunteer AI team
- **Data:** Python (Pandas, NumPy, Scikit-learn, Matplotlib, Jupyter), SQL, Excel, Power BI
- **Cloud and DevOps:** AWS (S3, Lambda, Glue, Athena, IAM), Terraform, Docker Compose, Git, GitHub Actions
- **Databases:** PostgreSQL, SQLite
- **Quality assurance:** functional, regression and exploratory testing, test cases, bug reports, Jira

## Tech I use

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat&logo=postgresql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)
![Gemini API](https://img.shields.io/badge/Gemini_API-8E75B2?style=flat&logo=googlegemini&logoColor=white)
![OpenAI API](https://img.shields.io/badge/OpenAI_API-412991?style=flat&logo=openai&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude_API-D97757?style=flat&logo=anthropic&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat&logo=n8n&logoColor=white)
![Zapier](https://img.shields.io/badge/Zapier-FF4F00?style=flat&logo=zapier&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat&logo=jira&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat&logo=figma&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)

## Projects

**[Blog Automation Pipeline](https://github.com/rafiasimran/blog-automation-pipeline-showcase)**
A weekly GitHub Actions pipeline that drafts technical blog posts with the Gemini API, checks them against my quality rules and sends them to DEV for me to review. Python, REST APIs, pytest.

**[EcoScope: ZEISS AI Challenge, 1st prize](https://github.com/rafiasimran/ecoscope-zeiss-case-study)**
A dashboard MVP that finds idle energy waste in microscope workflow data, with an AI assistant that suggests fixes. I led the product side: problem definition, user stories, Figma prototype, pitch and live demo. [Live demo](https://ecoscope-five.vercel.app/)

**[TaxoSort: AI learning content classifier](https://github.com/rafiasimran/taxosort1)**
Sorts course titles into structured taxonomies (L&D, Bloom's, skills frameworks) with Claude, Gemini or OpenAI, and exports LMS-ready CSV. Single-file web app, no backend. [Live demo](https://rafiasimran.github.io/taxosort1/taxosort1.html)

**[Q-Volution Hackathon: Rigetti Challenge, Top 5](https://q-volution-hackathon.vercel.app/)**
Industrial energy optimization with quantum-classical hybrid methods on Rigetti quantum hardware.

<img src="assets/QVolution%20Rigetti%20Dashboard%20hackathon.png" alt="Q-Volution dashboard: QAOA Max-Cut on a power-grid graph, compared with GW-SDP, simulated annealing and Rigetti Ankaa-3 hardware" width="100%">

*Our dashboard: graph partitioning with preconditioned QAOA, gate and depth metrics, and a comparison against classical methods and Rigetti Ankaa-3 hardware results.*

**[Munich Air Quality Monitor](https://github.com/rafiasimran/munich-air-quality-monitor)**
A daily pipeline that compares model air-quality data with two real measuring stations in Munich, checks both for sensor problems and labels every hour with the conditions an outdoor robot or drone would face (rain, fog, haze). On a busy road the model reads NO₂ about 10 µg/m³ too low; the checks also caught a station reporting more PM2.5 than PM10. Monthly versioned dataset releases. Python, SQL, pytest, GitHub Actions. [Live dashboard](https://rafiasimran.github.io/munich-air-quality-monitor/)

**[RoboTriage: fault triage for robot cells](https://github.com/rafiasimran/robotriage)**
Reads a week of robot cell logs, finds every stoppage, traces chains of alarms back to the one fault that caused them, ranks problems by downtime lost and flags faults that are getting worse. Runs every morning with GitHub Actions. Python, pytest. [Latest report](https://github.com/rafiasimran/robotriage/blob/main/reports/report.md)

**[Data QA for Machine Learning](https://github.com/rafiasimran/ml-data-qa)**
A test suite for training data: 21 checks for leakage, train/test overlap, label noise and drift, each with a severity and a fix, behind a gate that stops a broken dataset reaching training. On its sample data the broken version scores 0.93 AUC and the cleaned one 0.59, which is the real number. Python, pandas, numpy, pytest, GitHub Actions. [Findings](https://github.com/rafiasimran/ml-data-qa/blob/main/docs/FINDINGS.md)

**[Industrial Energy ETL on AWS](https://github.com/rafiasimran/industrial-energy-etl)**
A serverless pipeline that cleans messy factory energy readings (three timestamp formats, mixed Wh and kWh, duplicates, sensor faults) and makes them queryable in Athena. Every bucket, role, function and table is defined in Terraform, and each run writes a quality report: 7,416 rows in, 6,840 clean. I deployed it in my own AWS account. AWS (S3, Lambda, Glue, Athena), Terraform, Python, SQL, pytest, GitHub Actions.

## Writing

I write about AI, data and testing on [DEV](https://dev.to/rafiacloud).

## Let's talk

I'm open to working with teams building new products with AI, in Munich or remote.

[Live CV](https://rafiaimran.cloud) · [Blog on DEV](https://dev.to/rafiacloud) · imranrafia25789@gmail.com

🇬🇧 English (C1) · 🇩🇪 German (B1, in progress)
