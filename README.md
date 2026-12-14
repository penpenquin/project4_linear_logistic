Student Marks Prediction Using Linear Regression
Project Description

This project predicts students' exam marks based on the number of hours they study using Machine Learning.

It uses the Linear Regression algorithm from Scikit-learn to understand the relationship between study hours and exam marks.

Technologies Used
Python
Pandas
Matplotlib
Scikit-learn
Machine Learning
Dataset

The project uses a sample dataset containing two columns:

Study Hours	Marks
1	32
2	38
3	45
4	52
5	60
6	67
7	74
8	81
Project Workflow
Create the student marks dataset.
Inspect the dataset using Pandas.
Check missing values.
Separate input and output variables.
Split the dataset into training and testing data.
Train the Linear Regression model.
Predict student marks.
Evaluate the model using Mean Absolute Error (MAE).
Predict marks for a new student.
Visualize the results using Matplotlib.
Algorithm Used

Linear Regression

Linear Regression is a supervised machine learning algorithm used to predict continuous numerical values.

The equation is:

y = mx + c

Where:

y = Predicted marks
m = Slope
x = Study hours
c = Intercept
Installation

Install the required Python libraries:

bash
pip install pandas matplotlib scikit-learn

How to Run the Project
Download or clone the project.
Open the project folder.
Run the Python file:
bash
python student_marks.py

Model Evaluation

The model is evaluated using Mean Absolute Error (MAE).

MAE measures the average difference between actual marks and predicted marks.

A lower MAE indicates better prediction accuracy.

Prediction Example

The model predicts the marks of a student who studies for 5 hours.

python
new_hours = pd.DataFrame({"study_hours": [5]})
prediction = model.predict(new_hours)

print(prediction[0])

Visualization

The project generates a graph containing:

Actual student marks (Scatter Plot).
Predicted marks (Regression Line).
Project Objective

The main objective is to understand how study hours affect students' exam performance and apply Linear Regression to predict marks.

Author

Machine Learning Mini Project

License

This project is created for educational purposes.
