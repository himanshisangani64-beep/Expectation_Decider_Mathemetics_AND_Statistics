# 🎓 Expectation Decider | Mathematics & Statistics Project

## 📑 Table of Contents

| **No.** | **Section** | **No.** | **Section** |
|---|---|---|---|
| 01 | [📌 Project Overview](#-project-overview) | 08 | [🔍 Understanding Relationships](#-understanding-relationships) |
| 02 | [🎯 Project Objectives](#-project-objectives) | 09 | [🧠 Bayes Theorem Application](#-bayes-theorem-application) |
| 03 | [✨ Key Features](#-key-features) | 10 | [🛠️ Technologies Used](#️-technologies-used) |
| 04 | [📊 Dataset Information](#-dataset-information) | 11 | [📈 Key Insights](#-key-insights) |
| 05 | [🎲 Probability Analysis](#-probability-analysis) | 12 | [🎥 Video Explanation](#-video-explanation) |
| 06 | [📉 Probability Distribution & Visualization](#-probability-distribution--visualization) | 13 | [⚙️ Installation & Setup](#️-installation--setup) |
| 07 | [📋 Contingency Table Analysis](#-contingency-table--probability-calculations) | 14 | [👩‍💻 About the Author](#-about-the-author) |

---

## 📌 Project Overview

Expectation Decider is a Mathematics and Statistics project developed using Python and various data analysis and visualization libraries.

The main objective of this project is to understand how probability concepts can be applied to real-world student performance data.

This project analyzes student examination results and explores the relationship between different academic factors, such as:

- Study Hours
- Attendance
- Previous Test Scores
- Group Discussion Participation
- Final Examination Results

Various probability techniques are implemented to understand the likelihood of students passing examinations based on different academic factors.

The project also demonstrates how mathematical and statistical concepts help in analyzing real-world datasets and identifying meaningful patterns.

## 🎯 Project Objectives

- Understand fundamental probability concepts using real-world data.
- Calculate the probability of students passing and failing examinations.
- Explore theoretical and empirical probability.
- Understand random variables and probability distributions.
- Visualize relationships between events using Venn Diagrams.
- Analyze categorical variables using Contingency Tables.
- Calculate conditional probabilities.
- Apply Bayes Theorem to student performance analysis.
- Identify important factors associated with student examination results.
- Develop practical knowledge of Mathematics, Statistics, and Python.

## ✨ Key Features

- 📂 Student Performance Dataset Analysis
- 🎲 Basic Probability Calculations
- 📊 Theoretical and Empirical Probability
- 🔢 Random Variable and Probability Distribution
- 📉 Venn Diagram Visualization
- 📋 Contingency Table Analysis
- 🔍 Conditional Probability
- 🧠 Bayes Theorem Application
- 📈 Student Performance Insights
- 📊 Statistical Analysis Using Python

## 📊 Dataset Information

**Dataset:** Student Performance Dataset

The dataset contains student academic information and examination performance details.

### Important Dataset Columns

| **Column Name** | **Description** |
|---|---|
| student_ID | Unique student identification |
| attendance | Student attendance percentage |
| study_hours | Weekly study hours |
| previous_test_score | Previous examination score |
| group_discussion | Participation in group discussion |
| final_exam_pass | Final examination result (Pass/Fail) |

### Dataset Analysis

The following factors are analyzed to understand student performance:

- Attendance and examination results.
- Study hours and examination results.
- Previous test scores and examination results.
- Group discussion participation and examination results.

## 🎲 Probability Analysis

Probability measures the likelihood of an event occurring.

### Probability Formula

$$
P(A)=\frac{\text{Favourable Outcomes}}{\text{Total Outcomes}}
$$

### Key Probability Terminology

- **Experiment:** An action or process whose outcome is unknown before performing it.
- **Sample Space:** The set of all possible outcomes.
- **Outcome:** A single possible result of an experiment.
- **Event:** One or more possible outcomes of an experiment.

### Event Examples

- P(A): Probability of a student passing the examination.
- P(A'): Probability of a student failing the examination.
- P(A ∩ B): Probability of a student participating in group discussion AND passing the examination.

### 1. Basic Probability

Calculated the probability of:

- Student passing the final examination.
- Student failing the final examination.
- Student participating in group discussions.
- Student participating in group discussions and passing the examination.

### 2. Types of Probability

**Theoretical Probability**

Theoretical probability calculates the likelihood of an event using mathematical formulas.

Example: Probability of a student passing the examination.

$$
P(A)=\frac{\text{Number of Pass Students}}{\text{Total Students}}
$$

**Empirical Probability**

Empirical probability is calculated using observed data or experimental results.

$$
P(A)=\frac{\text{Observed Frequency of Event A}}{\text{Total Observations}}
$$

In this project, observed student data is used to explore the relationship between attendance and examination performance.

## 📉 Probability Distribution & Visualization

### 1. Random Variable

A random variable represents a numerical outcome of a random experiment.

**Example:**

Randomly selecting 3 students and observing their examination results.

- Pass = 1
- Fail = 0

### 2. Probability Distribution

Constructed a probability distribution table using Pass and Fail examination outcomes.

| **Exam Result** | **Probability** |
|---|---|
| Pass | Number of Pass Students / Total Students |
| Fail | Number of Fail Students / Total Students |

### 3. Mean and Variance

Calculated mean and variance of student attendance.

**Mean:**

$$
\mu=\frac{\sum X}{N}
$$

**Variance:**

$$
\sigma^2=\frac{\sum(X-\mu)^2}{N}
$$

### 4. Venn Diagram

Used Venn Diagrams to visualize the relationship between two events.

**Events:**

- Students studying more than 10 hours per week.
- Students having attendance greater than 80%.

Analyzed:

- Students belonging to Event A.
- Students belonging to Event B.
- Students belonging to both events.

The intersection represents students satisfying both conditions.

## 📋 Contingency Table & Probability Calculations

A Contingency Table represents the frequency distribution of two categorical variables.

In this project, a contingency table is created using:

- Group Discussion Participation
- Final Examination Results

### Probability Calculations

**1. Group Discussion AND Pass**

$$
P(A\cap B)=\frac{\text{Group Discussion and Pass Students}}{\text{Total Students}}
$$

**2. Probability of Passing**

$$
P(B)=\frac{\text{Total Pass Students}}{\text{Total Students}}
$$

**3. Conditional Probability**

Probability of passing the examination given that a student participates in group discussions.

$$
P(B|A)=\frac{P(A\cap B)}{P(A)}
$$

## 🔍 Understanding Relationships

### Independent Events

Two events are independent when the occurrence of one event does not change the probability of the other event.

Mathematical formula:

$$
P(A\cap B)=P(A)\times P(B)
$$

In this project, group discussion participation and examination results are explored to understand their relationship.

**Note:** Independence must be verified using actual joint and conditional probabilities. It should not be assumed without statistical verification.

### Conditional Probability

Conditional probability measures the probability of an event occurring when another event has already occurred.

$$
P(A|B)=\frac{P(A\cap B)}{P(B)}
$$

Example: Probability of passing an examination given that a student has participated in a group discussion.

## 🧠 Bayes Theorem Application

Bayes Theorem helps calculate the probability of an event based on previously available information.

### Real-World Scenario

Suppose historical data shows:

- 70% of students who pass had high attendance (greater than 80%).
- 40% of students who fail also had high attendance.
- 60% of all students had high attendance.

**Objective:** Calculate the probability that a student passed the examination given that the student has high attendance.

### Bayes Theorem Formula

$$
P(Pass|HighAttendance)=
\frac{P(HighAttendance|Pass)\times P(Pass)}
{P(HighAttendance)}
$$

### Calculation

$$
P(Pass|HighAttendance)=
\frac{0.70\times0.60}
{(0.70\times0.60)+(0.40\times0.40)}
$$

$$
=\frac{0.42}{0.58}
$$

$$
=0.72
$$

**Final Result: 0.72 (72%)**

Approximately 72% probability that a student passes the examination given that the student has high attendance, based on the hypothetical historical probabilities.

## 🛠️ Technologies Used

| **Technology** | **Purpose** |
|---|---|
| Python | Programming Language |
| Pandas | Data Manipulation and Analysis |
| NumPy | Numerical Computation |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Matplotlib-Venn | Venn Diagram Visualization |
| Jupyter Notebook | Data Analysis and Implementation |

## 📈 Key Insights

Based on the analysis:

- Previous Test Scores are an important factor associated with final examination performance.
- Study Hours are another important factor to explore when understanding student performance.
- Attendance can help identify patterns in student examination results.
- Group Discussion Participation can be analyzed against examination outcomes using conditional probability.
- Venn Diagrams help visualize overlapping conditions between student groups.
- Contingency Tables help understand relationships between categorical variables.
- Bayes Theorem demonstrates how prior information can update the probability of passing an examination.

**Final Observation:** Previous Test Scores and Study Hours were identified as important factors associated with the probability of passing the final examination.

## 🎥 Video Explanation

In this video, I explain the Expectation Decider project, including the mathematical concepts, Python implementation, probability calculations, and statistical observations.

🚀 **Watch the Complete Project Explanation:**

[▶️ View Full Project Explanation](https://drive.google.com/file/d/1yF3Y8rTHf8uK00d0GCe45Bei6C0_FYLZ/view?usp=drive_link)

### Topics Covered in the Video

- Introduction to Probability
- Basic Probability Terminology
- Theoretical and Empirical Probability
- Random Variables and Probability Distribution
- Mean and Variance
- Venn Diagram
- Contingency Table
- Independent and Conditional Probability
- Bayes Theorem
- Final Analysis and Insights

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Student-Performance-Probability-Analysis.git
```

### 2. Navigate to Project Directory

```bash
cd Student-Performance-Probability-Analysis
```

### 3. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn matplotlib-venn jupyter
```

### 4. Run Jupyter Notebook

```bash
jupyter notebook
```

Open the project notebook and execute the cells to explore the probability analysis.

## 🚀 Future Improvements

- Perform more advanced statistical analysis.
- Explore correlation between academic performance factors.
- Apply hypothesis testing to student performance.
- Explore different probability distributions.
- Build an interactive statistical dashboard.
- Apply Machine Learning algorithms to predict student examination performance.

## 👤 About the Author

**Himanshi Sangani**

Aspiring Machine Learning Engineer | Python | SQL | Pandas | NumPy | Mathematics & Statistics | Machine Learning

GitHub: [himanshisangani64-beep](https://github.com/himanshisangani64-beep)

---

⭐ If you find this project useful, feel free to explore and connect!
