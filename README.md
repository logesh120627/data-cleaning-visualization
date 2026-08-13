Titanic Data Cleaning & Visualization
📌 Project Overview

This project focuses on cleaning, processing, analyzing, and visualizing the Titanic passenger dataset using Python.

The objective is to transform raw data into meaningful insights by handling missing values, checking duplicates, identifying outliers, creating new features, and performing exploratory data analysis.

🎯 Objectives
Clean and preprocess the Titanic dataset
Handle missing values appropriately
Check and handle duplicate records
Detect potential outliers
Perform exploratory data analysis
Create meaningful features
Visualize important patterns and relationships
Generate data-driven insights
🛠️ Technologies Used
Python
Pandas – Data manipulation and cleaning
NumPy – Numerical operations
Matplotlib – Data visualization
Seaborn – Statistical visualization
Jupyter Notebook – Analysis environment
📂 Dataset

The project uses the Titanic passenger dataset containing information such as:

Passenger ID
Survival status
Passenger class
Name
Gender
Age
Number of siblings/spouses
Number of parents/children
Ticket
Fare
Cabin
Embarkation port

The dataset contains 891 passenger records and 12 original columns.

🧹 Data Cleaning

The following preprocessing steps were performed:

Missing Values
Missing Age values were replaced using the median.
Missing Embarked values were replaced using the mode.
Cabin was converted into a CabinKnown feature indicating whether cabin information was available.
Duplicate Records

Duplicate records were checked using:

titanic.duplicated().sum()


No duplicate records were found.

Outlier Detection

Boxplots were used to identify potential outliers in:

Age
Fare

The identified outliers were investigated rather than automatically removed because extreme values may represent legitimate passengers or fares.

🔧 Feature Engineering

Additional features were created to improve the analysis.

FamilySize
FamilySize = SibSp + Parch + 1

FamilyCategory

Passengers were grouped into:

Alone
Small Family
Large Family
CabinKnown

A binary feature was created:

0 → Cabin information unavailable
1 → Cabin information available
📊 Exploratory Data Analysis

The following analyses and visualizations were performed:

Titanic survival count
Survival by gender
Survival rate by gender
Survival by passenger class
Survival rate by passenger class
Age distribution
Age vs survival
Fare distribution
Fare outlier detection
Age outlier detection
Survival by embarkation port
Survival rate by family category
Correlation heatmap
🔍 Key Insights
Gender has a strong relationship with survival, with female passengers generally having a higher survival rate than male passengers.
Passenger class is an important factor in survival. First-class passengers generally had better survival outcomes than passengers in lower classes.
Age analysis provides information about the age distribution of passengers and differences between survivors and non-survivors.
Family size shows different survival patterns between passengers travelling alone and passengers travelling with family members.
Fare contains several high-value observations that appear as potential outliers. These were retained because they may represent legitimate high fares.
The correlation analysis helps identify relationships among variables such as passenger class, fare, family size, and survival.
📁 Project Structure
data-cleaning-visualization/
│
├── analysis.ipynb
├── Titanic-Dataset.csv
├── Titanic-Cleaned.csv
├── README.md
└── .gitignore

▶️ How to Run the Project
1. Clone the repository
git clone YOUR_GITHUB_REPOSITORY_URL

2. Open the project

Open the project folder in VS Code or Jupyter Notebook.

3. Install required libraries
pip install pandas numpy matplotlib seaborn jupyter

4. Open the notebook

Open:

analysis.ipynb

5. Run the notebook

Run the cells from top to bottom to reproduce the analysis.

📈 Final Outcome

The project demonstrates a complete data analysis workflow:

Raw Dataset
     ↓
Data Inspection
     ↓
Missing Value Analysis
     ↓
Data Cleaning
     ↓
Duplicate Checking
     ↓
Outlier Detection
     ↓
Feature Engineering
     ↓
Exploratory Data Analysis
     ↓
Visualization
     ↓
Correlation Analysis
     ↓
Key Insights

👨‍💻 Author

G. Logesh

BCA – Data Science

📌 Project Type

Data Cleaning & Visualization Project

This project was developed as part of a practical data science learning and internship assignment.