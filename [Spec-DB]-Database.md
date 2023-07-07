

**Database**

**Purpose**

The database is used to store all Freshemy data. More specifically, the database stores the following entity:

- users
- ratings
- enrolled
- categories
- courses
- courses\_categories
- sections
- lessons


![Untitled](https://github.com/cvn-intern/Freshemy/assets/80274435/13c258d2-e534-45ae-bbe1-86ae8588e4e4)

**Database Management System (DBMS)**

Freshemy use MySql to store and management data.

- MySql is a SQL DBMS
- MySql is a relational database
- MySql stores data entity with tables and records

**Data items**

- **User**






| **Associated Data** | **Description** | **Format** |
| --- | --- | --- |
| **id (PK)** | **Identifier code** | **int** |
| **first\_name** | **User's first name** | **varchar(25)** |
| **last\_name** | **User's last name** | **varchar(25)** |
| **email** | **User's email** | **varchar(50)** |
| **dob** | **User's day of birth** | **date** |
| **created\_at** | **Day of creating account** | **date** |
| **update\_at** | **Update's day inf (password)** | **date** |
| **url\_avatar** | **Url of avatar** | **text** |
| **description** | **User's description. This field default is blank. User's can write this when create account.** | **text** |

**Rating**

| **Associated Data** | **Description** | **Format** |
| --- | --- | --- |
| **id (PK)** | **Identifier code** | **AI int** |
| **course\_id (FK)** | **Id of the assessed course** | **Int** |
| **user\_id (FK)** | **Id of user create the rating** | **Int** |
| **content** | **Comment about this course** | **text** |
| **created\_at** | **Day of create this rating** | **date** |

**Enrolled**

| **Associated Data** | **Description** | **Format** |
| --- | --- | --- |
| **id (PK)** | **Identifier code** | **int** |
| **user\_id (FK)** | **User id enrolled this course** | **int** |
| **course\_id (FK)** | **Course id was enrolled** | **int** |
| **created\_at** | **Day when user was enrolled** | **date** |

**Categories**

| **Associated Data** | **Description** | **Format** |
| --- | --- | --- |
| **id (PK)** | **Identifier code** | **int** |
| **title** | **Title for course: "Life", "Sport",...** | **varchar(100)** |

**Courses**

| **Associated Data** | **Description** | **Format** |
| --- | --- | --- |
| **id (PK)** | **Identifier code** | **int** |
| **user\_id (FK)** | **Id of the user who created this course** | **int** |
| **slug** | **Slug for video** | **varchar(110)** |
| **tille** | **title for course** | **varchar(100)** |
| **summary** | **Summary about this course** | **varchar(255)** |
| **url\_thumbnail** | **Url for thumbnail of video** | **varchar(100)** |
| **description** | **More detail about this course** | **text** |
| **is\_delete** | **Var to show soft delete** | **Boolean (soft delete : 1), (default : 0)** |
| **status** | **Status of course:** | **Boolean (finish : 1), (updating : 0)** |
| **created\_at** | **Day of creating this course** | **date** |
| **updated\_at** | **Day of update this course** | **date** |

**courses\_categories**

| **Associated Data** | **Description** | **Format** |
| --- | --- | --- |
| **id (PK)** | **Identifier code** | **int** |
| **course\_id (FK)** | **Course id have category\_id** | **int** |
| **category\_id (FK)** | **Category id was assign for course\_id** | **int** |
| **created\_at** | **Day of create course** | **date** |

**Sessions**

| **Associated Data** | **Description** | **Format** |
| --- | --- | --- |
| **id (PK)** | **Identifier code** | **int** |
| **course\_id (FK)** | **Course id include this session** | **int** |
| **title** | **Title of session** | **varchar(100)** |
| **is\_delete** | **Var to show soft delete** | **Boolean (soft delete : 1), (default : 0)** |
| **created\_at** | **Day of create this session** | **date** |
| **updated\_at** | **Day of updating this session** | **date** |

**Lesson**

| **Associated Data** | **Description** | **Format** |
| --- | --- | --- |
| **id (PK)** | **Identifier code** | **int** |
| **session\_id (FK)** | **Session id include this lession** | **int** |
| **title** | **title for lesstion** | **varchar(100)** |
| **is\_deleted** | **Var to show soft delete** | **Boolean (soft delete : 1), (default : 0)** |
| **url\_video** | **Url of video in lession** | **varchar(100)** |
| **created\_at** | **Day of create this lession** | **date** |
| **updated\_at** | **Day of updating this lession** | **date** |