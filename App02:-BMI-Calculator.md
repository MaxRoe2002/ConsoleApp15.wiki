# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.
## Features
1. Output a heading and a introduction explaining the application
1. Allow the use a choice of imperial (weight in stones and pounds, height in feet and inches) or metric units (weight in Kg, and height in metres)
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
4. Outputs the WHO (World Health Organisation) weight status as illustrated below
5. Displays a message explaining to BAME groups their extra risks.
6. A Mobile Phone App version of the calculator

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |
## Design
### UML Activity Diagram
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02_ActivityDiagram.jpg)
### UML Class Diagram (10 Marks)
*The student should add a full class diagram here*
![Class Diagram](https://github.com/MaxRoe2002/ConsoleApp15/blob/master/ConsoleAppProject/App02/visual%20studio%20class%20diagram%20app2.PNG)
## Testing
### Console Screen Shots (12 Marks)
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

*Please replace these examples*    
![BMI Calculator](https://github.com/MaxRoe2002/ConsoleApp15/blob/master/ConsoleAppProject/App02/testing%20code.PNG)
![BMI Calculator](https://github.com/MaxRoe2002/ConsoleApp15/blob/master/ConsoleAppProject/App02/bmi%20test%202.PNG)   
### Web Screen Shots (12 Marks)
*Please replace these examples*    

<img src="https://github.com/MaxRoe2002/ConsoleApp15/blob/master/ConsoleAppProject/App02/web%20app%201.PNG" width="400" />    
<img src="https://github.com/MaxRoe2002/ConsoleApp15/blob/master/ConsoleAppProject/App02/web%20app%202.PNG" width=400" />      
    
### BMI Chart Used
![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)
### Black Box **OR** Unit Tests (48 Marks)
*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*     
*Alternatively one unit system could be tested using Black Box tests and the other using Unit Tests.  This must be shared if working as pair programmers*
| Test No | Proposed Test | Expected Result | Actual Result |
|:---:|-----|------|------|
| 01 | Does the code run | The code should run | The code runs and starts up the BMI calculator |
| 02 | Underweight class metric | The code should display as the user is underweight when the bmi results are underweight | Underweight is displayed | 
| 03 | Normal class  metric | The code should display as the user is normal when the bmi results are normal | Normal is displayed | 
| 04 | Overweight class metric | The code should display as the user is overweight when the bmi results are overweight | Overweight is displayed | 
| 05 | Slightly obese metric | The code should display as the user is slightly obese when the bmi results are slightly obese | Slightly obese is displayed | 
| 06 | Obese class metric | The code should display as the user is obese when the bmi results are obese | Obese is displayed | 
| 07 | Very obese class metric | The code should display as the user is very obese when the bmi results are very obese | Very obese is displayed | 
| 08 | Does the heading appear | Heading should appear | Heading appears | 
| 09 | Does the BMI calculation work on metric | Code should calculate users BMI with various inputs | BMI Calculation works | 
| 10 | Underweight class imperial | The code should display as the user is underweight when the bmi results are underweight | Underweight is displayed |
| 11 | Normal class imperial | The code should display as the user is normal when the bmi results are normal | Normal is displayed | 
| 12 | Overweight class imperial | The code should display as the user is overweight when the bmi results are overweight | Overweight is displayed | 
| 13 | Slightly obese class imperial | The code should display as the user is slightly obese when the bmi results are slightly obese | Slightly overweight is displayed | 
| 14 | Obese class imperial | The code should display as the user is obese when the bmi results are obese | Obese is displayed | 
| 15 | Very obese class imperial | The code should display as the user is very obese when the bmi results are very obese | Very obese is displayed | 
| 16 | Does BMI calculation work on imperial | Code should calculate users BMI with various inputs | BMI calculation works | 
| 17 | Does the web app load | Web app should load | Web app loaded | 
| 18 | Does the web app have different options | the web app should have different options on which app to use | Web app has multiple options | 
| 19 | Do the options go to different links | The links should lead to another page | Links lead to another page | 
| 20 | Does the BMI calculation work | BMI Calculation should work| BMI Calculation works | 

## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Maybe an example BMI calculation to show how the code properly works to the user.
2. A size comparison table to that users can convert different measurements easier.
3. Web app maybe should look a bit nicer as its quite plain.
4. Add a menu so that the user can choose between metric or imperial so they don't have to type which option they want.
5. Add more information about the different weight categories so that it can teach users more about themselves.