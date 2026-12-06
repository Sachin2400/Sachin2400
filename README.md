<!-- Top Section with Banner and Profile Picture Side-by-Side -->
<table width="100%" border="0" cellspacing="0" cellpadding="0">
  <tr>
    <td width="80%" valign="top">
      <!-- Dynamic Glowing Banner Header -->
      <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=0,163a6b,f5c542&height=180&section=header&text=Sachin%20Choudhary&fontSize=46&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Data%20Engineer%20%E2%80%A2%20SQL%20%26%20Analytics%20%E2%80%A2%20Full-Stack%20Developer&descSize=18&descAlignY=65&descColor=f5c542" alt="Sachin Choudhary Header Banner" width="100%" />
    </td>
    <td width="20%" align="center" valign="middle">
      <img src="assets/photo.png" alt="Sachin Choudhary" width="180" style="border-radius: 70%; border: 2px solid #f5c542;" />
    </td>
  </tr>
</table>

<div align="center">
  <!-- Animated Typing Tagline -->
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1000&color=F5C542&center=true&vCenter=true&width=640&lines=Designing+End-to-End+SQL+Data+Warehouses;Building+Real-Time+Data+%26+ML+Pipelines;Engineering+Scalable+Full-Stack+Web+Apps" alt="Typing SVG Animation" />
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
  <img src="https://img.shields.io/badge/Focus-SQL_%7C_Data_Pipelines_%7C_MERN-163a6b?style=for-the-badge" alt="Core Focus" />

</div>

<br>
<br>

<!-- section: about -->
<table width="100%" border="0" cellspacing="0" cellpadding="0">
  <tr>
    <td width="65%" valign="top">
      <h2>🚀 About Me</h2>
      <p>I am a <strong>Data &amp; Full-Stack Software Engineer</strong> building end-to-end <strong>MS SQL Server (T-SQL) Data Warehouses</strong>, <strong>Python/FastAPI Data &amp; ML Pipelines</strong>, and <strong>MERN Stack Web Applications</strong>.</p>
      <p>My work spans multi-layer Medallion ETL modeling, advanced SQL exploratory &amp; RFM analytics, indexed KPI reporting views, real-time anomaly/fraud detection pipelines, and responsive full-stack web platforms.</p>
    </td>
    <td width="35%" align="center" valign="middle">
      <img src="https://skillicons.dev/icons?i=py,fastapi,react,nodejs,mongodb,js&perline=3" alt="Core Engineering Stack" width="170" />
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

<!-- section: Data Pipelines, AI & Backend Systems -->
<h2>⚙️ Data Pipelines, Applied ML &amp; Backend Systems (Python / FastAPI)</h2>

<details open>
  <summary><b>🛡️ GuardAI Anomaly Detection &amp; PII Masking Pipeline</b></summary>
  <br>
  <table width="100%">
    <tr>
      <td width="12%" align="center" style="font-size: 32px;">🛡️</td>
      <td>
        <strong>Anomaly Detection &amp; Data Privacy Service</strong> | <a href="https://github.com/Sachin2400/guardai-anomaly-detection-pipeline">GitHub Repository</a>
        <br><br>
        <ul>
          <li><strong>ML &amp; Drift Monitoring:</strong> Combines Isolation Forest anomaly detection with Population Stability Index (PSI) drift checks and spaCy NER PII masking, served via FastAPI.</li>
        </ul>
      </td>
    </tr>
  </table>
</details>

<details>
  <summary><b>🚨 Real-Time Fraud Detection &amp; Schema Drift Pipelines</b></summary>
  <br>
  <table width="100%">
    <tr>
      <td width="12%" align="center" style="font-size: 32px;">🚨</td>
      <td>
        <strong>Streaming Validation &amp; Ingestion Reliability</strong> | <a href="https://github.com/Sachin2400/fraud-detection-system">Fraud Detection</a> • <a href="https://github.com/Sachin2400/schema-drift-ingestion-gateway">Schema Drift Gateway</a>
        <br><br>
        <ul>
          <li><strong>Fraud Detection System:</strong> Modular real-time fraud pipeline with schema-validated ingestion and rolling-window feature engineering.</li>
          <li><strong>Schema Drift Gateway:</strong> Automated schema drift detection, validation gates, and alerting for upstream ingestion pipelines.</li>
        </ul>
      </td>
    </tr>
  </table>
</details>

<details>
  <summary><b>🔐 Enterprise MCP Gateway &amp; Distributed Saga Orchestrator</b></summary>
  <br>
  <table width="100%">
    <tr>
      <td width="12%" align="center" style="font-size: 32px;">🔐</td>
      <td>
        <strong>Secure Agent Tooling &amp; Fault-Tolerant Transactions</strong> | <a href="https://github.com/Sachin2400/enterprise-mcp-gateway">Enterprise MCP Gateway</a> • <a href="https://github.com/Sachin2400/saga_orchestrator">Saga Orchestrator</a>
        <br><br>
        <ul>
          <li><strong>Enterprise MCP Gateway:</strong> Multi-agent data gateway enforcing SQL injection prevention, PII masking, and role-based access control (RBAC).</li>
          <li><strong>Saga Orchestrator:</strong> Distributed saga orchestrator built with <code>asyncio</code> + SQLite WAL persistence supporting compensating transactions and crash recovery.</li>
        </ul>
      </td>
    </tr>
  </table>
</details>

<details>
  <summary><b>📉 Predictive Analytics (Customer Churn &amp; Property Valuation)</b></summary>
  <br>
  <table width="100%">
    <tr>
      <td width="12%" align="center" style="font-size: 32px;">📉</td>
      <td>
        <strong>Supervised ML Modeling Notebooks</strong> | <a href="https://github.com/Sachin2400/Customer-Churn-Prediction">Customer Churn</a> • <a href="https://github.com/Sachin2400/Property-prediction-data">Property Price Prediction</a>
        <br><br>
        <ul>
          <li>Classification and regression workflows modeling customer retention risk and real-estate pricing from demographic and feature datasets.</li>
        </ul>
      </td>
    </tr>
  </table>
</details>

<br>
<br>

<!-- section: Full-Stack Web Applications -->
<h2>💻 Full-Stack Web Applications (MERN &amp; Django/React)</h2>

<!-- Web Project 1: E-Commerce -->
<details>
  <summary><b>🛒 MERN E-Commerce Platform</b></summary>
  <br>
  <table width="100%">
    <tr>
      <td width="12%" align="center" style="font-size: 32px;">🛒</td>
      <td>
        <strong>Full-Featured E-Commerce Ecosystem</strong> | <a href="https://github.com/Sachin2400/mern-ecommerce-platform">GitHub Repository</a>
        <br><br>
        <ul>
          <li><strong>Backend Architecture:</strong> Express &amp; Node.js REST API with JWT authentication, Admin/Customer RBAC, and Cloudinary media hosting.</li>
          <li><strong>Database &amp; Frontend:</strong> MongoDB models for products, carts, and orders paired with a React search, filter, and admin dashboard UI.</li>
        </ul>
      </td>
    </tr>
  </table>
</details>

<!-- Web Project 2: Booking App -->
<details>
  <summary><b>🏨 MERN Hotel &amp; Resource Booking Platform</b></summary>
  <br>
  <table width="100%">
    <tr>
      <td width="12%" align="center" style="font-size: 32px;">🏨</td>
      <td>
        <strong>Real-Time Reservation &amp; Booking System</strong> | <a href="https://github.com/Sachin2400/MERN-Booking-App-main">GitHub Repository</a>
        <br><br>
        <ul>
          <li><strong>Reservation Engine:</strong> Real-time availability validation, date-range pricing, HTTP-only cookie JWT auth, Multer photo streaming, and interactive React calendar UI.</li>
        </ul>
      </td>
    </tr>
  </table>
</details>

<!-- Web Project 3: Disease Predictor App -->
<details>
  <summary><b>🩺 Clinical Diagnostics &amp; Disease Predictor App</b></summary>
  <br>
  <table width="100%">
    <tr>
      <td width="12%" align="center" style="font-size: 32px;">🩺</td>
      <td>
        <strong>ML Health Intelligence Platform</strong> | <a href="https://github.com/Sachin2400/Disease-Predictor-Application">GitHub Repository</a>
        <br><br>
        <ul>
          <li><strong>Full-Stack Integration:</strong> Connects an SVM machine learning classifier and Django REST Framework backend to a React 18 interface for real-time symptom analysis and care guidance.</li>
        </ul>
      </td>
    </tr>
  </table>
</details>

<!-- Web Project 4: YouTube Clone -->
<details>
  <summary><b>📺 Video Streaming Frontend (YouTube Clone)</b></summary>
  <br>
  <table width="100%">
    <tr>
      <td width="12%" align="center" style="font-size: 32px;">📺</td>
      <td>
        <strong>High-Performance Media Streaming UI</strong> | <a href="https://github.com/Sachin2400/youtube-clone">GitHub Repository</a>
        <br><br>
        <ul>
          <li><strong>Frontend Architecture:</strong> Built with React 18, Vite, Redux Toolkit, Tailwind CSS, and YouTube Data API v3 with infinite scroll and quota fallback.</li>
        </ul>
      </td>
    </tr>
  </table>
</details>

<br>
<br>

<!-- section: technical stack -->
<div align="center">
  <h2>🧰 Technical Toolbox</h2>
  <br>
  <img src="https://img.shields.io/badge/MS%20SQL%20Server-T--SQL-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" alt="MS SQL Server" />
  <img src="https://img.shields.io/badge/Python-Data%20%26%20ML-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/MERN-Full--Stack-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MERN Stack" />
  <br><br>
  <img src="https://skillicons.dev/icons?i=py,js,ts,react,nodejs,express,mongodb,fastapi,django,sqlite,tailwind,redux,sklearn,git,github,postman,vscode" alt="Skills Toolbox" />
</div>

<br>
<br>

<!-- section: stats -->
<div align="center">
  <h2>📈 GitHub Highlights &amp; Core Stack</h2>
  <br>
  <img src="https://img.shields.io/badge/Profile-Sachin2400-0d1117?style=for-the-badge&logo=github&logoColor=f5c542" alt="GitHub Profile" />
  <img src="https://img.shields.io/badge/Core%20Stack-T--SQL%20%7C%20Python%20%7C%20FastAPI%20%7C%20MERN-163a6b?style=for-the-badge" alt="Core Stack" />
</div>

<br>
<br>

<!-- section: contact -->
<div align="center">
  <h3>Connect with me:</h3>
  <a href="https://linkedin.com/in/sachin-choudhary-391509410" target="_blank">LinkedIn</a> • <a href="mailto:sachin24250@gmail.com">Email</a>
</div>
