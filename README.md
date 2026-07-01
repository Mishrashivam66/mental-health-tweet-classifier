#  Mental Health Tweet Classifier  
### BERT-Based NLP Model | Real-time Prediction | CSV Analysis Dashboard | Animated UI

This project is an end-to-end Mental Health Detection System that analyzes tweets and classifies them into 5 mental health categories:

- **Stress**
- **Anxiety**
- **Depression**
- **Mental Health**
- **Other**

It uses **BERT (bert-base-uncased)** fine-tuned on a **26,000+ tweets dataset** (cleaned, balanced, engineered + synthetic augmentation).  
The web interface is built using **Flask + HTML/CSS/JS**, featuring:

1.Real-time single tweet classification  
2.CSV file prediction with graphs  
3.Dynamic responsive UI  
4.Animated dashboard   
5.smooth interactions & transitions  

---

## Features

### **NLP + Machine Learning**
- BERT for sequence classification  
- Advanced text preprocessing  
- Feature engineering (sentiment, emojis, hashtags)  
- Balanced dataset using oversampling  
- Synthetic data generation for minority classes  

###  **Modern UI & UX**
- Fully responsive  
- Glassmorphism + neon effects  
- Animated charts  
- Particles background  
- Slide-in transitions  
- Dark/Light theme toggle  

### **Dashboard**
- Auto-generated graphs from CSV:
  - Category distribution  
  - Prediction summary pie chart  
  - Sentiment polarity graph  
  - Tweet length distribution  
  - Top words & hashtags  

###  **Prediction Options**
- Predict a **single tweet**
- Upload **CSV file** (multiple tweets)
- Download predictions as CSV  

### CSV Input Format

For batch prediction, upload a CSV with one tweet per row. Use a `tweet` column
when possible, or a `text` column when exporting from another review tool.

```csv
tweet
"I feel overwhelmed and need help."
"Talking to a counselor made today easier."
```

Reviewed TweetClaw/OpenClaw exports can be mapped into the same format by
keeping only approved post text in the `tweet` or `text` column before upload.

---

## Project Structure

```
mental_health_ai/
│── app.py
│── bert_saved/              # Trained model + tokenizer
│── static/
│    ├── style.css
│    ├── script.js
│    └── logo.png
│── templates/
│    └── index.html
│── demo.csv                 # sample input file
│── requirements.txt
│── README.md
```

---

##  Model Training (BERT)

- Trained for **3 epochs**
- **Balanced 5-class dataset**
- Accuracy achieved: **~99% on evaluation**
- Fine-tuned using HuggingFace Trainer API

---

## How to Run Locally

### 1️ Install dependencies
```bash
pip install -r requirements.txt
```

### 2️Run Flask server
```bash
python app.py
```

### 3️Open browser
```
http://127.0.0.1:5000
```

---

##  Example Predictions

| Input Tweet | Model Output |
|-------------|--------------|
| *"I feel so empty these days."* | **Depression** |
| *"My heart is racing, I feel nervous."* | **Anxiety** |
| *"Assignments are stressing me out!"* | **Stress** |
| *"Talking to a therapist helps."* | **Mental Health** |
| *"I went for a walk today."* | **Other** |

---

##  Future Enhancements
- Transformer-based explainability (LIME / SHAP)
- Multi-lingual model (Hindi + English)
- REST API deployment
- Android mobile app
- RNN + GPT-based comparison study

---

##  Author
**Shivam Kumar Mishra**  
B.Tech CSE, Amity University  
AI • NLP • Data Science • ML Engineer  

---

##  Contribute
Feel free to fork the repo, open issues, and submit PRs.

If you like this project, give it a ⭐ on GitHub!
