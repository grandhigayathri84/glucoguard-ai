# 🩺 GlucoGuard AI

Smart Diabetes Risk Assessment Platform powered by Machine Learning.

✔ Instant Risk Detection  
✔ Health Risk Analytics  
✔ Clinical Report Generation (PDF)  

⚠️ Educational use only. Not medical advice.

---

## 🚀 Features
- Predict diabetes risk using Logistic Regression
- Risk levels: Low, Moderate, High
- Personalized recommendations
- Dataset insights (statistics, correlation heatmap)
- Model performance (accuracy, confusion matrix, ROC curve)
- Downloadable PDF report

---

## 📦 Installation

Clone the repository:
```bash
git clone https://github.com/your-username/glucoguard-ai.git
cd glucoguard-ai
```

Install dependencies:
```bash
pip install -r requirements.txt
```

---

## ▶️ Usage

Run the app locally:
```bash
python app.py
```

The Gradio interface will launch at:
```
http://127.0.0.1:7860
```

---

## ☁️ Deployment (Google Cloud Run)

1. Build container:
```bash
gcloud builds submit --tag gcr.io/PROJECT_ID/glucoguard-ai
```

2. Deploy:
```bash
gcloud run deploy glucoguard-ai \
  --image gcr.io/PROJECT_ID/glucoguard-ai \
  --platform managed \
  --region asia-south1 \
  --allow-unauthenticated
```

Your app will be available at:
```
https://glucoguard-ai-xyz.a.run.app
```


## 📊 Dataset & Model

- **Dataset**: Pima Indians Diabetes Dataset  
- **Algorithm**: Logistic Regression  
- **Accuracy**: ~77%  

## 📜 Disclaimer
This project is for **educational purposes only** and should not be used as medical advice.
