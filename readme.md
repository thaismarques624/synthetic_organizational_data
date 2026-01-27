# 📊 Synthetic Data Generator with Colab + Google Sheets

This project aims to **generate synthetic organizational structure data**, automatically store it in a **Google Sheets spreadsheet**, and **visualize organizational charts** in the following formats:

- 📄 **Static (HTML)**
- 🌐 **Interactive (Plotly)**
- 🧱 **Hierarchical by layers (L1–L7)**

The project was developed to run on **Google Colab**, using native Google authentication and open-source libraries.

---

## 🚀 Features

- Automatic generation of fictional employees (using **Faker** – pt_BR)
- Multi-level hierarchical structure (L1 to L7)
- Proportional distribution of roles per company
- Automatic export to Google Sheets
- Company-based filtering
- Generation of:
  - ✅ Organizational chart in **pure HTML**
  - ✅ **Interactive organizational chart with Plotly**
- Direct visualization inside Colab

---

## 🧱 Hierarchical Structure

| Layer | Role |
|------|------|
| L1 | General Director |
| L2 | Director / Head |
| L3 | Manager |
| L4 | Coordinator |
| L5 | Specialist / Senior |
| L6 | Analyst / Mid-level |
| L7 | Assistant / Junior |

Each employee record contains:
- Full name
- Corporate email
- Company
- Department / Area
- Direct manager
- Layer
- Role
- Level (e.g., I, II, Lead, Specialist)

---

## 🧰 Technologies Used

- **Python 3**
- **Google Colab**
- **Pandas**
- **Faker**
- **GSpread**
- **Google Auth**
- **Plotly**
- **Graphviz / PyGraphviz**
- **HTML + CSS**

---

## 📦 Dependency Installation

In Google Colab, run:

```bash
pip install faker gspread pyvis pygraphviz plotly graphviz
```

## 🌐 Language

⚠️ The system is currently available in Portuguese only.
