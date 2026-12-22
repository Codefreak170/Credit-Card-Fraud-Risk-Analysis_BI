# Credit Card Fraud Risk & Transaction Analytics Dashboard (Power BI)

## 📌 Project Overview
This project transforms raw Indian retail and digital payment transaction logs (`CSV`/`Excel`) into an interactive **Power BI Fraud Risk & Operations Dashboard**. Using **Power Query** for automated data cleaning and **DAX** for risk profiling, the dashboard tracks confirmed fraud exposure (`IsFraud`), monitors risk tiers (`Low`, `Medium`, `High`, `Critical`), and breaks down fraud vectors across Indian banks, card networks, merchants, and cities.

---

## 🛠️ Tools & Tech Stack
* **Raw Data Source (`CSV` / `Excel`):** 14-column Indian credit card transaction dataset spanning **December 2023 – December 2024**.
* **Power Query (Power BI):** Automated data cleaning, whitespace trimming, type enforcement, and date/risk feature extraction.
* **Power BI Desktop & DAX:** Interactive data modeling, KPI cards, slicer filtering, and visual fraud trend analysis.

---

## 📂 Dataset Schema
The raw dataset tracks transaction-level payment and risk attributes across major Indian merchants (`Amazon India`, `Flipkart`, `Swiggy`, `Zomato`, `Uber`, `Reliance Digital`, `Myntra`, `Tata Cliq`, `Big Bazaar`, `Lifestyle`) and banks (`HDFC Bank`, `ICICI Bank`, `SBI`, `Axis Bank`, `Kotak Bank`, `Bank of Baroda`, `Yes Bank`, `Federal Bank`, `Andhra Bank`):

| Column Name | Description |
| :--- | :--- |
| `Transaction ID` | Unique 8-digit identifier for each payment record |
| `Customer Name` | Cardholder name |
| `Merchant Name` & `Category` | Retail/digital merchant and sector (`E-commerce`, `Food Delivery`, `Electronics`, `Transportation`, `Groceries`, `Apparel`) |
| `Transaction Date` | Date of transaction (`YYYY-MM-DD`) |
| `Transaction Amount (INR)` | Payment value in Indian Rupees (₹) |
| `Card Type` & `Bank` | Card network (`Visa`, `Mastercard`, `Rupay`, `Amex`) and issuing bank |
| `State` & `Merchant Location` | Customer state and merchant city (`Bangalore`, `Mumbai`, `Delhi`, `Hyderabad`, `Chennai`, `Kolkata`, `Ahmedabad`, `Jaipur`, `Kochi`, `Lucknow`) |
| `Fraud Risk` & `Fraud Score` | Assigned risk tier (`Low`, `Medium`, `High`, `Critical`) and numerical risk score (`10–95`) |
| `Fraud Type` | Attack vector (`Card Not Present`, `Card Skimming`, `Phishing`, `Account Takeover`, `Identity Theft`) |
| `IsFraud` | Binary target flag (`1` = Confirmed Fraud, `0` = Legitimate Transaction) |

---

## 🧹 Data Cleaning & Transformation Workflow (Power Query)
To make the dashboard refreshable with new monthly exports, all cleaning steps were built directly in **Power Query**:
1. **Deduplication & Primary Key Validation:** Removed duplicate `Transaction ID` rows and filtered out incomplete records.
2. **Whitespace & Text Standardization:** Applied `Text.Trim` and `Text.Clean` across text columns (`Customer Name`, `Merchant Name`, `Bank`, `Merchant Location`) to fix double-space formatting anomalies (e.g., `"Yuvraj  Suri"`, `"Ahana  Wagle"`) and standardize categorical grouping.
3. **Data Type Enforcement:** Converted `Transaction Date` to `Date`, `Transaction Amount (INR)` to `Currency/Decimal`, and `IsFraud` / `Fraud Score` to `Whole Number`.
4. **Feature Engineering:**
   * Extracted `Month`, `Month-Year`, and `Quarter` from `Transaction Date` to track seasonal fraud spikes (such as festive-season e-commerce surges).
   * Created conditional risk bands and labeled status columns (`"Fraud"` vs. `"Legitimate"`) from `IsFraud` for cleaner chart legends and slicer filtering.

---

## 📊 Key DAX Measures & Dashboard Visuals
* **Total Transactions & Total Spend (INR):** Tracks overall payment volume and monetary throughput.
* **Confirmed Fraud Count & Fraud Rate (%):** `DIVIDE(CALCULATE(COUNTROWS('Transactions'), 'Transactions'[IsFraud] = 1), COUNTROWS('Transactions'), 0)`.
* **Fraudulent Exposure (INR):** Total Rupee value lost or flagged across confirmed `IsFraud = 1` transactions.
* **Average Fraud Score:** Compares mean `Fraud Score` across `Fraud Risk` tiers (`Critical`, `High`, `Medium`, `Low`) to evaluate alert threshold accuracy.
* **Interactive Breakdowns:**
  * Fraud incidents and INR loss by **Fraud Type** (`Card Skimming`, `Card Not Present`, `Phishing`, `Identity Theft`, `Account Takeover`).
  * Risk distribution across **Issuing Banks**, **Card Types (`Visa`, `Mastercard`, `Rupay`, `Amex`)**, and **Merchant Cities**.
  * Monthly transaction and fraud trend lines with interactive slicers for `Bank`, `Card Type`, `Fraud Risk`, and `Transaction Category`.

---

## 🔍 Key Analytical Findings
* **High-Risk Attack Vectors:** `Card Not Present` and `Card Skimming` account for the largest share of flagged alerts across `E-commerce` and `Electronics` transactions.
* **Score vs. Outcome Calibration:** Several transactions marked `Low` or `Medium` under static `Fraud Risk` labels still resulted in confirmed fraud (`IsFraud = 1`), demonstrating the need to combine `Fraud Score` thresholds with merchant-location mismatch checks.
* **Geo-Location Mismatches:** Cross-checking customer `State` against `Merchant Location` highlights cross-state card usage patterns useful for real-time alert triage.

---

## 🚀 How to Run This Project
1. Download the `.pbix` report file and the raw `.csv` dataset from this repository.
2. Open the `.pbix` file in **Power BI Desktop**.
3. Navigate to **Home -> Transform Data -> Data Source Settings**, update the file path to point to your local copy of the CSV file, and click **Refresh**.
