# **Courses Detail Page API**

## **Course detail**

### **Summary** : 

This API will select the details of the course

### **Endpoint** :

- GET: _/api/courses/{slug}_

### **Request Query** :

| **Params** | **Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| slug | string | true | slug of the course |

### **Response** :

- Success:
```json
{

    "success": true,

    "message": string,

    "status_code": number

    "data":{

                "id": number,

                "slug": string,

                "title": string,
                
                "thumbnail": string,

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

                "thumbnail": string,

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

                "updated_at": string,

                "status": boolean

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
| Status code | Message | Description|
| --- | --- | --- |
| 200| Get data successfully | Get course detail data successfully, return data|
| 400| Bad request | Bad request |
| 404| Can't find requested resource| Course detail data doesn't exist in the database |
| 500| Internal Server | Server is down |

## **Get list ratings of course**

### **Summary** : 

This API will select the course ratings

### **Endpoint** :

- GET: _/api/courses/{slug}/ratings?page_index={page\_index}_

### **Request Query** :

| **params** | **type** | **required** | **Description** |
| --- | --- | --- | --- |
| page\_index | number | true | page index to get data |

### **Request Params** :

| **Params** | **Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| slug | string | true | slug of the course | 

### **Response** :

- Success:
```json
{

    "success": true,

    "message": string,

    "status_code": number

    "data":{

                "total_page": number,

                "total_record": number

                "list_ratings":[

                                    {

                                        "id":number                                        

                                        "url_avatar": string,

                                        "content": string,

                                        "ratings": number,

                                        "created_at": string,

                                        "first_name": string,

                                        "last_name": string,

                                        "user_id":number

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
| Status code | Message | Description|
| --- | --- | --- |
| 200| Get data successfully | Get course rating data successfully, return data|
| 400| Validation failed | Request body field missing|
| 404| Cannot find requested resource| Course rating data doesn't exist in the database |
| 500| Internal Server | Server is down |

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

| **Params** | **Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| course\_id | number | true | course identifier |

### **Response** :

- Success:
```json
{

    "success": true,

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
| Status code | Message | Description|
| --- | --- | --- |
| 200| Subscribe successfully | Subscribe course successfully |
| 400| Bad request | Bad request |
| 400| Course id is required |  Course id in request body is missing  |
| 400| Course id must be a number | Course id in request body is not a number |
| 401| You don't have authorization | Unauthorized to subscribe course |
| 500| Internal Server | Server is down |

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

| **Params** | **Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| course\_id | number | true | course identifier |

**Response** :

- Success:
```json
{

    "success": true,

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
| Status code | Message | Description|
| --- | --- | --- |
| 200| Unsubscribe successfully | Unsubscribe course successfully|
| 400| Bad request | Bad request |
| 400| Course id is required |  Course id in request body is missing  |
| 400| Course id must be a number | Course id in request body is not a number |
| 401| You don't have authorization | Unauthorized to subscribe course |
| 500| Internal Server | Server is down |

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

| **Params** | **Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| course\_id | number | true | course identifier |
| ratings | number | true | score of rating |
| content | string | true | content of rating |

### **Response** :

- Success:
```json
{

    "success": true,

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
| Status code | Message | Description|
| --- | --- | --- |
| 200| Rate successfully | Rate course successfully|
| 400| Validation failed | Request body field missing|
| 401| You don't have authorization| Unauthorized to rate course |
| 500| Internal Server | Server is down |