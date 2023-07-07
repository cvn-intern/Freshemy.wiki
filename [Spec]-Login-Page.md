# LOGIN PAGE

## **Summary**

Users can login to the website with their account.

## **Login Page**

| **Site position** | Homepage \> Login |
| --- | --- |
| **Screen** | ![header-not-login-Login](https://github.com/cvn-intern/Freshemy/assets/83505991/0330747b-4e19-4fa4-943b-76177f96a3ba)|
| **Word Management** | |

## **Term**

| **Field** | **Occur Condition** | 
| --- | --- |
| Email| Email has to be valid ([abc@xyz.com](mailto:abc@xyz.com))| 
|| Email has to be unique |
|| Lower than 25 characters |

## **Item descriptions**

- Item-1: Email input
- Item-2: Error area for email input. This item is hidden by default
- Item-3: Password input
- Item-4: Error area for password input. This item is hidden by default
- Item-5: Login button
- Item-6: Link to the Sign-up page
- Item-7: Link to the Forgot password page

## **Operations**

- You have to enter the email in item-1 and password in item-2
- After input, click item 6 or enter on the keyboard to login to the website
  - If the email is empty, item-2 will be shown "Email is required"
  - If the email is the wrong format, item-2 will be shown as "Wrong format for email"
  - If the password is empty, item-4 will be shown "Password is required:
  - If the email or password is wrong, item-4 will be shown "Email or password is not correct"
- Click item-6 to move to the sign-up page
- Click item-7 to move to the forgot password page

## **Error**

| **Error code** | **Error Message** | **Occur Condition** | **Note** |
| --- | --- | --- | --- |
| LOGIN_0001 | Cannot login | When user login, the email or password is incorrect | New error message |
| LOGIN_0002 | Email is required | When a user logs in without entering an email. | New error message |
| LOGIN_0003 | Password is required | When a user login without entering a password. | New error message |
| LOGIN_0004 | The format of email is incorrect | When a user login, the email is wrong format | New error message |