# **RESET PASSWORD PAGE**

## **Summary**

Users can reset passwords here.

## **Forgot password**

| **Site position** | Verify link -> Reset password |
| --- | --- |
| **Screen**| ![header-not-login-reset password](https://github.com/cvn-intern/Freshemy/assets/83505991/686cfdb9-bb37-4f70-8c84-e0bcc02737c3) |

## **Term**

| **Field** | **Description** | 
| --- | --- |
| Password | Password has to be strong (8-15 characters, including number, upper, lower, special) |

## **Item descriptions**

- Item 1: New password input
- Item 2: Error new password - This field is hidden by default
- Item 3: Confirm new password input 
- Item 4: Error confirm new password - This field is hidden by default
- Item 5: Confirm button


## **Operations**

- Fill in your new password in item 1
    + If the new password is blank or violates the password term then item 2 will show, and the borderline  color of item 1 will turn to red
- Fill in your confirm new password in item 3
    + If its different from the input in item 1 then item 4 will show, and the borderline color of item 3 will turn to red
- When filling in all items, click item 5 to confirm the password change

## **Error**

| **Error code** | **Error Message** | **Occur Condition** | **Note** |
| --- | --- | --- | --- |
| RESET_PASSWORD_001| Required input | When the input is blank | |
| RESET_PASSWORD_002| Weak password | When the new password violates the password term | |
| RESET_PASSWORD_003| It must be the same with new password | When the confirm new password is different from new password | |