# Create New Course Page

## **Summary**

Users who have already been logged in can create a new course and upload the many videos by themselves.

## **Create New Course Page**

| **Site position** | Homepage > My course -> Create Course |
| --- | --- |
| **Screen** | ![header-not-login-Create Course](https://github.com/cvn-intern/Freshemy/assets/83505991/9a336567-5431-4cd9-b175-7b31348c8328) |

## **Item descriptions**

- Item-1: Image/Logo of course
- Item-2: Text Image/Logo's error
- Item-3: Input title of course
- Item-4: Text title's error
- Item-5: Drop down category
- Item-6: Text category's error
- Item-7: Drop down status
- Item-8: Text status's error
- Item-9: Input summary course
- Item-10: Text summary's error
- Item-11: Text area course’s description 
- Item-12: Text area's error
- Item-13: Button save
- Item-14: Button cancel
- Item-15: Options of drop down category
- Item-16: Options of drop down status

## **Operations**
- Users click on item-1 to upload photos from the computer to the system
- If item-1 is empty, item-2 will be displayed
- User enters course title in item-3.
- If item-3 is empty. Item-4 will be display
- User selects the category corresponding to the course in item-5 
  - The select dialog box appears with the corresponding category options in item-15
  - Users can choose many different categories but the limit is 4 categories
- The user selects the status corresponding to the course in item-7
  - The select dialog box appears with the corresponding status options in item-16 
- User enters course summary and detailed course description in item-9 and item-11
- If item-9 is empty, item-10 will be displayed.
- If item-11 is empty, item-12 will be displayed.
- After filling in all the fields, the user chooses item-13 to create a new course or press item-14 to cancel the operation

## **Error**

| **Error code** | **Error Message** | **Occur Condition** | **Note** |
| -- | -- | -- | -- |
| CREATE_COURSE_001 | Title is required | When a user creates a new course without entering a title. | New error message |
| CREATE_COURSE_002 | Description is required | When a user creates a new course without entering a description. | New error message |
| CREATE_COURSE_003 | Summary is required | When a user creates a new course without entering a summary. | New error message |
| CREATE_COURSE_004 | Category is required | When a user creates a new course without choosing category. | New error message |