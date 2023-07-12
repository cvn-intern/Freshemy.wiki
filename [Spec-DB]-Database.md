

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

![zzzz drawio](https://github.com/cvn-intern/Freshemy/assets/98411776/9697566d-f0c2-426a-b3c4-7d8707a4468b)


**Database Management System (DBMS)**

Freshemy uses MySql to store and manage data.

- MySql is a SQL DBMS
- MySql is a relational database
- MySql stores data entities with tables and records

**Data items**

- **users**






| **Associated Data** | **Description** | **Format** |
| --- | --- | --- |
| **id (PK)** | **Identifier code** | **int** |
| **first\_name** | **User's first name** | **varchar(25)** |
| **last\_name** | **User's last name** | **varchar(25)** |
| **email** | **User's email** | **varchar(50)** |
| **password** | **User's password** | **text** |
| **dob** | **User's day of birth** | **date** |
| **created\_at** | **Day of creating account** | **date** |
| **updated\_at** | **Update's day inf (password)** | **date** |
| **url\_avatar** | **Url of avatar** | **text** |
| **token** | **Store token to verify Email and forget password** | **text** |
| **is_verify** | **data field checks that the user has verified his email or not** | **Boolean** |
| **description** | **User's description. This field default is blank. Users can write this when creating an account.** | **text** |

**ratings**

| **Associated Data** | **Description** | **Format** |
| --- | --- | --- |
| **id (PK)** | **Identifier code** | **AI int** |
| **course\_id (FK)** | **Id of the assessed course** | **Int** |
| **user\_id (FK)** | **Id of user create the rating** | **Int** |
| **score** | **User's course ratings** | **Int** |
| **content** | **Comment about this course** | **text** |
| **created\_at** | **Day of create this rating** | **date** |
| **updated\_at** | **Day of update this rating** | **date** |

**enrolled**

| **Associated Data** | **Description** | **Format** |
| --- | --- | --- |
| **id (PK)** | **Identifier code** | **int** |
| **user\_id (FK)** | **User id enrolled this course** | **int** |
| **course\_id (FK)** | **Course id was enrolled** | **int** |
| **created\_at** | **Day when user was enrolled** | **date** |
| **updated\_at** | **Day when user was update enrolled** | **date** |

**categories**

| **Associated Data** | **Description** | **Format** |
| --- | --- | --- |
| **id (PK)** | **Identifier code** | **int** |
| **title** | **Title for the course: "Life", "Sport",...** | **varchar(100)** |
| **created\_at** | **Day of create this category** | **date** |
| **updated\_at** | **Day of update this category** | **date** |

**courses**

| **Associated Data** | **Description** | **Format** |
| --- | --- | --- |
| **id (PK)** | **Identifier code** | **int** |
| **user\_id (FK)** | **Id of the user who created this course** | **int** |
| **slug** | **Slug for video** | **varchar(110)** |
| **tille** | **title for course** | **varchar(100)** |
| **summary** | **Summary about this course** | **varchar(255)** |
| **url\_thumbnail** | **Url for thumbnail of video** | **varchar(100)** |
| **description** | **More detail about this course** | **text** |
| **is\_delete** | **Var to show soft delete** | **Boolean (soft delete: 1), (default : 0)** |
| **status** | **Status of course:** | **Boolean (finish: 1), (updating : 0)** |
| **created\_at** | **Day of creating this course** | **date** |
| **updated\_at** | **Day of update this course** | **date** |

**courses\_categories**

| **Associated Data** | **Description** | **Format** |
| --- | --- | --- |
| **id (PK)** | **Identifier code** | **int** |
| **course\_id (FK)** | **Course id have category\_id** | **int** |
| **category\_id (FK)** | **Category id was assign for course\_id** | **int** |
| **created\_at** | **Day of create course** | **date** |
| **updated\_at** | **Day of update course** | **date** |

**sections**

| **Associated Data** | **Description** | **Format** |
| --- | --- | --- |
| **id (PK)** | **Identifier code** | **int** |
| **course\_id (FK)** | **Course id include this Sections** | **int** |
| **title** | **Title of Sections** | **varchar(100)** |
| **is\_delete** | **Var to show soft delete** | **Boolean (soft delete: 1), (default : 0)** |
| **created\_at** | **Day of create this Sections** | **date** |
| **updated\_at** | **Day of updating this Sections** | **date** |

**lessons**

| **Associated Data** | **Description** | **Format** |
| --- | --- | --- |
| **id (PK)** | **Identifier code** | **int** |
| **section\_id (FK)** | **Sectionsid include this lesson** | **int** |
| **title** | **title for lesson** | **varchar(100)** |
| **is\_deleted** | **Var to show soft delete** | **Boolean (soft delete: 1), (default : 0)** |
| **url\_video** | **Url of video in lesson** | **varchar(100)** |
| **created\_at** | **Day of create this lesson** | **date** |
| **updated\_at** | **Day of updating this lesson** | **date** |