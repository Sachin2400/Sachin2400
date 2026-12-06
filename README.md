<!-- Top Section with Banner and Profile Picture Side-by-Side -->
<table width="100%" border="0" cellspacing="0" cellpadding="0">
  <tr>
    <td width="80%" valign="top">
      <!-- Dynamic Glowing Banner Header -->
      <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=0,163a6b,f5c542&height=180&section=header&text=Sachin%20Choudhary&fontSize=46&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Data%20Analytics%20%E2%80%A2%20SQL%20%26%20Business%20Intelligence&descSize=18&descAlignY=65&descColor=f5c542" alt="Sachin Choudhary Header Banner" width="100%" />
    </td>
    <td width="20%" align="center" valign="middle">
      <img src="assets/photo.png" alt="Sachin Choudhary" width="180" style="border-radius: 70%; border: 2px solid #f5c542;" />
    </td>
  </tr>
</table>

<div align="center">
  <!-- Animated Typing Tagline -->
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1000&color=F5C542&center=true&vCenter=true&width=640&lines=Designing+End-to-End+SQL+Data+Warehouses;Building+Exploratory%2C+YoY+%26+RFM+Analytics;Crafting+Indexed+KPI+Views+%26+Data+Pipelines" alt="Typing SVG Animation" />
  </a>

  <br><br>

  <!-- Quick Links & Status Badges -->
  <a href="https://linkedin.com/in/sachin-choudhary-391509410" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-Profile-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:sachin24250@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact_Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <img src="https://img.shields.io/badge/Status-Open_To_Work-2ECC71?style=for-the-badge&logo=codesandbox&logoColor=white" alt="Hiring Status" />
  <img src="https://img.shields.io/badge/Focus-Data_Analytics_%7C_SQL_%7C_Python-163a6b?style=for-the-badge" alt="Core Focus" />

</div>

<br>
<br>

<!-- section: about -->
<table width="100%" border="0" cellspacing="0" cellpadding="0">
  <tr>
    <td width="65%" valign="top">
      <h2>🚀 About Me</h2>
      <p>I am a <strong>Data Analyst &amp; SQL Data Engineer</strong> specializing in <strong>MS SQL Server (T-SQL) Data Warehousing</strong>, <strong>Exploratory Data Analysis (EDA)</strong>, and <strong>Python Data &amp; Predictive Analytics</strong>.</p>
      <p>I focus on turning raw, messy operational datasets into clean Star-Schema warehouses, actionable customer/product KPIs, indexed reporting views, and reliable data pipelines.</p>
    </td>
    <td width="35%" align="center" valign="middle">
      <img src="https://skillicons.dev/icons?i=py,sklearn,sqlite,fastapi&perline=2" alt="Data Analytics Stack" width="120" />
    </td>
  </tr>
</table>

<br>
<br>

<!-- section: SQL & Data Warehousing Projects -->
<h2>🗄️ Data Warehousing &amp; Business Analytics (MS SQL Server / T-SQL)</h2>

<!-- SQL Project 1 -->
<details open>
  <summary><b>🏗️ End-to-End SQL Data Warehouse &amp; Star-Schema Modeling</b></summary>
  <br>
  <table width="100%">
    <tr>
      <td width="12%" align="center" style="font-size: 32px;">🏗️</td>
      <td>
        <strong>Medallion Architecture (Bronze → Silver → Gold)</strong> | <a href="https://github.com/Sachin2400/sql-data-warehouse-star-schema">GitHub Repository</a>
        <br><br>
        <ul>
          <li><strong>Ingestion &amp; ETL Automation:</strong> Built parameterized T-SQL stored procedures (<code>bronze.load_bronze</code>, <code>silver.load_silver</code>) with <code>BULK INSERT</code>, batch timing, and <code>TRY/CATCH</code> diagnostics.</li>
          <li><strong>Data Cleansing &amp; SCD-2 Repair:</strong> Deduplicated CRM customer snapshots via <code>ROW_NUMBER()</code>, fixed overlapping product effective dates with <code>LEAD()</code>, sanitized malformed <code>YYYYMMDD</code> dates with <code>TRY_CONVERT</code>, and reconciled revenue totals.</li>
          <li><strong>Star Schema &amp; Quality Gate:</strong> Modeled <code>gold.dim_customers</code> (1,800 rows), <code>gold.dim_products</code> (26 active SKUs), and <code>gold.fact_sales</code> (15,014 rows) passing automated integrity checks with 0 defects.</li>
        </ul>
      </td>
    </tr>
  </table>
</details>

<!-- SQL Project 2 -->
<details open>
  <summary><b>📊 Exploratory Data Analysis &amp; Trend Analytics (SQL &amp; EDA)</b></summary>
  <br>
  <table width="100%">
    <tr>
      <td width="12%" align="center" style="font-size: 32px;">📊</td>
      <td>
        <strong>Modular T-SQL Analytical Suite</strong> | <a href="https://github.com/Sachin2400/sql-eda-trend-analysis">GitHub Repository</a>
        <br><br>
        <ul>
          <li><strong>Time-Series &amp; Growth Tracking:</strong> Evaluated YoY &amp; MoM revenue expansion across 2022–2025 ($17.64M total revenue, 10,887 orders) using CTEs, <code>DATETRUNC</code>, and <code>LAG()</code> window functions.</li>
          <li><strong>Cumulative &amp; Moving Metrics:</strong> Computed YTD running totals, all-time cumulative revenue, and 3-month/6-month moving averages via explicit <code>ROWS BETWEEN</code> window frames.</li>
          <li><strong>Pareto &amp; Product Benchmarking:</strong> Applied <code>ROW_NUMBER</code>, <code>DENSE_RANK</code>, <code>NTILE(4)</code>, and <code>CASE</code> logic to surface 80/20 revenue drivers and benchmark SKU trajectories against historical averages.</li>
        </ul>
      </td>
    </tr>
  </table>
</details>

<!-- SQL Project 3 -->
<details open>
  <summary><b>🎯 Customer Segmentation &amp; Indexed Business KPI Views</b></summary>
  <br>
  <table width="100%">
    <tr>
      <td width="12%" align="center" style="font-size: 32px;">🎯</td>
      <td>
        <strong>RFM Segmentation, Reusable BI Views &amp; Index Tuning</strong> | <a href="https://github.com/Sachin2400/sql-customer-segmentation-kpi-views">GitHub Repository</a>
        <br><br>
        <ul>
          <li><strong>Behavioral Segmentation:</strong> Implemented Spend-Tenure tiers (<code>VIP</code>, <code>Regular</code>, <code>New</code>) and 5-quintile <code>NTILE(5)</code> RFM segmentation (<code>Champions</code>, <code>Loyal</code>, <code>At Risk</code>, <code>Hibernating</code>).</li>
          <li><strong>Reusable KPI Layer:</strong> Consolidated order volume, total revenue, AOV, monthly revenue, gross margin, and recency into BI-ready views (<code>vw_customer_kpi_report</code>, <code>vw_product_kpi_report</code>, <code>vw_monthly_executive_kpis</code>).</li>
          <li><strong>Indexing Optimization:</strong> Built covering non-clustered indexes and schema-bound Indexed (Materialized) Views with <code>UNIQUE CLUSTERED INDEX</code>, cutting monthly aggregation I/O from 97 to 2 logical reads (<strong>97.9% reduction</strong>).</li>
        </ul>
      </td>
    </tr>
  </table>
</details>

<br>
<br>

<!-- section: Data Pipelines & Predictive Analytics -->
<h2>📈 Data Pipelines &amp; Predictive Analytics (Python)</h2>

<details open>
  <summary><b>🛡️ Anomaly Detection, Fraud &amp; Data Quality Pipelines</b></summary>
  <br>
  <table width="100%">
    <tr>
      <td width="12%" align="center" style="font-size: 32px;">🛡️</td>
      <td>
        <strong>Automated Data Quality &amp; Risk Analytics</strong> | <a href="https://github.com/Sachin2400/guardai-anomaly-detection-pipeline">GuardAI Anomaly Pipeline</a> • <a href="https://github.com/Sachin2400/fraud-detection-system">Fraud Detection</a> • <a href="https://github.com/Sachin2400/schema-drift-ingestion-gateway">Schema Drift Gateway</a>
        <br><br>
        <ul>
          <li><strong>GuardAI Anomaly Pipeline:</strong> Isolation Forest anomaly detection, Population Stability Index (PSI) drift checks, and spaCy NER PII masking.</li>
          <li><strong>Fraud Detection System:</strong> Schema-validated ingestion with rolling-window feature engineering for transactional risk scoring.</li>
          <li><strong>Schema Drift Gateway:</strong> Automated schema drift monitoring, validation gates, and alerting across data ingestion pipelines.</li>
        </ul>
      </td>
    </tr>
  </table>
</details>

<details open>
  <summary><b>📉 Predictive Modeling (Customer Churn &amp; Property Valuation)</b></summary>
  <br>
  <table width="100%">
    <tr>
      <td width="12%" align="center" style="font-size: 32px;">📉</td>
      <td>
        <strong>Classification &amp; Regression Analytics</strong> | <a href="https://github.com/Sachin2400/Customer-Churn-Prediction">Customer Churn Prediction</a> • <a href="https://github.com/Sachin2400/Property-prediction-data">Property Price Prediction</a>
        <br><br>
        <ul>
          <li><strong>Customer Churn Prediction:</strong> Classification model identifying high-risk churning customers from demographic, account, and behavioral features.</li>
          <li><strong>Property Valuation:</strong> Regression analytics estimating housing prices based on location and structural attributes.</li>
        </ul>
      </td>
    </tr>
  </table>
</details>

<br>
<br>

<!-- section: technical stack -->
<div align="center">
  <h2>🧰 Analytics &amp; Data Toolbox</h2>
  <br>
  <img src="https://img.shields.io/badge/MS%20SQL%20Server-T--SQL-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" alt="MS SQL Server" />
  <img src="https://img.shields.io/badge/Python-Data%20Analytics-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Scikit--Learn-Predictive%20ML-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-Learn" />
  <img src="https://img.shields.io/badge/FastAPI-Data%20Services-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <br><br>
  <img src="https://skillicons.dev/icons?i=py,sklearn,sqlite,fastapi,git,github,vscode" alt="Skills Toolbox" />
</div>

<br>
<br>

<!-- section: stats -->
<div align="center">
  <h2>📈 GitHub Highlights &amp; Core Stack</h2>
  <br>
  <img src="https://img.shields.io/badge/Profile-Sachin2400-0d1117?style=for-the-badge&logo=github&logoColor=f5c542" alt="GitHub Profile" />
  <img src="https://img.shields.io/badge/Core%20Stack-T--SQL%20%7C%20Star%20Schema%20%7C%20EDA%20%7C%20Python-163a6b?style=for-the-badge" alt="Core Stack" />
</div>

<br>
<br>

<!-- section: contact -->
<div align="center">
  <h3>Connect with me:</h3>
  <a href="https://linkedin.com/in/sachin-choudhary-391509410" target="_blank">LinkedIn</a> • <a href="mailto:sachin24250@gmail.com">Email</a>
</div>
