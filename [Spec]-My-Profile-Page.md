# MY PROFILE PAGE

## **Summary**

- User can check and update their own profile here
- User can also logout here

## **My Profile Page**

| **Site position** | Homepage \> Login |
| --- | --- |
| **Screen** | ![My profile page](https://github.com/cvn-intern/Freshemy/assets/70811800/4dea7fad-003d-4f87-a11b-6ccb44ba8e71)|
| **Word Management** | |

## **Term**

| **Field** | **Occur Condition** | 
| --- | --- |
| First name | Lower than 15 characters |
| Last name | Lower than 15 characters |
| About me (description) | Lower than 250 characters |

## **Item descriptions**

- Item 1: Avatar
- Item 2: First name input
- Item 3: First name error - this field is hidden by default
- Item 4: Last name input
- Item 5: Last name error - this field is hidden by default
- Item 6: Edit button
- Item 7: Logout button
- Item 8: About me input


## **Operations**

- Click item 1 to change avatar
- Fill first name in item 2, normal border color is black
  - If item 2 isn’t filled then item 3 will be shown, border color of item 2 will turn to red
- Fill last name in item 4, normal border color is black
  - If item 4 isn’t filled then item 5 will be shown, border color of item 4 will turn to red
- Fill description about yourself in item 8 (optional), normal border color is black
- When any of item 2, 4, 8 violated the limit number of characters, item 3, 5, 9 will be shown
  - Border color of item 2, 4, 8 will turn to red
- When all item are filled, click item 6 to edit profile
- Click item 7 to logout


## **Error**

| **Error code** | **Error Message** | **Occur Condition** | **Note** |
| --- | --- | --- | --- |
| MY_PROFILE_001 | First name is required | When first name field isn’t filled | New error message |
| MY_PROFILE_002 | Last name is required | When last name field isn’t filled | New error message |
| MY_PROFILE_003 | Input is too long | When terms about character limit is violated | New error message |
