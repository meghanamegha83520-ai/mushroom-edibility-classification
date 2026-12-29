# mushroom-edibility-classification
A Machine Learning web application that predicts whether a mushroom is edible or poisonous using a Random Forest Classification algorithm. Includes interactive dashboards, dataset visualization, model performance metrics, and real-time predictions.
# 🍄 Mushroom Edibility Classification

## Project Description
Mushroom Edibility Classification is a Machine Learning-based web application that predicts whether a mushroom is **Edible or Poisonous** based on its physical characteristics.

The project uses a Random Forest Classification algorithm to analyze mushroom features and make predictions. It provides an interactive dashboard to explore the dataset, understand model performance, and predict mushroom edibility.

## Features

- **Dashboard:** Displays mushroom statistics, edibility distribution, and feature importance.
- **Dataset:** Shows mushroom records and their characteristics.
- **Prediction:** Predicts whether a mushroom is edible or poisonous based on selected features.
- **Performance:** Displays accuracy, precision, recall, F1-score, and confusion matrix.
- **Data Visualization:** Uses charts to represent mushroom information.
- **Machine Learning:** Implements a Random Forest classification algorithm.

## Technologies Used

- React.js
- JavaScript
- HTML
- CSS
- Tailwind CSS
- Vite
- PapaParse
- Recharts
- Random Forest Algorithm

## Dataset

The project uses the UCI Mushroom Dataset.

The dataset contains mushroom characteristics such as:

- Cap Shape
- Cap Colour
- Odour
- Gill Size
- Gill Colour
- Stalk Shape
- Habitat

The target classes are:
- Edible
- Poisonous

The application uses 8,124 mushroom records and performs an 80:20 stratified train-test split.

## Machine Learning Algorithm

**Random Forest Classifier**

Random Forest is a supervised Machine Learning algorithm that combines multiple decision trees to make predictions.

In this project:
1. Mushroom data is loaded from a CSV file.
2. Mushroom features are converted into numerical values.
3. The dataset is divided into training and testing data.
4. A Random Forest model is trained using 100 decision trees.
5. The model predicts mushroom edibility.
6. Performance is evaluated using classification metrics.

## Project Structure

```text
mushroom-edibility-classification/
│
├── public/
│   └── mushrooms.csv
│
├── src/
│   ├── ml/
│   │   ├── metrics.js
│   │   ├── pipeline.js
│   │   └── randomForest.js
│   │
│   ├── pages/
│   │   ├── Dashboard.jsx
│   │   ├── Dataset.jsx
│   │   ├── Performance.jsx
│   │   ├── Prediction.jsx
│   │   └── ui.jsx
│   │
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
│
├── index.html
├── package.json
├── vite.config.js
└── netlify.toml
```

## Installation and Setup

Follow these steps to run the project on your computer.

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_LINK
```

### Step 2: Open the Project Folder

```bash
cd mushroom-edibility-classification
```

### Step 3: Install Dependencies

```bash
npm install
```

### Step 4: Run the Application

```bash
npm run dev
```

### Step 5: Open in Browser

Open the local URL displayed in your terminal, usually:

```text
http://localhost:5173
```

## Model Evaluation

The model performance is evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

## Important Note

This project is developed for educational and demonstration purposes only. Predictions should not be used to determine whether a real mushroom is safe to eat. Never consume a mushroom based on this application's prediction.

## Author

**Meghana A**

## License

This project is intended for educational purposes.
