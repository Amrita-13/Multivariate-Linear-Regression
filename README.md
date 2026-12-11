# Implementation of Multivariate Linear Regression
## Aim
To write a python program to implement multivariate linear regression and predict the output.
## Equipment’s required:
1.	Hardware – PCs
2.	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
```
Step 1: Import the required modules.
Step 2: Read the CSV file into a DataFrame.
Step 3: Separate the input variables X and the output variable y.
Step 4: Create the Linear Regression model object.
Step 5: Fit the model with X and y.
Step 6: Display the coefficients and the intercept.
Step 7: Create a test input DataFrame.
Step 8: Predict the CO2 emission.
Step 9: Print the predicted value.
Step 10: End.
```
## Program:
```
Developed by : Amrita B S
Reg No : 212225100002
```
```
import pandas as pd
from sklearn import linear_model
df = pd.read_csv("car.csv")
X = df[['Weight', 'Volume']]
y = df['CO2']
regr = linear_model.LinearRegression()
regr.fit(X, y)
print('Coefficients:', regr.coef_)
print('Intercept:', regr.intercept_)
predictedCO2 = regr.predict(pd.DataFrame([[3300, 1300]], columns=['Weight', 'Volume']))
print('Predicted CO2 for the corresponding weight and volume:', predictedCO2)
```
## Output:
<img width="862" height="650" alt="image" src="https://github.com/user-attachments/assets/ec11457e-ff47-4390-81bb-496d81743c92" />
<img width="983" height="737" alt="image" src="https://github.com/user-attachments/assets/858e83c8-fbf7-4f6a-b5e9-7e3f85e7b459" />

## Result
Thus the multivariate linear regression is implemented and predicted the output using python program.
