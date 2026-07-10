# House Price Prediction – Part 4
## LLM-Powered Model Prediction Explanation (Track C)

## Student Project

This project extends the machine learning model developed in Part 3 by integrating a Large Language Model (LLM) to generate human-readable explanations for house price predictions.

The trained Random Forest model (`best_model.pkl`) predicts whether a house belongs to the High Price or Low Price class. The prediction result, confidence score, and feature values are then sent to an LLM, which returns a structured JSON explanation.

The project also validates every LLM response using JSON Schema and blocks requests containing Personally Identifiable Information (PII).

---

# Track Selected

**Track C – Model Prediction Explanation Pipeline**

---

# Project Structure

```
Part4/
│
├── Part4_LLM_Feature.ipynb
├── best_model.pkl
├── cleaned_data.csv
└── README.md
```

---

# Technologies Used

- Python 3.x
- Pandas
- NumPy
- Scikit-learn
- Joblib
- Requests
- JSON
- JSONSchema
- OpenRouter API
- Jupyter Notebook

---

# Installation

Install the required libraries:

```bash
pip install pandas numpy scikit-learn requests joblib jsonschema python-dotenv
```

---

# Environment Variable

The API key is **NOT hardcoded**.

Create a `.env` file (or set an environment variable) containing:

```
LLM_API_KEY=YOUR_OPENROUTER_API_KEY
```

Example in Python:

```python
import os

api_key = os.getenv("LLM_API_KEY")
```

---

# How to Run

1. Open `Part4_LLM_Feature.ipynb`
2. Ensure `best_model.pkl` is available in the same folder.
3. Ensure `cleaned_data.csv` is present.
4. Set the environment variable `LLM_API_KEY`.
5. Run every notebook cell from top to bottom.

The notebook performs:

- Model loading
- Dataset preprocessing
- Prediction generation
- LLM explanation
- JSON validation
- PII detection
- Temperature comparison

---

# Design Decisions

The following design decisions were made during implementation.

## Machine Learning

- Best Random Forest model from Part 3 reused.
- Model loaded using `joblib.load()`.

## Feature Alignment

The dataset is reindexed using

```python
model.feature_names_in_
```

to guarantee the exact feature order expected by the trained model.

## Structured Output

The LLM returns only JSON.

JSON responses are validated using **JSON Schema** before being accepted.

## Guardrail

Every input is checked for

- Email addresses
- Phone numbers

before calling the LLM.

If PII is detected, the request is blocked.

---

# Prompt Design

## System Prompt

```
You are a real estate prediction assistant.

Return ONLY a valid JSON object with:

prediction_label
confidence_level
top_reason
second_reason
next_step

Do not return markdown or additional text.
```

---

## User Prompt Template

```
House Features:

{house_features}

Prediction:

{prediction}

Prediction Probability:

{probability}

Return the explanation in JSON format.
```

---

# JSON Schema

The expected JSON contains five required fields.

| Field | Type |
|--------|------|
| prediction_label | string |
| confidence_level | string |
| top_reason | string |
| second_reason | string |
| next_step | string |

Every response is validated using

```python
json.loads()

jsonschema.validate()
```

---

# Temperature Comparison

Two temperatures were evaluated.

| Temperature | Result |
|-------------|--------|
| 0.0 | Deterministic and consistent JSON output |
| 0.7 | More detailed and varied explanation |

## Why Temperature = 0?

Temperature 0 produces deterministic outputs, making it suitable for structured prediction explanations where consistent JSON formatting is required. Higher temperatures generate more variation in wording and creativity but are less suitable for reproducible structured outputs.

---

# PII Guardrail

Regex-based validation blocks:

- Email addresses
- Phone numbers

Example

Input:

```
john.doe@gmail.com
```

Output

```
Input blocked: PII detected.
```

Clean input proceeds normally to the LLM.

---

# End-to-End Demonstration

Three different house records were tested.

| Sample | Prediction | JSON Validation |
|---------|------------|----------------|
| Sample 0 | High Price | Passed |
| Sample 10 | Low Price | Passed |
| Sample 25 | High Price | Passed |

All generated valid JSON explanations.

---

# Key Findings

- Successfully integrated a Machine Learning model with an LLM.
- Generated structured JSON explanations.
- Validated every response using JSON Schema.
- Implemented regex-based PII protection.
- Compared deterministic and creative LLM outputs.
- Produced an end-to-end prediction explanation pipeline.

---

# Repository Contents

```
Part4/

Part4_LLM_Feature.ipynb
best_model.pkl
cleaned_data.csv
README.md
```

---

# Conclusion

This project successfully demonstrates an end-to-end LLM-powered prediction explanation pipeline.

The implementation satisfies the Track C requirements by:

- Loading the trained model
- Generating predictions
- Calling the LLM
- Producing structured JSON explanations
- Validating responses using JSON Schema
- Blocking PII before LLM calls
- Comparing temperature settings
- Documenting the complete workflow