# 😊 EmotionAI – NLP Based Emotion Detection

EmotionAI is a Machine Learning and Natural Language Processing (NLP) project that analyzes user-provided text and predicts the emotion associated with it.

The application uses a trained machine learning classification model and Bag of Words (BoW) vectorization to process text and identify emotions. It combines a **FastAPI backend** for prediction services with a **Streamlit frontend** for an interactive user experience.

## ✨ Features

- **Text-Based Emotion Detection:** Predict emotions from user-provided text.
- **Natural Language Processing:** Process and transform text into numerical features.
- **Bag of Words Vectorization:** Convert text into numerical representations using a trained vectorizer.
- **Machine Learning Classification:** Predict emotions using a trained classification model.
- **FastAPI Backend:** Expose predictions through a REST API.
- **Streamlit Frontend:** Interactive interface for entering text and viewing predictions.
- **Confidence Breakdown:** Display probability scores for different emotion categories.
- **Probability Visualization:** Represent prediction probabilities using progress bars.
- **Emotion Indicators:** Display emotion-specific icons for better visualization.
- **API Testing:** Test backend endpoints using Postman.

## 🧠 Supported Emotions

The application identifies emotions such as:

| Emotion  | Indicator |
|----------|-----------|
| Happy    | 😊       |
| Joy      | 😄       |
| Sadness  | 😢       |
| Sad      | 😔       |
| Anger    | 😡       |
| Angry    | 😠       |
| Fear     | 😨       |
| Surprise | 😲       |
| Love     | ❤️       |
| Neutral  | 😐       |

*The exact available labels depend on the trained model.*

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| NLP | NLTK |
| Machine Learning | Scikit-learn |
| Data Manipulation | Pandas, NumPy |
| Model Persistence | Joblib |
| Backend | FastAPI |
| Server | Uvicorn |
| Data Validation | Pydantic |
| Frontend | Streamlit |
| API Communication | Requests |
| API Testing | Postman |
| Development | Jupyter Notebook, VS Code |
| Version Control | Git, GitHub |

## 🏗️ Project Architecture

The project follows a separate frontend and backend architecture.

```text
             User
               |
               v
       Streamlit Frontend
            (app.py)
               |
               | POST /predict
               v
         FastAPI Backend
          (main.py)
               |
               v
       Text Preprocessing
               |
               v
       Bag of Words (BoW)
          Vectorizer
               |
               v
       Trained ML Model
               |
               v
       Emotion Prediction
               |
               v
       Probability Scores
               |
               v
        JSON Response
               |
               v
       Streamlit Frontend
               |
               v
       Display Prediction
```

## 📁 Project Structure

```text
Sentiment-Analysis-/
│
├── backend/
│   └── main.py                 # FastAPI prediction backend
│
├── app.py                      # Streamlit frontend
├── app.ipynb                   # NLP and model training notebook
│
├── emotion_model.pkl           # Trained emotion classification model
├── bow_vectorizer.pkl          # Saved Bag of Words vectorizer
├── reverse_map.pkl             # Numerical label to emotion mapping
│
├── train.txt                   # Training dataset
├── requirements.txt            # Python dependencies
├── .gitignore
└── README.md
```

## ⚙️ Machine Learning Workflow

The project follows an end-to-end NLP and machine learning pipeline.

### 1. Text Preprocessing

User-provided text is processed before being passed to the machine learning model.

### 2. Text Vectorization

The Bag of Words vectorizer converts text into numerical feature representations.

### 3. Model Prediction

The trained classification model predicts the emotion associated with the input text.

### 4. Probability Calculation

The application obtains probability scores for the available emotion classes.

### 5. Result Display

The predicted emotion and probability distribution are returned to the frontend and displayed using emotion-specific icons and progress bars.

## 🔌 Backend API

The FastAPI backend exposes a prediction endpoint.

### POST `/predict`

Accepts text as input and returns the predicted emotion along with probability scores.

**Request:**

```json
{
    "text": "I am very happy today"
}
```

**Example Response:**

```json
{
    "prediction": "happy",
    "probabilities": {
        "happy": 82.5,
        "sad": 5.2,
        "anger": 3.8,
        "fear": 2.1,
        "surprise": 4.4,
        "neutral": 2.0
    }
}
```

*The values above are illustrative; actual predictions depend on the input and trained model.*

## 🖥️ Streamlit Frontend

The Streamlit application provides an interactive interface where users can enter or paste text and analyze its associated emotion.

### User Workflow

1. Open the EmotionAI application.
2. Enter text into the input area.
3. Click the **Analyze Emotion** button.
4. The frontend sends a POST request to the FastAPI backend.
5. The backend processes the input and generates predictions.
6. The application displays the predicted emotion and confidence breakdown.

## ⚙️ Installation & Setup

Follow these steps to run the project locally.

### Prerequisites

- Python 3.12
- pip
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/deepti3004/Sentiment-Analysis-.git
```

### 2. Navigate to the Project

```bash
cd Sentiment-Analysis-
```

### 3. Create a Virtual Environment

```bash
py -3.12 -m venv .venv
```

### 4. Activate the Environment

**Windows – Git Bash:**

```bash
source .venv/Scripts/activate
```

**Windows – Command Prompt:**

```bash
.venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Start the FastAPI Backend

Open a terminal:

```bash
cd backend
python -m uvicorn main:app --reload
```

The backend will run at:

```text
http://127.0.0.1:8000
```

FastAPI interactive API documentation:

```text
http://127.0.0.1:8000/docs
```

### 7. Start the Streamlit Frontend

Open another terminal from the project root and activate the virtual environment if necessary.

```bash
streamlit run app.py
```

The frontend will be available at:

```text
http://localhost:8501
```

**Important:** Keep the FastAPI backend running while using the Streamlit frontend. The frontend must communicate with the correct backend URL.

## 🧪 API Testing with Postman

The prediction API can also be tested independently using Postman.

1. Start the FastAPI backend.
2. Create a new POST request.
3. Enter the endpoint:

```text
http://127.0.0.1:8000/predict
```

4. Select `Body → raw → JSON`.
5. Enter:

```json
{
    "text": "Today is a wonderful day"
}
```

6. Click Send to view the prediction response.

## 💾 Model Persistence

The trained machine learning components are saved using Joblib.

| File | Purpose |
|---|---|
| `emotion_model.pkl` | Stores the trained classification model |
| `bow_vectorizer.pkl` | Stores the fitted Bag of Words vectorizer |
| `reverse_map.pkl` | Maps numerical predictions to emotion labels |

These files allow the backend to load the trained components and generate predictions without retraining the model for every request.

## 📚 Key Learning Outcomes

Through this project, I gained practical experience in:

- Understanding NLP fundamentals and text classification.
- Transforming text data into numerical features using Bag of Words.
- Training and using machine learning classification models.
- Saving and loading trained ML models using Joblib.
- Building REST APIs using FastAPI.
- Connecting frontend applications with backend APIs.
- Validating and processing API requests.
- Building interactive interfaces using Streamlit.
- Testing REST APIs using Postman.
- Organizing applications using separate frontend and backend components.

## 🔮 Future Improvements

- Experiment with TF-IDF and transformer-based text representations.
- Improve classification performance using additional training data.
- Explore advanced deep learning models for emotion detection.
- Add sentiment classification alongside emotion detection.
- Introduce prediction history.
- Deploy the FastAPI backend independently for better scalability.
- Add more detailed model evaluation and performance visualizations.


---

⭐ If you find this project interesting, consider giving the repository a star!

*Built with Python, NLP, Scikit-learn, FastAPI, and Streamlit.*
