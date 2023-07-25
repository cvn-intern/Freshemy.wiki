- [1. Header](#1-Header)
- [2. Footer](#2-Footer)
- [3. Homepage](#3-Homepage)
- [4. Signup Page](#4-signup-page)
- [5. Login Page](#5-login-page)
- [6. Change Password Page](#6-change-password-page)
- [7. Forget Password Page](#7-forget-password-page)
- [8. Reset Password Page](#8-reset-password-page)
- [9. My Profile Page](#9-my-profile-page)
- [10. Author Profile Page](#10-author-profile-page)
- [11. List All Courses Page](#11-list-all-courses-page)
- [12. Enrolled Courses Page](#12-enrolled-courses-page)
- [13. My Course Page](#13-my-course-page)
- [14. Course Detail Page [Guest]](#14-course-detail-page-guest)
- [15. Course Detail Page [User]](#15-course-detail-page-user)
- [16. Course Detail Page [Author]](#16-course-detail-page-author)
- [17. Create New Course Page](#17-create-new-course-page)
- [18. Edit Course Detail Page](#18-edit-course-detail-page)
- [19. Watch Video Page](https://github.com/cvn-intern/Freshemy/wiki/%5BSpec%5D-Watch-Video-Page)

# 1. HEADER
## **Summary**

The header of the website.

## **Header**

| **Site position** | All Page |
| --- | --- |
| **Screen** |![header](https://github.com/cvn-intern/Freshemy/assets/101402004/2e4493b0-8d3d-4d65-ae1f-83539fdd6aea)  |

## **Item descriptions**

- Item-1: Logo that links to the homepage.
- Item-2: Search bar.
- Item-3: Login button, this item is hidden when logged.
- Item-4: Sign-up button, this item is hidden when logged.
- Item-5: Enrolled course link, this item is hidden when not login.
- Item-6: Link to the My course page, this item is hidden when not login.
- Item-7: Avatar button, this item is hidden when not login.
- Item-8: Profile setting link, this item is hidden when avatar not be clicked.
- Item-9: Change password link, this item is hidden when avatar not be clicked.
- Item-10: Logout link, this item is hidden when avatar not be clicked.

## **Operations**

- When you click item-1, it will direct you to the homepage.
- Find the course that you want, input the keyword into item-2 and enter on the keyboard.
  - The result will find the title and author of the course and direct you to the result page.
- Click item-3 will direct you to the login page.
- Click item-4 will direct you to the sign-up page.
- Click item-5 will direct you to the enrolled course that displays all your enrolled courses you teach.
- Click item-6 will direct you to the my course that displays all your courses you teach.
- Click item-7 will dropdown a list that contains item-8, item-9 and item-10.
- Click item-8 will direct you to your profile page.
- Click item-9 will direct you to change the password page.
- Click item-10 will logout the current logged account.
***

# 2. FOOTER
## **Summary**

The footer of the page contains information from the web.

## **Footer**

| **Site position** | All Page |
| --- | --- |
| **Screen** |![Footer](https://github.com/cvn-intern/Freshemy/assets/84017841/0bf14820-55fa-4e5b-9171-9180bda6b060)|

## **Item descriptions**

- Item-1: Logo of the website
- Item-2: The copyright by Freshemy
- Item-3: About us
- Item-4: Contact
- Item-5: Icon of social media

## **Operations**
- Click to the Item-3 will show information of abouts us.
- Click to the Item-4 will show information of contact us.
- Click to the Item-5 will navigate to Freshemy's social media like Twitter, Youtube, Facebook. 

## **Error**

***

# 3. HOMEPAGE
## **Summary**

Users or guests can overview information about the courses (popular videos, categories, advertisements, customers,...)

## **Home Page**

| **Site position** | Homepage |
| --- | --- |
| **Screen** | ![homepage](https://github.com/cvn-intern/Freshemy/assets/101402004/3e007930-5e8b-4b72-95cc-f2b05663d114)|

## **Item descriptions**

- Item-1: Category-item button. 
- Item-2: List the video with the most views or ratings. By default, we will choose the top 10 videos to display.
- Item-3: Button back slide
- Item-4: Button next slide 
- Item-5: Button category


## **Operations**

- After clicking item-1 or item-5, users/guest will link to Search page with corresponding category
- After clicking item-2, users/guest will link to Detail video page with corresponding video item
- After clicking item 3, the previous slide will change this position.
  - If the index of the slide is 1, it doesn’t matter when we click on this button. 
- After clicking item 4, the next slide will change this position. 
  - If we are in the last index of slide, then we it will display the first slide



## **Error**

| **Error code** | **Error Message** | **Occur Condition** | **Note** |
| --- | --- | --- | --- |

***

# 4. Signup Page
## **Summary**

Users can create new accounts here

## **Signup Page**

| **Site position** | Login/Homepage -> Signup |
| --- | --- |
| **Screen** |![Sign Up Page](https://github.com/cvn-intern/Freshemy/assets/84017841/a9227a3e-ea90-4b02-a985-55f162c1e066)|

## **Term**

| **Field** | **Occur Condition** | 
| --- | --- |
| Email| Email has to be valid ([abc@xyz.com](mailto:abc@xyz.com))| 
|| Email has to be unique |
|| Lower than 25 characters |
| Password | Password has to be strong (8-15 characters, including number, upper, lower, special) |
| Confirm Password | Confirm Password has to be strong (8-15 characters, including number, upper, lower, special) |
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
- Item 8: Error password, Weak password - this field is hidden by default
- Item 9: Confirm password input 
- Item 10: Wrong confirm password - this field is hidden by default
- Item 11: Create account button
- Item 12: Login link

## **Operations**

- Fill the first name in item 1, if item 1 isn’t filled then item 2 will be shown
- Fill the last name in item 3, if item 3 isn’t filled then item 4 will be shown
- Fill email in item 5, if email is invalid then item 6 will be shown
- Fill password in item 7, if password is weak then item 8 will be shown
- Fill confirm password in item 9, if wrong confirm password then item 10 will be shown
- When any of items 1, 3, 5, 7 and 9 violated the limit number of characters, items 2, 4, 6, 8 and 10 will be shown, and the border color of items 1, 3, 5, 7 and 9 will change to red 
- When all items are filled, click item 11 to create an account
  - If click item 11 when email has already existed in the user table, item 6 will be shown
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

***

# 5. Login Page
## **Summary**

Users can login to the website with their account.

## **Login Page**

| **Site position** | Homepage \> Login |
| --- | --- |
| **Screen**|![Login Page](https://github.com/cvn-intern/Freshemy/assets/84017841/83705993-abbf-4d75-886a-d2fe2ac73c8e)|

## **Term**

| **Field** | **Occur Condition** | 
| --- | --- |
| Email| Email has to be valid ([abc@xyz.com](mailto:abc@xyz.com))| 
|| Email has to be unique |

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

***

# 6. Change Password Page
## **Summary**

Users can change their password here

## **Change Password Page**

| **Site position** | Header -> Change password |
| --- | --- |
| **Screen** | ![header-not-login-Change password](https://github.com/cvn-intern/Freshemy/assets/83505991/0237a302-799e-4b02-ad5c-1a2e93ceb4c4)|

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
| CHANGE_PASSWORD_003| Must be the same with new password | When input of item 5 is different from item 3 | New error message |
| CHANGE_PASSWORD_004| Required input | When inputs are blank | New error message |

***

# 7. Forget Password Page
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
- When item 1 is filled, click item 3 to get verify link sent to email
- Click item 4 to go to Login page
- Click item 5 to back to Signup page


## **Error**

| **Error code** | **Error Message** | **Occur Condition** | **Note** |
| --- | --- | --- | --- |
| FORGOT_PASSWORD_001| Invalid email | When the email isn’t valid | |
| FORGOT_PASSWORD_002| Required input | When the input is blank | |
| FORGOT_PASSWORD_003| Wrong format | When the email isn’t well-formatted| |

***

# 8. Reset Password Page
## **Summary**

Users can reset passwords here.

## **Forgot password**

| **Site position** | Verify link -> Reset password |
| --- | --- |
| **Screen** |![resetpassword](https://github.com/cvn-intern/Freshemy/assets/101402004/2d034001-5abc-43ba-b0cd-a0b49532aabe)|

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

***

# 9. My Profile Page
## **Summary**

- User can check and update their own profile here
- User can also logout here

## **My Profile Page**

| **Site position** | Header -> My profile |
| --- | --- |
| **Screen** | ![mprofile](https://github.com/cvn-intern/Freshemy/assets/101402004/1424bb98-9881-493b-a722-281798aaf1a4) |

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

***

# 10. Author Profile Page
## **Summary**
Users can see the author's profile with (avatar, name, about, and list of author’s courses) 

## **My Profile Page**

| **Site position** | Homepage -> List All Course Page -> Course Detail -> Author Profile Page |
| --- | --- |
| **Screen** | ![header-not-login-Profile author page](https://github.com/cvn-intern/Freshemy/assets/83505991/751bc558-203a-4deb-a640-314f46a8799b)|

## **Item descriptions**

- Item 1: Author’s avatar
- Item 2: Author’s name
- Item 3: Author’s description
- Item 4: Course in the list of author’s courses

## **Operations**

Users can click on item-4 to see the course's detail


## **Error**

| **Error code** | **Error Message** | **Occur Condition** | **Note** |
| --- | --- | --- | --- |
## **Summary**
Users can see the author's profile with (avatar, name, about, and list of author’s courses) 

## **My Profile Page**

| **Site position** | Homepage -> List All Course Page -> Course Detail -> Author Profile Page |
| --- | --- |
| **Screen** | ![header-not-login-Profile author page](https://github.com/cvn-intern/Freshemy/assets/83505991/751bc558-203a-4deb-a640-314f46a8799b)|

## **Item descriptions**

- Item 1: Author’s avatar
- Item 2: Author’s name
- Item 3: Author’s description
- Item 4: Course in the list of author’s courses

## **Operations**

Users can click on item-4 to see the course's detail


## **Error**

| **Error code** | **Error Message** | **Occur Condition** | **Note** |
| --- | --- | --- | --- |

***

# 11. List All Courses Page
## **Summary**

Users can see all the courses that the website has.

## **List All Courses**

| **Site position** | Homepage \> Courses |
| --- | --- |
| **Screen** | ![header-not-login-List All Course (3)](https://github.com/cvn-intern/Freshemy/assets/83505991/8e91b848-f612-4b6d-a1c3-c9d37c137ade)|


## **Item descriptions**

- Item-1: Filter button
- Item-2: Sorting button dropdown
- Item-3: List of filter in dropdown list
- Item-4: Choice filter by rating star
- Item-5: Choice filter by category
- Item-6: The course
- Item-7: Link to the author profile
- Item-8: Previous button
- Item-9: Next button
- Item-10: Number of the page

## **Operations**
- Click item-2 to dropdown a list of standard sort.
- Click item-3 to sort by the standard you choose.
- Click item-4 to filt by the specific star you choose.
- Click item-5 to filt by the specific category you choose.
- Click item-6 to link to the detail course page.
- Click item-7 to move to author profile page.
- List of the enrolled courses will be splitted into many pages, starting with the number 1,2 and so on.
- To the previous page, click the item 4. If the current page is number 1, this item will be disabled and cannot be clicked.
- Go to the next page, click the item 5. If the current page is the last page, this item will be disabled and cannot be clicked.
- Click the item 10 with a specific number to go to the specific page, this will display 2 numbers, the next number and the previous number. Also the number of the last page will be displayed.

***

# 12. Enrolled Courses Page
## **Summary**

Users can see all their enrolled courses.

## **Enrolled courses**

| **Site position** | Homepage \> Enrolled Courses |
| --- | --- |
| **Screen** | ![header-not-login-Enrolled course](https://github.com/cvn-intern/Freshemy/assets/83505991/9f629625-6565-48b5-a41e-d71cfb6d1908)|

## **Item descriptions**

- Item-1: Search bar for the enrolled courses
- Item-2: The course
- Item-3: Course author
- Item-4: Previous page button
- Item-5: Next page button
- Item-6: Number of the page

## **Operations**

- Input the keyword to the item-1 and enter on the keyboard to search the course you want in the enrolled course list.
- Item-2 is the information of the course (description, author, rating score, status, attendees), click it will direct you to the details of that course.
- List of the enrolled courses will be splitted into many pages, starting with the number 1,2 and so on.
- To the previous page, click the item 4. If the current page is number 1, this item will be disabled and cannot be clicked.
- Go to the next page, click the item 5. If the current page is the last page, this item will be disabled and cannot be clicked
- Click the item 6 with a specific number to go to the specific page, this will display 2 numbers, the next number and the previous number. Also the number of the last page will be displayed.

## **Error**

| **Error code** | **Error Message** | **Occur Condition** | **Note** |
| --- | --- | --- | --- |
| 0001 | Cannot search | When user search without entering any keyword | Do not direct to the result page |

***

# 13. My Course Page
## **Summary**

- Users who have already been logged in can view all their courses which they created and uploaded videos on each course.

## **Course Detail Page [User]**

| **Site position** | Header -> My course |
| --- | --- |
| **Screen** |![My Course Page](https://github.com/cvn-intern/Freshemy/assets/84017841/0da515a5-c5a2-4abe-b7ca-b9197ac1c291)|
## **Item descriptions**

- Item 1: Search my course.
- Item 2: Course card
- Item 3: Create new course button 
- Item 4: Course card option
- Item 5: Edit course button
- Item 6: Delete course button
- Item 7: Previous page button
- Item 8: Page number 
- Item 9: Next page button
- Item 10: Delete confirm button
- Item 11: Cancel delete operation button

## **Operations**

- Fill input in item 1, press enter to search
- Each item 2 will display information of course: name, summary, author, rating, status, number of attendee
- Click item 3 to navigate to create course page
- Each item 2 will contains its own item 4, click item 4 to open dropdown
    + Click item 5 to navigate to edit course page
    + Click item 6 to open delete course pop-up
        * Click item 10 to confirm delete course
        * Click item 11 to cancel
- Each page will contains 5 item 1
    + Click item 7 to go to previous page, disabled when on first page
    + Click item 9 to go to next page, disabled when on last page
    + Click on page number to navigate to that page


## **Error**

| **Error code** | **Error Message** | **Occur Condition** | **Note** |
| --- | --- | --- | --- |

***

# 14. Course Detail Page [Guest]
## **Summary**

- Guest view course detail here
- Guest can watch sections, lessons of each sections, see comment of course
- Guest can get course


## **Course Detail Page [Guest]**

| **Site position** | Homepage -> Course detail |
| --- | --- |
|| All course - search -> Course detail |
| **Screen** |![header-not-login-Course detail (GUEST)](https://github.com/cvn-intern/Freshemy/assets/83505991/cf143afc-6e48-4330-a0e9-9737a18da59f)|

## **Term**


## **Item descriptions**

- Item 1: Each section of course 
- Item 2: Lessons of each section
- Item 3: Comment section
- Item 4: Get it button
- Item 5: Description section: More specific description
- Item 6: Information of course 


## **Operations**

- Item 6 will describe the course, it will show some information: course name, author, rating, short description, number of section
- Item 5 will describe the course more specific
- Each course will have their own sections, each section will be shown by item 1, when guest click item 1 it will shown section’s detail contains section’s lessons - item 2
- When click item 2, guest will go to lesson’s detail, contain preview video of that lesson and detail of lesson
- Item 3 will be the comment section, guest can read comments of subscribers of the course here, each comment will have the user name, avatar, comment and comment date, rating
- When guest click item 4, go to Login page

## **Error**

| **Error code** | **Error Message** | **Occur Condition** | **Note** |
| --- | --- | --- | --- |

***

# 15. Course Detail Page [User]
## **Summary**

- User view course detail here
- User can watch sections, lessons of each section, see comment of course
- User can get course, vote, or go to watch video page

## **Course Detail Page [User]**

| **Site position** | Homepage -> Course detail |
| --- | --- |
|| All course - search -> Course detail |
|| Enrolled course -> Course detail |
| **Screen** | ![coursedetailuser](https://github.com/cvn-intern/Freshemy/assets/101402004/ed2bc5f9-f97c-420b-9b52-c9c707b902d3)|

## **Item descriptions**

- Item 1: Lessons of each section
- Item 2: Each section of course  
- Item 3: Comment section
- Item 4: Description section: More specific description 
- Item 5: Vote button
- Item 6: Unsubscribe button
- Item 7: Information of course
- Item 8: Get it button
- Item 9: Comment, limit length in frontend
- Item 10: Vote
- Item 11: Save vote
- Item 12: Cancel vote



## **Operations**

- Item 7 will describe the course, it will show some information: course name, author, rating, short description, number of sections
- Item 4 will describe the course more specific
-  Each course will have their own sections, each section will be shown by item 1, when user click item 1 it will show section’s detail contains section’s lessons - item 2
-  When click item 2, user will go to lesson’s detail
    + Lesson's detail contains preview of video if user hasn't subscribed
    + Lesson's detail contains video if user subscribed.
-  Item 3 will be the comment section, user can read comments of attendees of the course here, each comment will have the attendee’s name, avatar, comment, rating and comment date
-  If user hasn’t attended to course, item 8 will be shown, click item 8 to become attendee, when become attendee, item 8 change to item 5, 6
-  When user click item 5, vote pop up appears
    + User will choose rating in item 10.
    + Comment in item 9 if needed, limits comment length in frontend
    + Then click item 11 to save vote.
    + Or click item 12 to end vote operation.
-  When user click item 6, user become not-attendee, item 5, 6 will turn to 8

## **Error**

| **Error code** | **Error Message** | **Occur Condition** | **Note** |
| --- | --- | --- | --- |

***

# 16. Course Detail Page [Author]
## **Summary**

- Users can view course detail here
- Users can watch sections, lessons of each section, see comments on course
- Users can edit, delete course

## **Course Detail Page [Author]**

| **Site position** | Homepage -> Course detail |
| --- | --- |
|| All course - search -> Course detail |
|| Enrolled course -> Course detail |
|| My course -> Course detail |
| **Screen** | ![Course Detail Page [Author]](https://github.com/cvn-intern/Freshemy/assets/70811800/c70533a8-0f03-4ca8-b9c9-ee448937dedd)|

## **Item descriptions**

- Item 1: Description section: More specific description
- Item 2: Lessons of each section
- Item 3: Each section of course  
- Item 4: Comment section
- Item 5: Edit button
- Item 6: Delete button
- Item 7: Information of course 
- Item 8: Confirm delete button
- Item 9: Cancel delete button

## **Operations**

- Item 7 will describe the course, it will show some information: course name, author, rating, short description, number of section
- Item 1 will describe the course more specific
- Each course will have their own sections, each section will be shown by item 2, when user click item 2 it will shown section’s detail contains section’s lessons - item 3
- When click item 3, user will go to lesson’s detail, contain preview video of that lesson and detail of lesson
- Item 4 will be the comment section, user can read comments of attendees of the course here, each comment will have the attendee’s name, avatar, comment, rating and comment date
- When user click item 5, change the page to Edit course page
- When user click item 6, Delete course pop up appears
  - Click item 8 to confirm delete (cannot undo)
  - Click item 9 to cancel delete operation

## **Error**

| **Error code** | **Error Message** | **Occur Condition** | **Note** |
| --- | --- | --- | --- |

***

# 17. Create New Course Page
## **Summary**

Users who have already been logged in can create a new course and upload the many videos by themselves.

## **Create New Course Page**

| **Site position** | Homepage > My course -> Create Course |
| --- | --- |
| **Screen** |![Create New Course](https://github.com/cvn-intern/Freshemy/assets/70811800/653cf24c-3d1f-4eb8-9b69-dfb1061c978f) |

## **Item descriptions**

- Item-1: Image/Logo of course
- Item-2: Input title of course
- Item-3: Drop down category
- Item-4: Drop down status
- Item-5: Input summary course
- Item-6: Textarea course’s description 
- Item-7: Button save
- Item-8: Button cancel
- Item-9: Options of drop down category
- Item-10: Options of drop down status
- Item-11: Text summary's error

## **Operations**
- Users click on item-1 to upload photos from the computer to the system
- User enters course name in item-2 
- User selects the category corresponding to the course in item-3 
  - The select dialog box appears with the corresponding category options in item-9 
  - Users can choose many different categories 
- The user selects the status corresponding to the course in item-3 
  - The select dialog box appears with the corresponding status options in item-10 
- User enters course summary and detailed course description in item-5 and item-6 
- After filling in all the fields, the user chooses item-7 to create a new course or press item-8 to cancel the operation

## **Error**

| **Error code** | **Error Message** | **Occur Condition** | **Note** |
| -- | -- | -- | -- |
| CREATE_COURSE_001 | Title is required | When a user creates a new course without entering a title. | New error message |
| CREATE_COURSE_002 | Description is required | When a user creates a new course without entering a description. | New error message |
| CREATE_COURSE_003 | Summary is required | When a user creates a new course without entering a summary. | New error message |
| CREATE_COURSE_004 | Category is required | When a user creates a new course without choosing category. | New error message |

***

# 18. Edit Course Detail Page
## **Summary**

- Users can edit their course’s detail here

## **Course Detail Page [User]**

| **Site position** | Course detail (author) -> Edit course |
| --- | --- |
| **Screen** | ![editcourse](https://github.com/cvn-intern/Freshemy/assets/101402004/c2f84c3b-320c-4226-990b-18a54b367e3b) |

## **Item descriptions**

- Item 1: Logo
- Item 2: Title input
- Item 3: Category dropdown 
- Item 4: Description input
- Item 5: Summary input 
- Item 6: Status dropdown
- Item 7: Status dropdown detail
- Item 8: Category dropdown detail
- Item 9: Save button 
- Item 10: Cancel button
- Item 11: New section’s name input
- Item 12: Add section button
- Item 13: Section’s card
- Item 14: Lesson’s card in session
- Item 15: Add lesson button
- Item 16: Edit section button
- Item 17: Delete section button
- Item 18: Edit section’s name input
- Item 19: Error section’s name input - this field is hidden by default
- Item 20: Save edit section’s name button
- Item 21: Cancel edit section’s name button 
- Item 22: Edit lesson button
- Item 23: Delete lesson button
- Item 24: Confirm delete button
- Item 24: Cancel delete button



## **Operations**

- Item 1 will show the logo, click on it to change logo
- Item 2 will show title
- Item 3 will show all the categories, click on it will dropdown item 8
    + Choose categories of the course here (multi options)
- Item 4 will show description
- Item 5 will show summary
- Item 6 will show status, click on it will dropdown item 7
    + Choose the status of the course here (1 option)
- Item 9 to save change to course delta
- Item 10 will cancel edit detail operation
- Fill item 11 with new section’s name
- Click item 12 to add new section to course
- Click item 13 to show list of item 14
- Click item 15 to go show pop-up add lesson/video
- Click item 16 to show pop-up edit section’s name
    + Fill section’s name into item 18
    + Click item 20 to save, if click when 18 is blank then item 19 will be shown
    + Click item 21 to cancel edit section’s name
    + Click item 17 to delete the section, the delete popup will appear
        * Click item 24 to confirm delete 
        * Click item 25 to cancel delete
- Click item 22 to edit lesson
- Click item 23 to delete lesson, the delete popup will appear
    + Click item 24 to confirm delete 
    + Click item 25 to cancel delete


## **Error**

| **Error code** | **Error Message** | **Occur Condition** | **Note** |
| --- | --- | --- | --- |
| COURSE_DETAIL_001 | Required input | When required field is blank | |


***
