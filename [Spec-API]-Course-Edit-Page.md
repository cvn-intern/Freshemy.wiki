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
        "Authorization": "Bearer tokennnnnnnnnn"
    }
```
### **Request Body** :

| **Params** | **Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| course\_id | number | true | course identifier |
| thumbnail | file | true | course thumbnail file |

### **Response** :

- Success:
```json
    {

        "success" : true,

        "message": string,

        "status_code": number
    }
```
- Failure:
```json
    {

        "success": false,

        "message": string,

        "status_code": number

    }
```
### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 401: If Unauthorized
- 500: If the server is down

## **Edit course information**

### **Summary** : 

This API will change the course information

**Endpoint** :

- PUT: _/api/courses/change-information_

**Header :**

- headers:
```json
    {

        "Authorization": "Bearer tokennnnnnnnnn"

    }
```
### **Request Body** :

| **Params** | **Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| course\_id | number | true | course identifier |
| title | string | true | title of course |
| slug | string | true | slug of course |
| summary | string | true | summary of course |
| description | string | true | description of course |
| categories | array\<int\> | true | list category of course |

### **Response** :

- Success:
```json
    {

        "success" : true,

        "message": string,

        "status_code": number

    }
```
- Failure:
```json
    {

        "success": false,

        "message": string,

        "status_code": number

    }
```
### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 401: If Unauthorized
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

        "Authorization": "Bearer tokennnnnnnnnn"

    }
```
### **Request Param** :

| **Params** | **Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| id | number | true | course identifier |

### **Response** :

- Success:
```json
    {

        "success" : true,

        "message": string,

        "status_code": number,

        "data":{

                "thumbnail": string,

                "id": number,

                "status": boolean,

                "categories": array\<int\>,

                "summary": string,

                "description": string,

                "title": string,

                "sections":[

                            {

                                "title": string,

                                "updated_at": string,

                                "lessons": [

                                            "title": string,

                                            "url_video": string

                                          ]

                            }

                          ]

               }
    }
```
- Failure:
```json
    {

        "success": false,

        "message": string,

        "status_code": number

    }
```
### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 401: If Unauthorized
- 404: If the server cannot find the requested resource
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

       "Authorization": "Bearer tokennnnnnnnnn"

    }
```
### **Request Body** :

| **Params** | **Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| title | string | true | title of section |
| course\_id | number | true | course identifier |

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

        "status_code": number

    }
```
### **Status code** :

- 201: If successfully created
- 400: If the request is failed
- 401: If Unauthorized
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

       "Authorization": "Bearer tokennnnnnnnnn"

    }
```
### **Request Param** :

| **Params** | **Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| id | number | true | section identifier  |

### **Response** :

- Success:
```json
    {

        "success" : true,

        "message": string,

        "status_code": number,

        "data":{

                    "id": number,

                    "title": string

                }
    }
```
- Failure:
```json
    {

        "success": false,

        "message": string,

        "status_code": number

    }
```
### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 401: If Unauthorized
- 404: If the server cannot find the requested resource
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

        "Authorization": "Bearer tokennnnnnnnnn"

    }
```
### **Request Param** :

| **Params** | **Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| id | number | true | section identifier |

### **Response** :

- Success:
```json
    {

        "success" : true,

        "message": string,

        "status_code": number,

    }
```
- Failure:
```json
    {

        "success": false,

        "message": string,

        "status_code": number

    }
```
### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 401: If Unauthorized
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

        "Authorization": "Bearer tokennnnnnnnnn"

    }
```
### **Request Param** :

| **Params** | **Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| id | number | true | section identifier |

### **Request Body** :

| **Params** | **Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| title | string | true | title of section |

### **Response** :

- Success:
```json
    {

        "success" : true,

        "message": string,

        "status_code": number,

    }
```
- Failure:
```json
    {

        "success": false,

        "message": string,

        "status_code": number

    }
```
### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 401: If Unauthorized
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

        "Authorization": "Bearer tokennnnnnnnnn"

    }
```
### **Request Body** :

| **Params** | **Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| video | file | true | video files of the lesson |
| title | string | true | title of lesson |
| section\_id | number | true | section identifier |

### **Response** :

- Success:
```json
    {

        "success" : true,

        "message": string,

        "status_code": number,

    }
```
- Failure:
```json
    {

        "success": false,

        "message": string,

        "status_code": number

    }
```
## **Status code** :

- 201: If successfully created
- 400: If the request is failed
- 401: If Unauthorized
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

        "Authorization": "Bearer tokennnnnnnnnn"

    }
```
### **Request Param** :

| **Params** | **Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| id | number | true | lesson identifier |

### **Response** :

- Success:
```json
    {

        "success" : true,

        "message": string,

        "status_code": number,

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

        "status_code": number

    }
```
### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 401: If Unauthorized
- 404: If the server cannot find the requested resource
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

        "Authorization": "Bearer tokennnnnnnnnn"

    }
```
### **Request Param** :

| **Params** | **Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| id | number | true | lesson identifier |

**Request Body** :

| **Params** | **Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| title | string | true | title of lesson |
| video | file | true | video files of the course |

**Response** :

- Success:
```json
    {

        "success" : true,

        "message": string,

        "status_code": number,

    }
```
- Failure:
```json
    {

        "success": false,

        "message": string,

        "status_code": number

    }
```
### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 401: If Unauthorized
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

        "Authorization": "Bearer tokennnnnnnnnn"

    }
```
### **Request Param** :

| **Params** | **Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| id | number | true | lesson identifier |

### **Response** :

- Success:
```json
    {

        "success" : true,

        "message": string,

        "status_code": number,

    }
```
- Failure:
```json
    {

        "success": false,

        "message": string,

        "status_code": number

    }
```
### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 401: If Unauthorized
- 500: If the server is down