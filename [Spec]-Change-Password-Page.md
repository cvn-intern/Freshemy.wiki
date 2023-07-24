# Change Password Page

## **Summary**

Users can change their password here

## **Change Password Page**

| **Site position** | Header -> Change password |
| --- | --- |
| **Screen** | ![changepassword](https://github.com/cvn-intern/Freshemy/assets/101402004/f90283f6-b94c-44b5-92fa-c7294fc2f281) |

## **Term**

| **Field** | **Occur Condition** | 
| --- | --- |
| Password| Password has to be strong (8-32 characters, including number, upper, lower, special)| 

## **Item descriptions**

- Item 1: Current password input 
- Item 2: Error current password - this field is hidden by default
- Item 3: New password input
- Item 4: Error new password- this field is hidden by default
- Item 5: Confirm new password input 
- Item 6: Error confirm new password - this field is hidden by default
- Item 7: Button save
- Item 8: Button cancel

## **Operations**

- Fill current password in item 1, normal border color is black
- Fill new password  in item 3, normal border color is black
  - If password is weak then item 4 will be shown, item 3 border color change to red
- Fill confirm new password in item 5, normal border color is black
  - If it’s different from input in item 3 then item 6 will be shown, item 5 border color change to red
- When all item are filled, click item 7 to save
  - If current password is wrong, item 2 will be shown, item 1 border color change to red
- Click item 8 to cancel operation, back to previous site



## **Error**

| **Error code** | **Error Message** | **Occur Condition** | **Note** |
| --- | --- | --- | --- |
| CHANGE_PASSWORD_001| Weak password | When the password isn’t strong enough (not satisfied the password term) | New error message |
| CHANGE_PASSWORD_002| Wrong password | When input of item 1 is wrong | New error message |
| CHANGE_PASSWORD_003| Confirm password must be the same with new password | When input of item 5 is different from item 3 | New error message |
| CHANGE_PASSWORD_004| Required input | When inputs are blank | New error message |
| CHANGE_PASSWORD_005| Password is too long | When new password is too long | New error message |