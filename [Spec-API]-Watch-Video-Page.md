# **Watch Video Page API**

## **Watch Video Page**

### **Summary** : 

This API will select the section, lesson of the course

### **Endpoint** :

- GET: _/api/courses/learn/{slug}_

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

                "author":{

                            "first_name": string,

                            "last_name": string,

                            "id": number

                         },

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
| 200| Get data successfully | Get course section, lesson data successfully, return data|
| 400| Bad request | Bad request |
| 404| Can't find requested resource| Course section, lesson data doesn't exist in the database |
| 500| Internal Server | Server is down |
