# **Watch Video Page API**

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
