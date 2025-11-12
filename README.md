# Cargills Sales Data Pipeline – High Level Architecture

![Cargills Sales Architecture](Cargills_Sales.drawio.png)

## 📘 Overview
This project demonstrates a **data engineering pipeline** designed to process and model sales data using a **layered lakehouse architecture** — Bronze, Silver, and Gold layers — before being used for **Power BI reporting**.

It represents a simplified end-to-end workflow commonly used in modern data engineering and analytics.

---

## ⚙️ Architecture Layers

### **1. Source Layer**
- **Object Type:** CSV File  
- **Folder:** `Sales_Data/`  
- **Interface:** File ingestion from local folder  

The source data is stored as CSV files representing raw sales transactions.

---

### **2. Bronze Layer (Raw Data)**
- Stores raw ingested files exactly as received (`sales_data_sample.csv`).  
- Acts as the immutable data archive.  

---

### **3. Silver Layer (Clean Data)**
This layer applies data cleaning and transformation, including:
- Standardizing data types  
- Trimming unnecessary whitespace  
- Parsing and correcting inconsistencies  

Result: clean, structured data ready for modeling.

---

### **4. Gold Layer (Curated Warehouse)**
The Gold Layer organizes data into a **Star Schema** optimized for BI and analytics.

#### **Fact Table**
- `fact_sales`
  - **Columns:**  
    `CustomerID`, `DateID`, `OrderID`, `ProductID`,  
    `EstimatedCost`, `PriceEach`, `Profit`, `ProfitMargin`,  
    `Quantity`, `SalesAmount`, `Year`, `Month`, `Quarter`

#### **Dimension Tables**
- `dim_order_gold`: `OrderStatus`, `OrderDate`, `OrderID`
- `dim_customer_gold`: `CustomerName`, `Country`, `City`, `CustomerID`
- `dim_product_gold`: `ProductCode`, `ProductLine`, `MSRP`, `ProductID`
- `dim_date_gold`: `Year`, `Month`, `Quarter`, `Day`, `DateID`

---

### **5. Consume Layer**
- Final datasets are visualized in **Power BI**.  
- Enables insights into **sales trends, profitability, and customer behavior**.

---

## 🧰 Tools & Technologies
- **Data Source:** CSV Files  
- **Processing:** Python / SQL / PySpark  
- **Architecture:** Bronze–Silver–Gold Data Lake Model  
- **Visualization:** Power BI  

---

## 📊 Use Cases
- Track **monthly and quarterly sales performance**  
- Measure **profit margins** by region or product line  
- Analyze **customer behavior and purchase trends**  
- Support **executive reporting and forecasting**

---

## 🚀 Future Improvements
- Automate ETL process using **Airflow** or **Azure Data Factory**  
- Implement **data quality validation**  
- Add **incremental data loads**  
- Integrate **real-time reporting dashboards**

---


