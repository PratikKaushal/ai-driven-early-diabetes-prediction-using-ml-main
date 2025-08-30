# AI-Driven Early Diabetes Prediction Using Machine Learning

A machine learning project that predicts diabetes using various ML algorithms based on medical diagnostic measurements from the Pima Indians Diabetes Database.

## Overview

This project implements multiple machine learning algorithms to predict diabetes based on diagnostic measurements. The system achieves up to 78.57% accuracy using K-Nearest Neighbors algorithm and includes a Flask web application for easy predictions.

## Features

- **Multiple ML Algorithms**: Implements 6 different algorithms for comparison
  - Logistic Regression
  - K-Nearest Neighbors (Best performer: 78.57% accuracy)
  - Support Vector Classifier
  - Naive Bayes
  - Decision Tree
  - Random Forest

- **Flask Web Application**: User-friendly interface for making predictions
- **Data Preprocessing**: Handles missing values and feature scaling
- **Feature Selection**: Uses key features (Glucose, Insulin, BMI, Age) for predictions

## Dataset

The project uses the [Pima Indians Diabetes Database](https://www.kaggle.com/uciml/pima-indians-diabetes-database) which contains:
- 768 patient records
- 8 medical predictor variables
- 1 target variable (Outcome: 0 = No diabetes, 1 = Diabetes)

### Features:
- Pregnancies
- Glucose
- Blood Pressure
- Skin Thickness
- Insulin
- BMI
- Diabetes Pedigree Function
- Age

## Project Structure

```
ai-driven-early-diabetes-prediction-using-ml/
│
├── diabetes.csv              # Dataset
├── diabetes.ipynb           # Jupyter notebook with analysis and model training
├── flask/                   # Flask web application
│   ├── app.py              # Flask application
│   ├── model.pkl           # Trained model
│   ├── diabetes.csv        # Dataset copy
│   ├── static/
│   │   ├── css/
│   │   │   └── style.css
│   │   └── image.png
│   └── templates/
│       └── index.html
└── README.md               # Project documentation
```

## Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/ai-driven-early-diabetes-prediction-using-ml.git
cd ai-driven-early-diabetes-prediction-using-ml
```

2. Install required packages:
```bash
pip install -r requirements.txt
```

## Usage

### Running the Jupyter Notebook

1. Open the notebook:
```bash
jupyter notebook diabetes.ipynb
```

2. Run all cells to:
   - Load and explore the dataset
   - Preprocess the data
   - Train multiple models
   - Evaluate performance

### Running the Flask Application

1. Navigate to the flask directory:
```bash
cd flask
```

2. Run the application:
```bash
python app.py
```

3. Open your browser and go to `http://localhost:5000`

4. Enter the required medical measurements to get a diabetes prediction

## Model Performance

| Algorithm | Accuracy |
|-----------|----------|
| K-Nearest Neighbors | 78.57% |
| Random Forest | 75.97% |
| Support Vector Classifier | 73.38% |
| Logistic Regression | 71.43% |
| Naive Bayes | 71.43% |
| Decision Tree | 68.18% |

## Key Insights

- The dataset shows high correlation between Outcome and features like Glucose, BMI, Age, and Insulin
- Data imbalance: More patients without diabetes than with diabetes
- Missing values (represented as 0) were replaced with mean values for better predictions
- Feature scaling using MinMaxScaler improved model performance

## Technologies Used

- **Python 3.x**
- **Machine Learning Libraries**: scikit-learn
- **Data Processing**: pandas, numpy
- **Visualization**: matplotlib, seaborn
- **Web Framework**: Flask
- **Frontend**: HTML, CSS

## Future Improvements

- Implement cross-validation for more robust model evaluation
- Add more advanced algorithms (XGBoost, Neural Networks)
- Improve the web interface with better UI/UX
- Add data validation in the web application
- Implement API endpoints for integration with other applications
- Add feature importance analysis
- Handle class imbalance using techniques like SMOTE

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Acknowledgments

- Dataset source: [Kaggle - Pima Indians Diabetes Database](https://www.kaggle.com/uciml/pima-indians-diabetes-database)
- Original data from National Institute of Diabetes and Digestive and Kidney Diseases