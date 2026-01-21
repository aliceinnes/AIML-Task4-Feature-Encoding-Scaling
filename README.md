# ⚙️ Task 4: Feature Encoding & Scaling

## 📌 Project Overview
This project focuses on **Feature Engineering**, specifically transforming raw data into a format that Machine Learning algorithms can understand. We used the **Adult Income Dataset** to demonstrate Encoding and Scaling techniques.

## 🛠️ Techniques Applied

### 1. Label Encoding
* **What it is:** Converting text categories into numbers (e.g., Low=0, Med=1, High=2).
* **Where applied:** Used on the `income` column (Target Variable) because it has a binary hierarchy (<=50K vs >50K).

### 2. One-Hot Encoding
* **What it is:** Creating new binary columns (0 or 1) for each category.
* **Where applied:** Used on `race` and `sex`.
* **Why:** These features are **nominal** (no intrinsic order). Assigning them numbers like 1, 2, 3 would confuse the model into thinking 3 is "better" than 1.

### 3. Feature Scaling (StandardScaler)
* **What it is:** Rescaling numerical features so they have a mean of 0 and a standard deviation of 1.
* **Where applied:** `age`, `capital-gain`, `hours-per-week`.
* **Impact:** Before scaling, `capital-gain` (ranges 0-99999) would dominate `age` (ranges 17-90) in distance-based algorithms. Scaling ensures all features contribute equally.

## 📂 Deliverables
* `task4_preprocessing.ipynb`: The notebook containing the encoding/scaling code.
* `task4_processed_adult_data.csv`: The final dataset, ready for model training.
