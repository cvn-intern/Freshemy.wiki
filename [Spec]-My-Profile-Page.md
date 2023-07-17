# MY PROFILE PAGE

## **Summary**

- Users can check and update their own profile here
- Users can also logout here

## **My Profile Page**

| **Site position** | Header -> My profile |
| --- | --- |
| **Screen** |  ![myprofile](https://github.com/cvn-intern/Freshemy/assets/101402004/57b270d9-8ac1-4a91-bb9e-8b31164ebb6b)|

## **Term**

| **Field** | **Description** | 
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
- Item 9: About me error - this field is hidden by default
- Item 10: Change avatar button


## **Operations**

- Click item 1 to change avatar
- Fill first name in item 2, the normal border color is black
  - If item 2 isn’t filled then item 3 will be shown, border color of item 2 will turn to red
- Fill last name in item 4, the normal border color is black
  - If item 4 isn’t filled then item 5 will be shown, border color of item 4 will turn to red
- Fill description about yourself in item 8 (optional), the normal border color is black
- When any of item 2, 4, or 8 violated the limit number of characters, item 3, 5, and 9 will be shown
  - The border color of item 2, 4, and 8 will turn red
- When all items are filled, click item 6 to edit the profile
- Click item 10 to open the Change image pop-up
- Click item 7 to logout


## **Error**

| **Error code** | **Error Message** | **Occur Condition** | **Note** |
| --- | --- | --- | --- |
| MY_PROFILE_001 | First name is required | When first name field isn’t filled | New error message |
| MY_PROFILE_002 | Last name is required | When last name field isn’t filled | New error message |
| MY_PROFILE_003 | Input is too long | When terms about character limit is violated | New error message |
