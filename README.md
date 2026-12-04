# AI Disease Predictor

An AI-powered health assessment web application that predicts possible diseases from selected symptoms using a machine learning model. It also provides precautionary guidance, an AI health chatbot with a rule-based fallback, printable assessment reports, and a shortcut to find nearby doctors.

> **Medical disclaimer:** This project is for educational and informational purposes only. Predictions are not medical diagnoses and must not replace evaluation by a qualified healthcare professional. Seek emergency care for severe or urgent symptoms.

## Features

- **Symptom-based disease prediction** – Select symptoms and receive a predicted condition with a confidence score and alternative predictions.
- **Risk-level indication** – Displays a preliminary risk category based on the predicted condition and selected emergency-related symptoms.
- **Precautionary guidance** – Shows general precautions associated with the predicted condition.
- **AI-assisted explanation** – Uses Google Gemini to generate a patient-friendly explanation, suggest a relevant specialist, and provide general urgency guidance.
- **Chat assistant with fallback** – Includes a rule-based health assistant and a Gemini-powered chat mode. The application falls back to rule-based responses when Gemini is unavailable.
- **Printable health assessment** – Print the assessment from the results screen; the browser print dialog can also be used to save it as a PDF.
- **Find doctors** – Opens a Google Maps search for doctors near the user based on the predicted condition.

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Backend | Python, Flask |
| Machine Learning | scikit-learn Decision Tree classifier, NumPy |
| AI Chat / Explanations | Google Gemini API (google-genai) |
| Frontend | HTML, CSS, JavaScript |
| Data Handling / Training | Pandas, scikit-learn |
| Model Storage | Pickle (.pkl) |

## Project Structure

```text
AI-Disease-Predictor/
├── app.py                  # Flask application, prediction and chatbot routes
├── train_model.py          # Decision Tree training script
├── disease_model.pkl       # Saved trained disease prediction model
├── symptoms_list.pkl       # Symptom feature names in model input order
├── requirements.txt        # Python dependencies currently listed by the project
├── data/
│   ├── Training.csv        # Training dataset
│   ├── Testing.csv         # Testing dataset
│   └── dataset.csv         # Additional disease/symptom dataset
├── symptoms_list.ipynb     # Exploratory data processing and model experiments
├── templates/
│   └── index.html          # Main user interface
└── static/
    └── style.css           # Stylesheet
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Rishibala-b/AI-Disease-Predictor.git
cd AI-Disease-Predictor
```

### 2. Create and activate a virtual environment

**Windows (PowerShell):**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

The current requirements.txt does not list every package imported by the application and training script. Install the required packages with:

```bash
pip install Flask numpy pandas scikit-learn google-genai python-dotenv
```

### 4. Configure Gemini (optional)

Create a .env file in the project root:

```env
GEMINI_API_KEY=your_gemini_api_key
```

If the API key is absent or Gemini cannot be reached, the application uses its rule-based fallback assistant. Keep your API key private and do not commit the .env file.

### 5. Run the application

Make sure disease_model.pkl and symptoms_list.pkl are present in the project root, then run:

```bash
python app.py
```

Open [http://127.0.0.1:5000](http://127.0.0.1:5000) in your browser.

## Machine Learning

The Flask application loads the saved model from disease_model.pkl and the ordered symptom feature list from symptoms_list.pkl. It converts the selected symptoms into a binary feature vector, obtains a prediction and class probabilities, and returns the leading prediction along with alternative predictions.

The train_model.py script trains a DecisionTreeClassifier and saves both pickle files. The notebook contains exploratory preprocessing and experiments with several classifiers.

**Dataset path note:** The training script currently looks for Training.csv and Testing.csv in the project root, while the repository stores them under data/. If you run the training script, place copies in the expected location or update the paths in the script to point to data/Training.csv and data/Testing.csv. The existing saved model files allow the web application to load a model without running training again.

## Application Routes

| Route | Method | Purpose |
| --- | --- | --- |
| / | GET | Loads the symptom selection interface |
| /predict | POST | Predicts a disease from selected symptoms |
| /chat | POST | Returns a rule-based assistant response |
| /chat2 | POST | Returns a Gemini response with rule-based fallback |
| /model-status | GET | Reports the active AI model and Gemini availability |

## Notes

- The chatbot's rule-based endpoint and the Gemini-enabled endpoint are separate routes.
- The printable report is generated through the browser's print functionality; use **Save as PDF** in the print dialog if a PDF copy is needed.
- The Find Doctors action opens Google Maps search results. It does not book appointments or verify a doctor's availability.
- Model confidence is a model output, not a measure of clinical certainty.
