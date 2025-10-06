# Corizo_Project- Working with NumPy Matrices (NHANES Dataset)

This project explores **multidimensional data analysis** using NumPy, Pandas, and Matplotlib.  
We work with body measurement data from the **National Health and Nutrition Examination Survey (NHANES)** to analyze and compare male and female participants across multiple anthropometric variables.


📌 Key Learnings

Practical use of NumPy for matrix operations.

Statistical interpretation of real-world health data.

Strengths & limitations of different body measurement ratios (BMI, WHtR, WHR).

Data visualization for meaningful comparisons.

---

## 📂 Dataset
Downloaded from [NHANES dataset](https://github.com/gagolews/teaching-data/tree/master/marek):

- `nhanes_adult_male_bmx_2020.csv`  
- `nhanes_adult_female_bmx_2020.csv`

Each dataset contains the following columns:

1. Weight (kg)  
2. Standing Height (cm)  
3. Upper Arm Length (cm)  
4. Upper Leg Length (cm)  
5. Arm Circumference (cm)  
6. Hip Circumference (cm)  
7. Waist Circumference (cm)  

---

## 🛠️ Tasks Performed
- **Data Import & Preprocessing**  
  - Loaded male and female datasets as NumPy matrices.  
  - Cleaned and standardized data (z-scores).  

- **Data Visualization**  
  - Histograms of male and female weights (side-by-side comparison).  
  - Boxplots for male vs. female weights.  
  - Scatterplot matrix (pairplot) for height, weight, waist circumference, hip circumference, and BMI.  

- **Statistical Analysis**  
  - Computed basic aggregates (mean, variance, skewness, etc.) for male and female weights.  
  - Pearson’s and Spearman’s correlation coefficients for selected variables.  
  - Compared waist-to-height and waist-to-hip ratios between males and females.  

- **BMI & Derived Ratios**  
  - Added BMI column for females.  
  - Added waist-to-height and waist-to-hip ratios for both males and females.  

- **Insights & Interpretation**  
  - Discussed distribution characteristics (skewness, dispersion).  
  - Compared male vs. female body measurements.  
  - Highlighted pros and cons of **BMI, waist-to-height ratio, and waist-to-hip ratio**.  
  - Analyzed standardized body measurements for participants with extreme BMI values.  

---

## 📊 Visualizations
- Histograms (weight distribution)  
- Boxplots (weight & ratios comparison)  
- Scatterplot matrices (correlation insights)  

---

## 🚀 Tools & Libraries
- Python  
- NumPy  
- Pandas  
- Matplotlib / Seaborn  

---

## ▶️ How to Run
 Clone this repository:
   ```bash
   git clone https://github.com/your-username/capstone-numpy-nhanes.git
   cd capstone-numpy-nhanes
   jupyter notebook Capstone1.ipynb

