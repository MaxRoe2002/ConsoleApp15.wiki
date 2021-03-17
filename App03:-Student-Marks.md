# App03: Student Marks
## Description
The first version of this application will allow a tutor to enter a single mark of each of a list of students and it will convert that mark into a grade.  The application will then be able to calculate simple statistics and also calculate and display a student grade profile.
### Features
1. Output and display an application heading
2. Input a single mark for each of at least 10 students
3. Display a list of the students together with their mark and their grade
3. Calculate and display the mean mark, the minimum mark and the maximum mark
4. Calculate and display a grade profile (the percentage of students obtaining each grade)     
5. A Mobile phone version of the App which can save, open and edit the student and their marks

[This is a key tutorial illustrating how to create an SQL Database from C# classes based on Contoso University](https://docs.microsoft.com/en-gb/aspnet/core/data/ef-mvc/intro?view=aspnetcore-5.0)     

| Mark Range | Grade | Classification |
| :----: | :----: | ---- |
| 70-100 | A | First Class |
| 60-69 | B | Upper Second Class |
| 50-59 | C | Lower Second Class |
| 40-49 | D | Third Class |
| 0-39 | F | Fail |
## Design
### UML: Use Case Diagram (12 Marks)
*to be inserted by the student*
![Class Diagram](https://github.com/MaxRoe2002/ConsoleApp15/blob/master/ConsoleAppProject/App03/case%20diagram.PNG)
### UML: Class Diagram (16 Marks)
*to be inserted by the student*
![Class Diagram](https://github.com/MaxRoe2002/ConsoleApp15/blob/master/ConsoleAppProject/App03/class%20diagram%203.PNG)
## Testing
### Example Screen Shots (36 Marks)
*Screen shots to be inserted by the student, should include examples of each of the features and the student's name*
![Test 1](https://github.com/MaxRoe2002/ConsoleApp15/blob/master/ConsoleAppProject/App03/test1.PNG)
![Test 2](https://github.com/MaxRoe2002/ConsoleApp15/blob/master/ConsoleAppProject/App03/app3test2.png)
### Results of Unit Testing (44 Marks)
*Unit testing screen shot to be inserted by the student*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result |
|:---:|-----|------|------|------|------|
| 01 | Output heading | Outputting the heading | Student Marks by Max Roe | Heading is outputted | 
| 02 | Input a number for a student | Inputted 50 to Bradley | 50 marks should be given to Bradley| Marks have been given | 
| 03 | Output the mean | 40,40,50,60,70,80,60,90,40,30 | Mean should be displayed | Mean is displayed | 
| 04 | Output highest mark | 100 | Should output the highest mark as 100 | Outputted highest mark as 100 | 
| 05 | Output lowest mark | 10 | Should output the lowest mark as 10 | Outputted lowest mark as 10 | 
| 06 | Calculate % for grade F | 10 | Should make grade F 100% | Made F grade 100% | 
| 07 | Enough students | 10 | Should move onto the next student for a total of 10 | Moves onto the next student | 
| 08 | Calculate % for Grade A | 100 | Should make grade A 100% | Made grade A 100% | 

## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Make the app calculate the mean for each student to analyse each student more indepth.
2. Create a table menu to make it more appealing to the user and more efficient.
3. Create an information function that will store information about students.
4. Have a student search function to find student information easier.
5. Allow a feature to add marks to just one specific student. 