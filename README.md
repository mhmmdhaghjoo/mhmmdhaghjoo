<h1 align="center">Hi, I'm Mohammad Haghjoo 👋</h1>

<p align="center">
  <b>💻 Analytics Engineering & BI</b><br>
  Microsoft Fabric + Power BI + SQL + Python + PySpark + DAX + Power Query + Git + Azure DevOps<br>
  📍 Nürnberg, Bavaria, Germany<br>
  <sub>English · <a href="#-auf-deutsch">Deutsch</a></sub>
</p>

<p align="center">
  <a href="https://mhmmdhaghjoo.github.io"><img src="https://img.shields.io/badge/Portfolio-0b1f3a?style=for-the-badge&logo=githubpages&logoColor=5ec8e5" alt="Portfolio site"></a>
  <a href="https://www.linkedin.com/in/mhmmdhaghjoo/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:mhmmdhaghjoo@gmail.com"><img src="https://img.shields.io/badge/Email-13315c?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Microsoft%20Fabric-0b1f3a?style=for-the-badge" alt="Microsoft Fabric">
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/SQL-13315c?style=for-the-badge" alt="SQL">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/PySpark-0b1f3a?style=for-the-badge" alt="PySpark">
  <img src="https://img.shields.io/badge/DAX-0b1f3a?style=for-the-badge" alt="DAX">
  <img src="https://img.shields.io/badge/Power%20Query-0b1f3a?style=for-the-badge" alt="Power Query">
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/Azure%20DevOps-0b1f3a?style=for-the-badge" alt="Azure DevOps">
</p>

---

## 🙋 About me

- 🏭 **5 years as an information systems specialist** at a fertilizer and chemicals plant. I ran the SQL databases behind 7 operational areas and built the SQL reports and 15+ Power BI reports that the managers of 4 of these departments and senior management used.
- 🗄️ **6 years part-time as an IT specialist** before that, mostly database administration
- 🎓 **M.Sc. International Information Systems** at FAU Erlangen-Nürnberg (in progress)
- 🎓 **Master's degree, Business Administration (Strategic Management)**, Allameh Tabataba'i University, alongside my job; thesis on big data analytics capability (survey of 59 companies, SmartPLS)
- 🎓 **B.Sc. Computer Engineering – Software**, Islamic Azad University, Central Tehran Branch
- 🔍 Looking for an **analytics engineering or BI role**, available immediately

---

## 🚀 Featured projects

| Project | Shows | Tools | Case study |
|---|---|---|---|
| 🏭 [Plant operations dashboard](https://github.com/mhmmdhaghjoo/plant-operations-dashboard) | A management report for a production plant: plan vs actual, downtime, energy | SQL · Power BI · DAX | [Read](https://mhmmdhaghjoo.github.io/plant-operations/) |
| 👥 [People analytics](https://github.com/mhmmdhaghjoo/people-analytics) | An HR pipeline end to end: messy exports → star schema with data checks → resignation-risk and pay-gap models → Power BI | Python · SQL · Power BI | [Read](https://mhmmdhaghjoo.github.io/people-analytics/) |
| 🛒 [Sales analytics](https://github.com/mhmmdhaghjoo/sales-analytics) | A yearly sales review on public invoice data: KPIs, price-volume-mix, ABC/XYZ, customer segments, forecast and plan vs actual | Python · pandas · seaborn · statsmodels | [Read](https://mhmmdhaghjoo.github.io/sales-analytics/) |
| ⚡ [Energy data pipeline](https://github.com/mhmmdhaghjoo/energy-pipeline-fabric) | A pipeline that runs every morning: SMARD API → lakehouse → data checks → Direct Lake model → Power BI | Microsoft Fabric · PySpark · Power BI · DAX | [Read](https://mhmmdhaghjoo.github.io/energy-pipeline/) |

### 🏭 [Plant operations dashboard](https://github.com/mhmmdhaghjoo/plant-operations-dashboard)

A management report for a fictional nitrogen-fertilizer plant, built on two years of synthetic data.

| | |
|---|---|
| 🎯 **Questions it answers** | Are we on plan? Which failures cost the most tonnes? Why is gas per tonne above the norm? |
| 🗃️ **Data** | SQL star schema; messy source files cleaned in SQL (Persian digits, duplicates, Jalali dates) |
| 📊 **Report** | Power BI with 24 DAX measures, a Pareto of downtime causes, KPI tracking against plan |
| 📅 **Hardest part** | Jalali and Gregorian calendars in one model |

<a href="https://github.com/mhmmdhaghjoo/plant-operations-dashboard">
  <img src="https://raw.githubusercontent.com/mhmmdhaghjoo/plant-operations-dashboard/main/docs/img/overview.jpg" alt="Plant overview page of the dashboard" width="100%">
</a>

### 👥 [People analytics](https://github.com/mhmmdhaghjoo/people-analytics)

A fictional manufacturer with about 800 employees. 24 monthly HR exports in two formats are cleaned in Python,
loaded to a SQL database and checked: headcount must equal last month plus hires minus leavers, every month.

| | |
|---|---|
| 🎯 **Questions it answers** | Who leaves, and when? Where is absence highest? Is there a gender pay gap? Who might resign next? |
| 🧪 **Analysis** | A resignation-risk model tested on a later date than it was trained on, with a fairness check by gender and age; raw and adjusted pay gap |
| 📊 **Report** | Power BI on the database: five pages, 24 DAX measures |

<a href="https://github.com/mhmmdhaghjoo/people-analytics">
  <img src="https://raw.githubusercontent.com/mhmmdhaghjoo/people-analytics/main/reports/powerbi/1_overview.jpg" alt="Workforce overview page of the people analytics report" width="100%">
</a>

### 🛒 [Sales analytics](https://github.com/mhmmdhaghjoo/sales-analytics)

The yearly sales review of an online wholesaler, in Python on two years of public invoice data (UCI Online Retail II,
about one million lines). Net sales grew 1.9 % while units fell 7 %, and a plan built on the best forecast was checked against actual sales by month and country.

| | |
|---|---|
| 🎯 **Questions it answers** | Did we grow, and why? Which products make the money? Who will buy next season? How good was the plan? |
| 🔍 **Checks** | A rise in cancellations turned out to be one order entered and cancelled within 16 minutes |
| 📈 **Forecast** | Three methods tested on a half-year they had not seen; the simplest one won |

<a href="https://github.com/mhmmdhaghjoo/sales-analytics">
  <img src="https://raw.githubusercontent.com/mhmmdhaghjoo/sales-analytics/main/reports/figures/plan_variance.png" alt="Plan against actual by month and the variance by country from the sales analytics project" width="100%">
</a>

### ⚡ [Energy data pipeline in Microsoft Fabric](https://github.com/mhmmdhaghjoo/energy-pipeline-fabric)

German electricity data (Bundesnetzagentur | SMARD.de, CC BY 4.0) loaded every morning by a Fabric pipeline,
checked, and reported in Power BI. Every Fabric item is created by code.

| | |
|---|---|
| ⏱️ **Pipeline** | Daily schedule; ingest, Delta MERGE, star schema, data checks; each step runs only if the one before succeeded |
| 🔍 **Checks** | Seven checks stop the run on a failure. The first run found a retired series and 954 hours of negative residual load |
| 📊 **Report** | Direct Lake semantic model with DAX measures; a page for the energy mix and one for pipeline health |

<a href="https://github.com/mhmmdhaghjoo/energy-pipeline-fabric">
  <img src="https://raw.githubusercontent.com/mhmmdhaghjoo/energy-pipeline-fabric/main/docs/img/report_overview.png" alt="Power BI report of the energy data pipeline" width="100%">
</a>

---

## 🧰 Toolbox

| Area | Tools |
|---|---|
| 🗄️ **SQL** | reporting queries, star schemas, data-quality checks |
| 🏗️ **Data pipelines** | Microsoft Fabric (lakehouse, pipelines, notebooks), PySpark, Delta Lake |
| 📊 **BI & reporting** | Power BI, DAX, Microsoft Fabric, Excel with Power Query |
| 🐍 **Python** | pandas, matplotlib, seaborn, statsmodels, scikit-learn, psycopg, SQLAlchemy, pytest |
| 🔧 **Version control & DevOps** | Git, GitHub, Azure DevOps |

## 🌍 Languages

🇬🇧 English **C1** &nbsp;·&nbsp; 🇩🇪 German **B1**

---

## 🇩🇪 Auf Deutsch

- 🏭 **5 Jahre Information Systems Specialist** in einem Werk für Düngemittel und Chemikalien: Ich habe die SQL-Datenbanken für 7 Betriebsbereiche betreut und die SQL-Berichte und über 15 Power-BI-Berichte erstellt, mit denen die Leiter von 4 dieser Abteilungen und die Geschäftsleitung gearbeitet haben.
- 🗄️ **Davor 6 Jahre IT Specialist in Teilzeit**, vor allem Datenbankadministration
- 🎓 **M.Sc. International Information Systems** an der FAU Erlangen-Nürnberg (laufend)
- 🎓 **Masterabschluss Business Administration (Strategic Management)**, Allameh Tabataba'i University, berufsbegleitend; Masterarbeit zur Big-Data-Analytics-Fähigkeit (Befragung in 59 Unternehmen, SmartPLS)
- 🔍 Gesucht: eine **Stelle in Analytics Engineering oder BI**, ab sofort

| Projekt | Inhalt | Fallstudie |
|---|---|---|
| 🏭 [Plant operations dashboard](https://github.com/mhmmdhaghjoo/plant-operations-dashboard) | Management-Bericht für ein Werk: Plan gegen Ist, Stillstände, Energie (SQL, Power BI) | [Lesen](https://mhmmdhaghjoo.github.io/de/plant-operations/) |
| 👥 [People analytics](https://github.com/mhmmdhaghjoo/people-analytics) | HR-Pipeline: Exporte bereinigen, Sternschema mit Datenprüfungen, Fluktuations- und Entgeltanalyse, Power BI | [Lesen](https://mhmmdhaghjoo.github.io/de/people-analytics/) |
| 🛒 [Sales analytics](https://github.com/mhmmdhaghjoo/sales-analytics) | Jährliche Vertriebsanalyse auf öffentlichen Rechnungsdaten: KPIs, Preis-Mengen-Mix, Kundensegmente, Prognosetest (Python) | [Lesen](https://mhmmdhaghjoo.github.io/de/sales-analytics/) |
| ⚡ [Energiedaten-Pipeline](https://github.com/mhmmdhaghjoo/energy-pipeline-fabric) | Tägliche Pipeline in Microsoft Fabric: SMARD-API, Lakehouse, Datenprüfungen, Direct-Lake-Modell, Power BI | [Lesen](https://mhmmdhaghjoo.github.io/de/energy-pipeline/) |

Jedes Repository hat eine deutsche README (`README.de.md`). Portfolio auf Deutsch: [mhmmdhaghjoo.github.io/de](https://mhmmdhaghjoo.github.io/de/)
