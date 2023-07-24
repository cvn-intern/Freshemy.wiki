# **FORGOT PASSWORD PAGE**

## **Summary**

Users can request reset passwords here.

## **Forgot password**

| **Site position** | Login -> Forget password |
| --- | --- |
| **Screen** |![header-not-login-Forgot password](https://github.com/cvn-intern/Freshemy/assets/83505991/6b78420e-3210-487a-8404-e483d6f9d16f)|

## **Item descriptions**

- Item 1: Email input
- Item 2: Error email - This field is hidden by default
- Item 3: Button reset password
- Item 4: Login link
- Item 5: Signup link


## **Operations**

- Fill your email in item 1, if term violated then item 2 will be shown, border color of item 1 will turn to red
- When item 1 is filled, click item 3 to get verify link sent to the email. Click the verify link to direct to the Reset password page.
- Click item 4 to go to the Login page
- Click item 5 to back to the Signup page


## **Error**

| **Error code** | **Error Message** | **Occur Condition** | **Note** |
| --- | --- | --- | --- |
| FORGOT_PASSWORD_001| Invalid email | When the email isn’t valid | |
| FORGOT_PASSWORD_002| Required input | When the input is blank | |
| FORGOT_PASSWORD_003| Wrong format | When the email isn’t well-formatted| |