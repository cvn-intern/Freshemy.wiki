# Signup Page

## **Summary**

Users can create new accounts here

## **Signup Page**

| **Site position** | Login/Homepage -> Signup |
| --- | --- |
| **Screen** |![Sign Up Page](https://github.com/cvn-intern/Freshemy/assets/84017841/487f66b0-2ed0-47ae-83dc-bea156afce5c)|

## **Term**

| **Field** | **Description** | 
| --- | --- |
| Email| Email has to be valid ([abc@xyz.com](mailto:abc@xyz.com))| 
|| Email has to be unique |
|| Lower than 25 characters |
| Password | Password has to be strong (8-15 characters, including number, upper, lower, special) |
| First name | Lower than 15 characters |
| Last name | Lower than 15 characters |

## **Item descriptions**

- Item 1: First name input 
- Item 2: Error first name - this field is hidden by default
- Item 3: Last name input
- Item 4: Error last name - this field is hidden by default
- Item 5: Email input 
- Item 6: Error email- this field is hidden by default
- Item 7: Password input
- Item 8: Error password - this field is hidden by default
- Item 9: Confirm password input
- Item 10: Error confirm password - this field is hidden by default
- Item 11: Create account button
- Item 12: Login link

## **Operations**

- Fill the first name in item 1, if item 1 isn’t filled then item 2 will be shown
- Fill the last name in item 3, if item 3 isn’t filled then item 4 will be shown
- Fill email in item 5, if the email is invalid then item 6 will be shown
- Fill password in item 7, if the password is weak then item 8 will be shown
- When any of items 1, 3, 5, and 7 violate the limit number of characters, items 2, 4, 6, and 8 will be shown, and the border color of items 1, 3, 5, and 7 will change to red 
- Filled again the password in item 9, if the confirm password is not match the password input, item-10 will be shown
- When all items are filled, click item 11 to create an account
  - If click item 11 when the email has already existed in the user table, item 6 will be shown
- Click item 12 to back to the Login page


## **Error**

| **Error code** | **Error Message** | **Occur Condition** | **Note** |
| --- | --- | --- | --- |
| SIGN_UP_001 | This email has already been used | When user login, the email or password is incorrect | New error message |
| SIGN_UP_002 | First name is required | When first name field isn’t filled | New error message |
| SIGN_UP_003 | Last name is required | When last name field isn’t filled | New error message |
| SIGN_UP_004 | Invalid email | When the email is wrong formatted | New error message |
| SIGN_UP_005 | Weak password | When the password isn’t strong enough (not satisfied the password term) | New error message |
| SIGN_UP_006 | Too many characters | When terms about character limit is violated | New error message |
| SIGN_UP_007 | Does not match the password | Confirm password is not match password | New error message |