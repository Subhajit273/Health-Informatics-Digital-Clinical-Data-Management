# Health Informatics: Digital Clinical Data Management (RHS)

## 📌 Project Overview
This project addresses the challenge of fragmented patient data across a **Regional Health System (RHS)**. The goal was to implement a **Master Data Management (MDM)** framework that consolidates clinical data from multiple sources into a single, reliable "Golden Record" for each patient.

## 🛠️ Tech Stack
* **Database:** [e.g., SQL / PostgreSQL]
* **Language:** [e.g., Python / Java]
* **Tools:** [e.g., ThingsBoard / MDM Tools]
* **Concepts:** Master Data Management (MDM), Data Governance, Survivorship Logic.

## 🚀 Key Features
* **MDM Survivorship Logic:** Implemented rules-based logic to resolve conflicts between data sources (e.g., prioritizing the most recent clinical update over older administrative data).
* **Data Consolidation:** Integrated disparate data points (Patient IDs, Lab Results, Demographics) into a unified schema.
* **Clinical Integrity:** Ensured data accuracy and health informatics standards were maintained throughout the ETL process.

## 📊 Logic & Workflow
The core of this project is the **Survivorship Logic**. When two sources provided different addresses or phone numbers for the same Patient ID, the system followed these rules:
1. **Recency:** Use the record with the most recent timestamp.
2. **Source Trust:** Prioritize clinical systems over external billing systems for medical data.
3. **Completeness:** Select the record with the fewest null values.

## 📂 Project Structure
* `/data`: Sample clinical data schemas.
* `/scripts`: Logic for data cleaning and survivorship.
* `/docs`: Architecture diagrams for the RHS workflow.
