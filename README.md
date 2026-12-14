# MoodLine - Emotion Detection using Deep Learning

MoodLine is an emotion detection web application that analyzes user text and predicts the underlying emotion using a deep learning BiGRU (Bidirectional Gated Recurrent Unit) model.

The project combines a TensorFlow/Keras deep learning model with a FastAPI backend and an interactive frontend built using HTML, CSS, and JavaScript.

---

## Features

- Detects emotions from text input
- Real-time emotion prediction
- Confidence score visualization
- Probability breakdown across all emotion classes
- Modern and responsive user interface
- FastAPI REST API backend
- Deep Learning model using Bidirectional GRU

---

## Supported Emotions

- Joy 😄
- Sadness 😢
- Anger 😠
- Fear 😨
- Love ❤️
- Surprise 😲

---

## Tech Stack

### Machine Learning
- Python
- TensorFlow / Keras
- BiGRU (Bidirectional Gated Recurrent Unit)
- NumPy
- Pandas
- Scikit-learn

### Backend
- FastAPI
- Uvicorn
- Pydantic

### Frontend
- HTML
- CSS
- JavaScript

---

## Project Structure

```text
DeepLearning-Sentiment-Analysis/
│
├── Artifacts/
│   ├── BiGRU_Model.keras
│   └── tokenizer.pkl
│
├── static/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── main.py
├── requirements.txt
├── runtime.txt
├── sentiment.ipynb
└── README.md
```

---

## Model Performance

### Advanced Bidirectional GRU (BiGRU)

```text
Loss     : 0.2074
Accuracy : 92.4%
```

The model was trained on a multi-class emotion dataset containing six emotion categories.

---

## Example Predictions

| Input Text | Predicted Emotion |
|------------|------------------|
| I feel delighted | Joy |
| I am depressed and hopeless | Sadness |
| I feel blessed | Love |
| I am terrified | Fear |

---
