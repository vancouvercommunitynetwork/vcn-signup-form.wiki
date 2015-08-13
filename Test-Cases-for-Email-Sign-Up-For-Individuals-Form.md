Note: QUnit can be used to automate the test for future.  In addition, the jquerry.validate.js has its own automated unit tests so that we can copy the syntax and apply to our codes.  
       
Open the email-sign-up-for-individuals.html on a browser and using these following test cases to test the form validation.    
   
| Test Data   |      Descriptions      |  Expected Result |Pass/Fail|Comments|
|--------------|----------------------|----------------|:-------:|-------------|
||Don't fill in any fields and click on "Submit" button|Error messages appear next to required fields which are fields with a *|Pass||
|Jane|Type **Jane** on the **Legal First and Last Name** field and go to the next field |Error message is changed to **Please enter your first and last name**|Pass||
|Jane Doe|Type **Jane Doe** on the **Legal First and Last Name** field |No error message shows|Pass||
|604789423|Type a less-than-10-digit phone number to the **Phone Number (Day)** field|Error message **Please specify a valid phone number** appears|Pass||
|1017878787|Type a 10-digit phone number with **INVALID Area code** to the **Phone Number (Day)** field|Error message **Please specify a valid phone number** appears|||
|6041878787|Type a 10-digit phone number with **INVALID Central Area code** to the **Phone Number (Day)** field|Error message **Please specify a valid phone number** appears|||
|6042118787|Type a 10-digit phone number with **INVALID Central Area code** to the **Phone Number (Day)** field|Error message **Please specify a valid phone number** appears|||
|6044567878|Type a valid 10-digit phone number to the **Phone Number (Day)** field|No error message shows|||
|778.724.0826 extension 0|Type a valid 10-digit phone number with extension to the **Phone Number (Day)** field|No error message shows|Fail|Remove the current phone's validation because it does not accept phone with extension.  Suggest to add another field for phone extension for form enhancements. |
|ab|Type an invalid username which is less than 3 characters to the **login** field|Error message **Please eneter a username started by a lowercase letter and between 3 to 8 either letters or numbers** appears|Pass||
|janedoe12|Type an invalid username which is more than 8 characters to the **login** field|Cannot type more than 8 characters in this field|Pass||
|janedoe|Type a valid username which is between 3 and 8 characters to the **login** field|No error message appears|Pass||
|12345678|Type an invalid password which contains no letter to the **password** field|Error message **Please enter a password with at least one letter and one digit. You can use these characters in your password as well ()'#.,-/ \ and space** appears|Pass||
|testingt|Type an invalid password which contains no digit to the **password** field|Error message **Please enter a password with at least one letter and one digit. You can use these characters in your password as well ()'#.,-/ \ and space** appears|Pass||
|test|Type an invalid password which is less than 6 characters to the **password** field|Error message **Your password may be between 6 to 8 characters** appears|Pass||
|test12345|Type a valid password but it is more than 8 characters to the **password** field|Cannot type more than 8 characters. |Pass||
|test12345|Type a valid password which contains at least one letter, one number and is between 6 and 8 characters to the **password** field|No error message appears|Pass||
|01011980|Type an invalid birthday which contains no "/" among month, day and year to the **Birthday** field|Error message **Please enter your birthday in format MM/DD/YYYY** appears|Pass||
|13/01/1980|Type an invalid birthday whose month is more than 12 to the **Birthday** field|Error message **Please enter your birthday in format MM/DD/YYYY** appears|Pass||
|12/32/1980|Type an invalid birthday whose day is more than 31 to the **Birthday** field|Error message **Please enter your birthday in format MM/DD/YYYY** appears|Pass|This validation could not check the day for moths that only has 30 or 28 or 29 days.  Suggest to implement a date picker instead for form enhancements|
|01/01/1980|Type a valid birthday to the **Birthday** field|No error message appears|Pass||
|test|Type a invalid keyword to the **Current email address, mothers maiden name, or another keyword** field|No error message appears|Pass||
|010|||||
|010|||||
|010|||||
|010|||||
|010|||||
|010|||||
|010|||||
|010|||||
|010|||||
|010|||||
|010|||||