# Employee Career Change Prediction

A data science project focused on predicting whether an employee is likely to transition to a new career path. This project uses professional demographics and experience data to build and compare multiple machine learning models.

---

###  Project Objective
The main goal is to analyze employee profiles and identify the key factors that lead to a career shift. By understanding these patterns, organizations can better predict employee movement and career transitions.

###  Data Preprocessing & Cleaning
To ensure the models were accurate, the raw data underwent a thorough cleaning process:
* **Missing Data**: Identified and fixed null values to prevent gaps in analysis.
* **Refining Features**: Removed unnecessary identifiers like `enrollee_id` to focus only on predictive data.
* **Integrity**: Removed duplicate entries to ensure every data point was unique.
* **Encoding**: Converted category-based information into numerical formats that computers can process.

###  Exploratory Data Analysis (EDA)
The project includes deep visual insights into the dataset:
* **Correlation Analysis**: Used Pearson, Spearman, and Kendall methods to see which factors (like city or experience) relate most to career changes.
* **Visual Distributions**: Used histograms and density plots to see how numerical data is spread out.
* **Outlier Detection**: Identified data variance using boxplots to ensure the model isn't misled by extreme values.
* **Class Balance**: Analyzed the target variable using pie charts to check for data fairness.

###  Machine Learning Models
The framework implements three distinct classification strategies:
1. **Logistic Regression**: Used as a baseline to understand the probability of a career change.
2. **K-Nearest Neighbors (KNN)**: Used to find patterns based on how similar different employees are to each other.
3. **Decision Tree Classifier**: Used to create a clear "decision path" showing which factors are the most important.

###  Results & Evaluation
Every model was tested for performance using standard industry metrics:
* **Accuracy Score**: Measures the overall percentage of correct predictions.
* **Classification Report**: Looks closely at Precision and Recall to ensure the model handles both "Will Change" and "Will Not Change" cases effectively.
* **Insights**: The Decision Tree provided the best view into the logic behind employee career shifts.

---

### 📜 License
This project is licensed under the **MIT License**.

###  Author
**Samiha Farhan** *Final-year Computer Science Undergraduate*
