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
```json
    {

        "success" : true,

        "message": string,

        "status_code": number

        "data":{

                    "id": number,

                    "slug": string,

                    "title": string,

                    "categories":[

                                    {

                                        "id": number

                                        "title": string

                                    }

                               ]

                    "summary": string,

                    "author":{

                                "first_name": string,

                                "last_name": string,

                                "id": number

                             },

                    "ratings": number,

                    "description": string,

                    "sections":[

                                {

                                    "title": string,

                                    "updated_at": string,

                                    "lessons": [

                                                "title": string,

                                                "url_video": string

                                              ]

                                }

                               ],

                    "created_at": string,

                    "updated_at": string

               }

    }
```
- Failure:
```json
    {

        "success": false,

        "message": string,

        "statusCode": number

    }
```
### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 404: If the server cannot find the requested resource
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
```json
    {

        "success" : true,

        "message": string,

        "status_code": number

        "data":{

                    "total_page": number,

                    "total_record": number

                    "list_ratings":[

                                    {

                                        "url_avatar": string,

                                        "content": string,

                                        "ratings": number,

                                        "created_at": string,

                                        "first_name": string,

                                        "last_name": string

                                    }

                                   ],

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
- 404: If the server cannot find the requested resource
- 500: If the server is down

## **Register course**

### **Summary** :

This API will register the course for the user

### **Endpoint** :

- POST: _/api/courses/registration_

### **Header :**

- headers:
```json
    {

        "Authorization": "Bearer tokennnnnnnnnn"

    }
```
### **Request Body** :

| **params** | **type** | **required** |
| --- | --- | --- |
| course\_id | number | true |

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

- 201: If successfully created
- 400: If the request is failed
- 401: If Unauthorized
- 500: If the server is down

## **Unsubscribe course**

### **Summary** : 

This API will unsubscribe from the course

### **Endpoint** :

- DELETE: _/api/courses/unsubscribe_

### **Header :**

- headers:
```json
    {

        "Authorization": "Bearer tokennnnnnnnnn"

    }
```
### **Request Body** :

| **params** | **type** | **required** |
| --- | --- | --- |
| course\_id | number | true |

**Response** :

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

## **Rating course**

### **Summary** : 

This API will rate the course and comment

### **Endpoint** :

- POST: _/api/courses/rating_

### **Header :**

- headers:
```json
    {

        "Authorization": "Bearer tokennnnnnnnnn"

    }
```
### **Request Body** :

| **params** | **type** | **required** |
| --- | --- | --- |
| course\_id | number | true |
| ratings | number | true |
| content | string | true |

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

- 201: If successfully created
- 400: If the request is failed
- 401: If Unauthorized
- 500: If the server is down