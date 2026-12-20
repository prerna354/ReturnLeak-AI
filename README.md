# ReturnLeak AI — E-Commerce Return Loss Detection System

![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14+-slatblue.svg)
![Streamlit](https://img.shields.io/badge/Streamlit-1.25+-red.svg)
![Pandas](https://img.shields.io/badge/Pandas-2.0+-green.svg)

An enterprise-level data analytics solution designed to isolate, quantify, and mitigate reverse-logistics financial leakage in modern multi-vendor e-commerce operations.

---

## 📌 Business Problem Definition
E-commerce reverse logistics often represents an invisible profit drain. Unmonitored return flows erode gross margins due to:
1. **Unchecked Reverse Shipping Costs**: Absorbing round-trip logistics expenses without vendor accountability.
2. **Category-Specific Sizing/Quality Mismatches**: High-volume return rates in Apparel and Footwear driven by poor sizing documentation.
3. **Vendor Defect Clustering**: A minority of third-party vendors shipping substandard goods, passing restocking and liquidation overhead back to the platform.

### Objectives
* Generate full relational datasets simulating **50,000+ realistic e-commerce transactions**.
* Run high-performance **PostgreSQL analytical queries** using window functions and CTEs to locate top cost drivers.
* Deliver an **Interactive Streamlit Dashboard** for business stakeholders to model mitigation strategies and track seller defect thresholds.
* Simulate targeted policy adjustments that **reduce net return loss by up to ~12%**.

---

## 🏗️ Technical Architecture & Stack
* **Language & Analysis**: Python 3.9+, Pandas, NumPy
* **Database & SQL Engine**: PostgreSQL (Compatible with ANSI SQL, Windowing functions, Recursive CTEs)
* **Visualization & Web App**: Streamlit, Plotly Express
* **Data Synthesis Engine**: Custom stochastic simulation (`generate_data.py`)

---

## 📊 Analytical Pipeline & Key Methodology

### 1. Data Generation & Ingestion Pipeline
The `generate_data.py` script creates six multi-relational schemas:
`sellers` ➔ `products` ➔ `customers` ➔ `orders` ➔ `order_items` ➔ `returns`

### 2. Advanced PostgreSQL Queries
Advanced analytical queries in `queries.sql` perform:
* **Category Leakage Breakdown**: Calculates gross margin vs. net shipping/scrapped losses.
* **Seller Pareto Analysis**: Uses `DENSE_RANK()` and running window totals (`SUM() OVER`) to rank seller risk profiles.
* **Regional Cohort Diagnostics**: Categorizes returns across geographical sectors to identify logistics bottlenecks.

### 3. Impact & Risk Quantification
Using Pareto analysis, the system isolates high-defect sellers (accounting for over proportional financial leakage) and sizing mismatches in apparel, modeling direct savings through offboarding and enhanced size guide deployment.

---

## 🛠️ Step-by-Step Installation & Execution Guide

### Prerequisites
* Python 3.9+ installed locally.
* Git installed.

### 1. Clone the Repository
```bash
git clone https://github.com/prerna354/ReturnLeak-AI.git
cd ReturnLeak-AI

 

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Generate the Dataset

```bash
python generate_data.py
```

This generates the CSV datasets inside the `data/` directory.

### 4. Run the Data Analysis

```bash
python analysis.py
```

This runs the analytical pipeline and displays financial leakage metrics, category-level analysis, seller risk rankings, and projected mitigation savings.

### 5. Launch the Interactive Dashboard

```bash
streamlit run app.py
```

Open the local URL displayed in your terminal to explore the dashboard.

---

## Project Structure

```text
ReturnLeak-AI/
├── data/
├── app.py
├── analysis.py
├── generate_data.py
├── queries.sql
├── requirements.txt
├── .gitignore
└── README.md
```

## PostgreSQL Analytics

The `queries.sql` file contains the PostgreSQL schema and analytical queries for category-level financial leakage, seller risk ranking, and regional return analysis.

**Note:** The Streamlit dashboard and Python analysis currently use generated CSV files. The PostgreSQL workflow is a separate SQL component and requires the corresponding tables to be populated before running its analytical queries.

**Warning:** The SQL setup section includes `DROP TABLE IF EXISTS` statements. Review the script before execution because it removes existing tables with matching names.

## Dataset Disclaimer

This project uses synthetically generated e-commerce data for demonstration and analytical purposes. The findings and projected savings are simulated estimates, not verified results from a real business deployment.

## Future Enhancements

- Integrate PostgreSQL directly with the dashboard.
- Add automated data validation and testing.
- Deploy the Streamlit dashboard to a cloud platform.

## License

This project is available for educational and portfolio demonstration purposes.
 

 

## Dashboard Preview

### 1. Main Dashboard

![ReturnLeak AI Dashboard](screenshots/dashboard.png.png)

### 2. Category Analysis

![Category Analysis](screenshots/category%20analysis.png.png)

### 3. Dashboard Analytics

![ReturnLeak AI Analytics](screenshots/Returnleak-AI%20dashboard.png.png)

### 4. Seller Analysis

![Seller Analysis](screenshots/Returnleak-AI%20dashboard1.png.png)


