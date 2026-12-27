# AI & Machine Learning 3-in-1: Python to Deep Learning

The notebooks for the Udemy course **AI & Machine Learning 3-in-1** by Solomon Igwe Emmanuel (Rae). Three complete courses in one: 83 lectures in 3 parts and 15 sections. Every lecture with code has a notebook here, numbered to match the course.

> In the videos, the parts appear as "Course A", "Course B" and "Course C". These are Part 1, Part 2 and Part 3.

## How to use these notebooks

1. Click **Open in Colab** next to any lecture below. Colab runs in your browser with a free Google account; nothing to install.
2. In Colab, choose **File → Save a copy in Drive** so your changes are kept.
3. Run the cells from top to bottom (**Runtime → Run all**), then try the "Your turn" exercise where there is one.

Prefer running locally? Install Python 3.10 or later, then:

```bash
git clone https://github.com/21Rae/ai-ml-3-in-1.git
cd ai-ml-3-in-1
pip install -r requirements.txt
jupyter lab
```

## Datasets

Every notebook creates or downloads its own data, so the notebooks run as they are. All the datasets are also in the [`datasets`](datasets/) folder as CSV files, so you can open them in Excel or Google Sheets, or use them in your own projects. The [datasets README](datasets/README.md) lists each file and the lectures that use it.

## Part 1: Python and Machine Learning for Beginners

Python from zero, NumPy, pandas, Matplotlib, then supervised learning from k-nearest neighbours to gradient boosting.

### Python Basics

| # | Lecture | Notebook |
| --- | --- | --- |
| 1 | Start Here | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-1-python-and-ml-for-beginners/01-python-basics/lecture-01-start-here.ipynb) · [view](part-1-python-and-ml-for-beginners/01-python-basics/lecture-01-start-here.ipynb) |
| 2 | Bonus - Using Google Colab | video only |
| 3 | Variables and Types | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-1-python-and-ml-for-beginners/01-python-basics/lecture-03-variables-and-types.ipynb) · [view](part-1-python-and-ml-for-beginners/01-python-basics/lecture-03-variables-and-types.ipynb) |
| 4 | Operators and Numbers | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-1-python-and-ml-for-beginners/01-python-basics/lecture-04-operators-and-numbers.ipynb) · [view](part-1-python-and-ml-for-beginners/01-python-basics/lecture-04-operators-and-numbers.ipynb) |
| 5 | Strings | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-1-python-and-ml-for-beginners/01-python-basics/lecture-05-strings.ipynb) · [view](part-1-python-and-ml-for-beginners/01-python-basics/lecture-05-strings.ipynb) |
| 6 | Lists and Tuples | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-1-python-and-ml-for-beginners/01-python-basics/lecture-06-lists-and-tuples.ipynb) · [view](part-1-python-and-ml-for-beginners/01-python-basics/lecture-06-lists-and-tuples.ipynb) |
| 7 | Dictionaries and Sets | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-1-python-and-ml-for-beginners/01-python-basics/lecture-07-dictionaries-and-sets.ipynb) · [view](part-1-python-and-ml-for-beginners/01-python-basics/lecture-07-dictionaries-and-sets.ipynb) |
| 8 | Conditionals | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-1-python-and-ml-for-beginners/01-python-basics/lecture-08-conditionals.ipynb) · [view](part-1-python-and-ml-for-beginners/01-python-basics/lecture-08-conditionals.ipynb) |
| 9 | Loops | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-1-python-and-ml-for-beginners/01-python-basics/lecture-09-loops.ipynb) · [view](part-1-python-and-ml-for-beginners/01-python-basics/lecture-09-loops.ipynb) |
| 10 | Functions | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-1-python-and-ml-for-beginners/01-python-basics/lecture-10-functions.ipynb) · [view](part-1-python-and-ml-for-beginners/01-python-basics/lecture-10-functions.ipynb) |
| 11 | Errors and Imports | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-1-python-and-ml-for-beginners/01-python-basics/lecture-11-errors-and-imports.ipynb) · [view](part-1-python-and-ml-for-beginners/01-python-basics/lecture-11-errors-and-imports.ipynb) |
| 12 | Working with Files | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-1-python-and-ml-for-beginners/01-python-basics/lecture-12-working-with-files.ipynb) · [view](part-1-python-and-ml-for-beginners/01-python-basics/lecture-12-working-with-files.ipynb) |
| 13 | Classes and Objects | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-1-python-and-ml-for-beginners/01-python-basics/lecture-13-classes-and-objects.ipynb) · [view](part-1-python-and-ml-for-beginners/01-python-basics/lecture-13-classes-and-objects.ipynb) |
| 14 | NumPy | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-1-python-and-ml-for-beginners/01-python-basics/lecture-14-numpy.ipynb) · [view](part-1-python-and-ml-for-beginners/01-python-basics/lecture-14-numpy.ipynb) |
| 15 | pandas | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-1-python-and-ml-for-beginners/01-python-basics/lecture-15-pandas.ipynb) · [view](part-1-python-and-ml-for-beginners/01-python-basics/lecture-15-pandas.ipynb) |
| 16 | Matplotlib | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-1-python-and-ml-for-beginners/01-python-basics/lecture-16-matplotlib.ipynb) · [view](part-1-python-and-ml-for-beginners/01-python-basics/lecture-16-matplotlib.ipynb) |
| 17 | Project - Explore the World with Data | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-1-python-and-ml-for-beginners/01-python-basics/lecture-17-project-explore-the-world-with-data.ipynb) · [view](part-1-python-and-ml-for-beginners/01-python-basics/lecture-17-project-explore-the-world-with-data.ipynb) |

### Supervised Learning

| # | Lecture | Notebook |
| --- | --- | --- |
| 18 | Welcome to Supervised Learning | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-1-python-and-ml-for-beginners/02-supervised-learning/lecture-18-welcome-to-supervised-learning.ipynb) · [view](part-1-python-and-ml-for-beginners/02-supervised-learning/lecture-18-welcome-to-supervised-learning.ipynb) |
| 19 | What Is Supervised Learning | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-1-python-and-ml-for-beginners/02-supervised-learning/lecture-19-what-is-supervised-learning.ipynb) · [view](part-1-python-and-ml-for-beginners/02-supervised-learning/lecture-19-what-is-supervised-learning.ipynb) |
| 20 | Preparing Data | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-1-python-and-ml-for-beginners/02-supervised-learning/lecture-20-preparing-data.ipynb) · [view](part-1-python-and-ml-for-beginners/02-supervised-learning/lecture-20-preparing-data.ipynb) |
| 21 | k-Nearest Neighbours | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-1-python-and-ml-for-beginners/02-supervised-learning/lecture-21-k-nearest-neighbours.ipynb) · [view](part-1-python-and-ml-for-beginners/02-supervised-learning/lecture-21-k-nearest-neighbours.ipynb) |
| 22 | Linear Regression | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-1-python-and-ml-for-beginners/02-supervised-learning/lecture-22-linear-regression.ipynb) · [view](part-1-python-and-ml-for-beginners/02-supervised-learning/lecture-22-linear-regression.ipynb) |
| 23 | Logistic Regression | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-1-python-and-ml-for-beginners/02-supervised-learning/lecture-23-logistic-regression.ipynb) · [view](part-1-python-and-ml-for-beginners/02-supervised-learning/lecture-23-logistic-regression.ipynb) |
| 24 | Evaluating Models | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-1-python-and-ml-for-beginners/02-supervised-learning/lecture-24-evaluating-models.ipynb) · [view](part-1-python-and-ml-for-beginners/02-supervised-learning/lecture-24-evaluating-models.ipynb) |
| 25 | Decision Trees | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-1-python-and-ml-for-beginners/02-supervised-learning/lecture-25-decision-trees.ipynb) · [view](part-1-python-and-ml-for-beginners/02-supervised-learning/lecture-25-decision-trees.ipynb) |
| 26 | Random Forests | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-1-python-and-ml-for-beginners/02-supervised-learning/lecture-26-random-forests.ipynb) · [view](part-1-python-and-ml-for-beginners/02-supervised-learning/lecture-26-random-forests.ipynb) |
| 27 | Naive Bayes | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-1-python-and-ml-for-beginners/02-supervised-learning/lecture-27-naive-bayes.ipynb) · [view](part-1-python-and-ml-for-beginners/02-supervised-learning/lecture-27-naive-bayes.ipynb) |
| 28 | Support Vector Machines | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-1-python-and-ml-for-beginners/02-supervised-learning/lecture-28-support-vector-machines.ipynb) · [view](part-1-python-and-ml-for-beginners/02-supervised-learning/lecture-28-support-vector-machines.ipynb) |
| 29 | Gradient Boosting | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-1-python-and-ml-for-beginners/02-supervised-learning/lecture-29-gradient-boosting.ipynb) · [view](part-1-python-and-ml-for-beginners/02-supervised-learning/lecture-29-gradient-boosting.ipynb) |
| 30 | Cross-Validation and Tuning | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-1-python-and-ml-for-beginners/02-supervised-learning/lecture-30-cross-validation-and-tuning.ipynb) · [view](part-1-python-and-ml-for-beginners/02-supervised-learning/lecture-30-cross-validation-and-tuning.ipynb) |
| 31 | Project - Loan Default Predictor | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-1-python-and-ml-for-beginners/02-supervised-learning/lecture-31-project-loan-default-predictor.ipynb) · [view](part-1-python-and-ml-for-beginners/02-supervised-learning/lecture-31-project-loan-default-predictor.ipynb) |

## Part 2: Data, Infrastructure and Deployment

Getting, cleaning and securing data, pretrained LLMs, packaging, versioning and deploying models.

### Infrastructure and Frameworks

| # | Lecture | Notebook |
| --- | --- | --- |
| 32 | Data Pipelines and Sources | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-2-data-infrastructure-and-deployment/03-infrastructure-and-frameworks/lecture-32-data-pipelines-and-sources.ipynb) · [view](part-2-data-infrastructure-and-deployment/03-infrastructure-and-frameworks/lecture-32-data-pipelines-and-sources.ipynb) |
| 33 | Module Summary - Infrastructure and Pipelines | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-2-data-infrastructure-and-deployment/03-infrastructure-and-frameworks/lecture-33-module-summary-infrastructure-and-pipelines.ipynb) · [view](part-2-data-infrastructure-and-deployment/03-infrastructure-and-frameworks/lecture-33-module-summary-infrastructure-and-pipelines.ipynb) |
| 34 | Model Development Frameworks | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-2-data-infrastructure-and-deployment/03-infrastructure-and-frameworks/lecture-34-model-development-frameworks.ipynb) · [view](part-2-data-infrastructure-and-deployment/03-infrastructure-and-frameworks/lecture-34-model-development-frameworks.ipynb) |
| 35 | Choosing a Framework | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-2-data-infrastructure-and-deployment/03-infrastructure-and-frameworks/lecture-35-choosing-a-framework.ipynb) · [view](part-2-data-infrastructure-and-deployment/03-infrastructure-and-frameworks/lecture-35-choosing-a-framework.ipynb) |

### Getting Data

| # | Lecture | Notebook |
| --- | --- | --- |
| 36 | Getting Data with SQL | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-2-data-infrastructure-and-deployment/04-getting-data/lecture-36-getting-data-with-sql.ipynb) · [view](part-2-data-infrastructure-and-deployment/04-getting-data/lecture-36-getting-data-with-sql.ipynb) |
| 37 | A Basic Web Scraper | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-2-data-infrastructure-and-deployment/04-getting-data/lecture-37-a-basic-web-scraper.ipynb) · [view](part-2-data-infrastructure-and-deployment/04-getting-data/lecture-37-a-basic-web-scraper.ipynb) |
| 38 | A Local Web Scraper | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-2-data-infrastructure-and-deployment/04-getting-data/lecture-38-a-local-web-scraper.ipynb) · [view](part-2-data-infrastructure-and-deployment/04-getting-data/lecture-38-a-local-web-scraper.ipynb) |
| 39 | Fetching Documents with a Scraper | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-2-data-infrastructure-and-deployment/04-getting-data/lecture-39-fetching-documents-with-a-scraper.ipynb) · [view](part-2-data-infrastructure-and-deployment/04-getting-data/lecture-39-fetching-documents-with-a-scraper.ipynb) |
| 40 | Data Sources for RAG vs Traditional ML | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-2-data-infrastructure-and-deployment/04-getting-data/lecture-40-data-sources-for-rag-vs-traditional-ml.ipynb) · [view](part-2-data-infrastructure-and-deployment/04-getting-data/lecture-40-data-sources-for-rag-vs-traditional-ml.ipynb) |

### Cleaning Data

| # | Lecture | Notebook |
| --- | --- | --- |
| 41 | Missing Values, Outliers and Scaling | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-2-data-infrastructure-and-deployment/05-cleaning-data/lecture-41-missing-values-outliers-and-scaling.ipynb) · [view](part-2-data-infrastructure-and-deployment/05-cleaning-data/lecture-41-missing-values-outliers-and-scaling.ipynb) |
| 42 | A Local Data Cleaning Tool | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-2-data-infrastructure-and-deployment/05-cleaning-data/lecture-42-a-local-data-cleaning-tool.ipynb) · [view](part-2-data-infrastructure-and-deployment/05-cleaning-data/lecture-42-a-local-data-cleaning-tool.ipynb) |
| 43 | Turning the Cleaning Steps into a Tool | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-2-data-infrastructure-and-deployment/05-cleaning-data/lecture-43-turning-the-cleaning-steps-into-a-tool.ipynb) · [view](part-2-data-infrastructure-and-deployment/05-cleaning-data/lecture-43-turning-the-cleaning-steps-into-a-tool.ipynb) |
| 44 | Apply the Preprocessing Tool to a Dummy Dataset | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-2-data-infrastructure-and-deployment/05-cleaning-data/lecture-44-apply-the-preprocessing-tool-to-a-dummy-dataset.ipynb) · [view](part-2-data-infrastructure-and-deployment/05-cleaning-data/lecture-44-apply-the-preprocessing-tool-to-a-dummy-dataset.ipynb) |

### Data Errors and Security

| # | Lecture | Notebook |
| --- | --- | --- |
| 45 | Finding Errors in Data Collection | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-2-data-infrastructure-and-deployment/06-data-errors-and-security/lecture-45-finding-errors-in-data-collection.ipynb) · [view](part-2-data-infrastructure-and-deployment/06-data-errors-and-security/lecture-45-finding-errors-in-data-collection.ipynb) |
| 46 | Data Security: Why It Matters and Common Practices | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-2-data-infrastructure-and-deployment/06-data-errors-and-security/lecture-46-data-security-why-it-matters-and-common-practices.ipynb) · [view](part-2-data-infrastructure-and-deployment/06-data-errors-and-security/lecture-46-data-security-why-it-matters-and-common-practices.ipynb) |
| 47 | Auditing ML Code for Security Vulnerabilities | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-2-data-infrastructure-and-deployment/06-data-errors-and-security/lecture-47-auditing-ml-code-for-security-vulnerabilities.ipynb) · [view](part-2-data-infrastructure-and-deployment/06-data-errors-and-security/lecture-47-auditing-ml-code-for-security-vulnerabilities.ipynb) |

### Models and LLMs

| # | Lecture | Notebook |
| --- | --- | --- |
| 48 | Overview of Pretrained LLMs | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-2-data-infrastructure-and-deployment/07-models-and-llms/lecture-48-overview-of-pretrained-llms.ipynb) · [view](part-2-data-infrastructure-and-deployment/07-models-and-llms/lecture-48-overview-of-pretrained-llms.ipynb) |
| 49 | Using Pretrained LLMs for Specific Tasks | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-2-data-infrastructure-and-deployment/07-models-and-llms/lecture-49-using-pretrained-llms-for-specific-tasks.ipynb) · [view](part-2-data-infrastructure-and-deployment/07-models-and-llms/lecture-49-using-pretrained-llms-for-specific-tasks.ipynb) |
| 50 | Implementing a Model End to End | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-2-data-infrastructure-and-deployment/07-models-and-llms/lecture-50-implementing-a-model-end-to-end.ipynb) · [view](part-2-data-infrastructure-and-deployment/07-models-and-llms/lecture-50-implementing-a-model-end-to-end.ipynb) |

### Deployment

| # | Lecture | Notebook |
| --- | --- | --- |
| 51 | Packaging and Containerizing Models | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-2-data-infrastructure-and-deployment/08-deployment/lecture-51-packaging-and-containerizing-models.ipynb) · [view](part-2-data-infrastructure-and-deployment/08-deployment/lecture-51-packaging-and-containerizing-models.ipynb) |
| 52 | Preparing a Model for Deployment (hands-on) | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-2-data-infrastructure-and-deployment/08-deployment/lecture-52-preparing-a-model-for-deployment-hands-on.ipynb) · [view](part-2-data-infrastructure-and-deployment/08-deployment/lecture-52-preparing-a-model-for-deployment-hands-on.ipynb) |
| 53 | Version Control for ML with Git and DVC | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-2-data-infrastructure-and-deployment/08-deployment/lecture-53-version-control-for-ml-with-git-and-dvc.ipynb) · [view](part-2-data-infrastructure-and-deployment/08-deployment/lecture-53-version-control-for-ml-with-git-and-dvc.ipynb) |
| 54 | Choosing a Deployment Platform | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-2-data-infrastructure-and-deployment/08-deployment/lecture-54-choosing-a-deployment-platform.ipynb) · [view](part-2-data-infrastructure-and-deployment/08-deployment/lecture-54-choosing-a-deployment-platform.ipynb) |
| 55 | Worked Example: A Platform for a Smart Traffic System | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-2-data-infrastructure-and-deployment/08-deployment/lecture-55-worked-example-a-platform-for-a-smart-traffic-system.ipynb) · [view](part-2-data-infrastructure-and-deployment/08-deployment/lecture-55-worked-example-a-platform-for-a-smart-traffic-system.ipynb) |

### Careers

| # | Lecture | Notebook |
| --- | --- | --- |
| 56 | Making AI/ML Systems Scalable and Reliable | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-2-data-infrastructure-and-deployment/09-careers/lecture-56-making-ai-ml-systems-scalable-and-reliable.ipynb) · [view](part-2-data-infrastructure-and-deployment/09-careers/lecture-56-making-ai-ml-systems-scalable-and-reliable.ipynb) |
| 57 | The AI/ML Engineer Role: Skills and Priorities | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-2-data-infrastructure-and-deployment/09-careers/lecture-57-the-ai-ml-engineer-role-skills-and-priorities.ipynb) · [view](part-2-data-infrastructure-and-deployment/09-careers/lecture-57-the-ai-ml-engineer-role-skills-and-priorities.ipynb) |

## Part 3: Machine Learning Algorithms and Deep Learning

Feature selection, unsupervised and reinforcement learning, neural networks, generative models, case studies and a capstone.

### Introduction

| # | Lecture | Notebook |
| --- | --- | --- |
| 58 | Welcome and Course Roadmap | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-3-ml-algorithms-and-deep-learning/10-introduction/lecture-58-welcome-and-course-roadmap.ipynb) · [view](part-3-ml-algorithms-and-deep-learning/10-introduction/lecture-58-welcome-and-course-roadmap.ipynb) |
| 59 | Implementing and Comparing Supervised Models | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-3-ml-algorithms-and-deep-learning/10-introduction/lecture-59-implementing-and-comparing-supervised-models.ipynb) · [view](part-3-ml-algorithms-and-deep-learning/10-introduction/lecture-59-implementing-and-comparing-supervised-models.ipynb) |

### Feature Selection

| # | Lecture | Notebook |
| --- | --- | --- |
| 60 | Feature Selection: Backward, Forward and LASSO | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-3-ml-algorithms-and-deep-learning/11-feature-selection/lecture-60-feature-selection-backward-forward-and-lasso.ipynb) · [view](part-3-ml-algorithms-and-deep-learning/11-feature-selection/lecture-60-feature-selection-backward-forward-and-lasso.ipynb) |
| 61 | Feature Selection in Practice | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-3-ml-algorithms-and-deep-learning/11-feature-selection/lecture-61-feature-selection-in-practice.ipynb) · [view](part-3-ml-algorithms-and-deep-learning/11-feature-selection/lecture-61-feature-selection-in-practice.ipynb) |

### Unsupervised Learning

| # | Lecture | Notebook |
| --- | --- | --- |
| 62 | What Is Unsupervised Learning? | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-3-ml-algorithms-and-deep-learning/12-unsupervised-learning/lecture-62-what-is-unsupervised-learning.ipynb) · [view](part-3-ml-algorithms-and-deep-learning/12-unsupervised-learning/lecture-62-what-is-unsupervised-learning.ipynb) |
| 63 | Clustering with k-Means | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-3-ml-algorithms-and-deep-learning/12-unsupervised-learning/lecture-63-clustering-with-k-means.ipynb) · [view](part-3-ml-algorithms-and-deep-learning/12-unsupervised-learning/lecture-63-clustering-with-k-means.ipynb) |
| 64 | Clustering with DBSCAN | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-3-ml-algorithms-and-deep-learning/12-unsupervised-learning/lecture-64-clustering-with-dbscan.ipynb) · [view](part-3-ml-algorithms-and-deep-learning/12-unsupervised-learning/lecture-64-clustering-with-dbscan.ipynb) |
| 65 | Dimensionality Reduction Explained | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-3-ml-algorithms-and-deep-learning/12-unsupervised-learning/lecture-65-dimensionality-reduction-explained.ipynb) · [view](part-3-ml-algorithms-and-deep-learning/12-unsupervised-learning/lecture-65-dimensionality-reduction-explained.ipynb) |
| 66 | Dimensionality Reduction in Practice (PCA) | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-3-ml-algorithms-and-deep-learning/12-unsupervised-learning/lecture-66-dimensionality-reduction-in-practice-pca.ipynb) · [view](part-3-ml-algorithms-and-deep-learning/12-unsupervised-learning/lecture-66-dimensionality-reduction-in-practice-pca.ipynb) |
| 67 | Comparing and Interpreting Unsupervised Results | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-3-ml-algorithms-and-deep-learning/12-unsupervised-learning/lecture-67-comparing-and-interpreting-unsupervised-results.ipynb) · [view](part-3-ml-algorithms-and-deep-learning/12-unsupervised-learning/lecture-67-comparing-and-interpreting-unsupervised-results.ipynb) |
| 68 | Project: Unsupervised Learning on a Real Dataset | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-3-ml-algorithms-and-deep-learning/12-unsupervised-learning/lecture-68-project-unsupervised-learning-on-a-real-dataset.ipynb) · [view](part-3-ml-algorithms-and-deep-learning/12-unsupervised-learning/lecture-68-project-unsupervised-learning-on-a-real-dataset.ipynb) |

### Reinforcement Learning

| # | Lecture | Notebook |
| --- | --- | --- |
| 69 | What Is Reinforcement Learning? | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-3-ml-algorithms-and-deep-learning/13-reinforcement-learning/lecture-69-what-is-reinforcement-learning.ipynb) · [view](part-3-ml-algorithms-and-deep-learning/13-reinforcement-learning/lecture-69-what-is-reinforcement-learning.ipynb) |
| 70 | Q-Learning vs Policy Gradients | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-3-ml-algorithms-and-deep-learning/13-reinforcement-learning/lecture-70-q-learning-vs-policy-gradients.ipynb) · [view](part-3-ml-algorithms-and-deep-learning/13-reinforcement-learning/lecture-70-q-learning-vs-policy-gradients.ipynb) |
| 71 | Measuring Reinforcement Learning Agents | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-3-ml-algorithms-and-deep-learning/13-reinforcement-learning/lecture-71-measuring-reinforcement-learning-agents.ipynb) · [view](part-3-ml-algorithms-and-deep-learning/13-reinforcement-learning/lecture-71-measuring-reinforcement-learning-agents.ipynb) |
| 72 | Supervised vs Unsupervised vs Reinforcement Learning | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-3-ml-algorithms-and-deep-learning/13-reinforcement-learning/lecture-72-supervised-vs-unsupervised-vs-reinforcement-learning.ipynb) · [view](part-3-ml-algorithms-and-deep-learning/13-reinforcement-learning/lecture-72-supervised-vs-unsupervised-vs-reinforcement-learning.ipynb) |

### Neural Networks and Deep Learning

| # | Lecture | Notebook |
| --- | --- | --- |
| 73 | Neural Networks: Features and Architectures | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-3-ml-algorithms-and-deep-learning/14-neural-networks-and-deep-learning/lecture-73-neural-networks-features-and-architectures.ipynb) · [view](part-3-ml-algorithms-and-deep-learning/14-neural-networks-and-deep-learning/lecture-73-neural-networks-features-and-architectures.ipynb) |
| 74 | Building a Neural Network with TensorFlow | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-3-ml-algorithms-and-deep-learning/14-neural-networks-and-deep-learning/lecture-74-building-a-neural-network-with-tensorflow.ipynb) · [view](part-3-ml-algorithms-and-deep-learning/14-neural-networks-and-deep-learning/lecture-74-building-a-neural-network-with-tensorflow.ipynb) |
| 75 | Deep Learning Techniques Explained | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-3-ml-algorithms-and-deep-learning/14-neural-networks-and-deep-learning/lecture-75-deep-learning-techniques-explained.ipynb) · [view](part-3-ml-algorithms-and-deep-learning/14-neural-networks-and-deep-learning/lecture-75-deep-learning-techniques-explained.ipynb) |
| 76 | FNNs, CNNs and RNNs in Practice | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-3-ml-algorithms-and-deep-learning/14-neural-networks-and-deep-learning/lecture-76-fnns-cnns-and-rnns-in-practice.ipynb) · [view](part-3-ml-algorithms-and-deep-learning/14-neural-networks-and-deep-learning/lecture-76-fnns-cnns-and-rnns-in-practice.ipynb) |
| 77 | GANs and Autoencoders | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-3-ml-algorithms-and-deep-learning/14-neural-networks-and-deep-learning/lecture-77-gans-and-autoencoders.ipynb) · [view](part-3-ml-algorithms-and-deep-learning/14-neural-networks-and-deep-learning/lecture-77-gans-and-autoencoders.ipynb) |
| 78 | Evaluating Generative Models | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-3-ml-algorithms-and-deep-learning/14-neural-networks-and-deep-learning/lecture-78-evaluating-generative-models.ipynb) · [view](part-3-ml-algorithms-and-deep-learning/14-neural-networks-and-deep-learning/lecture-78-evaluating-generative-models.ipynb) |
| 79 | Project: A Neural Network for a Real Dataset | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-3-ml-algorithms-and-deep-learning/14-neural-networks-and-deep-learning/lecture-79-project-a-neural-network-for-a-real-dataset.ipynb) · [view](part-3-ml-algorithms-and-deep-learning/14-neural-networks-and-deep-learning/lecture-79-project-a-neural-network-for-a-real-dataset.ipynb) |

### AI/ML in Industry

| # | Lecture | Notebook |
| --- | --- | --- |
| 80 | How Companies Use AI/ML: Case Studies | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-3-ml-algorithms-and-deep-learning/15-ai-ml-in-industry/lecture-80-how-companies-use-ai-ml-case-studies.ipynb) · [view](part-3-ml-algorithms-and-deep-learning/15-ai-ml-in-industry/lecture-80-how-companies-use-ai-ml-case-studies.ipynb) |
| 81 | Deploying and Repairing AI/ML Systems | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-3-ml-algorithms-and-deep-learning/15-ai-ml-in-industry/lecture-81-deploying-and-repairing-ai-ml-systems.ipynb) · [view](part-3-ml-algorithms-and-deep-learning/15-ai-ml-in-industry/lecture-81-deploying-and-repairing-ai-ml-systems.ipynb) |
| 82 | Planning an AI/ML Project: Customer Churn | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-3-ml-algorithms-and-deep-learning/15-ai-ml-in-industry/lecture-82-planning-an-ai-ml-project-customer-churn.ipynb) · [view](part-3-ml-algorithms-and-deep-learning/15-ai-ml-in-industry/lecture-82-planning-an-ai-ml-project-customer-churn.ipynb) |
| 83 | Capstone: Designing and Developing an AI/ML Solution | [Open in Colab](https://colab.research.google.com/github/21Rae/ai-ml-3-in-1/blob/main/part-3-ml-algorithms-and-deep-learning/15-ai-ml-in-industry/lecture-83-capstone-designing-and-developing-an-ai-ml-solution.ipynb) · [view](part-3-ml-algorithms-and-deep-learning/15-ai-ml-in-industry/lecture-83-capstone-designing-and-developing-an-ai-ml-solution.ipynb) |

## Questions

Ask in the course Q&A on Udemy, so other students can see the answer too.
