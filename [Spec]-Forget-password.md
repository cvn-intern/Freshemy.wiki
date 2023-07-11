# **FORGOT PASSWORD PAGE**

## **Summary**

User can recover password here.

## **Forgot password**

| **Site position** | Login -> Forget password |
| --- | --- |
| **Screen** |![forgotpassword](https://github.com/cvn-intern/Freshemy/assets/101402004/cf4d7113-f111-4112-ad69-ec536cc5d598) |

## **Item descriptions**

- Item 1: Email input
- Item 2: Error email - this field is hidden by default
- Item 3: Button reset password
- Item 4: Login link
- Item 5: Signup link


## **Operations**

- Fill your email in item 1, if term violated then item 2 will be shown, border color of item 1 will turn to red
- When item 1 is filled, click item 3 to get verify link sent to email. Click the verify link to direct to the reset password page.
- Click item 4 to go to Login page
- Click item 5 to back to Signup page


## **Error**

| **Error code** | **Error Message** | **Occur Condition** | **Note** |
| --- | --- | --- | --- |
| FORGOT_PASSWORD_001| Invalid email | When the email isn’t valid | |
| FORGOT_PASSWORD_002| Required input | When the input is blank | |
| FORGOT_PASSWORD_003| Wrong format | When the email isn’t well-formatted| |