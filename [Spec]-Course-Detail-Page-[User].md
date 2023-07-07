# **COURSE DETAIL PAGE [USER]**

## **Summary**

- User view course detail here
- User can watch sections, lessons of each section, see comment of course
- User can get course, vote, or go to watch video page

## **Course Detail Page [User]**

| **Site position** | Homepage -> Course detail |
| --- | --- |
|| All course - search -> Course detail |
|| Enrolled course -> Course detail |
| **Screen** |![coursedetail-user](https://github.com/cvn-intern/Freshemy/assets/101402004/50a5ff4f-5e40-45b4-9242-b9bcfd8b5927) |
| **Word Management** ||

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
