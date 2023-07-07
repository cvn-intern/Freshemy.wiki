# Signup Page

## **Summary**

Users can create new accounts here

## **Signup Page**

| **Site position** | Login/Homepage -> Signup |
| --- | --- |
| **Screen** | ![Signup Page](https://github.com/cvn-intern/Freshemy/assets/70811800/753d1ec9-0189-482a-91a5-489964f93bfa)|
| **Word Management** | |

## **Term**

| **Field** | **Occur Condition** | 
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
- Item 9: Create account button
- Item 10: Login link

## **Operations**

- Fill the first name in item 1, if item 1 isn’t filled then item 2 will be shown
- Fill the last name in item 3, if item 3 isn’t filled then item 4 will be shown
- Fill email in item 5, if email is invalid then item 6 will be shown
- Fill password in item 7, if password is weak then item 8 will be shown
- When any of items 1, 3, 5, 7 violated the limit number of characters, items 2, 4, 6, 8 will be shown, and the border color of items 1, 3, 5,7 will change to red 
- When all items are filled, click item 9 to create an account
  - If click item 9 when email has already existed in the user table, item 6 will be shown
- Click item 10 to back to the Login page


## **Error**

| **Error code** | **Error Message** | **Occur Condition** | **Note** |
| --- | --- | --- | --- |
| SIGN_UP_001 | This email has already been used | When user login, the email or password is incorrect | New error message |
| SIGN_UP_002 | First name is required | When first name field isn’t filled | New error message |
| SIGN_UP_003 | Last name is required | When last name field isn’t filled | New error message |
| SIGN_UP_004 | Invalid email | When the email is wrong formatted | New error message |
| SIGN_UP_005 | Weak password | When the password isn’t strong enough (not satisfied the password term) | New error message |
| SIGN_UP_006 | Too many characters | When terms about character limit is violated | New error message |