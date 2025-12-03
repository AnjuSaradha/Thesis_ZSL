# Fraud Call Detection using Zero-Shot Learning (ZSL)

This project implements a **Zero-Shot Learning (ZSL) based fraud call detection system** using **BERT, BART-MNLI, cosine similarity**, and **social engineering tactic modelling**.  
It is part of my postgraduate thesis work where the goal is to classify SMS/call messages into:

- **Fraud**
- **Normal**

…without using any task-specific training data.

---

## 🔍 **Project Overview**

This system uses:

### **1. BERT (bert-base-uncased)**
Used to generate embeddings for:
- Input text  
- Social engineering tactic descriptions  

### **2. Cosine Similarity**
Measures how closely a message matches four social-engineering tactics:
- **Urgency**
- **Authority**
- **Sensitive Information**
- **Impersonation**

### **3. BART-MNLI Zero-Shot Classifier**
Used twice:
- To check if a message is suspicious or normal  
- To identify whether a message is casual or business-like  

### **4. Rule-based Enhancements**
Fraud detection also uses:
- Fraud keyword library  
- Strong keyword checks  
- Casual phrase override  
- Context-specific exceptions  

The combination creates a **hybrid ZSL + rule-aware fraud detection model**.

---

## 🧠 **Key Features**

✔ Zero-shot classification — **no training dataset required**  
✔ Social engineering behavior scoring  
✔ Keyword and strong keyword detection  
✔ Context-aware fraud overrides  
✔ Confusion matrix and evaluation metrics  
✔ Outputs predictions for all messages (4000+ samples)

---

## 📁 **Project Structure**

```
/your-project-folder
│
├── notebooks/               # (Optional) Jupyter notebooks
│
├── fraud_call_4000_entries.csv
├── fraud_detection_output_zsl_final.csv
│
├── main.py                  # Your complete Python code
├── requirements.txt
└── README.md
```

---

## 📦 **Installation**

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git
cd YOUR_REPO
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## 📚 **Requirements**

Create a `requirements.txt` file containing:

```
torch
pandas
transformers
scikit-learn
matplotlib
```

(You may add more depending on your environment.)

---

## ▶️ **How to Run**

1. Place your dataset here:

```
D:/Anju_phython/ThesisZSL/fraud_call_4000_entries.csv
```

2. Run the script:

```bash
python main.py
```

3. Output will be saved as:

```
fraud_detection_output_zsl_final.csv
```

4. Two graphs will appear:
- Performance metrics bar chart  
- Confusion matrix plot  

---

## 🧪 **Model Workflow**

### **1. Load dataset**
- Text + Type (fraud/normal)

### **2. Encode tactic descriptions**
Using BERT embeddings.

### **3. Compute similarity scores**
For:
- Urgency  
- Authority  
- Sensitive Information  
- Impersonation  

### **4. Zero-Shot Classification**
BART-MNLI checks:
- Suspicion level  
- Casual vs business tone  

### **5. Hybrid rule engine**
- Keyword checks  
- Strong keyword checks  
- Context-aware exceptions  
- Multi-risk score thresholds  

### **6. Final Prediction**

Output includes:
- Predicted Type (fraud/normal)
- Reason
- Social-engineering tactic scores

---

## 📊 **Model Evaluation**

The script prints:

- Accuracy  
- Precision  
- Recall  
- F1 Score  
- Classification report  
- Confusion matrix  

---

## 🎓 **Thesis Context**

This project was developed as part of my postgraduate research focused on:

> **Zero-Shot Learning for fraud call detection with emphasis on social engineering indicators such as urgency, authority, impersonation, and sensitive-information extraction.**

It demonstrates:
- NLP embedding techniques  
- Zero-shot inference  
- Hybrid rule-based systems  
- Data processing and evaluation  

---

## 📬 **Contact**

If you'd like to discuss the project or collaborate:

**Name:** Anju Saradha  
**Email:** anjus1226@gmail.com  
**Location:** Auckland, NZ  

---

## ⭐ Contribution

Feel free to submit issues or suggestions for improvement.

If you found this useful, please give the repo a ⭐!

---

# ✅ Completed 🎉
If you want, I can also create for you:

✅ `requirements.txt`  
✅ Folder structure  
✅ A clean `main.py` file  
✅ A GitHub-ready project zip  

Just tell me **“Create all files”** or **“Convert code into main.py”**.
