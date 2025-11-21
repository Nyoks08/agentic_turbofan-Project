# 🛠️ Real-Time Fault Prediction and Autonomous Control with Agentic AI

This project implements an **Agentic AI system** for turbofan engine monitoring using the **NASA CMAPSS Jet Engine Simulated Data**.  
Our system demonstrates how machine learning + decision intelligence can support **real-time maintenance, control, and safety decisions**.

---

## 🚀 Features

✔️ Predicts **Remaining Useful Life (RUL)** of engines  
✔️ Classifies engine health: **Normal / Warning / Fault**  
✔️ Agentic Decision Layer recommends actions:
 🟢 Continue operation  
 🟡 Schedule maintenance  
 🔴 Shut down / safe mode  

✔️ Visual dashboard using **Streamlit**  
✔️ Scalable to other CMAPSS subsets (FD002–FD004)

---

## 📂 Project Structure

```txt
agentic-turbofan-project/
│
├── data/                  ← contains ONLY data files (NASA text files)
│   ├── train_FD001.txt        # Text file
│   ├── test_FD001.txt         # Text file
│   └── REANME.md              # Text file
│
├── notebooks/             ← contains Jupyter notebooks
│   └── TEAM1_AgenticAI_Models.ipynb   # Notebook file
│
├── src/                   ← Python package: model + agent logic
│   ├── inference.py           # Python file
│   └── __init__.py            # Python file
│
├── app/                   ← UI / Dashboard source
│   └── streamlit_app.py       # Python file
│
├── docs/                  ← Documentation (reports & papers)
│   ├── proposal.docx          # Word document
│   └── ieee_paper_draft.docx  # Word document
│
├── README.md              ← Markdown documentation (this file)
├── requirements.txt       ← Text file (Python dependencies)
└── .gitignore             ← Config file (files Git should ignore)
