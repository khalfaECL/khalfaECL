# Youssef Khalfa

**Data & AI Engineer** · Paris, France · Available now for a permanent role (CDI)  
[Email me](mailto:youssef.khalfa1@gmail.com) · [LinkedIn](https://www.linkedin.com/in/youssef-khalfa-a16224227/) · French (C1) · English (B2+)

I build data pipelines and search tools for retail and industrial teams. I use Python and SQL on Google Cloud, with Cloud Run for processing and BigQuery for analytics.

At **Retail 4 Brands**, I built a production pipeline that let a partner track competitors’ prices across **216 websites** in one report. During that six-month internship in 2026, I also automated recovery for failed jobs and added checks for unusual prices and schema changes.

## Selected projects

### [PipeMedic](https://github.com/khalfaECL/alpha-pipemedic) · Data reliability

Filling in a missing exchange rate with `1` can make a test pass while distorting revenue. That’s one of [12 failure scenarios](https://github.com/khalfaECL/alpha-pipemedic/blob/main/docs/chaos_matrix.md) I designed for PipeMedic. Its [LangGraph workflow](https://github.com/khalfaECL/alpha-pipemedic/blob/main/src/pipemedic/graph/workflow.py) tests proposed SQL fixes in isolation with dbt and flags ambiguous cases for human review.

### [HexaRail](https://github.com/khalfaECL/HEXARAIL-RAG-System) · Search for rail maintenance teams

An engineer can attach a photo of a part, ask a question in French and check the answer against the original manual. The [multimodal RAG pipeline](https://github.com/khalfaECL/HEXARAIL-RAG-System/blob/main/backend/services/rag/pipeline.py) uses CLIP and Milvus to find relevant pages and cite them in the response.

### [CloudCost](https://github.com/khalfaECL/cloudcost-finops) · Cloud cost analysis

CloudCost uses simulated AWS bills to trace spending spikes to individual teams and services. Its [SQL model](https://github.com/khalfaECL/cloudcost-finops/blob/main/dbt_project/models/marts/fct_waste_report.sql) uses CPU data to flag idle or underused instances and estimate monthly savings.

### [E-commerce data platform](https://github.com/khalfaECL/ecom-data-platform) · Pipeline orchestration

I used [Dagster](https://github.com/khalfaECL/ecom-data-platform/blob/main/dagster_project/assets.py) to orchestrate two data flows, one for products in MongoDB and one for customers and carts in PostgreSQL. [PySpark transformations](https://github.com/khalfaECL/ecom-data-platform/blob/main/src/spark/transformations.py) calculate revenue by category and rank customers by spending.

## Background

I studied optimization and operations research at **École Centrale Casablanca**, then earned my engineering degree in computer science at **École Centrale de Lyon**.

- At **ESITH**, I developed [line-balancing algorithms](https://github.com/khalfaECL/FLB-Line-Balancing) that helped raise production line efficiency from **78% to 94%**.
- At **Super Cables**, I wrote scripts to flag discrepancies between factory records and inventory in Sage X3.

[Request my CV and recommendation letter](mailto:youssef.khalfa1@gmail.com?subject=CV%20and%20recommendation%20letter) in English or French.

<details>
<summary>Présentation en français</summary>

Ingénieur diplômé de l’École Centrale de Lyon, je recherche un **CDI en data engineering à Paris**. Je suis disponible immédiatement.

Chez Retail 4 Brands, j’ai conçu un pipeline qui collecte les prix de 216 sites pour permettre à un partenaire de suivre les tarifs de ses concurrents. Je travaille aujourd’hui sur [PipeMedic](https://github.com/khalfaECL/alpha-pipemedic), un outil qui teste les corrections SQL et signale les anomalies qui nécessitent une décision humaine.

[Demander mon CV et ma lettre de recommandation](mailto:youssef.khalfa1@gmail.com?subject=CV%20et%20lettre%20de%20recommandation)

</details>
