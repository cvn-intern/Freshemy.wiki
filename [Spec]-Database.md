# **Database**

## **Purpose**

The database is used to store all Freshemy data. More specifically, the database stores the following entity:

- users
- ratings
- enrolled
- categories
- courses
- courses\_categories
- sections
- lessons

## **Database Management System (DBMS)**

Freshemy uses MySql to store and management data.

- MySql is a SQL DBMS
- MySql is a relational database
- MySql stores data entities with tables and records

## **Data items**

### **User**

| **Associated Data** | **Description** | **Format** |
| --- | --- | --- |
| **id (PK)** | **Identifier code** | **AI int** |
| **first\_name** | **User's first name** | **varchar(25)** |
| **last\_name** | **User's last name** | **varchar(25)** |
| **email** | **User's email** | **varchar(50)** |
| **dob** | **User's day of birth** | **date** |
| **created\_at** | **Day of creating account** | **date** |
| **update\_at** | **Update's day inf like:password** | **date** |
| **url\_avatar** | **Url of avatar** | **varchar(100)** |
| **description** | **User's description. This field default is blank. Users can write this when creating account.** | **text** |

### **Rating**

| **Associated Data** | **Description** | **Format** |
| --- | --- | --- |
| **id (PK)** | **Identifier code** | **AI int** |
| **course\_id (FK)** | **Id of the assessed course** | **Int** |
| **user\_id (FK)** | **Id of user create the rating** | **Int** |
| **content** | **Comment about this course** | **text** |
| **created\_at** | **Day of create this rating** | **date** |

### **Enrolled**

| **Associated Data** | **Description** | **Format** |
| --- | --- | --- |
| **id (PK)** | **Identifier code** | **int** |
| **user\_id (FK)** | **User id enrolled this course** | **int** |
| **course\_id (FK)** | **Course id was enrolled** | **int** |
| **created\_at** | **Day when user was enrolled** | **int** |

### **Categories**

| **Associated Data** | **Description** | **Format** |
| --- | --- | --- |
| **id (PK)** | **Identifier code** | **int** |
| **title** | **Title for course: "Life", "Sport",...** | **varchar(50)** |

### **Courses**

| **Associated Data** | **Description** | **Format** |
| --- | --- | --- |
| **id (PK)** | **Identifier code** | **int** |
| **user\_id (FK)** | **Id of the user who created this course** | **int** |
| **slug** | **Slug for video** | **varchar(50)** |
| **summary** | **Summary about this course** | **varchar(100)** |
| **url\_thumbnail** | **Url for thumbnail of video** | **varchar(100)** |
| **description** | **More detail about this course** | **text** |
| **is\_delete** | **Var to show soft delete** | **boolean**** - soft delete (1)****- default (0)** |
| **status** | **Status of course** | **boolean**** - Coursefinish (1)****- Updating (0)** |
| **is\_publish** | **Publish for every one (1), private (0)** | **boolean** |
| **created\_at** | **Day of creating this course** | **date** |
| **updated\_at** | **Day of update this course** | **date** |

### **courses\_categories**

| **Associated Data** | **Description** | **Format** |
| --- | --- | --- |
| **id (PK)** | **identifier code** | **int** |
| **course\_id (FK)** | **Course id have category\_id** | **int** |
| **category\_id (FK)** | **Categori id was assign for course\_id** | **int** |
| **created\_at** | **day of create course** | **date** |

### **Sessions**

| **Associated Data** | **Description** | **Format** |
| --- | --- | --- |
| **id (PK)** | **Identifier code** | **int** |
| **course\_id (FK)** | **Course id include this session** | **int** |
| **title** | **Title of session** | **varchar(100)** |
| **is\_delete** | **Var to show soft delete** | **boolean**** - soft delete (1)****- default (0)** |
| **created\_at** | **Day of create this session** | **date** |
| **updated\_at** | **Day of updating this session** | **date** |

### **Lession**

| **Associated Data** | **Description** | **Format** |
| --- | --- | --- |
| **id (PK)** | **Identifier code** | **int** |
| **session\_id (FK)** | **Session id include this lession** | **int** |
| **is\_deleted** | **Var to show soft delete** | **boolean**** - soft delete (1)****- default (0)** |
| **url\_video** | **Url of video in lession** | **varchar(100)** |
| **created\_at** | **Day of create this lession** | **date** |
| **updated\_at** | **Day of updating this lession** | **date** |