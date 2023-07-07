# Create New Course Page

## **Summary**

Users who have already been logged in can create a new course and upload the many videos by themselves.

## **Create New Course Page**

| **Site position** | Homepage > My course -> Create Course |
| --- | --- |
| **Screen** |![Create New Course](https://github.com/cvn-intern/Freshemy/assets/70811800/653cf24c-3d1f-4eb8-9b69-dfb1061c978f) |
| **Word Management** ||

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