# Datasets

Every dataset used in the course, in one place. You don't need these to run the notebooks, because each notebook creates or downloads its own data. They are here so you can:

- open the data in Excel, Google Sheets or any tool you like,
- run the code on your own machine without the setup cells,
- reuse the data in your own projects and experiments.

**Download everything:** on the repository's main page, click **Code → Download ZIP**. Or download one file by opening it on GitHub and clicking the download button.

**Load a file straight into Colab or pandas** without downloading it:

```python
import pandas as pd
base = "https://raw.githubusercontent.com/21Rae/ai-ml-3-in-1/main/datasets/"
houses = pd.read_csv(base + "course-data/houses.csv")
```

## course-data: the main datasets for Part 1

| File | Rows × columns | What it is | Used in lectures |
| --- | --- | --- | --- |
| `fruits.csv` | 120 × 3 | Weight and diameter of lemons, oranges and grapefruit. Classification. | 18, 19, 21, 23, 28 (k-NN, logistic regression, SVM) |
| `houses.csv` | 400 × 6 | House size, bedrooms, distance, age, area and price. Regression. | 18, 20–22, 25, 26, 29 (preparing data, linear regression, trees, forests, boosting) |
| `loans.csv` | 1,500 × 6 | Credit score, income, debt ratio, employment, loan amount and whether the loan defaulted. | 18, 25, 26, 29, 31 (loan default project) |
| `students.csv` | 300 × 4 | Hours studied, attendance, previous score and whether the student passed. | 18, 23, 30, 31 |
| `spam.csv` | 1,000 × 6 | Email features (links, exclamation marks, "free", sender known) and spam or not. | 18, 24 |
| `spam_messages.csv` | 910 × 2 | Short text messages labelled spam or ham. | 18, 27 (Naive Bayes) |
| `breast_cancer.csv` | 569 × 31 | Wisconsin Diagnostic Breast Cancer measurements. | 18, 24, 28, 30 |
| `gapminder.csv` | 1,704 × 6 | Life expectancy, population and GDP per person by country, 1952–2007. | 17 (Explore the World with Data) |

Fruits, houses, loans, students, spam and spam_messages were made for this course. The numbers are realistic but invented, so they describe no real person.

## lecture-samples: the small files individual notebooks build

Each of these is created by a cell near the top of its notebook. The copy here is exactly what that cell produces.

| File | Lecture |
| --- | --- |
| `lecture-15-students.csv` | 15 · Pandas |
| `lecture-32-raw_orders.csv` | 32 · Data Pipelines and Sources |
| `lecture-36-shop.db` | 36 · Getting Data with SQL (SQLite database: customers, orders, sales, accounts) |
| `lecture-41-sample.csv` | 41 · Missing Values, Outliers and Scaling |
| `lecture-42-your_dataset.csv` | 42 · A Local Data Cleaning Tool |
| `lecture-43-sales.csv` | 43 · Turning the Cleaning Steps into a Tool |
| `lecture-44-dummy_dataset.csv` | 44 · Apply the Preprocessing Tool to a Dummy Dataset |
| `lecture-47-user_data.csv` | 47 · Auditing ML Code for Security Vulnerabilities |
| `lecture-53-train.csv` | 53 · Version Control for ML with Git and DVC |

## scikit-learn: built-in datasets, saved as CSV

In the notebooks these load with one line, for example `load_digits()`. The CSV copies let you look at them outside Python. The last column is the target.

| File | Rows × columns | Used in lectures |
| --- | --- | --- |
| `digits.csv` | 1,797 × 65 (8×8 pixel values + digit) | 58, 62, 65, 66, 68, 74–78 |
| `wine.csv` | 178 × 14 | 65, 67, 72 |
| `breast_cancer.csv` | 569 × 31 | 33, 34, 61, 66, 83 |
| `diabetes.csv` | 442 × 11 | 60 |

## external

| File | Rows × columns | Used in lectures |
| --- | --- | --- |
| `pima-indians-diabetes.csv` | 768 × 9 | 79 · Project: A Neural Network for a Real Dataset |

This file has no header row. Load it the way lecture 79 does:

```python
cols = ['Pregnancies', 'Glucose', 'BloodPressure', 'SkinThickness', 'Insulin', 'BMI', 'Pedigree', 'Age', 'Outcome']
data = pd.read_csv(base + "external/pima-indians-diabetes.csv", names=cols)
```

## Sources and credits

- **Breast cancer, wine, digits, diabetes:** distributed with scikit-learn (BSD licence); originally from the UCI Machine Learning Repository and the studies cited in the scikit-learn documentation.
- **Gapminder:** an excerpt of Gapminder Foundation data (gapminder.org), free to use with credit to Gapminder.
- **Pima Indians diabetes:** originally from the National Institute of Diabetes and Digestive and Kidney Diseases, via the UCI Machine Learning Repository.
- **Everything else:** created for this course.
