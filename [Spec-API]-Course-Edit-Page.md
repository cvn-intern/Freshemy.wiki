# **Course Edit Page API**

## **Post thumbnail to cloudinary**

### **Summary** : 

This API will upload image to cloudinary

### **Endpoint** :

- POST: _/api/filestorage/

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
| upload_preset | string | true | preset of cloudinary |
| thumbnail | file(max: 4MB) | true | course thumbnail file |

### **Response** :

- Success:
```json
    {

        "success": true,

        "message": string,

        "status_code": number,

        "data": {

                "public_id":string,

                "width": number,

                "height": number,

                "url": string,

                "secure_url": string                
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
| 201| Upload image successfully | Upload image successfully |
| 400| Validation failed | Request body field missing|
| 401| Unauthorized | Unauthorized to upload the thumbnail of course |
| 500| Server down | Server is down |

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
| thumbnail | string | true | Url of thumbnail |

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
| 200| Change successfully | Change course information successfully |
| 400| Validation failed | Request body field missing|
| 401| Unauthorized | Unauthorized to change course information |
| 500| Server down | Server is down |

## **Get Section and lesson by course id**

### **Summary** : 

This API will select the sections and lessons that belong to that course id

**Endpoint** :

- GET: _/api/courses/{course_id}/section

**Header :**

- headers:
```json
    {

        "Authorization": "Bearer tokennnnnnnnnn"

    }
```
### **Request Params** :

| **Params** | **Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| course\_id | number | true | course identifier |

### **Response** :

- Success:
```json
{

    "success": true,

    "message": string,

    "status_code": number,
    "data":{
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
| Status code | Message | Description|
| --- | --- | --- |
| 200| Change successfully | Change course information successfully |
| 400| Validation failed | Request body field missing|
| 401| Unauthorized | Unauthorized to change course information |
| 500| Server down | Server is down |

## **Get course information**

### **Summary** : 

This API will get course information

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

    "success": true,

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
| 200| Get data successfully | Get course detail data successfully, return data |
| 400| Validation failed | Request body field missing|
| 401| Unauthorized | Unauthorized to get course detail|
| 404| Can't find requested resource | Course detail data doesn't exist in the database |
| 500| Server down | Server is down |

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

    "success": true,

    "message": string,

    "status_code": number,

    "data": {
               "id": number,
               "title": string,
               "course_id": number,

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
| 201| Create successfully | Create new section successfully |
| 400| Validation failed | Request body field missing|
| 401| Unauthorized | Unauthorized to create new section |
| 500| Server down | Server is down |

## **Get section**

### **Summary** : 

This API will select a section based on the Id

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

        "success": true,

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
| Status code | Message | Description|
| --- | --- | --- |
| 200| Get data successfully | Get section data successfully, return data |
| 400| Validation failed | Request body field missing|
| 401| Unauthorized | Unauthorized to get section data|
| 404| Can't find requested resource | Section data doesn't exist in the database |
| 500| Server down | Server is down |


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

    "success": true,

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
| Status code | Message | Description|
| --- | --- | --- |
| 200| Delete successfully | Delete section data successfully |
| 400| Validation failed | Request body field missing|
| 401| Unauthorized | Unauthorized to delete section |
| 500| Server down | Server is down |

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

    "success": true,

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
| Status code | Message | Description|
| --- | --- | --- |
| 200| Update successfully | Update section successfully|
| 400| Validation failed | Request body field missing|
| 401| Unauthorized | Unauthorized to update section |
| 500| Server down | Server is down |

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
| video(max: 100MB) | file | true, (file type : mp4,mov,mkv) | video files of the lesson |
| title | string | true | title of lesson |
| section\_id | number | true | section identifier |

### **Response** :

- Success:
```json
{

    "success": true,

    "message": string,

    "status_code": number,

    "data": {
               "id": number,
               "title": string,
               "section_id": number,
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
## **Status code** :
| Status code | Message | Description|
| --- | --- | --- |
| 201| Create successfully | Create lesson successfully|
| 400| Validation failed | Request body field missing|
| 401| Unauthorized | Unauthorized to create lesson |
| 500| Server down | Server is down |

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

    "success": true,

    "message": string,

    "status_code": number,

    "data":{

                id: number,

                url_video: string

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
| 200| Get data successfully | Get lesson data successfully, return data|
| 400| Validation failed | Request body field missing|
| 401| Unauthorized | Unauthorized to get lesson data |
| 404| Can't find requested resource | Lesson data doesn't exist in the database |
| 500| Server down | Server is down |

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
| video(max: 100MB) | file, (file type: mp4, mov, mkv) | true | video files of the course |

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
| Status code | Message | Description|
| --- | --- | --- |
| 200| Update successfully |Update lesson successfully|
| 400| Validation failed | Request body field missing|
| 401| Unauthorized | Unauthorized to update lesson |
| 500| Server down | Server is down |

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

    "success": true,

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
| Status code | Message | Description|
| --- | --- | --- |
| 200| Delete successfully | Delete lesson successfully|
| 400| Validation failed | Request body field missing|
| 401| Unauthorized | Unauthorized to delete lesson |
| 500| Server down | Server is down |