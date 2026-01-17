# Spam Classification Project

A simple machine learning project that classifies SMS messages as spam or ham (not spam) using Logistic Regression and text vectorization.

## Project Structure

```
simple-ml-classification-project/
│
├── data/
│   └── spam.csv                # SMS spam dataset
│
├── spam_classifier.ipynb       # Main notebook with the classifier
├── requirements.txt            # Python dependencies
└── README.md                   # Project documentation
```

## Dataset

The project uses the SMS Spam Collection dataset, which contains labeled SMS messages as either "spam" or "ham".

**Dataset Location:** `data/spam.csv`

## Features

- **Text Vectorization:** Converts SMS messages into numerical features using CountVectorizer
- **Machine Learning Model:** Logistic Regression classifier
- **Model Evaluation:** Accuracy score on test data
- **Prediction:** Ability to classify new messages

## Installation

1. Clone or download this project
2. Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Usage

1. Open the Jupyter notebook:

```bash
jupyter notebook spam_classifier.ipynb
```

2. Run all cells in order to:
   - Load and explore the dataset
   - Preprocess the data
   - Train the model
   - Evaluate performance
   - Test on new messages

## Steps Overview

1. **Import Libraries:** Import necessary packages (pandas, scikit-learn)
2. **Load Dataset:** Load the spam.csv file and explore the data
3. **Preprocess:** Select relevant columns and prepare the data
4. **Vectorization:** Convert text messages to numerical features
5. **Split Data:** Divide into training (80%) and testing (20%) sets
6. **Train Model:** Train a Logistic Regression classifier
7. **Evaluate:** Calculate model accuracy on test data
8. **Predict:** Test the model on new sample messages

## Requirements

- Python 3.7+
- pandas
- scikit-learn
- numpy
- jupyter

## Model Performance

The model typically achieves over 95% accuracy on the test set, making it effective for spam detection.

## Example Usage

```python
# Example prediction
sample_message = ["Congratulations! You won a free prize"]
sample_vector = vectorizer.transform(sample_message)
prediction = model.predict(sample_vector)
print(f"Prediction: {prediction[0]}")
```

## License

This project is for educational purposes.

## Author

Created as a simple machine learning classification project.
