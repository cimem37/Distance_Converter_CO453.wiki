# App01: Distance Converter
## Description
This application will allow the user to insert a number which distance is measured in 3 units ( Miles / feet / meters ) which once the value is inserted the user will be able to assign , the application works the selection of unit / conversions via menu in terminal e.g A numerical value will be requested once imputed the user is to select what unit from the other two options he wants to convert with the result calculated and displayed in the next line instantly followed by an option / secondary conversion in a yes / no format for the user to convert his result to the not previously not selected unit 



## UML Design

### Activity Diagram

![diagram](https://user-images.githubusercontent.com/76502749/223033682-da16343d-4958-4e12-afc8-e296ee855814.png)

### Class Diagram
*The student should add a Class diagram of their completed App01 here*

## Required Screen Shots
### Screen Shot 1 - Normal run


![image](https://user-images.githubusercontent.com/76502749/223038071-7ad6f0da-709f-4fbf-97cd-3c36de178ec1.png)


### Screen Shot 2 
Entering an invalid distance. 
This should show the user entering an invalid input an error message.
![image](https://user-images.githubusercontent.com/76502749/223038724-3a28c66c-e3fe-4f04-a90c-c2c8115730eb.png)

and the system display a sensible error message and prompts the user again.
### Screen Shot 3
Entering an invalid choice of distance unit.
If the choices of distance units are 1 to 3 then entering 4 will show error message to the user and a repeated request for a choice.
![image](https://user-images.githubusercontent.com/76502749/223039718-b5bcaef2-cac8-49cb-811f-4e220928ada2.png)

### Screen Shot 4
Screen shot showing that everything including every feature is working.
![image](https://user-images.githubusercontent.com/76502749/223040543-257fb045-48a8-4cbd-a051-8c8158e09440.png)


## Feature Testing
### Unit Testing (50% of Testing)
For the advanced features there should be 6 unit tests and the screen shot below should be replaced to show all 6 tests.

![Unit Testing](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/UnitTests-App01.jpg)

*This screen shot needs replacing by the students own unit testing*

### Valid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 2023.0 | 10681440 | 10681440 | Successful - accurate conversion |
| 02 | Feet to Miles | feet = 2023.0 | 0.38314393939393937 | 0.38314393939393937 | Successful - accurate conversion |
| 03 | Miles to Metres | metres = 2023.0 | 3255694.82 | 3255694.82 | Successful - accurate conversion |
| 04 | Metres to Miles | metres = 2023.0 | 1.257037046242559 | 1.257037046242559 | Successful - accurate conversion |
| 05 | Metres to Feet | metres = 2023.0 | 6637.13932 | 6637.13932 | Successful - accurate conversion |
| 06 | Feet to Metres | feet = 2023.0 | 616.6103802684678 | 616.6103802684678 | Successful - accurate conversion |

### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid input | numerical value = !@-;\" | Error Message & repeat| [ERROR] Invalid input. Please enter a numerical value: | Run properly as should |
| 02 | Invalid selection | 5 | Error Message & repeat | [ERROR] Invalid selection. Please enter 1, 2, or 3: | Run properly as should |



## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement: I could have made an GUI
2. Extension : I could have made the program in to an accessible application with a GUI ( cross platform )
3. Limitation : I could work on fixing some spelling mistakes / assigned names
4. Extension : I could have added more units to convert from 
5. Improvement : I could have made an share option for the result with app verification to show the app calculated it .