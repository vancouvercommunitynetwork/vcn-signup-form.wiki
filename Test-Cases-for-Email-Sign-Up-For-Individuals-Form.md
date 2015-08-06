Note: QUnit can be used to automate the test for future.  In addition, the jquerry.validate.js has its own automated unit tests so that we can copy the syntax and apply to our codes.  
       
Open the email-sign-up-for-individuals.html on a browser and using these following test cases to test the form validation.    
   
| Test Data   |      Descriptions      |  Expected Result |Pass/Fail|Comments|
|--------------|----------------------|----------------|:-------:|-------------|
||Don't fill in any fields and click on "Submit" button|Error messages appear next to required fields|Pass||
|John|Type **John** on the **Legal First and Last Name** field and go to the next field |Error message is changed to **Please enter your first and last name**|Pass||
|John Doe|Type **John Doe** on the **Legal First and Last Name** field |No error message shows|Pass||
|604789423|Type a less-than-10-digit phone number to the **Phone Number (Day)** field|Error message **Please specify a valid phone number** appears|Pass||
|101|Type a 10-digit phone number with **INVALID Area code** to the **Phone Number (Day)** field|Error message **Please specify a valid phone number** appears|Fail||
|006|Type a 10-digit phone number with extension to the **Phone Number (Day)** field|No error message shows|Fail|The validation for Phone Number does not support phone numbers with extension, so we should remove it for now.|
|007|||||
|008|||||
|009|||||
|010|||||