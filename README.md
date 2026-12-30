<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:090d16,50:0891b2,100:059669&height=175&section=header&text=Khushboo%20Kewat&fontSize=44&fontColor=f8fafc&fontAlignY=38&desc=Backend%20%26%20Data%20Engineer%20%7C%20AWS%20Serverless%20%E2%80%A2%20PySpark%20%E2%80%A2%20Airflow%20%E2%80%A2%20REST%20APIs&descSize=16&descAlignY=63&descColor=cbd5e1" alt="Khushboo Kewat Banner" width="100%" />

  <p>
    <a href="https://khushboo1234-kewat.github.io/">
      <img src="https://img.shields.io/badge/Live_Portfolio-khushboo1234--kewat.github.io-0891b2?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" />
    </a>
    <a href="https://www.linkedin.com/in/khushboo-kewat-91h">
      <img src="https://img.shields.io/badge/LinkedIn-khushboo--kewat--91h-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
    </a>
    <a href="mailto:kewatkhushboo790@gmail.com">
      <img src="https://img.shields.io/badge/Email-kewatkhushboo790%40gmail.com-0f172a?style=for-the-badge&logo=gmail&logoColor=22d3ee" alt="Email" />
    </a>
  </p>
</div>

---

### Engineering Focus

Backend & Data Engineer based in **Mumbai, India** with **8 months of industry experience at Sapio Analytics** across Data Analytics, Software Testing/UAT, and **Backend Data Engineering**.

- **Cloud & Local ETL Pipelines**: Built automated data pipelines locally with **Python, PySpark, Apache Airflow, and Docker**, and on AWS using **S3, Lambda, EventBridge, Step Functions, AWS Glue (PySpark), DynamoDB, and Athena**.
- **UIIE / Central Intelligence Platform**: Contributed across **Raw → Bronze → Staging → Deduplication / Entity Resolution → Silver Enrichment → Gold 360** publishing (`person_360`, `household_360`, `location_360`, household membership, and explainability datasets).
- **Backend APIs & Reliability**: Built backend REST APIs serving client-side applications and **AI Calling** workflows, paired with technical architecture documentation and data-quality validation (null handling, normalization, outliers, entity matching).
- **Education**: B.Tech in Computer Technology (2023–2027, CGPA **7.78**) at Ratan Tata Maharashtra State Skills University, Kharghar.

---

### Production Pipeline Pattern

```mermaid
flowchart LR
    subgraph Ingestion ["1. Ingestion & State"]
        A[Raw Sources] --> B[Amazon S3 Bronze]
        B --> C[EventBridge + Lambda]
        C --> D[(DynamoDB State)]
    end
    subgraph Processing ["2. Quality & Resolution"]
        C --> E[AWS Glue / PySpark Staging]
        E --> F[Deduplication & Entity Matching]
        F --> G[Step Functions: Silver Enrichment]
    end
    subgraph Serving ["3. Gold 360 & APIs"]
        G --> H[Gold: person_360 / household_360 / location_360]
        H --> I[Amazon Athena Validation]
        H --> J[REST APIs & AI Calling]
    end
```

---

### Core Technology Stack

**Cloud, Data & Orchestration**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![AWS](https://img.shields.io/badge/AWS_Glue_%7C_Lambda_%7C_S3_%7C_SFN-232F3E?style=flat-square&logo=amazonaws&logoColor=FF9900)
![Airflow](https://img.shields.io/badge/Apache_Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)

**Backend, Databases & Frontend**  
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Django](https://img.shields.io/badge/Django_REST-092E20?style=flat-square&logo=django&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=flat-square&logo=mongodb&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-005C84?style=flat-square&logo=mysql&logoColor=white)

---

### Selected Repositories

| Repository | Focus | Stack | Links |
| :--- | :--- | :--- | :--- |
| **[medallion-pyspark-airflow-pipeline](https://github.com/Khushboo1234-kewat/medallion-pyspark-airflow-pipeline)** | Bronze → Silver → Gold 360 ETL with CI tests | Python, Airflow, Docker, pytest | [Code](https://github.com/Khushboo1234-kewat/medallion-pyspark-airflow-pipeline) |
| **[AutoInsight_ML](https://github.com/Khushboo1234-kewat/AutoInsight_ML)** | No-code MLOps & hyperparameter tuning platform | FastAPI, React 18, MongoDB, Optuna | [Live Demo](https://auto-insight-ml.vercel.app) • [Code](https://github.com/Khushboo1234-kewat/AutoInsight_ML) |
| **[field-force-management-system](https://github.com/Khushboo1234-kewat/field-force-management-system)** | Full-stack RBAC task & visit analytics platform | Django REST, React, TypeScript | [Live Demo](https://khushboo1234-kewat.github.io/field-force-management-system/) • [Code](https://github.com/Khushboo1234-kewat/field-force-management-system) |
| **[Nyaya_Shield-legal-bot](https://github.com/Khushboo1234-kewat/Nyaya_Shield-legal-bot)** | AI legal assistant for IPC, CrPC & IT Act (5★) | Flask, NLP, PostgreSQL, JWT | [Code](https://github.com/Khushboo1234-kewat/Nyaya_Shield-legal-bot) |
| **[youtube-trending-pipeline](https://github.com/Khushboo1234-kewat/youtube-trending-pipeline)** | Automated trending video ETL pipeline | Python, ETL | [Code](https://github.com/Khushboo1234-kewat/youtube-trending-pipeline) |
| **[criminal-face-generator](https://github.com/Khushboo1234-kewat/criminal-face-generator)** | Prompt-to-face synthesis web app | PyTorch, Diffusers, Stable Diffusion, Gradio | [Code](https://github.com/Khushboo1234-kewat/criminal-face-generator) |

---

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Khushboo1234-kewat&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=22d3ee&icon_color=34d399&text_color=cbd5e1" alt="Khushboo's GitHub Stats" height="165" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Khushboo1234-kewat&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=22d3ee&text_color=cbd5e1" alt="Top Languages" height="165" />
</div>
