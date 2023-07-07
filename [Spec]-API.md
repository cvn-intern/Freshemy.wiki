# **HomePage API**

## **Search My Courses**

### **Summary** : 

This API will select the top 10 most registered courses

### **Endpoint** :

- GET: _/api/courses/top-10_

### **Request body** :

- None

### **Response** :

- Success:
```json
{

"success" : true,

"message": String,

"status\_code": number

"data":[

{

thumbnail: string,

author: string,

rate: number,

categories:[

{

id: number,

title: string,

}

],

title: string,

id: number

}

]

}
```

```json
- Failure:

{

"success": false,

"message": string,

"status\_code": number

}
```
### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 500: If the server is down

## **Get all categories**

### **Summary** : 

This API will select all the categories

### **Endpoint** :

- GET: _/api/categories/get-all_

### **Request body** :

- None

### **Response** :

- Success:
```json
{

"success" : true,

"message": string,

"status\_code": number

"data":[

{

title: string,

id: number

}

]

}
```

```json
- Failure:

{

"success": false,

"message": string,

"status\_code": number

}
```
### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 500: If the server is down

# **All Courses Page API**

## **Select courses**

### **Summary** : 

This API will select and then filter, sort, and search based on the params passed in the request body

### **Endpoint** :

- POST: _/api/courses/paging_

### **Request Body** :

| **params** | **type** | **required** |
| --- | --- | --- |
| page\_index | number | true |
| keyword | string | false |
| categories | array\<int\> | false |
| sort\_by | string | false |

### **Response** :

- Success:
```json
{

"success" : true,

"message": string,

"status\_code": number

"data":{

total\_page: number,

total\_record: number,

courses:[

{

thumbnail: string,

author:{

first\_name: string,

last\_name: string,

id: number

},

rate: number,

categories:[

{

id: number,

title: string

}

],

title: string,

id: number,

summary: string,

status: boolean,

attendees: number

}

]

}
```
```json
- Failure:

{

"success": false,

"message": string,

"status\_code": number

}
```json
### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 500: If the server is down

# **Enrolled Course Page API**

## **Search your own courses**

### **Summary** : 

Search for the course you've signed up for

### **Endpoint** :

- GET: _/api/courses/search-enrolled?&pageIndex={page\_index}&keyword={keyword}_

### **Header :**

- headers:{

Authorization: "Bearer tokennnnnnnnnn"

}

### **Request Body** :

| **params** | **type** | **required** |
| --- | --- | --- |
| page\_index | number | true |
| keyword | string | false |

### **Response** :

- Success:
```json
{

"success" : true,

"message": string,

"status\_code": number

"data":{

total\_page: number,

total\_record: number,

courses:[

{

id: number,

title: string,

summary: string,

rate: number

author: string

category: array

number\_section: number,

}

]

}

}
```
```json
- Failure:

{

"success": false,

"message": string,

"status\_code": number

}
```
### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 500: If the server is down

# **Login page API**

### **Summary** : 

This is the API used to login

### **Endpoint** :

- POST: _/api/auth/login_

### **Request body** :

| params | type | required |
| --- | --- | --- |
| email | string | true |
| password | string | true |

### **Response** :
```json
- Success:

{

"success" : true,

"message": string,

"status\_code": number

"data":{

token: string

}

}
```
```json
- Failure:

{

"success": false,

"message": string,

"status\_code": number

}
```
### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 500: If the server is down

# **Signup page API**

### **Summary** : 

This is the API used to register user accounts

### **Endpoint** :

- POST: _/api/auth/signup_

**Request body** :

| params | type | required |
| --- | --- | --- |
| first\_name | string | true |
| last\_name | string | true |
| email | string | true |
| password | string | true |

### **Response** :

- Success:
```
{

"success" : true,

"message": string,

"status\_code": number

}
```
```json
- Failure:

{

"success": false,

"message": string,

"status\_code": number

}
```
### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 500: If the server is down

# **My Profile Page API**

## **Edit user avatar**

### **Summary** : 

This api will change the user's avatar

### **Endpoint** :

- PATCH: _/api/users/change-avatar_

**Header :**
```json
- headers:{

Authorization: "Bearer tokennnnnnnnnn"

}
```
### **Request Body** :

| **params** | **type** | **required** |
| --- | --- | --- |
| avatar | file | true |

### **Response** :

- Success:
```json
{

"success" : true,

"message": string,

"status\_code": number

}
```

```json
- Failure:

{

"success": false,

"message": string,

"status\_code": number

}
```
### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 500: If the server is down

## **Edit user information**

### **Summary** : 

This api will change the user's information

### **Endpoint** :

- PUT: _/api/users/change-information_

### **Header :**
```json
- headers:{

Authorization: "Bearer tokennnnnnnnnn"

}
```
### **Request Body** :

| **params** | **type** | **required** |
| --- | --- | --- |
| last\_name | string | true |
| first\_name | string | true |
| description | string | true |

### **Response** :

- Success:
```json
{

"success" : true,

"message": string,

"status\_code": number

}
```
- Failure:
```json
{

"success": false,

"message": string,

"status\_code": number

}
```
### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 500: If the server is down

# **Create Course Page API**

## **Create Course**

### **Summary** : 

This API will create a course

### **Endpoint** :

- POST: _/api/courses/_

**Header :**
```json
- headers:{

Authorization: "Bearer tokennnnnnnnn"

}
```
### **Request Body** :

| **params** | **type** | **required** |
| --- | --- | --- |
| title | string | true |
| slug | string | true |
| status | boolean | true |
| description | string | true |
| summary | string | true |
| categories | array\<int\> | true |
| thumbnail | file | true |

### **Response** :

- Success:
```json
{

"success" : true,

"message": string,

"status\_code": number

}
```
- Failure:

{

"success": false,

"message": string,

"status\_code": number

}
```json
### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 500: If the server is down

### **Logout**

### **Summary** : 

This API will log out the user account

### **Endpoint** :

- POST: _/api/auth/logout_

**Request Body** :

- None

**Response** :

- Success:
```json
{

"success" : true,

"message": string,

"status\_code": number

}
```


- Failure:
```json
{

"success": false,

"message": string,

"status\_code": number

}
```
### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 500: If the server is down

## **Get user information**

### **Summary** : 

This API will log out the user account

### **Endpoint** :

- GET: _/api/auth/me_

**Header :**
```json
- headers:{

Authorization: "Bearer tokennnnnnnnnn"

}
```
### **Request Body** :

- None

**Response** :

- Success:
```json
{

"success" : true,

"message": string,

"status\_code": number,

"data":{

url\_avatar: string,

first\_name: string,

last\_name: string,

email: string,

description: string

}

}
```

```json
- Failure:

{

"success": false,

"message": string,

"status\_code": number

}
```
### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 500: If the server is down

# **MyCourses Page API**

## **Search your own courses**

### **Summary** : 

This API is used to search your own courses

### **Endpoint** :

- GET: _/api/courses/search-my-courses?pageIndex={page\_index}&keyword={keyword}_

### **Header :**

- headers:
```json
{

Authorization: "Bearer tokennnnnnnnnn"

}
```
### **Request Body** :

| **params** | **type** | **required** |
| --- | --- | --- |
| page\_index | number | true |
| keyword | string | false |

### **Response** :

- Success:
```json
{

"success" : true,

"message": string,

"status\_code": number

"data":{

total\_page: number,

total\_record: number,

courses:[

{

id: number,

title: string,

summary: string,

rate: number

author: string

category: array

number\_section: number,

}

]

}

}
```

```json
- Failure:

{

"success": false,

"message": string,

"status\_code": number

}
```
### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 500: If the server is down

## **Delete My Courses**

### **Summary** : 

This API will delete your course

### **Endpoint** :

- DELETE: _/api/courses/{id}_

### **Header :**

- headers:
```json
{

Authorization: "Bearer tokennnnnnnnnn"

}
```
### **Request body** :

| **params** | **type** | **required** |
| --- | --- | --- |
| id | number | true |

### **Response** :

- Success:
```json
{

"success" : true,

"message": string,

"status\_code": number

}
```

- Failure:
```json
{

"success": false,

"message": string,

"status\_code": number

}
```
### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 404: If the server can't find the courses
- 500: If the server is down

# **Header API**

## **Search Courses**

### **Summary** : 

This API will search every course that suits the keyword

### **Endpoint** :

- GET: _/api/courses/search-result_

### **Request body** :

- None

### **Response** :

- Success:

{

"success" : true,

"message": string,

"statusCode": number

"data":[

{

thumbnail: string,

author: string,

rate: number,

category: string,

title: string,

id: number

}

]

}

- Failure:

{

"success": false,

"message": string,

"statusCode": number

}

### **Status code** :

- 200: If the request is successful.
- 400: If the request is failed.
- 500: If the server is down.

# **Courses Detail Page API**

## **Course detail**

### **Summary** : 

This API will select the details of the course

### **Endpoint** :

- GET: _/api/courses/{slug}_

### **Request Query** :

| **params** | **type** | **required** |
| --- | --- | --- |
| slug | string | true |

### **Response** :

- Success:

{

"success" : true,

"message": string,

"status\_code": number

"data":{

id: number,

slug: string,

title: string,

categories:[

{

id: number

title: string

}

]

summary: string,

author:{

first\_name: string,

last\_name: string,

id: number

},

ratings: number,

description: string,

sections:[

{

title: string,

updated\_at: string,

lessions: [

title: string,

url\_video: string

]

}

],

created\_at: string,

updated\_at string

}

}

- Failure:

{

"success": false,

"message": string,

"statusCode": number

}

### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 500: If the server is down

## **Get list ratings of course**

### **Summary** : 

This API will select the course ratings

### **Endpoint** :

- GET: _/api/courses/{slug}/ratings?pageIndex={page\_index}_

### **Request Query** :

| **params** | **type** | **required** |
| --- | --- | --- |
| page\_index | number | true |

### **Request Params** :

| **params** | **type** | **required** |
| --- | --- | --- |
| slug | string | true |

### **Response** :

- Success:

{

"success" : true,

"message": string,

"status\_code": number

"data":{

total\_page: number,

total\_record: number

list\_ratings:[

{

url\_avatar: string,

content: string,

ratings: number,

created\_at: string,

first\_name: string,

last\_name: string

}

],

}

}

- Failure:

{

"success": false,

"message": string,

"status\_code": number

}

### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 500: If the server is down

## **Register course**

### **Summary** :

This API will register the course for the user

### **Endpoint** :

- POST: _/api/courses/registration_

### **Header :**

- headers:{

Authorization: "Bearer tokennnnnnnnnn"

}

### **Request Body** :

| **params** | **type** | **required** |
| --- | --- | --- |
| course\_id | number | true |

### **Response** :

- Success:

{

"success" : true,

"message": string,

"status\_code": number

}

- Failure:

{

"success": false,

"message": string,

"status\_code": number

}

### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 500: If the server is down

## **Unsubscribe course**

### **Summary** : 

This API will unsubscribe from the course

### **Endpoint** :

- POST: _/api/courses/unsubscribe_

### **Header :**

- headers:{

Authorization: "Bearer tokennnnnnnnnn"

}

### **Request Body** :

| **params** | **type** | **required** |
| --- | --- | --- |
| course\_id | number | true |

**Response** :

- Success:

{

"success" : true,

"message": string,

"status\_code": number

}

- Failure:

{

"success": false,

"message": string,

"status\_code": number

}

### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 500: If the server is down

## **Rating course**

### **Summary** : 

This API will rate the course and comment

### **Endpoint** :

- POST: _/api/courses/rating_

### **Header :**

- headers:{

Authorization: "Bearer tokennnnnnnnnn"

}

### **Request Body** :

| **params** | **type** | **required** |
| --- | --- | --- |
| course\_id | number | true |
| ratings | number | true |
| content | number | true |

### **Response** :

- Success:

{

"success" : true,

"message": string,

"status\_code": number

}

- Failure:

{

"success": false,

"message": string,

"status\_code": number

}

### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 500: If the server is down

# **Course Edit Page API**

## **Edit thumbnail**

### **Summary** : 

This API will change the course thumbnail

### **Endpoint** :

- PATCH: _/api/courses/change-thumbnail_

**Header :**

- headers:{

Authorization: "Bearer tokennnnnnnnnn"

}

### **Request Body** :

| **params** | **type** | **required** |
| --- | --- | --- |
| course\_id | number | true |
| thumbnail | file | true |

### **Response** :

- Success:

{

"success" : true,

"message": string,

"status\_code": number

- Failure:

{

"success": false,

"message": string,

"status\_code": number

}

### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 500: If the server is down

### **Edit course information**

### **Summary** : 

This API will change the course information

**Endpoint** :

- PUT: _/api/courses/change-information_

**Header :**

- headers:{

Authorization: "Bearer tokennnnnnnnnn"

}

### **Request Body** :

| **params** | **type** | **required** |
| --- | --- | --- |
| course\_id | number | true |
| title | string | true |
| slug | string | true |
| summary | string | true |
| description | string | true |
| categories | array\<int\> | true |

### **Response** :

- Success:

{

"success" : true,

"message": string,

"status\_code": number

- Failure:

{

"success": false,

"message": string,

"statusc\_ode": number

}

### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 500: If the server is down

## **Get course information**

### **Summary** : 

This API will change the course information

### **Endpoint** :

- GET: _/api/courses/{id}_

### **Header :**

- headers:{

Authorization: "Bearer tokennnnnnnnnn"

}

### **Request Param** :

| **params** | **type** | **required** |
| --- | --- | --- |
| id | number | true |

### **Response** :

- Success:

{

"success" : true,

"message": string,

"statusc\_ode": number,

"data":{

thumbnail: string,

id: number,

status: boolean,

categories: array\<int\>,

summary: string,

description: string,

title: string,

sections:[

{

title: string,

updated\_at: string,

lessions: [

title: string,

url\_video: string

]

}

]

}

- Failure:

{

"success": false,

"message": string,

"status\_code": number

}

### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 500: If the server is down

## **Create section**

### **Summary** : 

This API will create a new section

### **Endpoint** :

- POST: _/api/sections/_

### **Header :**

- headers:{

Authorization: "Bearer tokennnnnnnnnn"

}

### **Request Body** :

| **params** | **type** | **required** |
| --- | --- | --- |
| title | string | true |
| course\_id | number | true |

### **Response** :

- Success:

{

"success" : true,

"message": string,

"status\_code": number,

- Failure:

{

"success": false,

"message": string,

"status\_code": number

}

### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 500: If the server is down

## **Get section**

### **Summary** : 

This API will select a section based on Id

### **Endpoint** :

- GET: _/api/sections/{id}_

### **Header :**

- headers:{

Authorization: "Bearer tokennnnnnnnnn"

}

### **Request Param** :

| **params** | **type** | **required** |
| --- | --- | --- |
| id | number | true |

### **Response** :

- Success:

{

"success" : true,

"message": string,

"status\_code": number,

"data":{

id: number,

title: string

}

- Failure:

{

"success": false,

"message": string,

"status\_code": number

}

### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 500: If the server is down

## **Delete section**

### **Summary** : 

This API will delete a section based on Id

### **Endpoint** :

- DELETE: _/api/sections/{id}_

**Header :**

- headers:{

Authorization: "Bearer tokennnnnnnnnn"

}

### **Request Param** :

| **params** | **type** | **required** |
| --- | --- | --- |
| id | number | true |

### **Response** :

- Success:

{

"success" : true,

"message": string,

"status\_code": number,

- Failure:

{

"success": false,

"message": string,

"status\_code": number

}

### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 500: If the server is down

## **Update section**

### **Summary** : 

This API will update a section based on Id

### **Endpoint** :

- PUT: _/api/sections/{id}_

### **Header :**

- headers:{

Authorization: "Bearer tokennnnnnnnnn"

}

### **Request Param** :

| **params** | **type** | **required** |
| --- | --- | --- |
| id | number | true |

### **Request Body** :

| **params** | **type** | **required** |
| --- | --- | --- |
| title | string | true |

### **Response** :

- Success:

{

"success" : true,

"message": string,

"status\_code": number,

- Failure:

{

"success": false,

"message": string,

"status\_code": number

}

### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 500: If the server is down

## **Create lesson**

### **Summary** : 

This API will create a lesson for section based on sectionId

### **Endpoint** :

- POST: _/api/lessons_

### **Header :**

- headers:{

Authorization: "Bearer tokennnnnnnnnn"

}

### **Request Body** :

| **params** | **type** | **required** |
| --- | --- | --- |
| video | file | true |
| title | string | true |
| section\_id | number | true |

### **Response** :

- Success:

{

"success" : true,

"message": string,

"status\_code": number,

- Failure:

{

"success": false,

"message": string,

"status\_code": number

}

## **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 500: If the server is down

### **Get lesson**

### **Summary** : 

This API will select a lesson based on id

### **Endpoint** :

- GET: _/api/lessons/{id}_

### **Header :**

- headers:{

Authorization: "Bearer tokennnnnnnnnn"

}

### **Request Param** :

| **params** | **type** | **required** |
| --- | --- | --- |
| id | number | true |

### **Response** :

- Success:

{

"success" : true,

"message": string,

"status\_code": number,

"data":{

id: number,

url\_video: string

}

- Failure:

{

"success": false,

"message": string,

"status\_code": number

}

### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 500: If the server is down

## **Update lesson**

### **Summary** : 

This API will update a lesson based on Id

### **Endpoint** :

- PUT: _/api/lesson/{id}_

### **Header :**

- headers:{

Authorization: "Bearer tokennnnnnnnnn"

}

### **Request Param** :

| **params** | **type** | **required** |
| --- | --- | --- |
| id | number | true |

**Request Body** :

| **params** | **type** | **required** |
| --- | --- | --- |
| title | string | true |
| video | file | true |

**Response** :

- Success:

{

"success" : true,

"message": string,

"status\_code": number,

- Failure:

{

"success": false,

"message": string,

"status\_code": number

}

### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 500: If the server is down

## **Delete lesson**

### **Summary** : 

This API will delete a lesson based on Id

### **Endpoint** :

- DELETE: _/api/lesson/{id}_

### **Header :**

- headers:{

Authorization: "Bearer tokennnnnnnnnn"

}

### **Request Param** :

| **params** | **type** | **required** |
| --- | --- | --- |
| id | number | true |

### **Response** :

- Success:

{

"success" : true,

"message": string,

"status\_code": number,

- Failure:

{

"success": false,

"message": string,

"status\_code": number

}

### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 500: If the server is down

## **Profile Author Page API**

### **Summary** : 

This API will select the basic information of the author (their course list) or the user

### **Endpoint** :

- GET: _/api/users/{id}_

### **Request Param** :

| params | type | required |
| --- | --- | --- |
| id | number | true |

**Response** :

- Success:

{

"success" : true,

"message": string,

"status\_code": number,

"data":{

first\_name: string,

last\_name: string,

}

}

- Failure:

{

"success": false,

"message": string,

"status\_code": number

}

### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 404: If the server can't find the email
- 500: If the server is down