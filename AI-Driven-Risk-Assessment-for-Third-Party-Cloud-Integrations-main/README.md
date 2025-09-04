# AI-Driven Risk Assessment for Third-Party Cloud Integrations

## 📌 Overview
This project demonstrates a lightweight AI-assisted framework to assess risks in third-party cloud vendor integrations.  
It combines **rule-based scoring** (security controls, compliance, SLA) with **anomaly detection** (from vendor access logs).

Developed as part of EY Cybersecurity Training Program.

---

## ⚙️ Features
- Risk scoring based on vendor security attributes (MFA, encryption, certifications, SLA).  
- Bonus risk from anomalies in access logs (failed logins, after-hours activity, geo-diversity).  
- Risk levels categorized into **Low, Medium, High**.  
- Auto-generated **charts & reports** for management.  
- AI-based anomaly detection using IsolationForest.

---

## 📂 Project Structure
ai_risk_assessment_kit/
│── code/
│   └── risk_scoring.py       # Main script
│── data/
│   ├── vendor_profiles.csv   # Vendor attributes
│   └── access_logs.csv       # Access logs (optional)
│── outputs/
│   ├── vendor_risk_scores.csv
│   ├── vendor_risk_scores_bar.png
│   └── risk_level_counts.png
│── README.md                 # Documentation

---

## 🚀 How to Run
1. Install dependencies:
- Go to bash
- pip install pandas numpy matplotlib

2. Navigate to the code/ folder:
- cd ai_risk_assessment_kit/code

3. Run the script:
- python risk_scoring.py

4. Results are saved in the outputs/ folder:
- vendor_risk_scores.csv → Vendor risk table
- vendor_risk_scores_bar.png → Bar chart of risks
- risk_level_counts.png → Pie chart of risk distribution

---

## 📊 Example Output
- Vendor total risk scores are calculated using weighted security attributes.
- Anomaly bonus is added if suspicious log activity is detected.
- Final risk levels (Low/Medium/High) are assigned using percentiles.
- AI_Anomaly column flags outlier vendors.

---

## Example:
- Vendor A → Risk Score: 12 (High)
- Vendor B → Risk Score: 4 (Low)

---

## 📊 Visual Results

### Vendor Risk Scores
![Vendor Risk Scores](outputs/vendor_risk_scores_bar.png)

### Risk Level Distribution
![Risk Level Distribution](outputs/risk_level_counts.png)

## 📑 Reporting

- A PDF report is auto-generated in outputs/ folder.
- Includes vendor risk table and charts for visualization.
- Helps managers quickly understand risk distribution.

