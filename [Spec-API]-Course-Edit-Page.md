# **Course Edit Page API**

## **Edit thumbnail**

### **Summary** : 

This API will change the course thumbnail

### **Endpoint** :

- PATCH: _/api/courses/change-thumbnail_

**Header :**

- headers:
```json
    {

        Authorization: "Bearer tokennnnnnnnnn"

    }
```
### **Request Body** :

| **params** | **type** | **required** |
| --- | --- | --- |
| course\_id | number | true |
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

### **Edit course information**

### **Summary** : 

This API will change the course information

**Endpoint** :

- PUT: _/api/courses/change-information_

**Header :**

- headers:
```json
    {

        Authorization: "Bearer tokennnnnnnnnn"

    }
```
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

        "statusc\_ode": number

    }
```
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

- headers:
```json
    {

        Authorization: "Bearer tokennnnnnnnnn"

    }
```
### **Request Param** :

| **params** | **type** | **required** |
| --- | --- | --- |
| id | number | true |

### **Response** :

- Success:
```json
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

## **Create section**

### **Summary** : 

This API will create a new section

### **Endpoint** :

- POST: _/api/sections/_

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
| title | string | true |
| course\_id | number | true |

### **Response** :

- Success:
```json
    {

        "success" : true,

        "message": string,

        "status\_code": number,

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

## **Get section**

### **Summary** : 

This API will select a section based on Id

### **Endpoint** :

- GET: _/api/sections/{id}_

### **Header :**

- headers:
```json
    {

       Authorization: "Bearer tokennnnnnnnnn"

    }
```
### **Request Param** :

| **params** | **type** | **required** |
| --- | --- | --- |
| id | number | true |

### **Response** :

- Success:
```json
    {

        "success" : true,

        "message": string,

        "status\_code": number,

        "data":{

                    id: number,

                    title: string

                }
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

## **Delete section**

### **Summary** : 

This API will delete a section based on Id

### **Endpoint** :

- DELETE: _/api/sections/{id}_

**Header :**

- headers:
```json
    {

        Authorization: "Bearer tokennnnnnnnnn"

    }
```
### **Request Param** :

| **params** | **type** | **required** |
| --- | --- | --- |
| id | number | true |

### **Response** :

- Success:
```json
    {

        "success" : true,

        "message": string,

        "status\_code": number,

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

## **Update section**

### **Summary** : 

This API will update a section based on Id

### **Endpoint** :

- PUT: _/api/sections/{id}_

### **Header :**

- headers:
```json
    {

        Authorization: "Bearer tokennnnnnnnnn"

    }
```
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
```json
    {

        "success" : true,

        "message": string,

        "status\_code": number,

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

## **Create lesson**

### **Summary** : 

This API will create a lesson for section based on sectionId

### **Endpoint** :

- POST: _/api/lessons_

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
| video | file | true |
| title | string | true |
| section\_id | number | true |

### **Response** :

- Success:
```json
    {

        "success" : true,

        "message": string,

        "status\_code": number,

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

- headers:
```json
    {

        Authorization: "Bearer tokennnnnnnnnn"

    }
```
### **Request Param** :

| **params** | **type** | **required** |
| --- | --- | --- |
| id | number | true |

### **Response** :

- Success:
```json
    {

        "success" : true,

        "message": string,

        "status\_code": number,

        "data":{

                    id: number,

                    url\_video: string

               }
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

## **Update lesson**

### **Summary** : 

This API will update a lesson based on Id

### **Endpoint** :

- PUT: _/api/lesson/{id}_

### **Header :**

- headers:
```json
    {

        Authorization: "Bearer tokennnnnnnnnn"

    }
```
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
```json
    {

        "success" : true,

        "message": string,

        "status\_code": number,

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

## **Delete lesson**

### **Summary** : 

This API will delete a lesson based on Id

### **Endpoint** :

- DELETE: _/api/lesson/{id}_

### **Header :**

- headers:
```json
    {

        Authorization: "Bearer tokennnnnnnnnn"

    }
```
### **Request Param** :

| **params** | **type** | **required** |
| --- | --- | --- |
| id | number | true |

### **Response** :

- Success:
```json
    {

        "success" : true,

        "message": string,

        "status\_code": number,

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
```json
    {

        "success" : true,

        "message": string,

        "status\_code": number,

        "data":{

                    first\_name: string,

                    last\_name: string,

               }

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
- 404: If the server can't find the email
- 500: If the server is down